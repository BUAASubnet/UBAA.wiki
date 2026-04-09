# 发布与部署

## 发布流水线

发布工作流：`.github/workflows/release.yml`

当前发布产物：

| 产物 | 构建任务 | 备注 |
| :--- | :--- | :--- |
| Android APK | `:androidApp:assembleRelease` | 上传 `UBAA-Android-v<version>.apk` |
| Linux Deb | `:composeApp:packageReleaseDeb` | 上传 `UBAA-Linux-v<version>.deb` |
| Windows Exe | `:composeApp:packageReleaseExe` | 上传 `UBAA-Windows-v<version>.exe` |
| Web Wasm | `:composeApp:wasmJsBrowserDistribution` | 打包 zip 上传 |
| Web JS | `:composeApp:jsBrowserDistribution` | 打包 zip 上传 |
| iOS Framework | `:composeApp:linkReleaseFrameworkIosArm64` | 上传 framework zip |
| Server JAR | `:server:buildFatJar` | 上传 `UBAA-Server-v<version>.jar` |

## 本地发布构建常用命令

```bash
./gradlew :server:buildFatJar
./gradlew :androidApp:assembleRelease
./gradlew :composeApp:packageReleaseDeb :composeApp:packageReleaseExe
./gradlew :composeApp:wasmJsBrowserDistribution :composeApp:jsBrowserDistribution
```

## 服务端部署最低要求

1. JDK 21
2. 可用 Redis（`REDIS_URI`）
3. 安全配置的 `JWT_SECRET`

示例：

```bash
JWT_SECRET=replace-me \
REDIS_URI=redis://redis.internal:6379 \
SERVER_PORT=5432 \
java -jar server/build/libs/UBAA-Server-all.jar
```

## 多节点部署建议

- 所有节点共用同一 `JWT_SECRET` 与 `REDIS_URI`
- 每个节点设置不同 `INSTANCE_ID`
- 负载均衡可用无粘性策略（会话权威在 Redis）

## 健康检查与监控

- 存活：`GET /health/live`
- 就绪：`GET /health/ready`（Redis 不可用会返回 `503`）
- 指标：`GET /metrics`（Prometheus）

建议重点观察：

- Redis readiness（`ubaa_redis_ready`）
- 活跃会话（`ubaa_sessions_active`）
- 登录成功/超时相关指标
- `ktor_http_server_requests_seconds_*`

## 客户端发布注意事项

- `API_ENDPOINT` 为构建时注入：后端地址变化后要重建客户端产物。
- Android Release 签名参数来自 `local.properties` 或环境变量（`SIGNING_*`）。
