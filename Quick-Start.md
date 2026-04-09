# 快速开始

本页目标：让你在本地 **跑通后端 + 一个客户端入口**，并定位到主要开发目录。

## 前置环境

| 组件 | 版本要求 | 说明 |
| :--- | :--- | :--- |
| JDK | 21 | 所有 Gradle 模块统一基于 JDK 21 |
| Gradle | 使用仓库 Wrapper | 使用 `./gradlew` / `gradlew.bat` |
| IDE | Android Studio / IntelliJ IDEA | Kotlin Multiplatform 开发 |
| Xcode | 16+（仅 iOS） | iOS 壳工程调试需要 |
| Redis | 建议本地可用 | 认证会话主路径依赖 Redis |

## 一次性初始化

```bash
git clone <your-repo-url>
cd UBAA
cp .env.sample .env
```

Windows PowerShell：

```powershell
Copy-Item .env.sample .env
```

## 启动后端

macOS/Linux:

```bash
./gradlew :server:run
```

Windows:

```powershell
.\gradlew.bat :server:run
```

默认监听 `SERVER_BIND_HOST:SERVER_PORT`（默认 `0.0.0.0:5432`）。

## 启动客户端（推荐先桌面）

macOS/Linux:

```bash
./gradlew :composeApp:run
```

Windows:

```powershell
.\gradlew.bat :composeApp:run
```

## 其他平台入口

| 平台 | 命令 / 入口 |
| :--- | :--- |
| Android | `./gradlew :androidApp:installDebug` |
| Web (Wasm) | `./gradlew :composeApp:wasmJsBrowserDevelopmentRun` |
| Web (JS) | `./gradlew :composeApp:jsBrowserDevelopmentRun` |
| iOS | Xcode 打开 `iosApp/iosApp.xcodeproj` |

## 首次开发建议

1. 先看 [架构总览](./Architecture-Overview.md)。
2. 再看你要改的模块：
   - UI 改动：[`composeApp`](./Module-ComposeApp.md)
   - 接口/DTO：[`shared`](./Module-Shared.md)
   - 后端逻辑：[`server`](./Module-Server.md)
3. 开始前执行最小验证命令：

```bash
./gradlew :server:test :shared:jvmTest :composeApp:jvmTest
```

## 关键注意

- `API_ENDPOINT` 在 `shared/build.gradle.kts` **构建时注入**到 `BuildKonfig.API_ENDPOINT`；改了地址要重新构建客户端产物。
- 认证不是纯 JWT：服务端还维护 Redis 中的上游会话/Cookie。
