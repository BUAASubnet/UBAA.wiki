# 开发工作流

## 常用命令（按模块）

> macOS/Linux 用 `./gradlew`，Windows 用 `gradlew.bat`。

### 本地运行

| 目标 | 命令 |
| :--- | :--- |
| 后端 | `:server:run` |
| 后端（开发模式） | `:server:run -Pdevelopment` |
| 桌面客户端 | `:composeApp:run` |
| Web (Wasm) | `:composeApp:wasmJsBrowserDevelopmentRun` |
| Android 安装 Debug | `:androidApp:installDebug` |

### 构建

| 目标 | 命令 |
| :--- | :--- |
| 后端 | `:server:build` |
| shared | `:shared:build` |
| composeApp | `:composeApp:build` |
| Android Debug APK | `:androidApp:assembleDebug` |
| Server Fat JAR | `:server:buildFatJar` |

### 测试与质量

| 目标 | 命令 |
| :--- | :--- |
| 后端测试 | `:server:test` |
| shared 测试 | `:shared:jvmTest` |
| composeApp 测试 | `:composeApp:jvmTest` |
| 推荐组合 | `:server:test :shared:jvmTest :composeApp:jvmTest` |
| 格式检查 | `spotlessCheck` |
| 自动格式化 | `spotlessApply` |
| Android Lint | `lint` |
| 覆盖率报告 | `koverHtmlReport` |

## 新功能开发（端到端）

1. **先改契约（`shared`）**
   - 新增/调整 DTO（`model/dto`）
   - 新增 API 封装（`api/*Api.kt`）
2. **再改服务端（`server`）**
   - 新增路由（`*Routes.kt`）
   - 新增服务逻辑（`*Service.kt`）
   - 复用统一错误返回与指标埋点模式
3. **最后接 UI（`composeApp`）**
   - ViewModel 组织状态与调用 API
   - Screen 渲染状态
   - `MainAppScreen` 挂导航入口
4. **补测试**
   - shared API 测试
   - server 路由/服务测试
   - composeApp ViewModel 状态测试

## 提交前清单

1. 执行推荐组合测试命令。
2. 执行 `spotlessApply` 后确认无额外格式噪音。
3. 检查是否需要同步更新文档（接口、配置、运行方式变更时必须更新）。

## 调试建议

- 登录/会话问题先看 `server/logs/server.log` 与 `/health/ready`。
- 多节点会话问题优先关注 Redis 连接与 `INSTANCE_ID`。
- 客户端地址错乱优先检查 `BuildKonfig.API_ENDPOINT` 是否重新构建生效。
