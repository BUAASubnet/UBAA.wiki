# 架构总览

## 仓库形态

UBAA 是 Kotlin Multiplatform 全栈单仓库，核心模块如下：

| 组件 | 类型 | 主要职责 |
| :--- | :--- | :--- |
| `shared` | KMP 库 | 共享 DTO、客户端 API 封装、Token/凭据/clientId 存储 |
| `composeApp` | KMP UI 模块 | Android/iOS/Desktop/Web 共享 UI、导航与 ViewModel |
| `androidApp` | Android 应用壳层 | 打包、签名、`MainActivity` 承载 `App()` |
| `iosApp` | Xcode 壳工程 | SwiftUI 嵌入 Compose Framework |
| `server` | Ktor + Netty 网关 | 认证、会话管理、北航系统适配、统一 API |

## 依赖方向

```text
composeApp -> shared
server     -> shared
androidApp -> composeApp
iosApp     -> ComposeApp framework
```

## 请求流

```text
用户端(Compose UI)
  -> shared ApiClient
  -> server /api/v1/*
  -> 北航上游系统 (SSO / UC / BYXT / BYKC / ...)
```

## 认证与会话模型

系统是 **JWT + refresh token + 服务端会话(Cookie)** 的组合模型：

1. 客户端 `preload` 创建预登录上下文（`clientId`）。
2. `login` 完成 CAS/SSO 登录。
3. 服务端提交用户会话到 Redis（会话元数据 + Cookie 存储）。
4. 客户端持有 access/refresh token。
5. access token 过期后，客户端通过 `/api/v1/auth/refresh` 自动续签。

关键结论：即使 JWT 有效，服务端仍需依赖 Redis 恢复上游会话。

## 服务端路由边界

- 匿名：`/api/v1/auth/*`、`/api/v1/app/version`
- JWT 保护：`/api/v1/user`、`/api/v1/schedule`、`/api/v1/exam`、`/api/v1/bykc`、`/api/v1/signin`、`/api/v1/classroom`、`/api/v1/cgyy`、`/api/v1/evaluation`、`/api/v1/spoc`、`/api/v1/ygdk`
- 运维：`/metrics`、`/health/live`、`/health/ready`

## 代码入口速览

| 入口 | 路径 |
| :--- | :--- |
| 客户端顶层状态机 | `composeApp/.../App.kt` |
| 客户端主导航壳层 | `composeApp/.../ui/navigation/MainAppScreen.kt` |
| 后端启动与路由注册 | `server/.../Application.kt` |
| 共享 API 客户端 | `shared/.../api/ApiClient.kt` |
| 共享认证 API | `shared/.../api/AuthApi.kt` |

## 测试分层

- `server/src/test/kotlin`: 后端路由/服务/认证行为
- `shared/src/commonTest/kotlin`: DTO/API/存储与网络封装
- `composeApp/src/commonTest/kotlin`: ViewModel 与状态逻辑
