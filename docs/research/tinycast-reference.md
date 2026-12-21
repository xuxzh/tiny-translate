# tinycast 参考调研：全局面板、全局热键与工程组织

> 面向 tiny-translate 的 macOS 26+ 中英翻译小工具（`LSUIElement` + SwiftUI/AppKit + Option+Space 面板）。
>
> - **调研对象**：<https://github.com/abue-ammar/tinycast>
> - **调研基线 commit**：`378d70142bfd6e84c3dac3cef09c3e4d57ff5d1a`（2026-12-21）
> - **本地克隆**：`/tmp/tinycast-ref`
> - **调研日期**：2026-（本工单执行日）
> - **行号约定**：tinycast 的行号均指向上述 commit 的文件内容；Apple 侧引用给出 SDK 头文件路径 + 行号
>   （`/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk`）或 developer.apple.com 文档 URL。

---

## 0. 结论速览（TL;DR）

| 议题 | tinycast 的做法 | 对我们的建议 |
| --- | --- | --- |
| 全局热键 | **Carbon `RegisterEventHotKey`**，不是 `CGEventTap` | 直接照抄 Carbon 路线；**Option+Space 不需要辅助功能权限** |
| 辅助功能权限 | 只有"单独按修饰键"（双击 ⌥/⌘）才用 `CGEventTap`，且是 `listenOnly` | 我们不需要双击手势 → **完全不需要 Accessibility** |
| 热键被占用 | 注册失败只 `NSLog`，绑定仍可见但不发火；另有"探针式"冲突检测 | 照抄，并补一个 UI 提示 |
| 面板已开时再按热键 | `togglePalette()` → 已开则隐藏 | 照抄（**toggle 语义**） |
| 面板类型 | `NSPanel` 子类，`styleMask: [.borderless, .fullSizeContentView, .nonactivatingPanel]` | 照抄 |
| 窗口 level | **AppKit 没有 `.palette`**；tinycast 自定义 `NSWindow.Level.modalPanel.rawValue + 1` | 照抄自定义 level 的做法 |
| 焦点 | `canBecomeKey = true` + `makeKeyAndOrderFront` + `orderFrontRegardless` | 照抄 |
| 非激活面板 + 中文输入 | 只能通过 **field editor 的 `NSTextInputContext`** 限定输入源 | 必须照抄，否则中文 IME 在面板里不工作 |
| 定位 | 目标屏幕 `NSScreen.underCursor`，**顶部**居中（顶部 margin 18%），不是垂直居中 | 我们要"鼠标所在屏幕**上方居中**"，需改 `PalettePlacement.defaultAnchor` 的公式 |
| 外部点击关闭 | 依赖 `windowDidResignKey`；另有 `NSPanel` 用 global/local mouse monitor 的备选 | 建议抄 `CameraPanel` 的 monitor 方案（对非激活面板更可靠） |
| Esc 关闭 | 在 `NSPanel.sendEvent` 里拦截 `kVK_Escape`；**先清空查询再退出** | 照抄 |
| 关闭后还原焦点 | 打开时记录 `previousApp` / `previousOwnWindow`，关闭时 `makeKeyAndOrderFront` 或 `activate()` | 照抄 |
| 分层 | `Model/`(纯) / `Service/`(副作用) / `UI/`(视图) / 协调器；用 **SwiftLint 自定义规则 `model_purity`** 机器化约束 | 照抄，这是本篇最值得直接搬的一条 |
| 工程组织 | Xcode 工程拥有 app bundle；根 `Package.swift` 把 app 源码作为 **library target** 供 SwiftPM 测试 | 小工具可只留 Xcode 工程 + SwiftPM 包做纯逻辑测试 |
| 未签名本地构建 | `CODE_SIGNING_ALLOWED=NO`（CI）或固定的自签名身份 `Tinycast Self-Signed`（本地） | 照抄"固定自签名身份"这一条：否则每次重签 macOS 会忘记辅助功能授权 |

---

## 1. 全局热键

### 1.1 路线选择：Carbon `RegisterEventHotKey`，不是 `CGEventTap`

tinycast 的热键核心是一个**只有一层**的 Carbon 封装：

- `Tinycast/Features/HotKeys/Service/HotKeyCenter.swift`
  - `:1` `import Carbon.HIToolbox`
  - `:51` `private let signature: OSType = 0x5459_4354  // FourCC "TYCT"` —— 应用私有的四字符签名，用来过滤掉别的进程投递过来的 `kEventHotKeyPressed`
  - `:64-75` `register(id:shortcut:onKeyDown:onKeyUp:)` —— 先 `unregister(id:)` 再登记，**同一个 id 不会泄漏出两个组合**
  - `:110-129` `activate(_:)` —— 真正调用 `RegisterEventHotKey`，参数是 `(carbonKeyCode, carbonModifiers, EventHotKeyID(signature:id:), GetEventDispatcherTarget(), 0, &ref)`
  - `:138-156` `installEventHandlerIfNeeded()` —— 在 `GetEventDispatcherTarget()` 上安装 `kEventClassKeyboard` 的 `kEventHotKeyPressed` / `kEventHotKeyReleased` 两个 kind
  - `:1-25` `hotKeyCarbonEventHandler` —— 从事件的 `kEventParamDirectObject` 取出 `EventHotKeyID`，再回调 `HotKeyCenter.handle`
  - `:158-175` `handle(_:kind:flagsRaw:)` —— **按签名 + 自增 id 校验来源**，是本进程登记的才派发

关键的"Carbon 不需要辅助功能权限"这一点，可以从 Apple 头文件的文档注释直接读出来 —— Carbon 热键注册根本不在 TCC 管辖范围内（只有 AX/CGEventTap 才在）：

- `MacOSX.sdk/System/Library/Frameworks/Carbon.framework/Frameworks/HIToolbox.framework/Headers/CarbonEvents.h`
  - `:15382-15389` `EventHotKeyID` / `EventHotKeyRef` 类型定义
  - `:15406-15418` `kEventHotKeyNoOptions = 0` / `kEventHotKeyExclusive = (1 << 0)`，并注明：**"注册独占热键时，若另一进程已用独占方式登记了同一组合，会返回错误"**
  - `:15428-15487` `RegisterEventHotKey` 的文档注释：
    - "Only one such combination can exist for the current application"（同进程内唯一）
    - "The same hot key can, however, be registered by multiple applications"（**跨进程不唯一** —— 所以两个 app 可以同时收到 ⌥Space）
    - `inOptions` 传 `kEventHotKeyExclusive` 才要求独占
    - `Result` 段："`eventHotKeyExistsErr` is returned if an attempt is made to register a hotkey using the `kEventHotKeyExclusive` option when another process has already registered the same hotkey using the `kEventHotKeyExclusive` option."
  - `:15521` `UnregisterEventHotKey`（注释明确说进程退出时系统会自动注销，所以**不需要**在退出时手动清理）

> ⚠️ 结论：**不要**用 `kEventHotKeyExclusive`。tinycast 正常登记时传 `0`（`HotKeyCenter.swift:119`），只有冲突**探针**才临时用独占登记（`:102-107`），因为独占登记失败（`eventHotKeyExistsErr`）恰好就是"别人占用了"的信号。

### 1.2 `CGEventTap` 什么时候才需要，权限代价是什么

tinycast 里 `CGEventTap` **只**服务于"单独敲一下修饰键"这类 Carbon 看不见的绑定（双击 ⌥/⌘/⌃/⇧）：

- `Tinycast/Features/HotKeys/Service/ModifierTapMonitor.swift`
  - `:38-50` `Installer.session` —— `CGEvent.tapCreate(tap: .cgSessionEventTap, place: .tailAppendEventTap, options: .listenOnly, ...)`
    - `options: .listenOnly`：**只监听、不改写**，所以 macOS 不把它当成"篡改输入"的行为
    - `place: .tailAppendEventTap`：追加到末尾，避免和 Hyper Key 的重写 tap 抢顺序
  - `:285-311` `installTapIfNeeded()` —— **tap 创建失败（返回 `nil`）就置 `needsAccessibility = true`**，并 `NSLog`，UI 上提示用户去开辅助功能
  - `:327-331` `tapWasDisabled()` —— 响应 `.tapDisabledByTimeout` / `.tapDisabledByUserInput`
- 文档侧同一结论：`docs/features/hotkeys.md:52-55` —— "Every `CGEvent` call lives in `Service/ModifierTapMonitor.swift`, which is listen-only, installs _only_ while a modifier-only shortcut is bound, and **never prompts for Accessibility**."
  （"never prompts" 的准确含义是：它**不主动弹窗**，但 macOS 会在 tap 创建失败时把用户挡在门外，所以 tinycast 在 UI 里显式暴露 `needsAccessibility`。）

Apple 头文件把权限门槛写得很清楚：

- `MacOSX.sdk/System/Library/Frameworks/CoreGraphics.framework/Headers/CGEvent.h`
  - `:269-270` —— "Taps may only be placed at `kCGHIDEventTap` by a process running as the root user."
  - `:272-278` —— "Taps placed at `kCGHIDEventTap`, `kCGSessionEventTap`, `kCGAnnotatedSessionEventTap`, or on a specific process may only receive **key up and down events if access for assistive devices is enabled** ... or the caller is enabled for assistive device access, as by `AXMakeProcessTrusted`. If the tap is not permitted to monitor these events when the tap is created, then the appropriate bits in the mask are cleared. If that results in an empty mask, then **NULL is returned**."
  - `:296-301` `CGEventTapCreate` 声明

也就是说：**用 `CGEventTap` 抓按键 = 必须有辅助功能授权**（`AXIsProcessTrustedWithOptions`，见
`MacOSX.sdk/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/HIServices.framework/Versions/A/Headers/AXUIElement.h:55-64`）；
**用 Carbon `RegisterEventHotKey` 抓按键 = 不需要**。

> ✅ **我们的结论**：Option+Space 是一个带修饰键的普通组合，Carbon 完全能看见，**走 Carbon，不需要辅助功能权限**。
> 这样我们的应用就完全不必申请 Accessibility，用户安装即用。

### 1.3 注册失败 / 被占用时怎么办

tinycast 有三套处理，层次很清楚：

1. **登记失败不崩、不吞键** —— `HotKeyCenter.swift:110-129`

   ```swift
   let error = RegisterEventHotKey(...)
   // Another app may own the combo; the binding stays visible but doesn't fire.
   guard error == noErr, let ref else {
       NSLog("Tinycast: could not register hotkey for %@ (OSStatus %d)", id, error)
       return
   }
   ```

   绑定的键位仍然显示在设置里，只是不会触发。

2. **主动探针"外部是否占用"** —— `HotKeyCenter.swift:83-108` `isReservedOutsideApp(_:)`

   - 先查系统符号热键：`CopySymbolicHotKeys(&symbolicHotKeys)`，比对 `kHISymbolicHotKeyEnabled` / `kHISymbolicHotKeyCode` / `kHISymbolicHotKeyModifiers`（`:85-94`）—— 覆盖 Spotlight、输入法切换等**系统级**占用。
   - 再做一次**独占临时登记**（`kEventHotKeyExclusive`，`:102-106`），成功则立刻 `UnregisterEventHotKey`；返回 `eventHotKeyExistsErr` 即"被别的进程独占占了"。
   - 探针前会先把自己的同名登记临时 deactivate 再 activate（`:97-99`），避免"自己和自己冲突"。

3. **设置 UI 里的冲突提示** —— `Tinycast/Features/HotKeys/Service/HotKeyManager.swift:406-421` `conflictOwner(of:excluding:includingExternal:)`
   - 先和**本进程内**其它 action 比（`:411-418`），返回冲突方名字；
   - `includingExternal` 时再问 `center.isReservedOutsideApp(shortcut)`，返回 `"macOS or another app"`（`:419-421`）。
   - 相关规则见 `docs/features/hotkeys.md:26-33`：macOS 符号热键（Spotlight）优先于任何 app 的登记，tinycast 甚至能**替用户关掉 Spotlight 的符号热键**并写回 `com.apple.symbolichotkeys` 偏好（`Tinycast/Features/HotKeys/Service/SpotlightShortcut.swift:22-45`，走的是私有 SPI `SkyLight`，运行时解析，解析不到就退回普通冲突提示，见 `docs/features/hotkeys.md:59-61`）。

4. **关掉功能时必须把键从 Carbon 撤掉** —— `HotKeyManager.swift:325-343` `applyAllowance()`
   > 注释原文（`:325-326`）："A refused combo must leave Carbon, which otherwise swallows the key in every other app."
   —— 也就是说，**如果我们的翻译功能被关闭，`Option+Space` 必须 `UnregisterEventHotKey`**，否则这个键会被 Carbon 吞掉、其它 app 也收不到。

> ✅ **对我们的建议**：Option+Space 固定为默认组合，但允许用户在设置里改。改绑时复用上面第 2 条的探针逻辑（系统符号热键 + 独占探针），失败时在 UI 上明确提示"该快捷键已被 macOS 或其它应用占用"。

### 1.4 面板已经打开时再按热键

tinycast 的语义是 **toggle**：

- `Tinycast/Features/HotKeys/Service/HotKeyManager.swift:516-522` `perform(_:)` → `case .togglePalette: onTogglePalette?()`
- `Tinycast/App/AppCore.swift:499` → `hotKeys.onTogglePalette = { [weak self] in self?.paletteCoordinator.togglePalette() }`
- `Tinycast/Palette/PaletteCoordinator.swift:69-75`

  ```swift
  func togglePalette() {
      if isShowing(.launcher) {
          hidePalette()
      } else {
          showPalette(mode: .launcher, restoreAnyMode: true)
      }
  }
  ```

- 带模式的版本 `PaletteCoordinator.swift:77-84`：`togglePalette(mode:seeding:)` —— **带查询词的再次触发永远是"打开"而不是"关闭"**（"A carried query always opens: it is new input, not the second press that would close."），因为携带了新输入。

另外注意一个细节：`HotKeyManager.perform` 在最前面有一道 `allowsAction` 闸门（`HotKeyManager.swift:517-518`），翻译功能被关掉时快捷键根本不会走到 toggle。

> ✅ **对我们的建议**：Option+Space 在面板打开时**关闭面板**（toggle）。但要注意：如果用户在输入框里正打到一半，再按 Option+Space 就没了 —— 建议做成"第一次关闭、第二次清空"或者干脆用 Esc 关闭，Option+Space 只做开/关切换。

### 1.5 Option+Space 的具体编码与已知冲突面

- 键码：`kVK_Space = 49`（Carbon `Events.h`），修饰符：`optionKey = 0x0800`。
  tinycast 的写法见 `Tinycast/Features/HotKeys/Service/KeyShortcut.swift:5-17`（`carbonKeyCode` + `carbonModifiers`，构造时用 `Self.allModifiers` 掩掉设备位），
  以及 `:39-50`（`carbonModifiers` ↔ `NSEvent.ModifierFlags` 双向映射）。
- 编码约定（tinycast 的做法）：chord 字符串用 `HotKeySpelling` 解析/序列化，见 `Tinycast/Features/HotKeys/Model/HotKeySpelling.swift:119`（`optionKey` → `"option"`，别名 `"opt"` / `"alt"`）、`:126`、`:196`。
- **系统已占用**：`⌃Space`（切换输入源）与 `⌘Space`（Spotlight / 旧版"显示 Spotlight"）是 macOS 的符号热键，会在 Carbon 之前被系统吃掉。`⌥Space` 在 macOS 默认键盘快捷键里**未被系统占用**，但第三方工具（输入法、Alfred、Raycast、Karabiner）可能占用 —— 所以第 1.3 条的探针不是可选项。
- 开发期经验（tinycast 自己的说明）：`docs/development.md:83` —— "Don't bind the same global hotkey in both; whichever registered first wins."

---

## 2. 浮动面板

### 2.1 `NSPanel` 的 `styleMask` / `level` / `collectionBehavior`

tinycast 的面板类：`Tinycast/Palette/PalettePanel.swift:5` `final class PalettePanel: NSPanel, AnimatedPanel`

构造（`PalettePanel.swift:212-241`）：

```swift
init<Content: View>(rootView: Content) {
    super.init(
        contentRect: NSRect(x: 0, y: 0, width: Theme.Size.panelWidth, height: Theme.Size.panelHeight),
        styleMask: [.borderless, .fullSizeContentView, .nonactivatingPanel],   // :216
        backing: .buffered,
        defer: false
    )

    isFloatingPanel = true                       // :221
    allowsToolTipsWhenApplicationIsInactive = true  // :222
    acceptsMouseMovedEvents = true               // :223
    level = .palette                             // :224
    collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary]  // :225
    isMovableByWindowBackground = false          // :226
    titleVisibility = .hidden                   // :227
    titlebarAppearsTransparent = true           // :228
    isOpaque = false                             // :229
    backgroundColor = .clear                    // :230
    hasShadow = true                             // :231
    followMotion()
    isReleasedWhenClosed = false                 // :233
    ...
    let hosting = NSHostingView(rootView: rootView)
    hosting.wantsLayer = true
    hosting.sizingOptions = []                  // :238  ← 关键：不让 SwiftUI 驱动窗口尺寸
    contentView = hosting
}
```

响应链与激活能力（`:257-259`）：

```swift
override var canBecomeKey: Bool { true }
override var canBecomeMain: Bool { true }
```

**Apple 侧依据**（`MacOSX.sdk/System/Library/Frameworks/AppKit.framework/Headers/`）：

- `NSWindow.h:51` —— `@const NSWindowStyleMaskNonactivatingPanel  Specifies that a panel that does not activate the owning application. Only applicable for \c NSPanel (or a subclass thereof).`
- `NSWindow.h:66` —— `NSWindowStyleMaskNonactivatingPanel = 1 << 7`
- `NSWindow.h:88-142` —— `NSWindowCollectionBehavior` 全部取值；`:130` `NSWindowCollectionBehaviorCanJoinAllSpaces = 1 << 0`（"The window can appear in all spaces."）、`:141` `NSWindowCollectionBehaviorFullScreenAuxiliary = 1 << 8`（"Windows with this collection behavior can be shown with the fullscreen window."）
- `NSPanel.h:15` —— `@property (getter=isFloatingPanel) BOOL floatingPanel;`
- `NSPanel.h:16` —— `@property BOOL becomesKeyOnlyIfNeeded;`
- `NSPanel.h:17` —— `@property BOOL worksWhenModal;`
- `NSWindow.h:438-439` —— `canBecomeKeyWindow` / `canBecomeMainWindow`（Swift 侧覆写为 `canBecomeKey` / `canBecomeMain`）
- `NSWindow.h:422` `makeKeyAndOrderFront:`、`:427` `orderFrontRegardless`

### 2.2 ⚠️ 重要坑：AppKit **没有** `NSWindow.Level.palette`

tinycast 的 `level = .palette` 不是系统常量，而是自己定义的：

- `Tinycast/Platform/WindowLevel.swift:1-10`

  ```swift
  extension NSWindow.Level {
      /// Above `.modalPanel`, where other apps' open panels and sheets-as-windows sit.
      static let palette = NSWindow.Level(rawValue: NSWindow.Level.modalPanel.rawValue + 1)
      /// One step under the palette, so guides clear other apps but not the dragged panel.
      static let paletteDropGuide = NSWindow.Level(rawValue: palette.rawValue - 1)
      /// Above the palette, so a confirmation is never buried under its trigger.
      static let dialog = NSWindow.Level(rawValue: palette.rawValue + 1)
  }
  ```

Apple 文档里 `NSWindow.Level` 的**全部**常量是：
`normal` / `floating` / `statusBar` / `dock` / `modalPanel` / `mainMenu` / `popUpMenu` / `screenSaver` / `submenu` / `tornOffMenu`
（`https://developer.apple.com/documentation/appkit/nswindow/level-swift.struct`，其 `Constants` 段共 10 项，**没有 `palette`**）。
所以 `level = .palette` 若不自己扩展就编译不过。

> ✅ **对我们的建议**：照抄这个扩展。`modalPanel + 1` 是一个足够高的自定义 level，能盖住其它 app 的 sheet-as-window，又不会盖住系统 UI。

### 2.3 取得键盘焦点：非激活面板 + 文本输入

**取焦**（`Tinycast/Palette/PaletteWindowController.swift:91-97`）：

```swift
// Non-activating, so summoning never raises our own aux windows behind it.
panel.makeKeyAndOrderFront(nil)
panel.orderFrontRegardless()
// A never-activated login item can drop the first key request, so re-assert.
DispatchQueue.main.async { [weak panel] in
    guard let panel, panel.isVisible, !panel.isKeyWindow else { return }
    panel.makeKeyAndOrderFront(nil)
}
```

要点：
- `makeKeyAndOrderFront` 让面板成为 **key window**，但因为 styleMask 含 `.nonactivatingPanel`，**不会激活本 App**（用户正在用的 app 仍是 frontmost）。
- 紧接着 `orderFrontRegardless()`，保证即使本 App 从未激活过（登录项启动）面板也能上屏。
- `DispatchQueue.main.async` 里**补一次** `makeKeyAndOrderFront`：注释明说"never-activated login item can drop the first key request" —— 这是登录项启动场景的实战坑。

**文本输入与非激活面板共存**（这是中英翻译工具最关键的一段）：

- `Tinycast/Palette/PalettePanel.swift:29-34`

  ```swift
  /// Nil until a field takes focus; a non-activating panel can only scope input to this.
  var fieldEditorContext: NSTextInputContext? { fieldEditor?.inputContext }
  /// Search and inline arguments share the window's field editor.
  private var fieldEditor: NSTextView? { firstResponder as? NSTextView }
  ```

  注释里的 "a non-activating panel can only scope input to this" 是本节的核心结论：**在一个不激活 App 的面板里，你没法全局切换输入法来源，只能把输入源限定到那个 field editor 的 `NSTextInputContext`。**

- `Tinycast/Platform/Input/InputSourceSwitcher.swift:43-48`

  ```swift
  /// Goes through the field's own context, so the switch follows the palette's focus.
  func applySession(to inputContext: NSTextInputContext) {
      guard let session, !session.applied else { return }
      inputContext.selectedKeyboardInputSource = session.preferredInputSourceID
      self.session?.applied = true
  }
  ```

  `beginSession`（`:34-40`）在面板显示时记下"当前输入源"，`endSession`（`:50-57`）在面板隐藏时**只撤销自己做过的那次切换**（用户自己换的就保留）。
  调用点：`PaletteWindowController.swift:84-85`（show 时 `beginSession`）、`:169`（hide 时 `endSession`）、`:416-418`（`panel.onFieldEditorFocused` 时 `applySession`）、`:268-272`（`windowDidBecomeKey` 时把已就位的 field editor context 交给 switcher）。

- **IME 组字（marked text）跟踪** —— `PalettePanel.swift:60-90`
  - `makeFirstResponder` 覆写（`:60-70`）：字段拿到焦点时立刻把 `fieldEditorContext` 交出去，并开始跟踪组字。
  - `trackComposition()`（`:71-90`）：监听 `NSTextView.didChangeSelectionNotification`（"Selection is the only notification a marked-text change posts; `didChange` waits for commit."），把 `paletteState.isComposing` 与 `editor.hasMarkedText()` 同步。
  - 用途：Esc / 退格 / ⌘ 快捷键在组字期间必须让路（`PaletteWindowController.swift:436-463` 里大量 `!core.palette.isComposing` 判断）。

- SwiftUI 侧的字段是 `NSTextField`（不是 `TextField`）—— `Tinycast/Palette/PaletteSearchField.swift:27-79`（`NSViewRepresentable` 包 `NSTextField`，`:35-47` 创建），这样才能拿到 `field.currentEditor() as? NSTextView`（`:55`）和 marked text 状态。

> ✅ **对我们的建议**：
> 1. 搜索框用 `NSTextField`（`NSViewRepresentable`）而不是 SwiftUI `TextField`，否则拿不到 field editor 的 `NSTextInputContext`。
> 2. 需要"英译中"时，用 `inputContext.selectedKeyboardInputSource` 把中文输入法限定到该 field editor；面板关闭时只撤销自己的切换。
> 3. 跟踪 `hasMarkedText()`，组字期间不要吞 Esc/退格。

### 2.4 定位：显示在鼠标所在屏幕上方居中

tinycast 的定位是三层：

- **选屏幕** —— `PaletteWindowController.swift:544-547`

  ```swift
  /// The display to anchor to; never `NSScreen.main`, which follows the focused window.
  private func targetScreen() -> NSScreen? {
      core.settings.openOnCursorScreen ? NSScreen.underCursor : NSScreen.primary
  }
  ```

  注释很关键：**不要用 `NSScreen.main`**（它跟着焦点窗口走），要用 `NSScreen.underCursor` 或 `NSScreen.primary`。

- **算锚点** —— `Tinycast/Palette/PalettePlacement.swift:20-29`

  ```swift
  /// The untouched placement: centred, top edge a fraction of the way down, growing downward.
  static func defaultAnchor(in visibleFrame: CGRect, width: CGFloat, topMarginFraction: CGFloat) -> CGPoint {
      CGPoint(
          x: visibleFrame.midX - width / 2,
          y: visibleFrame.maxY - visibleFrame.height * topMarginFraction
      )
  }
  ```

  `topMarginFraction = 0.18`（`Tinycast/DesignSystem/Theme.swift:98`）。
  即：**水平居中，垂直方向在顶部往下 18% 处，向下生长**。

- **套用到窗口** —— `PalettePlacement.swift:8-11` `frame(at:size:outset:)`：`CGRect(x: anchor.x, y: anchor.y - size.height, ...)`，即 anchor 是**顶边**。

- **一次求解、缓存** —— `PaletteWindowController.swift:534-542` `positionPanel` + `:550-556` `resolveAnchor`（anchor 在 `show()` 时置 nil 重算，`hide()` 时清空，`PaletteWindowController.swift:177`）。这样面板在 compact↔expanded 之间改变高度时**顶边不动**。

> ⚠️ **与我们的需求有偏差**：issue 要的是"显示在**鼠标所在屏幕上方居中**"，tinycast 是"顶部偏下居中"。我们要把 `defaultAnchor` 改成：水平 `visibleFrame.midX - width/2`（不变），垂直取 `visibleFrame.midY + height/2` 附近（`PalettePlacement.expandedCenterY` 已有现成实现，`PalettePlacement.swift:37-39`）。
> 另外**必须用 `visibleFrame`**（`PaletteWindowController.swift:552, 576`）而不是 `frame`，否则会被 Dock / 菜单栏遮住。

### 2.5 点击外部关闭 / Esc 关闭

**Esc** —— 在 `NSPanel.sendEvent` 里拦截，而不是靠 SwiftUI：

- `Tinycast/Palette/PalettePanel.swift:134-192` `override func sendEvent(_ event: NSEvent)`
  - `:164-173` 拦截 `kVK_Escape`（要求不带 ⌘⌥⌃⇧），交给 `onEscape?()`；返回 `true` 即吞掉。
  - `:156-163` 菜单打开时冻结输入（除导航键外）。
  - `:171-181` 单独处理裸退格（field editor 会先吞掉退格）。
- 关闭逻辑在 `PaletteWindowController.swift:436-463` `panel.onEscape = { ... }`：
  - 处于某个编辑器模式 → 取消编辑，返回 `true`（不关闭）；
  - 否则返回 `false` → 事件继续下沉，最终由 SwiftUI 侧处理。
- **"先清查询、再退出"** 的两段式语义写在文档里：`docs/features/palette.md:168-175`
  > "**Escape clears a non-empty query before it leaves the screen**, so one press clears and the next leaves: a pushed screen pops, and a root hides the palette."
- 还有一个独立的 `⌘esc` 全局 tap（`Tinycast/Palette/CommandEscapeTap.swift`），因为 "⌘esc: the window server claims it, so no keystroke is left for the responder chain to see."（`PaletteWindowController.swift:29-33`）

**点击外部关闭** —— 主力方案是 `windowDidResignKey`：

- `PaletteWindowController.swift:244-262`

  ```swift
  func windowDidResignKey(_ notification: Notification) {
      commandEscapeTap.disable()
      guard isVisible, !core.isShowingDialog else { return }
      if core.palette.menuOpen { return }
      if quickLook.isVisible { quickLook.noteKeyLost(); return }
      if core.extensionCoordinator.shown?.screen.hasForegroundInteraction == true {
          panel?.level = .normal
          return
      }
      // A file panel sets its own level under ours, so sink rather than dismiss.
      if NSApp.modalWindow != nil { panel?.level = .normal; return }
      core.paletteCoordinator.hidePalette(restoreFocus: false)
  }
  ```

  `docs/architecture.md:170-171` 也确认："The panel auto-dismisses on `windowDidResignKey`, unless a modal panel holds key."

  两条"不要误关"的例外值得抄：① 有 modal window 时**下沉 level**而不是关闭；② 子界面需要前台交互时也下沉。

  `PalettePanel.swift:243-247` 还覆写了 `resignKey()`：键盘焦点丢失是"修饰键还按着"这条消息的最后来源。

**非激活面板的外部点击：备选方案（更可靠）** —— `Tinycast/Features/Camera/CameraPanel.swift:58-88`

  ```swift
  override func resignKey() {
      super.resignKey()
      guard let onAction else { return }
      if Self.systemUIIsUnderPointer { watchForClickAway() } else { onAction(.cancel) }
  }

  /// With key already gone, a click away raises no further `resignKey`; only a monitor sees it.
  private func watchForClickAway() {
      guard clickMonitors.isEmpty else { return }
      let clicks: NSEvent.EventTypeMask = [.leftMouseDown, .rightMouseDown, .otherMouseDown]
      let otherApps = NSEvent.addGlobalMonitorForEvents(matching: clicks) { [weak self] _ in
          self?.clickedAway()
      }
      // The global monitor never sees this app's own windows.
      let thisApp = NSEvent.addLocalMonitorForEvents(matching: clicks) { [weak self] event in
          if event.window !== self { self?.clickedAway() }
          return event
      }
      clickMonitors = [otherApps, thisApp].compactMap { $0 }
  }
  ```

  注释说明了为什么需要它：**key 已经丢了之后，再点外面不会再触发 `resignKey`**，只有 monitor 能看见。
  另外 `CameraPanel.swift:95-108` 用 `CGWindowListCopyWindowInfo` 判断指针下是否是系统 UI（菜单栏/Dock），避免点菜单栏时误关。

  > ✅ **我们的建议**：主路径用 `windowDidResignKey`；如果实测非激活面板下"点击外部"关不掉，就补一个 global+local mouse monitor（照抄 `CameraPanel`）。

### 2.6 关闭后把焦点还给之前的 App

**打开时记录** —— `PaletteWindowController.swift:61-73`

```swift
func show() {
    ...
    let key = NSApp.keyWindow
    // A mode switch must keep the editor or app that held the caret at summon time.
    if !isVisible || key !== panel {
        let frontmost = FrontmostApp.current
        previousApp = frontmost == .current ? nil : frontmost
        previousOwnWindow = key
        previousTarget = InjectionTarget.behindPalette(ownWindow: key, app: previousApp)
        ...
    }
```

**关闭时还原** —— `PaletteWindowController.swift:163-196` `hide(restoreFocus:)`

```swift
guard restoreFocus else { return }
// Our own window first: it is still open, and activating another app would bury it.
if let own = previousOwnWindow, own.isVisible {
    own.makeKeyAndOrderFront(nil)
} else {
    previousApp?.activate()
}
```

三个要点：
1. **自己的窗口优先**（`:191-194`）：如果之前的前台窗口是本 App 自己的窗口（设置窗口），先把它 `makeKeyAndOrderFront`，否则 `activate()` 别的 app 会把自己的窗口埋掉。
2. `restoreFocus: false` 的用法：拖拽落点后关闭（`PaletteCoordinator.swift:146-148` `dragLanded()`）、粘贴到外部 app 后关闭（`:56-61` `dismissForPaste`）——这些场景**不该**把焦点抢回来。
3. `FrontmostApp` 的取法 —— `Tinycast/Platform/FrontmostApp.swift:5-14`：

   ```swift
   static var current: NSRunningApplication? {
       let workspace = NSWorkspace.shared
       // With a window of ours in key, the reader is in Tinycast, not wherever the menu bar is.
       guard let frontmost = workspace.frontmostApplication,
           frontmost.processIdentifier == NSRunningApplication.current.processIdentifier,
           NSApp.keyWindow == nil
       else { return workspace.frontmostApplication }
       return workspace.menuBarOwningApplication ?? frontmost
   }
   ```

   即：**当本 App 有 key window 时，`frontmostApplication` 就是本 App**，所以要特判，否则会记录成"自己"。

---

## 3. 状态与分层

### 3.1 `PaletteState` / `PaletteScreen` / `PaletteCoordinator` 三者的职责

| 类型 | 文件 | 职责 |
| --- | --- | --- |
| `PaletteState` | `Tinycast/Palette/PaletteState.swift:14`（`@MainActor @Observable final class`） | **纯状态**：mode、query、backStack、selection、各种 token。`:16-19` `PaletteFrame` 记录"返回时要恢复的现场"。`:58` `focusToken`、`:59` `resetToken`、`:60` `followToken`、`:62` `queryRewriteToken` 等 UUID token 是"SwiftUI 观察不到变化时用 token 逼它刷新"的惯用法。 |
| `PaletteScreen` | `Tinycast/Palette/PaletteScreen.swift:68`（`@MainActor protocol`） | **一个面板屏幕的协议**：`:71` `var rows: [Row]`（"its single source of visible order, so selection indexes it"）、`:92` `func activate(at selection: Int)`、以及一整套"这个键归不归我"的方法（`ownsVerticalKeys`、`tab(at:backwards:)`、`perform(_:at:)` 等）。 |
| `PaletteCoordinator` | `Tinycast/Palette/PaletteCoordinator.swift:6`（`@MainActor final class`） | **协调器**：`:4` 注释 "Owns summoning the palette and nothing else; where and how big stays with the controller." 负责 open/close/toggle/导航，**不持有窗口**。 |
| `PaletteWindowController` | `Tinycast/Palette/PaletteWindowController.swift:7`（`NSObject, NSWindowDelegate`） | **窗口**：frame、level、焦点、显示/隐藏。`:14` 注释 "The controller **solely** owns the frame"。 |
| `PaletteWindowController` 的 view | `Tinycast/Palette/RootPaletteView.swift`（1759 行） | SwiftUI 视图。 |

`docs/architecture.md:84-86` 给出了这条链的官方表述：

> "Each `PaletteScreen` supplies its selectable rows in visible order. `PaletteState` clamps the selection to that row count. The shared primitives in `DesignSystem/` and system shims in `Platform/` may not depend on a feature."

### 3.2 分层：`Model/` 纯逻辑层

tinycast 的四层（`docs/architecture.md:6-84`）：

```
PURE      → 只依赖 Foundation（+ 必要的 SQLite3 / CoreGraphics），环境事实全部注入
EFFECT    → 所有平台 I/O：AXUIElement、CGEventTap、NSWorkspace、URLSession、FileManager、CoreAudio
OBSERVABLE→ @MainActor @Observable 的 store / session / state
VIEW      → SwiftUI 屏幕、视图、各 feature 的协调器
```

目录约定（`docs/architecture.md:65-73`）：

> - **`Model/`: pure.** Foundation only, plus SQLite3 or CoreGraphics where the data demands it. Everything from the environment is **injected** ... This is the layer that **decides** things.
> - **`Service/`: effects.** Stores, monitors, runners, scanners and AppKit glue. Every `AXUIElement` call, `CGEventTap`, `NSWorkspace.open`, `URLSession` request, `FileManager` walk and CoreAudio read lives here. This is the layer that **does** things.
> - **`UI/` and `Settings/`: views**, plus the feature's coordinator. Declarative, thin, holding no policy.

### 3.3 ⭐ 怎么用测试/lint 约束 Model 不依赖 AppKit/SwiftUI

这是本篇**最值得直接搬**的一条。tinycast 用 **SwiftLint 自定义规则**把这条约定变成机器可检查的：

- `.swiftlint.yml:70-83`

  ```yaml
  custom_rules:
    model_purity:
      name: Model purity
      included:
        - 'Tinycast/Features/.+/Model/.*\.swift$'
        - 'Tinycast/Features/AppleShortcuts/AppleShortcut\.swift$'
        - 'Tinycast/Features/Calculator/CalcNumberStyle\.swift$'
        - 'Tinycast/Features/Support/SupportReminderSchedule\.swift$'
        - 'Tinycast/Platform/JSONValue\.swift$'
        - '^(.*/)?Sources/.*\.swift$'
      regex: '^\s*((@\w+(\([^)]*\))?|public|package|internal|fileprivate|private)\s+)*import\s+(\w+\s+)?(AppKit|SwiftUI|Cocoa)\b'
      excluded_match_kinds: [comment, doccomment, string]
      message: 'Keep UI imports out of pure models and engines. Pass in the facts they need.'
      severity: error
  ```

  即：**`Model/` 下的文件一旦 `import AppKit` / `SwiftUI` / `Cocoa`，lint 直接失败**（severity: error）。

- 触发方式 —— `Scripts/lint.sh:1-31`

  ```bash
  lint_options=(--quiet --cache-path "$PWD/build/SwiftLint")
  [ "${1:-}" = "--fix" ] && swiftlint lint --fix "${lint_options[@]}"
  if ! swiftlint lint "${lint_options[@]}"; then
      echo; echo "Lint errors above. Warnings do not block; errors do." >&2
      exit 1
  fi
  if ! node Scripts/check-settings-search.js; then exit 1; fi
  if ! node Scripts/check-localizations.js; then exit 1; fi
  ```

- 文档侧的表述 —— `docs/architecture.md:74-77`
  > "The rule is checkable, which is the point: **a file under `Model/` may not import AppKit or SwiftUI**, and `./Scripts/lint.sh` fails when one does. A `Model/` type that a suite cannot build without the running app is the signal that an effect leaked into the decision layer."

`.swiftlint.yml` 里还有一组**针对测试**的自定义规则（同一思路，可按需取用）：

| 规则 | 行 | 作用 |
| --- | --- | --- |
| `test_process_stop` | `:84-90` | 禁止 `exit` / `fatalError` / `assert` —— 会杀掉整个 test host |
| `test_mutable_global` | `:91-97` | 禁止测试里的可变全局状态（并行执行会串） |
| `test_xctest` | `:98-104` | 只用 Swift Testing，不用 XCTest |
| `test_unexplained_skip` | `:105-111` | `.disabled()` 必须写原因 |
| `test_blocking_wait` | `:112-118` | 禁止 `Thread.sleep` / `DispatchSemaphore` / `RunLoop.run` |
| `test_shared_defaults` | `:119-125` | 禁止用 `UserDefaults.standard` |
| `test_shared_pasteboard` | `:126-132` | 禁止用 `NSPasteboard.general` |

### 3.4 测试怎么分层（可测性来自"注入"）

tinycast 的可测性不是靠 mock 框架，而是靠**协议 + 注入**：

- `HotKeyCenter.swift:27-34` 定义协议，让测试不碰系统：

  ```swift
  /// What `HotKeyManager` needs from the Carbon layer, so a suite registers nothing system-wide.
  @MainActor
  protocol HotKeyRegistering: AnyObject {
      var isPaused: Bool { get set }
      func register(id: String, shortcut: KeyShortcut, onKeyDown: @escaping (UInt64) -> Void, onKeyUp: (() -> Void)?)
      func unregister(id: String)
      func isReservedOutsideApp(_ shortcut: KeyShortcut) -> Bool
  }
  ```

- 测试里的假实现 —— `Tests/TinycastTests/Features/HotKeys/HotKeyDispatchTests.swift:563-597` `final class FakeHotKeyCenter: HotKeyRegistering`（含 `press()` / `tap()` 辅助方法）。
- 纯函数例子 —— `Tinycast/Palette/PalettePlacement.swift` 整个文件都是纯函数（`defaultAnchor` / `snapped` / `restored`），注释明说 "Pure, with every screen fact injected, so this stays testable off a display."（`PalettePlacement.swift:4`）。`HotKeySpelling.swift` 同理（纯解析/序列化）。
- `HotKeySpelling`/`KeyShortcut` 属于 `Model/`，被 lint 规则保护。

> ✅ **对我们的建议**：
> - 目录用 `Model/`（纯：翻译请求构造、结果比对、快捷键解析、面板状态机）/ `Service/`（Carbon 热键、AX 取词、网络请求）/ `UI/`（SwiftUI 视图 + 协调器）。
> - 直接照抄 `.swiftlint.yml` 的 `model_purity` 自定义规则（把路径改成我们的）。
> - 热键层按 `HotKeyRegistering` 协议注入，测试里用 Fake，从而**测试套件不会在系统上真的注册全局热键**。

---

## 4. 工程组织与打包

### 4.1 `Package.swift` 与 app 工程的关系

**核心事实：Xcode 工程拥有 app bundle；SwiftPM 只把 app 源码当成一个 library target。**

- `Package.swift:1-58`（根 package）

  ```swift
  // swift-tools-version: 6.4
  let package = Package(
      name: "TinycastWorkspace",
      defaultLocalization: "en",
      platforms: [.macOS(.v26)],                       // :8
      products: [
          .library(name: "FileIndexing", targets: ["FileIndexing"]),
          .library(name: "DictationCore", targets: ["DictationCore"]),
          .library(name: "ProcessIO", targets: ["ProcessIO"])
      ],
      dependencies: [
          .package(path: "Packages/CalculatorEngine"),
          .package(path: "Packages/SyntaxHighlighting")
      ],
      targets: [
          ...
          .target(
              name: "Tinycast",                          // :24  ← app 源码作为 library
              dependencies: [...],
              path: "Tinycast",                          // :27
              exclude: [
                  "Assets.xcassets", "tinycast.icon", "Info.plist", "Tinycast.entitlements",
                  "TinycastCloud.entitlements"           // :28-31
              ],
              resources: [...]),                         // :32-36
          .executableTarget(name: "ClipboardTextHelper", path: "Helpers/ClipboardTextHelper"),  // :37
          ...
          .testTarget(
              name: "TinycastTests",
              dependencies: ["Tinycast", "CalculatorEngine", ...],
              resources: [.copy("Fixtures")]),           // :43-49
          .testTarget(name: "TinycastEndToEndTests", exclude: ["TinycastEndToEndTests.entitlements"]),  // :50-51
          .testTarget(name: "CalculatorEngineTests", ...),  // :52-54
          .testTarget(name: "SyntaxHighlightingTests", ...) // :55-57
      ]
  )
  ```

  注意 `exclude` 里排除了 `Info.plist` 和 entitlements —— 因为 SwiftPM 不打 app bundle。

- Xcode 工程反过来**引用**本地 SwiftPM 包 —— `Tinycast.xcodeproj/project.pbxproj:1217-1230`

  ```
  /* Begin XCLocalSwiftPackageReference section */
      457A19181B464AC93A841C60 /* XCLocalSwiftPackageReference "Packages/CalculatorEngine" */ = {
          isa = XCLocalSwiftPackageReference;
          relativePath = Packages/CalculatorEngine;
      };
      480294C96F7DACFE96B0DCBF /* XCLocalSwiftPackageReference "." */ = {
          isa = XCLocalSwiftPackageReference;
          relativePath = ".";
      };
      A1A5FABB99C63F794B300D5E /* XCLocalSwiftPackageReference "Packages/SyntaxHighlighting" */ = {
          isa = XCLocalSwiftPackageReference;
          relativePath = Packages/SyntaxHighlighting;
      };
  /* End XCLocalSwiftPackageReference section */
  ```

  即：**Xcode 工程 → 本地 SwiftPM 包**（含根包 `"."`），单向。

- 官方表述 —— `docs/architecture.md:88-92`
  > "The [root package](../Package.swift) compiles the app sources as a library for indexing and tests. **Only Xcode builds the app entry point**, which requires the signed bundle's identity and Info.plist. Both build systems compile the three helper executables and link the same shared libraries."

  `docs/development.md:41-46`
  > "The native Xcode project owns the app bundle, entitlements, signing and helper embedding. `Package.swift` gives SwiftPM the app sources as a library for indexing and tests. ... Both Xcode and SwiftPM discover files in their target folders automatically."

- 构建产物目录：`Package.swift` 的 target `path: "Tinycast"` 与 Xcode target 的源目录同名，所以**两边自动发现新文件**，不需要手工维护文件列表（`docs/development.md:44-45`）。

> ✅ **对我们的建议**：工具很小，最省事的形态是
> **Xcode 工程（app target，拥有 Info.plist / entitlements / 签名）+ 同仓库根 `Package.swift`（把 app 源码作为 library target，供 `swift test` 跑纯逻辑测试）**，
> 或者更简单：**纯 Xcode 工程 + 一个只含 `Model/` 的 SwiftPM 包**（这样 `swift test` 不需要拖进整个 AppKit 依赖树）。后者更省事，但要接受 `Model/` 与 `Service/` 分两个 target 管理。

### 4.2 `Info.plist` 与 `LSUIElement`

- `Tinycast/Info.plist:60-63`

  ```xml
  <key>LSMinimumSystemVersion</key>
  <string>$(MACOSX_DEPLOYMENT_TARGET)</string>
  <key>LSUIElement</key>
  <true/>
  ```

  Apple 文档：`https://developer.apple.com/documentation/bundleresources/information-property-list/lsuielement`

- 运行时**仍然**切一次 activation policy —— `Tinycast/App/AppCore.swift:429`

  ```swift
  NSApp.setActivationPolicy(.accessory)
  ```

  （`Tinycast/App/SettingsApp.swift:32` 里设置进程用 `.regular`。）

- `docs/architecture.md:176-178` 解释了为什么 **不用 SwiftUI `Window` scene**：
  > "SwiftUI `Window` scenes are unreliable for accessory apps, so this is deliberate. Its lifecycle is independent of the palette's in both directions, and it stays accessory rather than registering Dock ownership, so closing it can open the palette without an activation-policy change stealing focus."

  → **我们的翻译面板也应该是手写的 `NSPanel`，不要用 SwiftUI `Window`/`WindowGroup`。**

- 沙箱关闭 —— `Tinycast/Tinycast.entitlements:5-6`

  ```xml
  <key>com.apple.security.app-sandbox</key>
  <false/>
  ```

  （后面 `:9` `com.apple.security.automation.apple-events`、`:12` camera、`:15` microphone、`:17` calendars。）

> ✅ **对我们的建议**：`LSUIElement = true`，沙箱关闭（全局热键 + AX 取词 + 网络都需要）。注意 `NSApp.setActivationPolicy(.accessory)` 与 `LSUIElement` 双保险。

### 4.3 测试 target

- SwiftPM 侧：`Package.swift:43-57` 四个 test target：`TinycastTests`（默认路径 `Tests/TinycastTests`）、`TinycastEndToEndTests`、`CalculatorEngineTests`、`SyntaxHighlightingTests`。
- Xcode 侧：共享 scheme `Tinycast` 跑 `TinycastTests` + 两个包的测试（`docs/testing.md:28-30`）。
- 运行命令（`docs/testing.md:31-43`）：

  ```sh
  xcodebuild test -project Tinycast.xcodeproj -scheme Tinycast -destination "platform=macOS,arch=$(uname -m)" \
      -derivedDataPath build/DerivedData -parallel-testing-enabled NO -quiet
  # 或（VS Code / 命令行）
  swift test
  ```

- E2E UI 测试单独跑（`docs/testing.md:94-96`）：
  `swift test --filter 'TinycastEndToEndTests.*escapeClearsSearchBeforeClosing'`

### 4.4 本地未签名构建 / 运行

**(a) CI 里的完全未签名构建** —— `.github/workflows/macos-fallback.yml:70-76`

```yaml
- name: Check release tools and build without signing
  run: |
    for tool in gh jq hdiutil ditto security codesign lipo; do command -v "$tool"; done
    for tool in notarytool stapler cktool vtool; do xcrun --find "$tool"; done
    xcodebuild -project Tinycast.xcodeproj -scheme Tinycast -configuration Release \
      -destination "platform=macOS,arch=arm64" \
      -derivedDataPath "$RUNNER_TEMP/DerivedData" ARCHS=arm64 ONLY_ACTIVE_ARCH=NO \
      CODE_SIGNING_ALLOWED=NO -quiet build
```

→ **`CODE_SIGNING_ALLOWED=NO`** 就是一个完全不签名的本地构建方式。

**(b) 本地开发用的固定自签名身份（推荐）** —— `docs/signing.md:5-43`

> - "**Local builds** sign with a **stable self-signed identity** called `Tinycast Self-Signed`." （`:5`）
> - 理由（`:6-8`）："Keeping the _same_ identity on every build is what makes macOS remember the Accessibility permission across rebuilds; **ad-hoc signing changes every build and macOS forgets the grant.**"

生成方式（`docs/signing.md:14-43`）：`openssl req` 生成 10 年期 codeSigning 证书 → `openssl pkcs12` 导出 → `security import` 到 login keychain → `security find-identity -p codesigning | grep "Tinycast Self-Signed"` 验证。

工程里的落点 —— `Tinycast.xcodeproj/project.pbxproj:784-789`（Debug 配置）

```
CODE_SIGN_IDENTITY = "Tinycast Self-Signed";
CODE_SIGN_STYLE = Manual;
DEVELOPMENT_TEAM = "";
```

其它相关设置：`:807` `MACOSX_DEPLOYMENT_TARGET = 26.0`、`:817` `SWIFT_VERSION = 6.0`、`:820` `TINYCAST_BUNDLE_IDENTIFIER = com.abueammar.tinycast.dev`、`:822` `TINYCAST_ENTITLEMENTS = Tinycast/Tinycast.entitlements`、`:824` `TINYCAST_PROVISIONING_PROFILE = ""`。

**(c) 本地配置覆盖** —— `Config/Tinycast.xcconfig`

```
// Contributors build self-signed with no iCloud; a signer's own gitignored Local.xcconfig adds it.
#include? "Local.xcconfig"
```

`#include?` 是**可选**包含：没有 `Local.xcconfig` 也能构建。

**(d) 本地构建命令** —— `docs/development.md:32-37`

```sh
xcodebuild -project Tinycast.xcodeproj -scheme Tinycast -configuration Debug \
    -destination "platform=macOS,arch=$(uname -m)" -derivedDataPath build/DerivedData build
```

`docs/development.md:39-40` 提醒：`xcodebuild` 用 `xcode-select` 指向的 Xcode；如果是 Command Line Tools 要加
`DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`（SwiftUI 的 `@State`/`@FocusState` 宏需要 Xcode 的 macOS 平台）。

> ✅ **对我们的建议**：
> - CI 用 `CODE_SIGNING_ALLOWED=NO`（或 `CODE_SIGN_IDENTITY=""` + `CODE_SIGNING_REQUIRED=NO`）。
> - 本地开发用**固定自签名身份**，避免每次重签导致 macOS 忘记授权（对我们尤其重要：即使我们不申请辅助功能，未来若加了 AX 取词就会踩这个坑）。
> - `#include? "Local.xcconfig"` 的写法值得抄，让本地私有配置不进版本库。

---

## 5. 给 tiny-translate 的落地清单

### 5.1 建议的模块划分（照抄 tinycast 的分层）

```
Sources/                          ← SwiftPM 根包（.macOS(.v26), swift-tools 6.4）
├── TinycastTranslation/          ← 或者直接叫我们的 App 名，Xcode 与 SwiftPM 共用
│   ├── App/                      ← AppDelegate / AppCore（组合根）
│   ├── Palette/                  ← 翻译面板
│   │   ├── TranslationPanel.swift        ← NSPanel 子类（styleMask / level / collectionBehavior）
│   │   ├── TranslationState.swift        ← @MainActor @Observable 纯状态
│   │   ├── TranslationScreen.swift       ← 屏幕协议
│   │   ├── TranslationCoordinator.swift  ← 只管开关与导航
│   │   ├── TranslationWindowController.swift ← 只管 frame / level / 焦点
│   │   └── Placement.swift               ← 纯函数：鼠标所在屏幕上方居中
│   ├── HotKeys/
│   │   ├── Model/KeyShortcut.swift       ← 纯：carbonKeyCode + modifiers + 拼写
│   │   └── Service/HotKeyCenter.swift    ← 纯 Carbon 封装
│   ├── Model/                         ← 纯逻辑（lint 保护）
│   ├── Service/                       ← 平台副作用
│   └── UI/                            ← SwiftUI 视图 + 协调器
├── Tests/…
```

### 5.2 需要改掉 / 注意的地方（与 tinycast 不同）

1. **垂直定位要改**：`PalettePlacement.defaultAnchor` 是"顶部往下 18%"，我们要"鼠标所在屏幕**上方居中**" → 用 `visibleFrame.midY` 计算。
2. **不做双击修饰键手势**：这样可以完全绕开 `CGEventTap`，也就完全不需要辅助功能权限 —— 这是相对 tinycast 的**净简化**。
3. **翻译面板要处理"取词"**：若要做"选中即翻译"，那就必须用 AX（`AXUIElement`）+ 辅助功能权限，那是 tinycast 的 `Service/AXWindowAccess` 一路，权限模型完全不同。建议把"手动输入 + 粘贴板翻译"作为 v1，把"选中即翻译"作为可选增强并单独处理 TCC。
4. **`Option+Space` 的二次触发**：tinycast 是纯 toggle。我们可以做得更好：第一次关面板、第二次清空输入、第三次重新打开 —— 但要写进状态机（我们的工单 #6 正在做交互状态机，可以在那里定）。
5. **中文输入**：字段用 `NSTextField` + `NSTextInputContext.selectedKeyboardInputSource`，并跟踪 `hasMarkedText()`。

### 5.3 明确**不**要抄的东西

- `HyperKey` / `HyperKeyTap` / `KeyboardRemapper`（`Tinycast/Features/HotKeys/Service/HyperKey*.swift`）：需要私有 SPI + HID 权限，和翻译工具无关。
- `SpotlightShortcut` 的"抢 Spotlight"能力（私有 SkyLight SPI）：风险与收益都不对等，我们只需要"检测到冲突就提示"。
- `ModifierTapMonitor`（双击修饰键）：v1 不需要。
- `.paletteDropGuide` / 拖拽定位 / 吸附（`PalettePlacement.swift:42-101`）：面板固定位置，不需要。

---

## 6. 引用清单

### tinycast 源码（`/tmp/tinycast-ref`，commit `378d701`）

| 主题 | 路径 : 行 |
| --- | --- |
| Carbon 热键注册 | `Tinycast/Features/HotKeys/Service/HotKeyCenter.swift:1-25, 51, 64-75, 77-81, 83-108, 110-129, 131-136, 138-156, 158-175` |
| 热键管理/冲突 | `Tinycast/Features/HotKeys/Service/HotKeyManager.swift:139-156, 251-306, 325-343, 406-421, 482-494, 516-522` |
| 快捷键模型 | `Tinycast/Features/HotKeys/Service/KeyShortcut.swift:5-50` |
| 快捷键拼写 | `Tinycast/Features/HotKeys/Model/HotKeySpelling.swift:93, 119, 126, 196` |
| 修饰键 tap（对照） | `Tinycast/Features/HotKeys/Service/ModifierTapMonitor.swift:4-31, 38-50, 53-58, 285-311, 327-331` |
| Spotlight 符号热键 | `Tinycast/Features/HotKeys/Service/SpotlightShortcut.swift:1-45` |
| 面板窗口 | `Tinycast/Palette/PalettePanel.swift:5, 29-34, 60-90, 134-192, 212-241, 243-247, 249-256, 257-259` |
| 面板控制器 | `Tinycast/Palette/PaletteWindowController.swift:7, 14, 61-97, 163-196, 244-262, 264-272, 416-418, 436-463, 534-576` |
| 面板协调器 | `Tinycast/Palette/PaletteCoordinator.swift:4-6, 38-61, 69-75, 77-84, 96-133, 139-143, 146-148` |
| 面板状态 | `Tinycast/Palette/PaletteState.swift:14-19, 21-118` |
| 屏幕协议 | `Tinycast/Palette/PaletteScreen.swift:68-100` |
| 定位纯函数 | `Tinycast/Palette/PalettePlacement.swift:4, 8-11, 20-29, 37-39, 42-101` |
| 搜索字段 | `Tinycast/Palette/PaletteSearchField.swift:3-79` |
| 自定义 window level | `Tinycast/Platform/WindowLevel.swift:1-10` |
| 输入源切换 | `Tinycast/Platform/Input/InputSourceSwitcher.swift:1-57` |
| 前台 app 判定 | `Tinycast/Platform/FrontmostApp.swift:1-14` |
| 外部点击备选 | `Tinycast/Features/Camera/CameraPanel.swift:52-108` |
| HUD 面板（对照） | `Tinycast/Windows/HUD/HUDPanel.swift:1-27` |
| App 组合根 | `Tinycast/App/AppCore.swift:429, 499` |
| App 代理 | `Tinycast/App/AppDelegate.swift:1-66` |
| Info.plist | `Tinycast/Info.plist:60-63` |
| entitlements | `Tinycast/Tinycast.entitlements:5-17` |
| SwiftPM 清单 | `Package.swift:1-58` |
| Xcode 工程 | `Tinycast.xcodeproj/project.pbxproj:339-460, 519-521, 784-824, 929-936, 1217-1250` |
| lint 配置 | `.swiftlint.yml:1-132`（`model_purity` 在 `:70-83`） |
| lint 脚本 | `Scripts/lint.sh:1-31` |
| 签名配置 | `Config/Tinycast.xcconfig:1-2` |
| CI 未签名构建 | `.github/workflows/macos-fallback.yml:68-76` |
| 架构文档 | `docs/architecture.md:6-100, 160-200` |
| 热键文档 | `docs/features/hotkeys.md:1-33, 52-61, 110-140` |
| 面板文档 | `docs/features/palette.md:155-210, 488-500, 540-610` |
| 开发文档 | `docs/development.md:1-100, 150-160` |
| 签名文档 | `docs/signing.md:1-43, 95-105, 160-190` |
| 测试文档 | `docs/testing.md:1-100` |
| 测试假实现 | `Tests/TinycastTests/Features/HotKeys/HotKeyDispatchTests.swift:563-597` |

### Apple 文档

| 主题 | 引用 |
| --- | --- |
| `RegisterEventHotKey` | `MacOSX.sdk/System/Library/Frameworks/Carbon.framework/Frameworks/HIToolbox.framework/Headers/CarbonEvents.h:15382-15389, 15406-15418, 15428-15487, 15521` |
| `kEventHotKeyPressed` / `kEventHotKeyReleased` | 同上 `:4498-4499`, `:4693`, `:4715` |
| `NSWindowStyleMaskNonactivatingPanel` | `MacOSX.sdk/System/Library/Frameworks/AppKit.framework/Headers/NSWindow.h:51, 66` |
| `NSWindowCollectionBehavior` | 同上 `:88-142`（`CanJoinAllSpaces` `:130`，`FullScreenAuxiliary` `:141`） |
| `canBecomeKey` / `canBecomeMain` | 同上 `:438-439` |
| `makeKeyAndOrderFront:` / `orderFrontRegardless` | 同上 `:422`, `:427` |
| `NSPanel.floatingPanel` / `becomesKeyOnlyIfNeeded` / `worksWhenModal` | `.../AppKit.framework/Headers/NSPanel.h:15-17` |
| `NSWindow.Level` 常量集合（**无 `palette`**） | <https://developer.apple.com/documentation/appkit/nswindow/level-swift.struct> |
| `NSWindow.StyleMask.nonactivatingPanel` | <https://developer.apple.com/documentation/appkit/nswindow/stylemask-swift.struct/nonactivatingpanel>（摘要："The window is a panel or a subclass of NSPanel that does not activate the owning app."） |
| `NSWindow.CollectionBehavior.canJoinAllSpaces` | <https://developer.apple.com/documentation/appkit/nswindow/collectionbehavior-swift.struct/canjoinallspaces>（"The window can appear in all spaces."） |
| `NSWindow.CollectionBehavior.fullScreenAuxiliary` | <https://developer.apple.com/documentation/appkit/nswindow/collectionbehavior-swift.struct/fullscreenauxiliary>（"The window displays on the same space as the full screen window."） |
| `NSWindow.canBecomeKey` | <https://developer.apple.com/documentation/appkit/nswindow/canbecomekey> |
| `LSUIElement` | <https://developer.apple.com/documentation/bundleresources/information-property-list/lsuielement> |
| `CGEventTap` 与辅助功能权限 | `MacOSX.sdk/System/Library/Frameworks/CoreGraphics.framework/Headers/CGEvent.h:255-301`（`:272-278` 是关键段落） |
| `AXIsProcessTrustedWithOptions` | `MacOSX.sdk/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/HIServices.framework/Versions/A/Headers/AXUIElement.h:55-64` |

---

## 7. 待确认 / 风险

1. **Option+Space 的实际占用**：macOS 默认不占用 ⌥Space，但第三方输入法/工具可能占用。需要在真机上跑一遍 `CopySymbolicHotKeys` + 独占探针验证。
2. **非激活面板下"点击外部关闭"**：`windowDidResignKey` 在 `.nonactivatingPanel` 上的触发时机需要实测；备选方案已在 `CameraPanel` 里（global + local mouse monitor）。
3. **自签名的必要性**：如果我们坚持不做 AX 取词，就不需要任何 TCC 授权，"固定自签名身份"的价值仅在于未来扩展；可以先不做。
4. **SwiftPM + Xcode 双轨的取舍**：对一个小工具来说，维护两份 target 配置的成本可能高于收益；可考虑只保留 Xcode 工程 + 把纯逻辑单独放进一个 SwiftPM 包。
5. **tinycast 的 `PaletteScreen` 协议较重**（`:68-100` 二十多个方法），对我们只有 1~2 个屏幕的翻译工具可能过度设计；建议只保留"行数组 + 选中 + 激活 + 键归属"这几个方法。
