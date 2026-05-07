# 常见问题

## 1. 改了 `API_ENDPOINT` 但客户端还在请求旧地址

`API_ENDPOINT` 是构建时注入到 `BuildKonfig.API_ENDPOINT`。重新构建客户端模块后才会生效。

本地联调时还要确认 `.env` 不是 `.env.sample` 的线上示例：

```properties
API_ENDPOINT=http://127.0.0.1:5432
```

## 2. Web/Wasm 本地请求被 CORS 拦截

Wasm dev server 通常在 `http://localhost:8080`。服务端 `.env` 需要允许该 origin：

```properties
CORS_ALLOWED_ORIGINS=http://localhost:8080
```

如果端口不同，按浏览器地址栏的实际 origin 配置。改 `.env` 后重启服务端。

## 3. 登录状态异常 / 频繁失效

优先检查：

1. Redis 是否可用（`/health/ready`）
2. `JWT_SECRET` 是否在多节点一致
3. TTL 配置是否被误改（access/refresh/session）
4. 是否切换过连接模式；切换模式会清理 token、clientId、本地 Cookie 和直连会话

## 4. `/health/ready` 返回 503

通常是 Redis 不可达或超时。检查：

- `REDIS_URI`
- Redis 实例状态
- 网络与防火墙
- `REDIS_HEALTH_TIMEOUT_MS` 是否过低

本地 Docker Redis：

```bash
docker run --name ubaa-redis -p 6379:6379 redis:7
```

已创建容器时：

```bash
docker start ubaa-redis
```

## 5. 登录接口偶发 `auth_upstream_timeout`

这是上游超时保护触发。可排查：

- 北航上游可达性（含 VPN/代理）
- `AUTH_*_TIMEOUT_MS` 配置
- 高并发下 `LOGIN_MAX_CONCURRENCY` 和分布式锁等待
- 服务端日志 `server/logs/server.log`

## 6. `grade_error`

`grade_error` 表示成绩上游查询或解析失败。排查方向：

- 当前账号是否支持成绩查询
- `termCode` 是否存在并能解析到学年/学期
- 直连模式和服务器中转模式是否同样失败
- 服务端 `GradeRoutesTest` / `GradeServiceTest` 或 shared 直连逻辑是否需要补 mock 覆盖

## 7. `judge_auth_failed` / `judge_error` / `judge_timeout`

Judge/希冀依赖 `judge.buaa.edu.cn` 的 SSO 跳转、课程列表、作业列表和详情页。

- `judge_auth_failed`：上游登录态异常，通常需要重新登录。
- `judge_error`：上游页面结构、请求链路或服务状态异常。
- `judge_timeout`：上游响应超过 deadline。

排查时先确认列表是否能取到轻量摘要，再看详情加载。不要把初始列表改成一次性拉取所有详情，大账号会超时。

## 8. SPOC 登录或作业失败

常见错误码：

- `spoc_auth_failed`：上游登录态异常，重新登录后重试。
- `spoc_error`：SPOC 上游不可用或响应结构变化。

SPOC 和 Judge 都有列表/详情两阶段逻辑；优先定位是摘要失败还是详情失败。

## 9. CGYY 预约类型为空或预约失败

研讨室预约依赖 `/api/codes`、签名、验证码和订单接口。直连模式下目的类型应与服务端中转一样具备 fallback：上游 `/api/codes` 失败或解析为空时返回静态目的类型。

排查：

- 先跑 `:shared:jvmTest` 中的 `LocalCgyyApiBackendTest`
- 再看 `CgyyRoutesTest` / `CgyyServiceTest`
- 确认不是 UI 表单控件本身的问题

## 10. BYKC 数据解析异常

临时打开调试变量：

```properties
BYKC_DEBUG_RAW_API_LOG=true
BYKC_DEBUG_PARSED_COURSE_LOG=true
```

只在排查上游结构或解密结果时开启，排障结束后关闭，避免日志过大或泄露业务数据。

## 11. YGDK 图片或提交失败

阳光打卡提交使用 multipart。无照片时相关实现会使用默认/占位图路径；如果失败，确认：

- 图片选择器是否返回了有效文件/字节
- 上游图片上传是否成功返回文件名
- 错误码是否为 `ygdk_error` 或 `ygdk_timeout`
- 直连模式和服务器中转模式是否表现一致

## 12. Web 发布后部分用户白屏或资源 404

常见原因是入口资源缓存过久。确保：

- `index.html` 不使用长缓存
- `composeApp.js`、`.wasm`、`sw.js` 不使用不合理的长期缓存
- 发布后执行 CDN 缓存刷新
- Cloudflare Pages 部署目录是 `composeApp/build/dist/wasmJs/productionExecutable`

## 13. Cloudflare Pages 部署失败

检查 workflow secrets：

- `API_ENDPOINT`
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

确认构建任务是 `:composeApp:wasmJsBrowserDistribution`，部署命令指向 `composeApp/build/dist/wasmJs/productionExecutable`。

## 14. Android Release 打包失败（签名）

检查签名输入是否完整：

- `SIGNING_KEY`
- `SIGNING_STORE_PASSWORD`
- `SIGNING_KEY_ALIAS`
- `SIGNING_KEY_PASSWORD`

## 15. iOS 侧看不到最新 UI

先确认是否重新构建了 Compose Framework，再在 Xcode 重新加载对应产物。

## 16. Playwright 自动化点不到 Compose/Wasm 控件

Compose/Wasm 部分控件走 canvas/Compose 命中测试，搜索框、排序弹窗、下拉菜单可能对语义 locator 不稳定。优先确认页面状态已经渲染，再使用坐标点击或更贴近真实交互的方式验证。
