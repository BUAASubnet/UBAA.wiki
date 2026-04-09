# UBAA 开发 Wiki

这套文档面向 **第一次进入仓库的开发者**，目标是让你在阅读后可以直接开始改代码、跑服务、提 PR。

## 5 分钟上手

1. 复制配置并按需修改：`cp .env.sample .env`
2. 启动后端：`./gradlew :server:run`（Windows 用 `gradlew.bat :server:run`）
3. 启动桌面客户端：`./gradlew :composeApp:run`
4. 进入功能代码：
   - 客户端 UI：`composeApp/src/commonMain/kotlin/cn/edu/ubaa`
   - 共享契约/API：`shared/src/commonMain/kotlin/cn/edu/ubaa`
   - 服务端：`server/src/main/kotlin/cn/edu/ubaa`

> 当前认证与会话主路径依赖 Redis（默认 `redis://localhost:6379`）。

## 推荐阅读路径

- **先跑起来：** [快速开始](./Quick-Start.md) -> [配置说明](./Configuration.md)
- **理解全局：** [架构总览](./Architecture-Overview.md)
- **按模块开发：**
  - [shared 模块指南](./Module-Shared.md)
  - [composeApp 模块指南](./Module-ComposeApp.md)
  - [server 模块指南](./Module-Server.md)
- **接口与质量：**
  - [API 契约](./API-Contracts.md)
  - [测试与质量](./Testing-and-Quality.md)
  - [编码规范](./Coding-Standards.md)
- **发布部署与排障：**
  - [发布与部署](./Release-and-Deployment.md)
  - [常见问题](./Troubleshooting.md)

## 新功能开发最短路径

1. 在 `shared` 定义/调整 DTO 与 API 封装。
2. 在 `server` 新增或调整路由与服务实现。
3. 在 `composeApp` 增加 ViewModel + Screen + 导航入口。
4. 执行最小验证：`./gradlew :server:test :shared:jvmTest :composeApp:jvmTest`
5. 格式化与检查：`./gradlew spotlessApply lint`
