# 常见问题

## 1. 改了 `API_ENDPOINT` 但客户端还在请求旧地址

`API_ENDPOINT` 是构建时注入到 `BuildKonfig.API_ENDPOINT`。  
**重新构建客户端模块**后才会生效。

## 2. 登录状态异常 / 频繁失效

优先检查：

1. Redis 是否可用（`/health/ready`）
2. `JWT_SECRET` 是否在多节点一致
3. TTL 配置是否被误改（access/refresh/session）

## 3. `/health/ready` 返回 503

通常是 Redis 不可达或超时。检查：

- `REDIS_URI`
- Redis 实例状态
- 网络与防火墙
- `REDIS_HEALTH_TIMEOUT_MS` 是否过低

## 4. 登录接口偶发 `auth_upstream_timeout`

这是上游超时保护触发。可排查：

- 北航上游可达性（含 VPN/代理）
- `AUTH_*_TIMEOUT_MS` 配置
- 高并发下 `LOGIN_MAX_CONCURRENCY` 和分布式锁等待

## 5. Web 发布后部分用户白屏或资源 404

常见原因是入口资源缓存过久。确保：

- `index.html` 不使用长缓存
- `composeApp.js`、`sw.js` 不使用长期缓存
- 发布后执行 CDN 缓存刷新

## 6. Android Release 打包失败（签名）

检查签名输入是否完整：

- `SIGNING_KEY`
- `SIGNING_STORE_PASSWORD`
- `SIGNING_KEY_ALIAS`
- `SIGNING_KEY_PASSWORD`

## 7. iOS 侧看不到最新 UI

先确认是否重新构建了 Compose Framework，再在 Xcode 重新加载对应产物。
