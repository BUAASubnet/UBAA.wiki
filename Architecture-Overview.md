# 架构总览

## 仓库形态

UBAA 是 Kotlin Multiplatform 全栈单仓库，核心模块如下：

| 组件 | 类型 | 主要职责 |
| :--- | :--- | :--- |
| `shared` | KMP 库 | 共享 DTO、客户端 API 封装、连接模式分发、本地存储、直连/WebVPN 客户端实现 |
| `composeApp` | KMP UI 模块 | Android/iOS/Desktop/Web 共享 UI、导航、ViewModel、首页聚合 |
| `androidApp` | Android 应用壳层 | 打包、签名、`MainActivity` 承载 `App()` |
| `iosApp` | Xcode 壳工程 | SwiftUI 嵌入 Compose Framework |
| `server` | Ktor + Netty 网关 | 认证、会话管理、北航系统适配、统一 API、观测与运维接口 |

## 依赖方向

```text
composeApp -> shared
server     -> shared
androidApp -> composeApp
iosApp     -> ComposeApp framework
```

`shared` 是前后端契约和客户端基础设施的交汇点。服务端复用 DTO；客户端 UI 通过 `shared/api` 调业务接口。

## 连接模式与请求流

应用支持三种连接模式：

| 模式 | 说明 | 平台 |
| :--- | :--- | :--- |
| `SERVER_RELAY` | 客户端调用 UBAA 服务端 `/api/v1/*`，由服务端访问北航上游 | 全平台 |
| `DIRECT` | 客户端本地直接访问北航上游，复用 shared 中的 `Local*Backend` | Android/iOS/JVM |
| `WEBVPN` | 客户端本地经北航 WebVPN URL 转写访问上游 | Android/iOS/JVM |

JS/Wasm 不支持本地直连能力，只暴露 `SERVER_RELAY`。连接模式由 `ConnectionRuntime` 管理；切换模式会清理 token、clientId、本地 Cookie、直连会话、共享 HttpClient、Judge 缓存和学期缓存，并关闭自动登录。

服务端中转请求流：

```text
Compose UI
  -> shared Relay*Backend / ApiClient
  -> server /api/v1/*
  -> 北航上游系统 (SSO / UC / BYXT / BYKC / CGYY / SPOC / Judge / ...)
```

直连/WebVPN 请求流：

```text
Compose UI
  -> shared Local*Backend
  -> LocalConnectionAuth / LocalCookieStore / LocalUpstreamClientProvider
  -> 北航上游系统或 WebVPN 转写地址
```

## 认证与会话模型

系统是 **JWT + refresh token + 服务端会话(Cookie)** 的组合模型：

1. 客户端 `preload` 创建或恢复预登录上下文（`clientId`）。
2. `login` 完成 CAS/SSO 登录，必要时携带验证码与 execution。
3. 服务端将正式用户会话提交到 Redis（会话元数据 + Cookie 存储）。
4. 客户端持有 access/refresh token。
5. access token 过期后，客户端通过 `/api/v1/auth/refresh` 自动续签。

关键结论：即使 JWT 有效，服务端仍需依赖 Redis 恢复上游会话。JWT 校验时会确认服务端会话存在；业务路由再通过当前用户会话刷新活跃时间或标记上游认证失效。

直连/WebVPN 模式不依赖 UBAA 服务端保存上游 Cookie，但仍在本地用 `LocalAuthSessionStore`、`LocalCookieStore` 和 mode-scoped store 保存会话状态。

## 服务端路由边界

- 匿名：`/api/v1/auth/preload`、`/api/v1/auth/login`、`/api/v1/auth/login-stats`、`/api/v1/auth/refresh`、`/api/v1/auth/captcha/{captchaId}`、`/api/v1/app/version`
- 需要有效会话但不在 Ktor `authenticate {}` 块内：`/api/v1/auth/status`、`/api/v1/auth/logout`
- JWT 保护：`/api/v1/user`、`/api/v1/schedule`、`/api/v1/exam`、`/api/v1/grade`、`/api/v1/bykc`、`/api/v1/signin`、`/api/v1/classroom`、`/api/v1/cgyy`、`/api/v1/evaluation`、`/api/v1/spoc`、`/api/v1/judge`、`/api/v1/ygdk`
- 运维：`/metrics`、`/health/live`、`/health/ready`、`/`

## 业务域分层

多数功能按同一条链路落地：

```text
shared DTO
  -> shared API interface + Relay/Local backend
  -> server Route/Service/Client
  -> composeApp ViewModel + Screen
  -> MainAppScreen / HomeTodo 导航聚合
```

SPOC 和 Judge 都是作业聚合类功能。Judge 列表坚持轻量摘要先返回，详情按需加载，避免大账号初始请求超时。

## 代码入口速览

| 入口 | 路径 |
| :--- | :--- |
| 客户端顶层状态机 | `composeApp/src/commonMain/kotlin/cn/edu/ubaa/App.kt` |
| 客户端主导航壳层 | `composeApp/src/commonMain/kotlin/cn/edu/ubaa/ui/navigation/MainAppScreen.kt` |
| 首页待办聚合 | `composeApp/src/commonMain/kotlin/cn/edu/ubaa/ui/screens/menu/HomeTodo.kt` |
| 后端启动与路由注册 | `server/src/main/kotlin/cn/edu/ubaa/Application.kt` |
| 共享 API 工厂 | `shared/src/commonMain/kotlin/cn/edu/ubaa/api/ApiFactory.kt` |
| 连接模式运行时 | `shared/src/commonMain/kotlin/cn/edu/ubaa/api/ConnectionRuntime.kt` |
| 共享认证 API | `shared/src/commonMain/kotlin/cn/edu/ubaa/api/AuthApi.kt` |
| 服务端会话中心 | `server/src/main/kotlin/cn/edu/ubaa/auth/session/SessionManager.kt` |

## 测试分层

- `server/src/test/kotlin`: 后端路由、服务编排、认证、健康检查、指标和上游解析
- `shared/src/commonTest/kotlin`: DTO/API/存储、连接模式分发、本地直连 backend
- `shared/src/jvmTest/kotlin`: 需要 JVM 环境的真实或近真实集成验证
- `composeApp/src/commonTest/kotlin`: ViewModel、页面状态逻辑、首页聚合和展示规则
