# API 契约

本文档基于当前 `server` 路由实现与 `shared/api` 调用路径整理。

## 基础说明

- API 前缀：`/api/v1`
- JSON 序列化：`kotlinx.serialization`
- 鉴权：Bearer access token
- refresh：`/api/v1/auth/refresh`

## 匿名接口

| 方法 | 路径 | 说明 |
| :--- | :--- | :--- |
| `POST` | `/api/v1/auth/preload` | 预加载登录状态，Body: `LoginPreloadRequest(clientId)` |
| `POST` | `/api/v1/auth/login` | CAS/SSO 登录，Body: `LoginRequest(username, password, captcha?, execution?, clientId)` |
| `POST` | `/api/v1/auth/refresh` | refresh token 换新 token 对，Body: `TokenRefreshRequest(refreshToken)` |
| `GET` | `/api/v1/auth/captcha/{captchaId}` | 获取验证码图片 |
| `GET` | `/api/v1/app/version` | 客户端版本与服务端版本对齐检查，Query: `clientVersion`，返回 `AppVersionCheckResponse(serverVersion, aligned, downloadUrl, releaseNotes?)` |

## 需鉴权接口

> `/api/v1/auth/status` 与 `/api/v1/auth/logout` 也需要 Authorization 头。

### 认证与用户

| 方法 | 路径 | 说明 |
| :--- | :--- | :--- |
| `GET` | `/api/v1/auth/status` | 查询会话状态 |
| `POST` | `/api/v1/auth/logout` | 注销并失效会话（无请求体） |
| `GET` | `/api/v1/user/info` | 获取用户资料 |

### 课表/考试

| 方法 | 路径 | 参数 |
| :--- | :--- | :--- |
| `GET` | `/api/v1/schedule/terms` | - |
| `GET` | `/api/v1/schedule/weeks` | `termCode` |
| `GET` | `/api/v1/schedule/week` | `termCode`, `week` |
| `GET` | `/api/v1/schedule/today` | - |
| `GET` | `/api/v1/exam/list` | `termCode` |

### BYKC

| 方法 | 路径 | 参数/说明 |
| :--- | :--- | :--- |
| `GET` | `/api/v1/bykc/profile` | - |
| `GET` | `/api/v1/bykc/courses` | `page`, `size`, `all` |
| `GET` | `/api/v1/bykc/courses/{courseId}` | - |
| `GET` | `/api/v1/bykc/courses/chosen` | - |
| `GET` | `/api/v1/bykc/statistics` | - |
| `POST` | `/api/v1/bykc/courses/{courseId}/select` | 报名 |
| `DELETE` | `/api/v1/bykc/courses/{courseId}/select` | 退选 |
| `POST` | `/api/v1/bykc/courses/{courseId}/sign` | Body: `BykcSignRequest` |

### 其他业务

| 域 | 方法 | 路径 | 参数/说明 |
| :--- | :--- | :--- | :--- |
| Signin | `GET` | `/api/v1/signin/today` | - |
| Signin | `POST` | `/api/v1/signin/do` | Query: `courseId` |
| Classroom | `GET` | `/api/v1/classroom/query` | `xqid`, `date` |
| CGYY | `GET` | `/api/v1/cgyy/sites` | - |
| CGYY | `GET` | `/api/v1/cgyy/purpose-types` | - |
| CGYY | `GET` | `/api/v1/cgyy/day-info` | `venueSiteId`, `date` |
| CGYY | `POST` | `/api/v1/cgyy/reservations` | Body: `CgyyReservationSubmitRequest` |
| CGYY | `GET` | `/api/v1/cgyy/orders` | `page`, `size` |
| CGYY | `GET` | `/api/v1/cgyy/orders/{orderId}` | - |
| CGYY | `POST` | `/api/v1/cgyy/orders/{orderId}/cancel` | - |
| CGYY | `GET` | `/api/v1/cgyy/orders/lock-code` | - |
| Evaluation | `GET` | `/api/v1/evaluation/list` | - |
| Evaluation | `POST` | `/api/v1/evaluation/submit` | Body: `List<EvaluationCourse>` |
| SPOC | `GET` | `/api/v1/spoc/assignments` | - |
| SPOC | `GET` | `/api/v1/spoc/assignments/{assignmentId}` | - |
| YGDK | `GET` | `/api/v1/ygdk/overview` | - |
| YGDK | `GET` | `/api/v1/ygdk/records` | `page`, `size` |
| YGDK | `POST` | `/api/v1/ygdk/records` | multipart（可含照片） |

## 运维接口

| 方法 | 路径 | 说明 |
| :--- | :--- | :--- |
| `GET` | `/metrics` | Prometheus 指标 |
| `GET` | `/health/live` | 进程存活 |
| `GET` | `/health/ready` | Redis 就绪检查 |

## 错误响应

统一错误结构：

```json
{
  "error": {
    "code": "invalid_request",
    "message": "..."
  }
}
```

常见错误码：`invalid_request`、`invalid_token`、`invalid_refresh_token`、`invalid_credentials`、`auth_upstream_timeout`、`internal_server_error`。

## 与 `shared` 的映射

`shared/src/commonMain/kotlin/cn/edu/ubaa/api` 已覆盖上述主要域（Auth、Schedule、Bykc、Cgyy、Signin、Classroom、Evaluation、Spoc、Ygdk、UpdateService）。新增服务端接口时应同步扩展 `shared` API 封装与 DTO。
