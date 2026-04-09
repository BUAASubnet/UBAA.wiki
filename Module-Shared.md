# shared 模块指南

`shared` 是客户端与服务端共用的契约层和客户端基础设施层。

## 你会在这里做什么

- 新增/修改 DTO（前后端共用）
- 新增客户端 API 封装
- 调整 Token/凭据/clientId 本地存储行为
- 调整多平台 HTTP 客户端基础能力

## 关键目录

```text
shared/src/commonMain/kotlin/cn/edu/ubaa/
├── api/
├── model/dto/
├── model/evaluation/
├── Platform.kt
└── AppInfo.kt
```

## 核心组件

| 组件 | 作用 |
| :--- | :--- |
| `ApiClient` | 统一 Ktor Client、默认 base URL、鉴权与自动 refresh |
| `AuthTokensStore` | access/refresh token 持久化 |
| `CredentialStore` | 记住密码/自动登录偏好 |
| `ClientIdStore` | 预登录 clientId 持久化 |
| `safeApiCall` | HTTP 错误转换与统一异常包装 |

## `API_ENDPOINT` 机制

`shared/build.gradle.kts` 在构建时写入 `BuildKonfig.API_ENDPOINT`。  
修改 `.env` 后必须重新构建客户端模块，运行时不会热更新。

## 新增接口的标准做法

1. 在 `model/dto` 新增请求/响应 DTO。
2. 在 `api` 新增或扩展服务类（例如 `XxxApi.kt`）。
3. 通过 `safeApiCall` 返回 `Result<T>`，保持错误处理一致。
4. 在 `shared/src/commonTest` 为新 API 写 `MockEngine` 测试。
5. 服务端同步落地对应路由与实现。

## 常见坑

- DTO 变更只改客户端不改服务端（或反过来）会导致解析/序列化问题。
- 直接在 UI 层拼 URL，绕过 `shared` API，后续很难统一维护。
