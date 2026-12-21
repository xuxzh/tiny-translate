# 调研：Apple Translation framework 在 LSUIElement（非 Dock）macOS App 中的接入与语言包机制

- 调研日期：2026-12-21
- 调研环境（本机实测）：macOS 27.2.1（26B131）、Xcode 27.3（27C47）、Swift 6.4.4
- SDK：`$(xcrun --sdk macosx --show-sdk-path)` → `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.sdk`（macOS 27.3 SDK）
  - 注：本机 `xcrun --show-sdk-path`（不带 `--sdk macosx`）会落到 CommandLineTools 的 macOS 27.2 SDK；需用 `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun --sdk macosx --show-sdk-path` 才能拿到 Xcode 27.3 的 SDK。
- 目标：回答 issue #3 的 1–4 四个问题（非 App Store、`LSUIElement=1`、可关闭 Sandbox 的原生 macOS 26+ App，做 `zh-Hans` ↔ `en` 互译）
- 一手来源：Apple 官方文档（developer.apple.com）、WWDC24 session 10117、macOS 26 Release Notes、本机 SDK 的 `.swiftinterface` / 头文件，以及本机实跑的探针程序。

---

## 0. 结论速览

| 问题 | 一句话答案 |
| --- | --- |
| 1. AppKit 里能不能直接代码驱动 `TranslationSession` | **能**。macOS 26+ 有 `TranslationSession(installedSource:target:)` convenience init，可在任何 AppKit 代码里直接创建；SDK 接口**没有** `@MainActor` 标注。但该 session 的 `canRequestDownloads == false`，**不能**触发语言包下载。 |
| 2. `LanguageAvailability` 判定 | `.installed` = 语言资产已下载安装可用；`.supported` = 框架支持该语言对但尚未安装；`.unsupported` = 该语言对不支持（同语种必然 unsupported）。本机实测 `zh-Hans ↔ en` 两侧均为 `.supported`（即“支持但未安装”），本机语言包列表共 21 种语言，含 `zh/Hans/CN`、`zh/Hant/TW`、`en/Latn/US`、`en/Latn/GB`。 |
| 3. 未安装时 `prepareTranslation()` | 只有 **`.translationTask` 提供的 session** 才会弹系统下载确认；直接 `init(installedSource:target:)` 创建的 session 调用 `prepareTranslation()` 直接抛 `TranslationError.notInstalled`（本机实测）。系统下载 UI 由框架代管（有进度指示器），**没有**任何公开的进度/回调 API；用户在下载中关闭进度条 → 抛 `CocoaError.userCancelled`，但下载在后台继续。 |
| 4. 限制 / 错误 / 取消 / 并发 / 离线 | 官方**未文档化**字符数上限；`translate(_:)` 文档措辞是“translates a single line of text”，批量用 `translate(batch:)`/`translations(from:)`，且**同一批次必须是同一源语言**。取消只有 macOS 26+ 的 `session.cancel()`（整个 session 作废，之后所有调用抛 `.alreadyCancelled`）。翻译在**设备端**完成，模型系统级共享，只有首次下载需要联网。 |

> **给 tiny-translate 的落点建议**：AppKit 浮动面板里用 `init(installedSource:target:)` 直接驱动翻译（无需 SwiftUI）；语言包缺失时用 `LanguageAvailability.status(from:to:)` 检测，然后由面板内嵌的一个 SwiftUI `NSHostingView` + `.translationTask` 负责“请求下载授权”这一次交互，下载完成后再走直连 session。或者干脆按 Apple 在 macOS 26 Release Notes 里的建议：让用户去“系统设置”预先下载语言。

---

## 1. AppKit 浮动面板中能否直接创建并调用 `TranslationSession`

### 1.1 可用 API（来自 SDK 接口文件）

来源：`$SDK/System/Library/Frameworks/Translation.framework/Modules/Translation.swiftmodule/arm64e-apple-macos.swiftinterface`（200 行，下同）

```swift
// macOS 15.0+：SwiftUI .translationTask 提供的 session，以及 26.0+ 的直连 init
public class TranslationSession {
    final public let sourceLanguage: Locale.Language?
    final public let targetLanguage: Locale.Language?

    // macOS 26.0+
    public var canRequestDownloads: Bool { get }
    // macOS 26.0+
    public var isReady: Bool { get async }
    // macOS 26.4+
    public struct Strategy { public static let highFidelity: Strategy; public static let lowLatency: Strategy }
    public var preferredStrategy: Strategy { get }          // macOS 26.4+

    public func translate(_ string: String) async throws -> TranslationSession.Response
    public func translate(_ string: AttributedString) async throws -> TranslationSession.Response   // macOS 26.4+
    public func translate(batch: [TranslationSession.Request]) -> TranslationSession.BatchResponse
    public func translations(from batch: [TranslationSession.Request]) async throws -> [TranslationSession.Response]
    public func prepareTranslation() async throws

    // macOS 26.0+
    public func cancel()

    // macOS 26.0+ —— 关键：不需要 SwiftUI 就能创建
    convenience public init(installedSource source: Locale.Language, target: Locale.Language?)
    // macOS 26.4+
    convenience public init(installedSource source: Locale.Language, target: Locale.Language?, preferredStrategy: TranslationSession.Strategy)
}
```

`init(installedSource:target:)` 的官方文档（Apple 明确写明这是给“没有 UI 的场景”用的）：

> “Another way for contexts where there’s no UI, you can directly initialize the TranslationSession using `init(installedSource:target:)` to translate between languages. This initializer requires that you specify which source language you use and throws an error if the languages aren’t already installed on the person’s device.”
> — <https://developer.apple.com/documentation/translation/translationsession>

> “If one or both of the languages aren’t installed on the device already, attempting to translate will throw errors. In order to get the person’s permission to download languages that aren’t already installed, translate using a `TranslationSession` provided by `.translationTask(_:action:)` or `.translationTask(source:target:action:)`.
> — <https://developer.apple.com/documentation/translation/translationsession/init(installedsource:target:)>

注意该 init **本身不抛错**（签名里没有 `throws`）：语言未安装时，错误是在后续 `translate` / `prepareTranslation` 调用时抛出的（见 §3.2 实测）。

### 1.2 并发 / actor 要求

- **接口里没有 `@MainActor`**：对 `arm64e-apple-macos.swiftinterface` 执行 `grep -c MainActor` 结果为 **0**；`TranslationSession`、`LanguageAvailability`、`TranslationSession.Configuration` 均未标注 actor 隔离，`TranslationSession` 也**没有** `Sendable` 一致性（只有 `LanguageAvailability.Status`、`TranslationSession.Response` 是 `Sendable`）。
- SwiftUI 侧的入口是 `nonisolated` 的（`$SDK/System/Library/Frameworks/_Translation_SwiftUI.framework/Modules/_Translation_SwiftUI.swiftmodule/arm64e-apple-macos.swiftinterface`）：

  ```swift
  extension SwiftUICore::View {
    nonisolated public func translationTask(_ configuration: TranslationSession.Configuration?, action: @escaping (TranslationSession) async -> Void) -> some View
    nonisolated public func translationTask(source: Locale.Language? = nil, target: Locale.Language? = nil, action: @escaping (TranslationSession) async -> Void) -> some View
    nonisolated public func translationTask(source: Locale.Language? = nil, target: Locale.Language? = nil, preferredStrategy: TranslationSession.Strategy, action: @escaping (TranslationSession) async -> Void) -> some View   // macOS 26.4+
  }
  ```
- 结论：**API 本身没有 `@MainActor` 约束**，可以从任意 actor 调用；但 `TranslationSession` 不是 `Sendable`，且框架在下载期间可能弹系统 UI，实践上建议**在 MainActor 上持有并驱动 session**（AppKit 面板本就在主线程），不要把同一个 session 并发传给多个 task。
- 本机用 Swift 6 语言模式（`swiftc -swift-version 6`）编译“把 session 捕获进 `Task.detached`”的样例，未产生诊断（Swift 6.4 的 region-based isolation / SE-0461 允许把未再被使用的局部值转移进新任务），所以**不会**因为 actor 问题被编译器挡住——但这是“编译器不管”，不是“框架承诺线程安全”。

### 1.3 两个必须知道的坑

1. **`canRequestDownloads == false`**（直连 init 创建的 session）：
   > “A session created using `.translationTask()` can always request downloads, however when it’s created directly using `init(installedSource:target:)` it cannot request downloads. The system only throws an error when attempting to translate and the languages aren’t installed.”
   > — <https://developer.apple.com/documentation/translation/translationsession/canrequestdownloads>
2. **`.translationTask` 给出的 session 与视图生命周期绑定**：
   > “The system throws a `fatalError` if you use a `TranslationSession` instance after the attached view disappears or if you use it after changing the configuration.”
   > — <https://developer.apple.com/documentation/swiftui/view/translationtask(_:action:)>

   WWDC24 10117 同样强调：
   > “Be careful with how you store TranslationSession instances. TranslationSession is doing a lot of work for you under the hood, but this requires occasionally showing UI to the user. What powers this is by being anchored to a view in your app. Each instance of TranslationSession is tied to the view it was anchored to, so it won’t work if the underlying view disappears. This also means you shouldn’t store an instance outside the lifetime of its view, for instance in a persistent model object, since the session may not be usable later on.”
   > — <https://developer.apple.com/videos/play/wwdc2024/10117/>

   ⇒ 对一个**随时可能被用户关掉的浮动面板**：绝不能把 `.translationTask` 的 session 存进长生命周期对象；关面板前应 `cancel()`（macOS 26+）或直接丢弃引用，避免 `fatalError`。

### 1.4 结论（问题 1）

- **可以**在 AppKit 代码里直接 `TranslationSession(installedSource: zhHans, target: en)`，然后 `try await session.translate(text)`；无需 SwiftUI、无需 `translationTask`。
- 代价：**这个 session 不会也不能弹下载确认**，语言包没装时只能得到 `TranslationError.notInstalled`。
- 需要“下载授权”交互时，可行的组合是：AppKit 面板里放一个 `NSHostingView` 承载一个 SwiftUI 视图，用 `.translationTask(configuration)` 拿到可下载的 session；SwiftUI 侧完成下载授权后，AppKit 侧用直连 session 做实际翻译（或直接复用 SwiftUI 给出的 session，但要注意上面的生命周期约束）。

```swift
// AppKit 直连（macOS 26+），本机实测可用
let zhHans = Locale.Language(languageCode: "zh", script: Locale.Script("Hans"))
let en     = Locale.Language(languageCode: "en")
let session = TranslationSession(installedSource: zhHans, target: en)   // 不抛错
if session.canRequestDownloads { /* 永远不会为 true */ }
let ready = await session.isReady                                        // false（未安装）
let response = try await session.translate("你好，世界")                  // 未安装 → 抛 .notInstalled
```

---

## 2. 查询语言对支持与安装状态（`LanguageAvailability`）

### 2.1 API 与状态语义

来源同 §1.1 的 `.swiftinterface`：

```swift
public class LanguageAvailability {
    public enum Status { case installed; case supported; case unsupported }
    public var supportedLanguages: [Locale.Language] { get async }
    public func status(from source: Locale.Language, to target: Locale.Language?) async -> Status
    public func status(for text: String, to target: Locale.Language?) async throws -> Status
    public init()
}
```

官方文档：

- `Status.supported`：“A language or language pairing is ready for use in a translation after it downloads and installs.”（<https://developer.apple.com/documentation/translation/languageavailability/status/supported>）
- `LanguageAvailability` 概览：“A language must download and install before you can use it in a translation.”、示例代码用 `.installed, .supported → true`、`.unsupported → false`（<https://developer.apple.com/documentation/translation/languageavailability>）
- `status(from:to:)`：“Use this function to check whether the system has installed the required language assets and the languages are ready to use for translation.”；旁注：“The framework doesn’t support translating from and to the same language. For example, you can’t translate from English (US) to English (UK).”（<https://developer.apple.com/documentation/translation/languageavailability/status(from:to:)>）
- `status(for:to:)`：用样本文本自动识别源语言，识别不出会抛 `TranslationError`；旁注：“For best results in automatic language detection, pass in a sample string of at least 20 characters in length.”（<https://developer.apple.com/documentation/translation/languageavailability/status(for:to:)>）
- `supportedLanguages`：“A language must download before it can be used in a translation.”（<https://developer.apple.com/documentation/translation/languageavailability/supportedlanguages>）

判定规则（综合文档与实测）：

| 状态 | 含义 | App 应做什么 |
| --- | --- | --- |
| `.installed` | 语言资产已下载并安装，**可直接翻译** | 直接调用 `translate` |
| `.supported` | 框架**支持**该语言对，但语言资产**尚未安装** | 先引导下载授权（见 §3），否则 `translate` 抛 `.notInstalled` |
| `.unsupported` | 该语言对框架不支持（同语种互译必然 unsupported） | 不要发起翻译，换语言对或提示用户 |

### 2.2 本机实测（macOS 27.2.1 / Xcode 27.3 SDK）

探针（`/tmp/tlprobe/main.swift`，可用文末命令复现）：

```
SUPPORTED_COUNT 21
zh zh/Hans/-  en en/Latn/-
zhHans_to_en supported
en_to_zhHans supported
zhHans_to_zhHans unsupported
text_to_en supported
ZH_LIST ["zh/Hant/TW", "zh/Hans/CN"]
EN_LIST ["en/Latn/GB", "en/Latn/US"]
```

结论：

- 本机 `supportedLanguages` 共 **21** 种语言，其中含 **`zh/Hans/CN`（简体中文）与 `zh/Hant/TW`**，以及 `en/Latn/US`、`en/Latn/GB`。
- **`zh-Hans ↔ en` 双向都是 `.supported`** —— 也就是说：SDK 支持这对语言，但本机**尚未下载安装**语言包（`.supported` 而非 `.installed`），因此直接翻译会得到 `.notInstalled`。
- `zh-Hans → zh-Hans` 为 `.unsupported`（同语种），与文档一致。
- `status(for:to:)` 对一段中文样本 + 目标语言 `en` 返回 `.supported`（识别成功）。
- WWDC24 10117 的提醒同样适用：“For the best results, you should use languages returned by the `LanguageAvailability.supportedLanguages` API.”——即用 `supportedLanguages` 里的 `zh/Hans/CN` 而不是手写 `zh-Hans` 更稳；实测两者都能正确返回 `.supported`。

---

## 3. 语言包未安装时 `prepareTranslation()` 的行为

### 3.1 官方语义

- `prepareTranslation()`（macOS 15+）：“If you know ahead of time which languages the person needs to translate, you can prompt them to download those languages in advance by calling this method. When you call this method, the framework asks the person for permission to download the `sourceLanguage` and `targetLanguage`. **If the languages are already installed or in the middle of downloading, the function returns without prompting them.** If you call this function when the `sourceLanguage` is `nil`, it throws `TranslationError.unableToIdentifyLanguage` error, since there’s no sample text to identify which source language to use for translation.”
  （<https://developer.apple.com/documentation/translation/translationsession/preparetranslation()>）
- WWDC24 10117：“If you know what languages the user is likely to need ahead of time, you can ask the user for download approval without translating by using `TranslationSession.prepareTranslation()`. This is useful for situations where the user will be offline when they want to use translation, so they should start downloads ahead of time.”
- `translate(_:)` / `translate(batch:)` / `translations(from:)` 的文档统一写明：
  > “If the source or target language aren’t installed, the framework asks the person for permission to download the languages. During the download a progress indicator displays. After it completes, the framework performs the translation.”
  > 抛错条件包含：“The person doesn’t agree to downloading the languages / The person dismisses the progress view during language downloads / TranslationSession fails system validation / **The session doesn’t allow requesting downloads and languages aren’t installed** / You already cancelled the session / Something goes wrong during translation”
  > “If a person dismisses the progress view while the languages download, the system throws a `CocoaError.Code.userCancelled` error, and **the languages continue to download in the background**.”
  > 旁注：“This function call can take several minutes while languages download.”
  > （<https://developer.apple.com/documentation/translation/translationsession/translate(_:)-4m20l>、<https://developer.apple.com/documentation/translation/translationsession/translate(batch:)>、<https://developer.apple.com/documentation/translation/translationsession/translations(from:)>）

### 3.2 直连 session 的实测行为（关键结论）

本机探针（`/tmp/tlprobe2/probe2.swift`，macOS 27.2.1）：

```
SOURCE zh/Hans
TARGET en/Latn
CAN_REQUEST_DOWNLOADS false
IS_READY false
TRANSLATE_TRANSLATIONERROR TranslationError(cause: Translation.TranslationError.Cause.notInstalled, sourceLanguage: nil, targetLanguage: nil) notInstalled=true
PREPARE_TRANSLATIONERROR TranslationError(cause: Translation.TranslationError.Cause.notInstalled, sourceLanguage: nil, targetLanguage: nil)
```

即：

- 用 `init(installedSource:target:)` 创建的 session，`canRequestDownloads == false`；
- `prepareTranslation()` **不会**弹下载确认，而是直接抛 `TranslationError.notInstalled`；
- `translate(...)` 同样抛 `TranslationError.notInstalled`；
- 官方对 `notInstalled` 的定义：“This error is thrown if `canRequestDownloads` is false and either the languages are supported but the person hasn’t approved them or if the person has approved them but the languages haven’t finished downloading.”
  （<https://developer.apple.com/documentation/translation/translationerror/notinstalled>）

⇒ **在纯 AppKit 代码里，没有任何 API 能弹出系统的语言包下载确认框**。下载授权只能来自 `.translationTask` 提供的 session（SwiftUI）。

### 3.3 在 LSUIElement（无 Dock）App 中的呈现问题

一手事实：

1. `LSUIElement=1` 等价于 `NSApplicationActivationPolicyAccessory`：“The application does not appear in the Dock and does not have a menu bar, **but it may be activated programmatically or by clicking on one of its windows**. This corresponds to `LSUIElement=1` in the Info.plist.”
   （`$SDK/System/Library/Frameworks/AppKit.framework/Headers/NSRunningApplication.h`，`NSApplicationActivationPolicy` 枚举注释）
   ⇒ Accessory App 依然是普通前台 App：窗口可见、可编程激活，只是没有 Dock 图标和菜单栏。
2. 下载/进度 UI 是**系统 UI**，且由框架代管：“the framework asks the person for permission to download the languages. During the download a progress indicator displays.”（translate 文档）WWDC24 10117 进一步说明这套 UI 需要“anchored to a view in your app”。
3. Apple 文档**没有**任何关于 `LSUIElement` 的特殊说明；唯一已知的相关已知问题是 **Mac Catalyst** 专属：“For Catalyst apps using `.translationTask()`, buttons in the download approval UI might not work. (151313115) Either manually download the languages you need beforehand from System Settings, or build your Catalyst app with the ‘Optimize for Mac’ setting.”
   （<https://developer.apple.com/documentation/macos-release-notes/macos-26-release-notes> → “Translation / Known Issues”）

结论与建议（推论部分已标注）：

- **[推论]** 原生 macOS accessory App 本身不构成障碍：系统弹窗由系统进程呈现，App 需要有一个**可见且可激活的窗口**；触发下载授权前先 `NSApp.activate()`（macOS 14 起 `NSApplicationActivateIgnoringOtherApps` 已废弃，`activate()` 会把 key window 提到前面），避免弹窗出现在不可见/非激活的面板后面。
- **[推论]** 由于 `.translationTask` 的 session 与视图生命周期绑定、且文档说 session 使用 UI 是“anchored to a view”，在浮窗里最好用一个**常驻的小 SwiftUI 宿主视图**（`NSHostingView`）承担下载授权，而不是在面板关闭后才去用它的 session。
- **[事实]** 框架没有暴露任何下载进度回调：`arm64e-apple-macos.swiftinterface` 中 `grep -i "delegate|progress|notification|observer"` **无任何命中**。App 侧只能：
  - 用 `session.isReady`（macOS 26+）轮询“语言是否就绪”；
  - 用 `LanguageAvailability.status(from:to:)` 复查 `.installed`；
  - 自己显示一个不确定进度的 spinner。
- **[事实]** 用户在下载中关掉进度条 → 抛 `CocoaError.userCancelled`，但**下载在后台继续**；下一次调用若语言已装好即可直接翻译。
- **[事实]** 是否需要引导用户去“系统设置”：Apple 在 macOS 26 Release Notes 的 Translation 已知问题里给出的官方建议就是 “manually download the languages you need beforehand from **System Settings**”；框架本身没有提供跳转系统设置的 API，下载完全由系统 UI 接管。

---

## 4. 长度限制、错误类型、取消、并发约束与离线可用性

### 4.1 长度限制

- **官方未文档化任何字符数 / 条数上限**：`TranslationSession.Request`（`sourceText` + `clientIdentifier`）、`translate(_:)`、`translate(batch:)`、`translations(from:)` 的文档里都没有提到字符或条目上限（<https://developer.apple.com/documentation/translation/translationsession/request>）。
- 文档对单条调用的措辞是 “This function translates **a single line of text**”（`translate(_:)`、`translate(batch:)` 文档同款措辞）——即**单次调用按“一行文本”设计**。
- 官方建议长文本/多条文本用批量 API（WWDC24 10117：“When translating multiple strings of the same language, it’s best and most efficient to use one of the batch translation functions”），并用 `clientIdentifier` 关联请求与响应（流式 `BatchResponse` 尤其需要）。
- **[推论]** 没有官方上限 ≠ 没有实际上限；稳妥做法是自行分块（例如每块 ≤ 数百字～一两千字符），并用 `translate(batch:)` 逐块流式返回，避免单次超长文本带来长尾延迟。

### 4.2 错误类型

`TranslationError`（`LocalizedError`）在 SDK 接口中的全部成员（macOS 15+；`alreadyCancelled` 为 macOS 26+）：

| 成员 | 触发场景（依据官方文档） |
| --- | --- |
| `unsupportedSourceLanguage` | 源语言不受支持 |
| `unsupportedTargetLanguage` | 目标语言不受支持 |
| `unsupportedLanguagePairing` | 该语言对不支持（如英→英） |
| `unableToIdentifyLanguage` | 无法从内容识别源语言（`status(for:to:)`、`prepareTranslation()` 在 `sourceLanguage == nil` 时） |
| `nothingToTranslate` | 没有可翻译的内容（官方页面未展开说明） |
| `alreadyCancelled`（macOS 26+） | `cancel()` 之后仍调用翻译方法 |
| `notInstalled`（macOS 26+） | `canRequestDownloads == false` 且语言未安装/未下载完 |
| `internalError` | 框架内部错误 |

另外还有两个**非** `TranslationError` 的来源：

- `CocoaError.Code.userCancelled`：用户在下载过程中关闭了进度视图（下载继续在后台）。
- “The person doesn’t agree to downloading the languages”（用户拒绝下载授权）——文档未指明具体错误类型，实测见 §4.6。

### 4.3 取消进行中的翻译

- 唯一公开的取消 API 是 macOS 26+ 的 `TranslationSession.cancel()`：“Future requests will throw an error that the session is already cancelled.”（<https://developer.apple.com/documentation/translation/translationsession/cancel()>）
  - 它是**整个 session 级**的取消，不是取消单次请求；调用后 session 永久作废，需新建 session（`.translationTask` 侧则通过 `configuration.invalidate()` 触发新 session）。
  - `alreadyCancelled` 的定义：“A TranslationSession instance throws this error when you call one of its translate methods after calling its `cancel()` method.”（<https://developer.apple.com/documentation/translation/translationerror/alreadycancelled>）
- 文档**没有**说明 Swift `Task` 的取消（`Task.cancel()`）会中断框架内部的翻译工作——不要假设它会。**[推论]** 需要“可中断”语义时，用 `session.cancel()` 并丢弃该 session。

### 4.4 并发 / 多次调用约束

- **同一批次必须同源语言**：`translate(batch:)` / `translations(from:)` 文档：“The framework only supports string translations of the same language. The strings must either match the `sourceLanguage` you set in the configuration, or if the `sourceLanguage` is `nil`, be of the same language.”
- **混合语言要分批调用**（WWDC24 10117）：“Any batch of requests should have all source text in the same language. Mixing different languages in the same batch will produce poor results. … Instead, you should make separate calls to translate each language in a separate batch using the same session… it's important to note that the session's source language must be nil when doing this.”
- **源语言 `nil` 的自动识别**：目标语言可传 `nil`，框架按源语言和用户偏好自动选目标（WWDC24 10117）；`nil` 源语言且无法识别时，框架会**弹窗让用户选择源语言**。
- **不支持的语言对会让整个 session 失效**：WWDC24 10117：“You should also only specify languages that are supported. Otherwise all translations with this session will produce an error.”
- **`.translationTask` session 随视图消亡**（见 §1.3），且“配置变更后继续使用旧 session 会 `fatalError`”。
- **[推论]** 同一个 session 上并发发起多次 `translate` 没有官方保证；建议串行化（例如在 `@MainActor` 上用一个 actor/队列串起来），并且“换语言对”时换新 session。

### 4.5 离线可用性

- 文档旁注：“**All translations using the `TranslationSession` class are processed on the user’s device.** Apple may collect API usage and performance metrics including the app bundle ID and the original and translated language, but this data does not include the original or translated content.”（<https://developer.apple.com/documentation/translation/translationsession>）
- WWDC24 10117：“TranslationSession performs translation using **on-device ML models**. These models are **shared with all apps on the system**, including the Translate app. If the user has already downloaded languages, your app can use them too.”以及“these downloads will continue in the background when the user dismisses this sheet, or even if they leave your app entirely.”
- ⇒ **只有首次下载语言资产需要联网**；模型下载安装后，翻译在设备端完成，可离线使用（WWDC24 10117 也把 `prepareTranslation()` 定位为“离线场景前预先下载”的手段）。
- 附带隐私结论（非 App Store / 私有分发同样适用）：**翻译内容不出设备**，Apple 只收集 bundle ID + 源/目标语言等遥测。

### 4.6 其他环境约束

- **模拟器不可用**：WWDC24 10117：“These translation APIs don’t function in the simulator.”（只能在真机 / 真 Mac 上调试。）
- **系统校验**：错误列表里的 “TranslationSession fails system validation” 指的是系统完整性校验，不是 App Store 分发要求；框架本身**没有** entitlement 要求，`Translation.tbd` 中也没有 `requires-entitlement` 声明（实测 `grep -c requires-entitlement` = 0）。**[推论]** Sandbox 打开与否不影响框架可用性。

### 4.7 实测补充（直连 session 的错误形状）

```
TranslationError(cause: Translation.TranslationError.Cause.notInstalled, sourceLanguage: nil, targetLanguage: nil)
```

⇒ 判断“语言未安装”建议用 `TranslationError.notInstalled ~= error`（SDK 提供 `~=` 运算符重载，见 `.swiftinterface`：`public static func ~= (match: TranslationError, error: any Error) -> Bool`），而不是比较 `error as? TranslationError` 的等值。

---

## 5. 给 tiny-translate 的落点建议（基于以上事实的推论）

1. **主路径（纯 AppKit）**：面板内直接 `TranslationSession(installedSource: zhHans, target: en)`，`try await session.translate(text)`；错误按 `notInstalled` / `alreadyCancelled` / `unsupportedLanguagePairing` 分别处理。
2. **前置检查**：入口用 `await LanguageAvailability.status(from: zhHans, to: en)`；`.installed` → 直接翻译；`.supported` → 走下载授权流程；`.unsupported` → 不提供该方向。
3. **下载授权**：在浮窗内嵌一个 `NSHostingView`（常驻、不随面板关闭销毁），用 `.translationTask(configuration)` 拿到可下载 session，调用 `prepareTranslation()` 或直接 `translate` 触发系统下载确认；下载期间显示自己的不确定进度；捕获 `CocoaError.userCancelled` 提示“下载已取消，后台仍在继续”。
4. **生命周期**：面板关闭时 `session.cancel()`（macOS 26+），不要把 `.translationTask` 的 session 存到面板之外。
5. **降级路径**：引导用户去“系统设置”预先下载语言（Apple 在 macOS 26 Release Notes 中给出的官方做法）。
6. **不要**依赖官方未文档化的行为（字符上限、并发安全、`Task.cancel()` 中断翻译）。

---

## 6. 来源清单

### Apple 官方文档（developer.apple.com）

- Translation framework 总览 — <https://developer.apple.com/documentation/translation>
- `TranslationSession` — <https://developer.apple.com/documentation/translation/translationsession>
- `TranslationSession.init(installedSource:target:)` — <https://developer.apple.com/documentation/translation/translationsession/init(installedsource:target:)>
- `TranslationSession.prepareTranslation()` — <https://developer.apple.com/documentation/translation/translationsession/preparetranslation()>
- `TranslationSession.canRequestDownloads` — <https://developer.apple.com/documentation/translation/translationsession/canrequestdownloads>
- `TranslationSession.isReady` — <https://developer.apple.com/documentation/translation/translationsession/isready>
- `TranslationSession.cancel()` — <https://developer.apple.com/documentation/translation/translationsession/cancel()>
- `TranslationSession.translate(_:)`（String 重载）— <https://developer.apple.com/documentation/translation/translationsession/translate(_:)-4m20l>
- `TranslationSession.translate(_:)`（AttributedString 重载，macOS 26.4+）— <https://developer.apple.com/documentation/translation/translationsession/translate(_:)-59zi2>
- `TranslationSession.translate(batch:)` — <https://developer.apple.com/documentation/translation/translationsession/translate(batch:)>
- `TranslationSession.translations(from:)` — <https://developer.apple.com/documentation/translation/translationsession/translations(from:)>
- `TranslationSession.Request` — <https://developer.apple.com/documentation/translation/translationsession/request>
- `TranslationSession.Configuration` — <https://developer.apple.com/documentation/translation/translationsession/configuration>
- `TranslationSession.Strategy`（macOS 26.4+）— <https://developer.apple.com/documentation/translation/translationsession/strategy>
- `LanguageAvailability` — <https://developer.apple.com/documentation/translation/languageavailability>
- `LanguageAvailability.status(from:to:)` — <https://developer.apple.com/documentation/translation/languageavailability/status(from:to:)>
- `LanguageAvailability.status(for:to:)` — <https://developer.apple.com/documentation/translation/languageavailability/status(for:to:)>
- `LanguageAvailability.supportedLanguages` — <https://developer.apple.com/documentation/translation/languageavailability/supportedlanguages>
- `TranslationError` 及各 case（如 `notInstalled`、`alreadyCancelled`）— <https://developer.apple.com/documentation/translation/translationerror>
- `SwiftUI.View.translationTask(_:action:)` — <https://developer.apple.com/documentation/swiftui/view/translationtask(_:action:)>
- macOS 26 Release Notes → “Translation / Known Issues” — <https://developer.apple.com/documentation/macos-release-notes/macos-26-release-notes>

### WWDC

- WWDC24 session 10117 “Meet the Translation API”（16:31，含逐字稿）— <https://developer.apple.com/videos/play/wwdc2024/10117/>

### 本机 SDK（Xcode 27.3 / macOS 27.3 SDK）

- `$SDK/System/Library/Frameworks/Translation.framework/Modules/Translation.swiftmodule/arm64e-apple-macos.swiftinterface`（200 行，框架全部公开 Swift API 与可用性标注）
- `$SDK/System/Library/Frameworks/_Translation_SwiftUI.framework/Modules/_Translation_SwiftUI.swiftmodule/arm64e-apple-macos.swiftinterface`（`translationTask` / `translationPresentation` 的 `nonisolated` 声明）
- `$SDK/System/Library/Frameworks/Translation.framework/Versions/A/Translation.tbd`（导出符号；公开 API 中无 delegate/progress 回调；`Translation.h` 为空壳，框架为纯 Swift 实现）
- `$SDK/System/Library/Frameworks/AppKit.framework/Headers/NSRunningApplication.h`（`NSApplicationActivationPolicyAccessory` = `LSUIElement=1`）

### 本机实测复现命令

```bash
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun --sdk macosx --show-sdk-path     # -> .../MacOSX27.3.sdk
xcrun --sdk macosx swiftc -O main.swift -o probe && ./probe   # LanguageAvailability 探针
xcrun --sdk macosx swiftc -O -parse-as-library probe2.swift -o probe2 && ./probe2  # 直连 session 探针
```

探针源码见附录 A / B（可直接复制运行）。

---

## 附录 A：`LanguageAvailability` 探针（`main.swift`）

```swift
import Foundation
import Translation

let availability = LanguageAvailability()
let langs = await availability.supportedLanguages
print("SUPPORTED_COUNT \(langs.count)")
func desc(_ l: Locale.Language) -> String {
    "\(l.languageCode?.identifier ?? "?")/\(l.script?.identifier ?? "-")/\(l.region?.identifier ?? "-")"
}
let zh = Locale.Language(languageCode: "zh", script: Locale.Script("Hans"))
let en = Locale.Language(languageCode: "en")
print("zh \(desc(zh))  en \(desc(en))")
print("zhHans_to_en \(await availability.status(from: zh, to: en))")
print("en_to_zhHans \(await availability.status(from: en, to: zh))")
print("zhHans_to_zhHans \(await availability.status(from: zh, to: zh))")
do {
    let s = try await availability.status(for: "这是一段中文测试文本，用于检查语言识别与语言包的安装状态。", to: en)
    print("text_to_en \(s)")
} catch {
    print("text_to_en ERROR \(error)")
}
let zhList = langs.filter { $0.languageCode?.identifier == "zh" }.map(desc)
print("ZH_LIST \(zhList)")
print("EN_LIST \(langs.filter { $0.languageCode?.identifier == "en" }.map(desc))")
```

运行：

```bash
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun --sdk macosx swiftc -O main.swift -o probe && ./probe
```

输出（本机）：

```
SUPPORTED_COUNT 21
zh zh/Hans/-  en en/Latn/-
zhHans_to_en supported
en_to_zhHans supported
zhHans_to_zhHans unsupported
text_to_en supported
ZH_LIST ["zh/Hant/TW", "zh/Hans/CN"]
EN_LIST ["en/Latn/GB", "en/Latn/US"]
```

## 附录 B：直连 `TranslationSession` 探针（`probe2.swift`）

```swift
import Foundation
import Translation

@main
struct Probe2 {
    static func desc(_ l: Locale.Language) -> String {
        "\(l.languageCode?.identifier ?? "?")/\(l.script?.identifier ?? "-")"
    }
    static func main() async {
        let zh = Locale.Language(languageCode: "zh", script: Locale.Script("Hans"))
        let en = Locale.Language(languageCode: "en")
        let session = TranslationSession(installedSource: zh, target: en)
        print("SOURCE \(session.sourceLanguage.map { desc($0) } ?? "nil")")
        print("TARGET \(session.targetLanguage.map { desc($0) } ?? "nil")")
        print("CAN_REQUEST_DOWNLOADS \(session.canRequestDownloads)")
        print("IS_READY \(await session.isReady)")
        do {
            _ = try await session.translate("你好，世界，这是一个测试。")
            print("TRANSLATE_OK")
        } catch let e as TranslationError {
            print("TRANSLATE_TRANSLATIONERROR \(e) notInstalled=\(TranslationError.notInstalled ~= e)")
        } catch {
            print("TRANSLATE_OTHER \(error)")
        }
        do {
            try await session.prepareTranslation()
            print("PREPARE_OK")
        } catch let e as TranslationError {
            print("PREPARE_TRANSLATIONERROR \(e)")
        } catch {
            print("PREPARE_OTHER \(error)")
        }
    }
}
```

运行：

```bash
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun --sdk macosx swiftc -O -parse-as-library probe2.swift -o probe2 && ./probe2
```

输出（本机）：

```
SOURCE zh/Hans
TARGET en/Latn
CAN_REQUEST_DOWNLOADS false
IS_READY false
TRANSLATE_TRANSLATIONERROR TranslationError(cause: Translation.TranslationError.Cause.notInstalled, sourceLanguage: nil, targetLanguage: nil) notInstalled=true
PREPARE_TRANSLATIONERROR TranslationError(cause: Translation.TranslationError.Cause.notInstalled, sourceLanguage: nil, targetLanguage: nil)
```

---

## 附：事实 / 推论标注约定

- 标注为“**[事实]**”的结论可直接回溯到上面 §6 的文档、SDK 文件或 WWDC 逐字稿。
- 标注为“**[推论]**”的结论是基于这些事实的工程建议，Apple 未直接写明。
- 本文档未使用二手博客、转载或社区文章作为依据。
