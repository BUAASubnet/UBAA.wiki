# 发布与部署

## 发布流水线

发布工作流：`.github/workflows/release.yml`

触发方式：

- GitHub Release `published`
- 手动 `workflow_dispatch`

当前发布产物：

| 产物 | 构建任务 | 备注 |
| :--- | :--- | :--- |
| Android APK | `:androidApp:assembleRelease` | 上传 `UBAA-Android-v<version>.apk` |
| Linux Deb | `:composeApp:packageReleaseDeb` | 上传 `UBAA-Linux-v<version>.deb` |
| Windows Exe | `:composeApp:packageReleaseExe` | 上传 `UBAA-Windows-v<version>.exe` |
| Web Wasm | `:composeApp:wasmJsBrowserDistribution` | 打包 `composeApp/build/dist/wasmJs/productionExecutable` 为 zip |
| Web JS | `:composeApp:jsBrowserDistribution` | 打包 `composeApp/build/dist/js/productionExecutable` 为 zip |
| iOS Framework | `:composeApp:linkReleaseFrameworkIosArm64` | 上传 framework zip |
| Server JAR | `:server:buildFatJar` | 从 `server/build/libs/*-all.jar` 复制并重命名为 `UBAA-Server-v<version>.jar` |

Release workflow 常用 Secrets：

| Secret | 用途 |
| :--- | :--- |
| `API_ENDPOINT` | 构建客户端时注入服务端地址 |
| `SIGNING_KEY` | Android release keystore 的 base64 内容 |
| `SIGNING_STORE_PASSWORD` | Android keystore 密码 |
| `SIGNING_KEY_ALIAS` | Android key alias |
| `SIGNING_KEY_PASSWORD` | Android key 密码 |

## Cloudflare Pages 上传

Web Wasm 自动部署工作流：`.github/workflows/upload.yml`

触发方式：

- GitHub Release `published`
- 手动 `workflow_dispatch`

流程：

1. 设置 JDK 21 和 Gradle。
2. 用 `API_ENDPOINT=${{ secrets.API_ENDPOINT }}` 构建 `:composeApp:wasmJsBrowserDistribution`。
3. 使用 `cloudflare/wrangler-action@v3` 执行：

```bash
pages deploy "composeApp/build/dist/wasmJs/productionExecutable" --project-name=ubaa
```

所需 Secrets：

| Secret | 用途 |
| :--- | :--- |
| `API_ENDPOINT` | Web 客户端构建时注入的后端地址 |
| `CLOUDFLARE_API_TOKEN` | Wrangler Pages deploy token |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account id |

部署目录 `composeApp/build/dist/wasmJs/productionExecutable` 可直接作为 Pages 静态站点目录，包含 `index.html`、JS/Wasm、manifest、service worker 和资源。

## 本地发布构建常用命令

```bash
./gradlew :server:buildFatJar
./gradlew :androidApp:assembleRelease
./gradlew :composeApp:packageReleaseDeb :composeApp:packageReleaseExe
./gradlew :composeApp:wasmJsBrowserDistribution :composeApp:jsBrowserDistribution
```

Server fat jar 当前输出匹配 `server/build/libs/*-all.jar`，常见本地文件名为 `server-all.jar`。release workflow 会再重命名为用户可读的 `UBAA-Server-v<version>.jar`。

## 服务端部署最低要求

1. JDK 21
2. 可用 Redis（`REDIS_URI`）
3. 生产安全的 `JWT_SECRET`
4. 运行目录中的 `.env`，尤其用于 `SERVER_PORT` / `SERVER_BIND_HOST`

示例 `.env`：

```properties
JWT_SECRET=replace-me
REDIS_URI=redis://redis.internal:6379
SERVER_PORT=5432
SERVER_BIND_HOST=0.0.0.0
ENABLE_FORWARDED_HEADERS=true
UPDATE_DOWNLOAD_URL=https://github.com/BUAASubnet/UBAA/releases
```

启动：

```bash
java -jar server/build/libs/server-all.jar
```

如果使用 release asset：

```bash
java -jar UBAA-Server-v<version>.jar
```

## 多节点部署建议

- 所有节点共用同一 `JWT_SECRET` 与 `REDIS_URI`
- 每个节点设置不同 `INSTANCE_ID`
- 负载均衡可用无粘性策略（会话权威在 Redis）
- 反向代理后保持 `ENABLE_FORWARDED_HEADERS=true`
- 生产环境收紧 `CORS_ALLOWED_ORIGINS`

## 健康检查与监控

- 存活：`GET /health/live`
- 就绪：`GET /health/ready`（Redis 不可用会返回 `503`）
- 指标：`GET /metrics`（Prometheus）

建议重点观察：

- Redis readiness（`ubaa.redis.ready`）
- 活跃会话（`ubaa.sessions.active`）
- 登录成功/超时相关指标
- 各业务缓存 gauge（`ubaa.bykc.cache`、`ubaa.cgyy.cache`、`ubaa.spoc.cache`、`ubaa.judge.cache`、`ubaa.ygdk.cache`）
- 业务操作和上游请求耗时（`ubaa.business.operations`、`ubaa.upstream.requests`）
- Ktor HTTP 请求指标

## 客户端发布注意事项

- `API_ENDPOINT` 为构建时注入：后端地址变化后要重建客户端产物。
- Wasm/JS 发布后注意 `index.html`、`composeApp.js`、`.wasm` 和 `sw.js` 缓存策略，避免老资源白屏。
- Android Release 签名参数来自 `local.properties` 或环境变量（`SIGNING_*`）。
