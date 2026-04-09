# shared 模块指南

`shared` 是客户端与服务端的契约层 + 客户端基础设施层。`composeApp` 和 `server` 都依赖它；它不承载后端业务实现。

## 这一层负责什么

- 定义前后端共用 DTO
- 封装客户端 HTTP 调用
- 管理 token、`clientId`、记住密码、CGYY 表单草稿等本地状态
- 提供更新检查和通用网络错误映射
- 给 UI ViewModel 提供稳定的 `Result<T>` 风格 API

## 文件清单

### 基础元信息

| 文件 | 作用 |
| :--- | :--- |
| `AppInfo.kt` | 暴露 `BuildKonfig.VERSION`，给 UI 和版本页使用 |
| `Greeting.kt` | 跨平台示例问候语，服务端根路径 `/` 会直接返回它 |
| `Platform.kt` | `expect/actual` 平台信息入口 |

### `api/`

| 文件 | 作用 |
| :--- | :--- |
| `ApiClient.kt` | 统一 `HttpClient`，默认 `BuildKonfig.API_ENDPOINT`，Bearer token 自动刷新 |
| `ApiService.kt` | 早期统一 API 门面，保留课表/考试/BYKC 的聚合接口和 `ApiServiceImpl` |
| `AuthApi.kt` | 登录、预加载、状态、注销、用户信息调用封装 |
| `ScheduleApi.kt` | 课表与考试 API 封装 |
| `BykcApi.kt` | 博雅课程 API 封装 |
| `CgyyApi.kt` | 研讨室预约 API 封装 |
| `ClassroomApi.kt` | 空教室查询 API 封装 |
| `SigninApi.kt` | 课堂签到 API 封装 |
| `SpocApi.kt` | SPOC 作业 API 封装 |
| `YgdkApi.kt` | 阳光打卡 API 封装，提交使用 multipart |
| `EvaluationService.kt` | 评教 API 封装，提交时直接发课程列表 |
| `UpdateService.kt` | 调用 `/api/v1/app/version` 做版本对齐检查 |
| `NetworkUtils.kt` | `safeApiCall`、`ApiCallException`、验证码异常映射 |
| `TokenStore.kt` | `AuthTokensStore`、`ClientIdStore`，都以 `Settings()` 持久化 |
| `CredentialStore.kt` | 记住密码 / 自动登录开关与凭据存储 |
| `CgyyReservationFormStore.kt` | 保存 CGYY 预约表单草稿 |
| `TermRepository.kt` | 学期列表内存缓存，避免重复拉取 |

### `model/dto/`

| 文件 | 领域 |
| :--- | :--- |
| `Auth.kt` | 登录、预加载、验证码、token 刷新 |
| `UserInfo.kt` | 用户个人信息 |
| `Schedule.kt` | 学期、周次、课表、今日课表 |
| `Exam.kt` | 考试安排 |
| `Bykc.kt` | 博雅课程、选课、签到、统计 |
| `Cgyy.kt` | 研讨室场地、时段、订单、锁码、提交 |
| `Classroom.kt` | 空教室查询 |
| `Signin.kt` | 课堂签到列表与结果 |
| `Spoc.kt` | SPOC 作业摘要与详情 |
| `Ygdk.kt` | 阳光打卡概览、记录、提交 |

### `model/evaluation/`

| 文件 | 作用 |
| :--- | :--- |
| `EvaluationModel.kt` | 评教任务、课程、进度、结果 |

## 关键运行时行为

- `shared/build.gradle.kts` 在构建时注入 `BuildKonfig.API_ENDPOINT`，默认值是 `https://ubaa.mofrp.top`
- `ApiClient` 通过 Bearer 认证插件自动刷新 token，刷新接口是 `/api/v1/auth/refresh`
- `safeApiCall()` 会把 401、422、网络超时和普通网络异常统一转成 UI 可直接消费的异常/错误文本
- `AuthTokensStore`、`ClientIdStore`、`CgyyReservationFormStore` 都暴露可替换的 `settings`，方便测试和平台注入
- `TermRepository` 运行期缓存学期列表；强刷用 `forceRefresh = true`

## 改动契约时的顺序

1. 先改 `model/dto/`
2. 再改 `api/`
3. 再同步 `server` 路由和返回体
4. 最后改 `composeApp` 的 ViewModel / Screen
