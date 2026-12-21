# OpenAI 兼容翻译接口契约 与 本机 API Key 存储（一手资料调研）

- 对应工单：[xuxzh/tiny-translate#2](https://github.com/xuxzh/tiny-translate/issues/2)（父工单 #1）
- 调研日期：2026-12-21
- 方法：只采用一手来源——OpenAI 官方文档站与官方 SDK 源码仓库、DeepSeek 官方 API 文档、Apple 官方开发者文档、Apple 开放源码 Security 框架。凡属推断而非文档明述的地方，均标注 **［推断］**。

---

## TL;DR（English）

1. **One request contract covers both vendors.** `POST {baseURL}/chat/completions`, headers `Content-Type: application/json` + `Authorization: Bearer <key>`, body `{model, messages:[{role,content}], stream:false}`, response `object:"chat.completion"` → `choices[0].message.content`. OpenAI base URL `https://api.openai.com/v1`; DeepSeek base URL `https://api.deepseek.com`. Only **baseURL + API key + model** differ.
2. **Model must always be sent explicitly.** OpenAI's current lineup: `gpt-6.3-astra` (flagship), `gpt-6.2-sol` (default everyday), `gpt-6.1-terra`, `gpt-6-luna` (cheapest/high-volume), `gpt-oss`. DeepSeek: `deepseek-flash` (serves DeepSeek-V4.1-Flash-1214), `deepseek-v4-pro`.
3. **Non-streaming is sufficient for translation.** Both vendors document `stream` default `false` and return the full translation in `choices[0].message.content`.
4. **Two real incompatibilities to handle:** OpenAI deprecated `max_tokens` (rejected by reasoning models, use `max_completion_tokens`), while DeepSeek documents only `max_tokens`; and DeepSeek's message roles are `system|user|assistant|tool` (no `developer`), while OpenAI prefers `developer` on reasoning models — so use `system` (or put instructions in the `user` message) for a shared code path.
5. **Store the API key in the Keychain** (`kSecClassGenericPassword` + `kSecAttrService` + `kSecAttrAccount`), not in `UserDefaults`/JSON. Apple's own `UserDefaults` doc says the defaults system stores data on disk **unencrypted** and that sensitive data belongs in the Keychain.
6. **Rebuilds / ad-hoc signing cause keychain prompts**, because macOS keychain ACLs trust apps by *code signature*. Sign with a stable Apple Development/Developer ID identity to avoid repeated `"…wants to use your confidential information stored in … in your keychain"` prompts.
7. **Disabling App Sandbox does not change keychain prompt behavior** — prompts are governed by the item ACL + code-signing identity, not by the sandbox. The sandbox only changes where plaintext files (UserDefaults/JSON) can live and who can read them.

---

## 1. 端点与 baseURL

| | OpenAI | DeepSeek |
|---|---|---|
| base URL（官方文档给出） | `https://api.openai.com/v1` | `https://api.deepseek.com` |
| Chat Completions | `POST https://api.openai.com/v1/chat/completions` | `POST https://api.deepseek.com/chat/completions` |
| Responses | `POST https://api.openai.com/v1/responses` | `POST https://api.deepseek.com/responses`（base URL 相同） |
| 模型列表 | `GET /v1/models` | `GET /models` |
| 官方 SDK 默认 base URL | `https://api.openai.com/v1`（openai-python 源码常量） | DeepSeek 文档要求显式传 `base_url="https://api.deepseek.com"` |
| Anthropic 兼容 base URL | — | `https://api.deepseek.com/anthropic` |

来源：

- OpenAI quickstart：`curl "https://api.openai.com/v1/responses"` → <https://developers.openai.com/api/docs/quickstart>
- OpenAI Chat Completions 参考：`POST /chat/completions`，示例 `curl https://api.openai.com/v1/chat/completions` → <https://developers.openai.com/api/reference/chat/subresources/completions/methods/create>
- openai-python 默认 base URL（源码）：`base_url = _sdk_client.MTLS_API_BASE_URL if x509_identity is not None else "https://api.openai.com/v1"` → <https://github.com/openai/openai-python/blob/main/src/openai/lib/_client_auth.py>
- DeepSeek「Your First API Call」表格：`base_url (OpenAI) https://api.deepseek.com`、`base_url (Anthropic) https://api.deepseek.com/anthropic` → <https://api-docs.deepseek.com/>
- DeepSeek Chat Completions 参考：`POST /chat/completions` → <https://api-docs.deepseek.com/api/create-chat-completion>
- DeepSeek Responses API 指南：「our API now supports the Responses API format, with the base_url being https://api.deepseek.com」→ <https://api-docs.deepseek.com/guides/responses_api>
- DeepSeek 模型列表：`GET /models` → <https://api-docs.deepseek.com/api/list-models>

> **结论**：一套 HTTP 客户端只需替换 **baseURL / API Key / model** 三个值即可在两家之间切换。`openai-python` 这类 OpenAI 兼容 SDK 直接改 `base_url` 即可（DeepSeek 官方示例正是这么做的）。

---

## 2. 鉴权头

两家一致：**`Authorization: Bearer <API_KEY>`** + **`Content-Type: application/json`**。

- OpenAI：`-H "Content-Type: application/json" -H "Authorization: Bearer $OPENAI_API_KEY"` → <https://developers.openai.com/api/docs/quickstart>
- DeepSeek：`-H "Content-Type: application/json" -H "Authorization: Bearer ${DEEPSEEK_API_KEY}"` → <https://api-docs.deepseek.com/>

没有其他必需头（不需要 `api-key` / `x-api-key`，那是 Azure 等其他厂商的形态）。

---

## 3. 请求 JSON（最小可用集合）

两家在 Chat Completions 上的字段名一致（OpenAI 兼容层）：

| 字段 | OpenAI | DeepSeek |
|---|---|---|
| `model` | 必填，字符串（枚举或任意字符串） | **required**，`Possible values: deepseek-flash, deepseek-v4-pro` |
| `messages` | 必填数组，`minItems 1`；`role` 支持 `developer`/`system`/`user`/`assistant`/`tool` | 必填数组，`minItems 1`；`role` 支持 `system`/`user`/`assistant`/`tool`（无 `developer`） |
| `stream` | `optional boolean`，**default `false`** | `nullable`，**Default value: false** |
| `temperature` | `optional number`，default `1` | `nullable`，`>= 0 and <= 2` |
| `top_p` | `optional number`，default `1` | `nullable`，`> 0 and <= 1` |
| `stop` | `optional string 或 string[]` | `nullable` |
| `response_format` | `optional`，支持 `{type:"json_object"}` / `json_schema` | `optional`，`{"type":"json_object"}` |
| 输出上限 | `max_completion_tokens`（推荐）；`max_tokens` **已废弃**，o-series/部分推理模型直接拒绝 | 仅文档化 `max_tokens`（1–384K；非思考模式默认 8K，思考模式 64K/128K） |
| 厂商扩展 | — | `thinking: {type:"enabled"\|"disabled"}`、`reasoning_effort: none\|low\|high\|max`（默认 high） |

来源：OpenAI 参数表 <https://developers.openai.com/api/reference/chat/subresources/completions/methods/create>；DeepSeek 参数表 <https://api-docs.deepseek.com/api/create-chat-completion>；DeepSeek JSON Output 指南 <https://api-docs.deepseek.com/guides/json_mode>。

**最小翻译请求（两家都能跑）：**

```json
{
  "model": "<vendor model id>",
  "messages": [
    { "role": "system", "content": "Translate the user's text into English. Output only the translation, with no commentary." },
    { "role": "user",   "content": "<source text>" }
  ],
  "stream": false
}
```

### 两个必须显式处理的兼容差异

1. **输出 token 上限字段名不同。** OpenAI：`max_tokens is deprecated. O-series models and some other reasoning models reject it. To set a limit, remove max_tokens and set max_completion_tokens to a positive integer.`（<https://developers.openai.com/api/reference/chat/subresources/completions/methods/create>）DeepSeek 文档里根本没有 `max_completion_tokens`（grep 结果为 0 命中）。→ **共同代码路径不要设置上限**；若要限长，按厂商分支（OpenAI `max_completion_tokens` / DeepSeek `max_tokens`）。
2. **角色名不同。** OpenAI：「On current reasoning models, developer messages replace system messages.」（同上）；DeepSeek 的 `messages[].role` 取值集合里没有 `developer`（<https://api-docs.deepseek.com/api/create-chat-completion>）。→ **跨厂商统一用 `system`**（OpenAI 仍接受 `ChatCompletionSystemMessageParam`），或把指令直接写进 `user` 消息。

---

## 4. 响应 JSON

两家响应结构一致（同为 `object: "chat.completion"`）：

```jsonc
{
  "id": "chatcmpl-…",              // DeepSeek 则是 UUID，如 "88beaa90-17fd-45fc-939c-2ef75e2d913c"
  "object": "chat.completion",
  "created": 1741569952,
  "model": "gpt-6.2-sol",           // DeepSeek: "deepseek-flash"
  "choices": [
    {
      "index": 0,
      "message": { "role": "assistant", "content": "译文…" },
      "logprobs": null,
      "finish_reason": "stop"       // stop | length | content_filter
    }
  ],
  "usage": {
    "prompt_tokens": 19,
    "completion_tokens": 10,
    "total_tokens": 29
  }
}
```

- OpenAI 响应样例（含 `usage.prompt_tokens_details` / `completion_tokens_details` / `service_tier`）→ <https://developers.openai.com/api/reference/chat/subresources/completions/methods/create>
- DeepSeek 响应样例（额外字段 `usage.prompt_cache_hit_tokens` / `prompt_cache_miss_tokens`、`system_fingerprint`）→ <https://api-docs.deepseek.com/api/create-chat-completion>

**取译文的稳定写法**：`response.choices[0].message.content`（两家一致）。注意 `finish_reason` 可能为 `length`（被截断）或 `content_filter`，建议据此提示用户。

---

## 5. 「默认模型」与可选模型

两家 API 都**没有 "default model" 概念**：`model` 必填，必须每次显式指定。

- OpenAI 官方 OpenAPI spec 中 `components.schemas.CreateChatCompletionRequest.required` = `[model]` → <https://github.com/openai/openai-openapi/blob/master/openapi.yaml>
- DeepSeek Chat Completions 参考中 `model` 标注为 **required** → <https://api-docs.deepseek.com/api/create-chat-completion>

### OpenAI（<https://developers.openai.com/api/docs/models>、<https://developers.openai.com/api/docs/guides/latest-model>）

| Model ID | 定位 | 输入/输出价（$/MTok） | 上下文 |
|---|---|---|---|
| `gpt-6.3-astra` | 旗舰（“If you're not sure where to start, use GPT-6.3 Astra”） | 8 / 40 | 1.05M |
| `gpt-6.2-sol` | “go-to model for everyday work” | 2 / 10 | 1.05M |
| `gpt-6.1-terra` | 快速、清晰自然写作 | 1 / ? | 1.05M |
| `gpt-6-luna` | “most efficient model for focused, high-volume tasks” | 0.1 / 0.5 | 1.05M |
| `gpt-oss` | 开放权重系列 | — | — |

> 翻译场景（短文本、高频、要求低成本与稳定）：**`gpt-6-luna`** 最省，`gpt-6.2-sol` 是通用默认；追求最好质量用 `gpt-6.3-astra`。

### DeepSeek（<https://api-docs.deepseek.com/quick_start/pricing>、<https://api-docs.deepseek.com/>）

| Model ID | 实际服务版本 | 说明 |
|---|---|---|
| `deepseek-flash` | DeepSeek-V4.1-Flash-1214 | 官方示例默认模型；旧名 `deepseek-v4-flash` / `deepseek-v4-flash-vision-exp` 仍被接受但已下线 |
| `deepseek-v4-pro` | DeepSeek-V4-Pro-0813 | 更强；上下文 1M，最大输出 384K |

两者均支持 JSON Output / Tool Calls / Responses API / Anthropic API 格式；`deepseek-flash` 支持视觉，`deepseek-v4-pro` 不支持。

> DeepSeek 翻译场景若走 `deepseek-flash`，记得关掉思考模式以省时省钱：`thinking: {"type": "disabled"}` 或 `reasoning_effort: "none"`（默认是 **thinking 开启 + effort=high**）。

---

## 6. 错误码

### OpenAI（<https://developers.openai.com/api/docs/guides/error-codes>）

| 状态码 | 含义 |
|---|---|
| 400 | Bad request / 无效 `service_tier` |
| 401 | Invalid Authentication / Incorrect API key provided / 未加入组织 / IP 不在允许列表 |
| 403 | 所在国家/地区不支持 |
| 404 | 资源不存在（例如模型名写错） |
| 429 | 速率限制、余额/额度用尽（细分 `error.code`：`credit_balance_exhausted`、`slow_down`、`organization_spend_limit_exceeded` 等） |
| 500 | 服务端处理错误 |
| 503 | 模型临时过载（`error.type = server_error`） |

- 错误体统一为 `{"error": {"message": …, "type": …, "code": …, "param": …}}`；429 时可带 `Retry-After`。
- 速率限制响应头：`Retry-After`、`x-ratelimit-limit-requests`、`x-ratelimit-remaining-requests`、`x-ratelimit-reset-requests`、`x-ratelimit-limit-tokens` 等（<https://developers.openai.com/api/docs/guides/rate-limits>）。
- 官方 SDK 的状态码→异常映射：400 `BadRequestError`、401 `AuthenticationError`、403 `PermissionDeniedError`、404 `NotFoundError`、409 `ConflictError`、422 `UnprocessableEntityError`、429 `RateLimitError`、`>=500` `InternalServerError`、连接失败 `APIConnectionError`（<https://github.com/openai/openai-python#error-handling>）。

### DeepSeek（<https://api-docs.deepseek.com/quick_start/error_codes>）

| 状态码 | 含义 |
|---|---|
| 400 | Invalid Format（请求体格式错误） |
| 401 | Authentication Fails（API key 错误） |
| 402 | Insufficient Balance（余额不足） |
| 408 | Request Timeout |
| 413 | Request Too Large |
| 422 | Invalid Parameters |
| 429 | Rate Limit Reached |
| 500 | Server Error |
| 503 | Server Overloaded |
| 504 | Gateway Timeout |

**共同处理建议**：401 → 提示用户检查 Key（不要重试）；429/5xx/408 → 指数退避重试，优先遵守 `Retry-After`；400/422 → 不重试，直接把错误展示给用户。

---

## 7. 超时与取消

### 服务端/SDK 侧

- openai-python 默认 **timeout 600s（10 分钟）**、**`max_retries = 2`**，且「requests that time out are retried twice by default」；默认重试 **HTTP 408、409、429 和 5xx**（连接错误也重试）。
  - `DEFAULT_TIMEOUT = httpx2.Timeout(timeout=600, connect=5.0)`、`DEFAULT_MAX_RETRIES = 2` → <https://github.com/openai/openai-python/blob/main/src/openai/_constants.py>
  - 说明见 <https://github.com/openai/openai-python#timeouts> 与 <https://github.com/openai/openai-python#retries>
- 对翻译这类短请求，**显式设置 30–60s 的请求超时**比沿用 600s 默认更合适（避免 UI 长时间挂起）。

### 客户端（macOS / Swift URLSession）侧

- `URLSessionConfiguration.timeoutIntervalForRequest`：**默认 60 秒**；「the request timeout interval controls how long (in seconds) a task should wait for additional data to arrive before giving up」，且新数据到达会重置该计时器 → <https://developer.apple.com/documentation/foundation/urlsessionconfiguration/timeoutintervalforrequest>
- `timeoutIntervalForResource`：整个资源传输的总时限 → 同页。
- 取消：`URLSessionTask.cancel()`「returns immediately, marking the task as being canceled」，任务随后以 `NSURLErrorDomain` / `NSURLErrorCancelled` 结束 → <https://developer.apple.com/documentation/foundation/urlsessiontask/cancel()>
- **取消是纯客户端行为**：取消后本机不再等待/接收响应，但服务端已经开始的生成不会被撤销 **［推断］**（两家文档均未提供“取消生成”的 API；因此对已开始的长生成，取消不会退还 token 费用）。
- 因此：翻译场景用**非流式**即可（输出短、一次请求拿完整结果）；若需要「边写边出」的体验再开 `stream: true`（流式下可以更早拿到首 token，见 <https://developers.openai.com/api/docs/guides/production-best-practices> 的 Streaming 章节）。

---

## 8. Keychain 最小实现（`kSecClassGenericPassword`）

### 关键事实（均出自 Apple 官方文档）

- 通用密码项的**复合主键**是 `kSecAttrAccessGroup` + `kSecAttrAccount` + `kSecAttrService` + `kSecAttrSynchronizable`；四者全同即视为重复项 → `errSecDuplicateItem`。
  → <https://developer.apple.com/documentation/security/ksecclassgenericpassword>
- `kSecAttrService`：字符串，「the service associated with this item. Items of class kSecClassGenericPassword have this attribute.」→ <https://developer.apple.com/documentation/security/ksecattrservice>
- `kSecAttrAccount`：字符串，「contains an account name. Items of class kSecClassGenericPassword and kSecClassInternetPassword have this attribute.」→ <https://developer.apple.com/documentation/security/ksecattraccount>
- `kSecValueData` 存放真正的密钥字节（`Data`）→ <https://developer.apple.com/documentation/security/secitemadd(_:_:)>
- `kSecAttrAccessible` 决定「何时可读」：`kSecAttrAccessibleWhenUnlocked`（默认，最严格）、`...AfterFirstUnlock`（适合后台任务）、`...Always`（不推荐）。**注意 macOS 限制**：该属性在 macOS 上仅当同时设置 `kSecUseDataProtectionKeychain = true` 或 `kSecAttrSynchronizable = true` 时才生效 → <https://developer.apple.com/documentation/security/ksecattraccessible>、<https://developer.apple.com/documentation/security/restricting-keychain-item-accessibility>
- Apple 建议 macOS 上统一使用 `kSecUseDataProtectionKeychain = true`：「It's highly recommended that you set the value of this key to true for all keychain operations… Use it unless you specifically need access to items previously stored in a legacy keychain in macOS.」→ <https://developer.apple.com/documentation/security/ksecusedataprotectionkeychain>
- **线程**：`SecItemAdd` / `SecItemCopyMatching` 会阻塞调用线程，「can cause your app's UI to hang if called from the main thread」→ 放到后台队列 → <https://developer.apple.com/documentation/security/secitemadd(_:_:)>、<https://developer.apple.com/documentation/security/secitemcopymatching(_:_:)>
- 访问组（access group）来自**签名时嵌入的 entitlement**（`keychain-access-groups`、`application-identifier` / `com.apple.application-identifier`）；访问不属于你的组 → `errSecMissingEntitlement`（-34018）→ <https://developer.apple.com/documentation/security/ksecattraccessgroup>、<https://developer.apple.com/documentation/security/errsecmissingentitlement>
- `kSecUseAuthenticationUI`：控制「是否允许弹窗要求用户认证」，默认 `kSecUseAuthenticationUIAllow`；设 `kSecUseAuthenticationUIFail` 可在需要交互时直接失败（返回 `errSecInteractionNotAllowed`），适合后台/翻译流水线避免卡住 UI → <https://developer.apple.com/documentation/security/ksecuseauthenticationui>

### 相关 OSStatus（Apple 开放源码 `SecBase.h` → <https://github.com/apple-oss-distributions/Security/blob/main/base/SecBase.h>）

| 常量 | 值 | 含义 |
|---|---|---|
| `errSecSuccess` | 0 | 成功 |
| `errSecAuthFailed` | -25293 | 认证失败 |
| `errSecDuplicateItem` | -25299 | 项已存在 |
| `errSecItemNotFound` | -25300 | 未找到 |
| `errSecInteractionNotAllowed` | -25308 | 不允许用户交互 |
| `errSecInteractionRequired` | -25315 | 需要用户交互但当前不允许 |
| `errSecMissingEntitlement` | -34018 | 缺少所需 entitlement |

### 最小 Swift 实现骨架

```swift
import Security

enum KeychainStore {
    static let service = "com.example.tinytranslate"   // 你的 bundle id / app 名
    static let account = "openai-compatible-api-key"   // 区分多 provider / 多 key

    /// 写入（不存在则新增，已存在则更新）
    static func save(_ secret: String) throws {
        let data = Data(secret.utf8)
        let base: [String: Any] = [
            kSecClass as String:            kSecClassGenericPassword,
            kSecAttrService as String:      service,
            kSecAttrAccount as String:      account,
            kSecUseDataProtectionKeychain as String: true, // macOS 推荐，见上文
            kSecAttrAccessible as String:   kSecAttrAccessibleAfterFirstUnlock, // 仅在 DP keychain 下生效
        ]

        let query: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account,
        ]

        let status = SecItemUpdate(query as CFDictionary,
                                    [kSecValueData as String: data] as CFDictionary)
        if status == errSecItemNotFound {
            var add = base
            add[kSecValueData as String] = data
            let addStatus = SecItemAdd(add as CFDictionary, nil)
            guard addStatus == errSecSuccess else { throw KeychainError(status: addStatus) }
        } else if status != errSecSuccess {
            throw KeychainError(status: status)
        }
    }

    /// 读取（找不到返回 nil）
    static func read() throws -> String? {
        let query: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account,
            kSecUseDataProtectionKeychain as String: true,
            kSecReturnData as String:  true,
            kSecMatchLimit as String:  kSecMatchLimitOne,
            kSecUseAuthenticationUI as String: kSecUseAuthenticationUIFail, // 不弹窗
        ]
        var item: CFTypeRef?
        let status = SecItemCopyMatching(query as CFDictionary, &item)
        if status == errSecItemNotFound { return nil }
        guard status == errSecSuccess, let data = item as? Data else {
            throw KeychainError(status: status)
        }
        return String(data: data, encoding: .utf8)
    }

    /// 删除
    static func delete() throws {
        let query: [String: Any] = [
            kSecClass as String:       kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account,
            kSecUseDataProtectionKeychain as String: true,
        ]
        let status = SecItemDelete(query as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else {
            throw KeychainError(status: status)
        }
    }
}
```

调用约定：**所有 Keychain 调用都在后台队列执行**（`SecItemAdd`/`SecItemCopyMatching` 会阻塞线程）。

---

## 9. 重建 / 重新签名后的访问行为

这是本机自用 app 最容易踩的坑。

### 机制（Apple 官方文档 + Apple 开放源码）

- macOS 上「每个受保护的 keychain 项都带一个 ACL，其中每条 ACL entry 包含一组操作和一组被信任来执行这些操作的应用」；访问时若调用方**不在** trusted apps 中，「the system prompts the user for confirmation. The user may choose to Deny, Allow, or Always Allow… Always Allow 会把该应用加入 trusted apps」→ <https://developer.apple.com/documentation/security/access-control-lists>
- Apple 开放源码 Security 框架里，trusted application 的校验是**按代码签名**做的：
  - `TrustedApplication::verifyToDisk()`：若条目带 requirement，则 `SecStaticCodeCheckValidity(ondisk, kSecCSDefaultFlags, requirement)`；否则退化为比对 legacy code hash → <https://github.com/apple-oss-distributions/Security/blob/main/OSX/libsecurity_keychain/lib/TrustedApplication.cpp>
  - ACL 的主体格式注释直接写明：`// app-list format: THRESHOLD(1, n): sign(1), ..., sign(n), PROMPT` → <https://github.com/apple-oss-distributions/Security/blob/main/OSX/libsecurity_keychain/lib/ACL.cpp>
- keychain 授权本身也绑定签名：`SecItemAdd` 文档：「When you use Xcode to create an application, Xcode adds an application-identifier entitlement to the application bundle. Keychain Services uses this entitlement to grant the application access to its own keychain items.」→ <https://developer.apple.com/documentation/security/secitemadd(_:_:)>

### 由此得到的结论

| 场景 | 传统 macOS keychain（默认） | Data Protection keychain（`kSecUseDataProtectionKeychain=true`） |
|---|---|---|
| 同一签名下重建后读取 | 直接可读 | 直接可读 |
| 换成**不同的证书/开发者账号**重新签名 | 弹窗「…wants to use your confidential information stored in … in your keychain」；用户选 **Always Allow** 后 ACL 更新为新签名，之后不再弹 | 访问组随签名/entitlement 变化，通常不再匹配 |
| **ad-hoc 签名**（每次构建 hash 都变） | 每次构建后首次访问都会弹窗 **［推断，基于上面的代码签名校验机制］** | 无有效 team/应用标识 entitlement → 可能 `errSecMissingEntitlement`（-34018） |

**缓解措施（按推荐度）**

1. **用稳定的 Apple Development（或 Developer ID）证书签名**，让代码签名（及其 designated requirement）在多次构建间保持稳定 → 一次 “Always Allow” 后长期免打扰。
2. 不要用 ad-hoc 签名作为长期方案。
3. 想彻底禁止弹窗：在查询字典里加 `kSecUseAuthenticationUI = kSecUseAuthenticationUIFail`，此时需要交互会直接返回 `errSecInteractionNotAllowed`（-25308），由应用自己给出「请在系统设置中授权」的提示 → <https://developer.apple.com/documentation/security/ksecuseauthenticationui>、<https://developer.apple.com/documentation/security/errsecinteractionnotallowed>
4. 使用 `kSecUseDataProtectionKeychain = true` 走 iOS 语义（access group + `kSecAttrAccessible` 生效），但要求应用有正确的签名 entitlement。

---

## 10. 「关闭 App Sandbox（sandbox-disabled）」对 Keychain 提示有影响吗？

**结论：没有实质影响。** 依据：

- Keychain 提示的触发条件是**条目 ACL 中的 trusted-apps 校验**（代码签名维度），与进程是否处于沙盒无关 → <https://developer.apple.com/documentation/security/access-control-lists>
- keychain 授权依据的是**签名里嵌入的 entitlement**（access group / application-identifier），同样与沙盒无关 → <https://developer.apple.com/documentation/security/secitemadd(_:_:)>、<https://developer.apple.com/documentation/security/ksecattraccessgroup>
- Keychain 是**系统级加密数据库**，不属于 app sandbox 容器；跨 app 共享条目靠 access group 而不是沙盒容器 → <https://developer.apple.com/documentation/security/keychain-services>、<https://developer.apple.com/documentation/security/sharing-access-to-keychain-items-among-a-collection-of-apps>

沙盒开关真正影响的是**明文落盘方案**：

- 沙盒**开启**：UserDefaults / JSON 文件被限制在 app 容器里（`~/Library/Containers/<bundle-id>/`），其他沙盒 app 读不到，但用户本人仍可读。
- 沙盒**关闭**：JSON 文件可以放在任意路径（如 `~/.config/`），**同机的任何进程/用户都能读到**，暴露面更大。

也就是说：**关沙盒不会让 Keychain 少弹窗，但会让「把 key 写进 JSON」变得更危险。**

---

## 11. Keychain vs UserDefaults / JSON 对比

Apple 对 UserDefaults 的官方定性（关键判据）：

> “Don't store personal or sensitive information as settings. The defaults system stores information on disk in an unencrypted format. Store personal or sensitive information in the person's Keychain instead.”
> —— <https://developer.apple.com/documentation/foundation/userdefaults>

| 维度 | Keychain（`kSecClassGenericPassword`） | UserDefaults | JSON 文件 |
|---|---|---|---|
| 静态加密 | ✅ 系统加密存储（文件型 keychain 为加密数据库；DP keychain 由数据保护保护） | ❌ 磁盘明文 | ❌ 磁盘明文 |
| 其他本地进程可读 | ❌（ACL + 签名校验） | ✅（同用户进程可读） | ✅ |
| 实现成本 | 中（~60–100 行 + 后台队列调用） | 极低（`UserDefaults.standard.set`） | 极低 |
| 重建/换签名稳定性 | 传统 keychain：签名变了会弹窗；DP keychain：需匹配 access group | ✅ 完全稳定 | ✅ 完全稳定 |
| 用户交互 | 可能弹系统授权框（可通过 `kSecUseAuthenticationUIFail` 抑制） | 无 | 无 |
| 适合存放 | API Key / token / 密码 | baseURL、model 名、语言、UI 偏好 | 复杂配置（但**不能**放 key） |

**推荐做法**：

- **API Key → Keychain**（`kSecClassGenericPassword`，`kSecAttrService` = app 标识，`kSecAttrAccount` = provider/key 标识）。
- **baseURL / model / 目标语言 / UI 偏好 → UserDefaults**（非敏感、可随时改）。
- **不要**把 API Key 放进 UserDefaults 或 JSON。

---

## 12. 给实现的最小结论清单

1. 客户端层抽象成 `TranslationProvider`：`baseURL` + `apiKey` + `model` + `messages` 三个可变点；请求 `POST {baseURL}/chat/completions`，头 `Authorization: Bearer`，体 `{model, messages, stream:false}`，解析 `choices[0].message.content`。
2. 预置两组配置：OpenAI（`https://api.openai.com/v1` + `gpt-6-luna` 或 `gpt-6.2-sol`）、DeepSeek（`https://api.deepseek.com` + `deepseek-flash`，并设 `thinking:{"type":"disabled"}` / `reasoning_effort:"none"`）。
3. `UserDefaults` 存 provider/baseURL/model 等；Keychain 存 API Key。
4. 超时：URLSession 显式设 `timeoutIntervalForRequest`（如 60s，远低于 SDK 默认 600s）；取消用 `URLSessionTask.cancel()`，并接受「服务端可能已完成生成」。
5. 错误处理：401 → 让用户换 Key；429/5xx → 指数退避（读 `Retry-After`）；400/422 → 原样展示。
6. Keychain 调用放到后台线程；签名保持稳定以避免反复弹窗。

---

## 13. 来源清单（全部为一手来源）

**OpenAI 官方**
1. Chat Completions 参考（端点/参数/响应样例）— <https://developers.openai.com/api/reference/chat/subresources/completions/methods/create>
2. Chat Completions 概览 — <https://developers.openai.com/api/reference/chat-completions/overview>
3. Quickstart（curl 示例、`Authorization: Bearer`）— <https://developers.openai.com/api/docs/quickstart>
4. 错误码 — <https://developers.openai.com/api/docs/guides/error-codes>
5. 速率限制与响应头 — <https://developers.openai.com/api/docs/guides/rate-limits>
6. 模型目录与定价 — <https://developers.openai.com/api/docs/models>
7. 最新模型指引 — <https://developers.openai.com/api/docs/guides/latest-model>
8. Responses vs Chat Completions（“Responses is recommended for all new projects… Chat Completions remains supported”）— <https://developers.openai.com/api/docs/guides/responses-vs-chat-completions>
9. 生产最佳实践 — <https://developers.openai.com/api/docs/guides/production-best-practices>
10. openai-python（README：错误映射/超时/重试；`_client_auth.py` 默认 base URL；`_constants.py` 默认 timeout & max_retries）— <https://github.com/openai/openai-python>
10b. OpenAI 官方 OpenAPI spec（`CreateChatCompletionRequest.required = [model]`）— <https://github.com/openai/openai-openapi/blob/master/openapi.yaml>

**DeepSeek 官方**
11. Your First API Call（base URL、model、curl/python/node 示例）— <https://api-docs.deepseek.com/>
12. Chat Completions API 参考 — <https://api-docs.deepseek.com/api/create-chat-completion>
13. Models & Pricing — <https://api-docs.deepseek.com/quick_start/pricing>
14. Error Codes — <https://api-docs.deepseek.com/quick_start/error_codes>
15. Rate Limit & Isolation — <https://api-docs.deepseek.com/quick_start/rate_limit>
16. Responses API 指南 — <https://api-docs.deepseek.com/guides/responses_api>
17. JSON Output 指南 — <https://api-docs.deepseek.com/guides/json_mode>
18. Lists Models（`GET /models`）— <https://api-docs.deepseek.com/api/list-models>

**Apple 官方**
19. Keychain services — <https://developer.apple.com/documentation/security/keychain-services>
20. Keychain items — <https://developer.apple.com/documentation/security/keychain-items>
21. Access control lists（macOS 提示语义）— <https://developer.apple.com/documentation/security/access-control-lists>
22. `kSecClassGenericPassword`（复合主键）— <https://developer.apple.com/documentation/security/ksecclassgenericpassword>
23. `kSecAttrService` — <https://developer.apple.com/documentation/security/ksecattrservice>
24. `kSecAttrAccount` — <https://developer.apple.com/documentation/security/ksecattraccount>
25. `kSecAttrAccessible` — <https://developer.apple.com/documentation/security/ksecattraccessible>
26. `kSecAttrAccessGroup` — <https://developer.apple.com/documentation/security/ksecattraccessgroup>
27. `kSecUseDataProtectionKeychain` — <https://developer.apple.com/documentation/security/ksecusedataprotectionkeychain>
28. `SecItemAdd(_:_:)`（entitlement 与阻塞线程）— <https://developer.apple.com/documentation/security/secitemadd(_:_:)>
29. `SecItemCopyMatching(_:_:)` — <https://developer.apple.com/documentation/security/secitemcopymatching(_:_:)>
30. `errSecMissingEntitlement` — <https://developer.apple.com/documentation/security/errsecmissingentitlement>
31. `errSecInteractionNotAllowed` — <https://developer.apple.com/documentation/security/errsecinteractionnotallowed>
32. `errSecDuplicateItem` — <https://developer.apple.com/documentation/security/errsecduplicateitem>
33. `errSecItemNotFound` — <https://developer.apple.com/documentation/security/errsecitemnotfound>
34. `kSecUseAuthenticationUI` — <https://developer.apple.com/documentation/security/ksecuseauthenticationui>
35. Sharing access to keychain items among a collection of apps — <https://developer.apple.com/documentation/security/sharing-access-to-keychain-items-among-a-collection-of-apps>
36. Using the keychain to manage user secrets — <https://developer.apple.com/documentation/security/using-the-keychain-to-manage-user-secrets>
37. Adding a password to the keychain — <https://developer.apple.com/documentation/security/adding-a-password-to-the-keychain>
38. Searching for keychain items — <https://developer.apple.com/documentation/security/searching-for-keychain-items>
39. Restricting keychain item accessibility — <https://developer.apple.com/documentation/security/restricting-keychain-item-accessibility>
40. `UserDefaults`（明文存储告警）— <https://developer.apple.com/documentation/foundation/userdefaults>
41. `URLSessionConfiguration.timeoutIntervalForRequest`（默认 60s）— <https://developer.apple.com/documentation/foundation/urlsessionconfiguration/timeoutintervalforrequest>
42. `URLSessionTask.cancel()` — <https://developer.apple.com/documentation/foundation/urlsessiontask/cancel()>
43. Apple 开放源码 Security 框架：`SecBase.h` 错误码 — <https://github.com/apple-oss-distributions/Security/blob/main/base/SecBase.h>
44. Apple 开放源码 Security 框架：`TrustedApplication.cpp`（按代码签名校验）— <https://github.com/apple-oss-distributions/Security/blob/main/OSX/libsecurity_keychain/lib/TrustedApplication.cpp>
45. Apple 开放源码 Security 框架：`ACL.cpp`（trusted app list + PROMPT）— <https://github.com/apple-oss-distributions/Security/blob/main/OSX/libsecurity_keychain/lib/ACL.cpp>

---

## 14. 未验证 / 待确认项

- **［推断］** 标出的两处（ad-hoc 签名后每次构建都弹窗、取消不会撤销服务端生成）文档未明述，但可由 Apple 文档 + 开放源码实现直接推出；建议在实机上用一次“改签名重建”做回归确认。
- Apple 的 **App Sandbox** 文档页（`https://developer.apple.com/documentation/xcode/app-sandbox`）为 JS 渲染、无法在本次调研中静态抓取正文；本节关于沙盒的结论只依赖可抓取的一手来源（ACL 文档、`SecItemAdd` 的 entitlement 说明、UserDefaults 文档）。
- 未做真实网络调用验证（无 API Key），请求/响应结构均取自官方参考文档的 schema 与示例。
