# server 模块指南

`server` 是 Ktor 网关，不是传统本地数据库 CRUD 服务。

## 关键入口与职责

主入口：`server/src/main/kotlin/cn/edu/ubaa/Application.kt`

启动时完成：

1. Netty 启动与端口绑定
2. 插件安装（JWT/CORS/JSON/日志/Metrics）
3. 路由注册
4. 会话与缓存清理任务
5. `/metrics`、`/health/*` 暴露

## 当前路由域

- 认证：`auth`
- 用户：`user`
- 业务：`schedule`、`exam`、`bykc`、`signin`、`classroom`、`cgyy`、`evaluation`、`spoc`、`ygdk`
- 版本：`app/version`
- 运维：`metrics`、`health`

## 认证/会话核心

| 组件 | 说明 |
| :--- | :--- |
| `AuthService` | 登录预加载、登录、刷新、注销、会话校验编排 |
| `SessionManager` | 用户会话/预登录会话生命周期管理与恢复 |
| `RedisSessionStore` | 会话元数据持久化（含 generation/revision） |
| `RedisCookieStorage*` | 上游 Cookie 持久化 |
| `RedisRefreshTokenStore` | refresh token 持久化与轮换 |
| `RedisDistributedLockManager` | fresh login / prelogin 提升并发保护 |

## 代码模式（建议遵循）

### 路由层

- 参数校验与错误码映射
- 调用服务层
- 使用 `observeBusinessOperation` 记录业务指标

### 服务层

- 编排上游请求
- 超时预算使用 `withUpstreamDeadline(...)`
- 统一抛出领域异常，不做吞错

### 错误响应

- 使用 `respondError(status, code, fallback?)`
- 返回统一结构：`{ "error": { "code", "message" } }`

## 新增受保护业务域（推荐步骤）

1. 新建 `XxxRoutes.kt` + `XxxService.kt`（必要时 `XxxClient.kt`）。
2. 在 `Application.module()` 的 `authenticate(JwtAuth.JWT_AUTH)` 中注册 `xxxRouting()`。
3. 复用现有错误处理/指标模式。
4. 在 `server/src/test` 增加路由与服务测试。

## 运维观察点

- 健康检查：`/health/live`、`/health/ready`
- 指标：`/metrics`
- 日志：`server/src/main/resources/logback.xml`，文件输出到 `logs/server.log`
