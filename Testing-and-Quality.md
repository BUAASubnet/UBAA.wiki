# 测试与质量

## 测试目录

| 模块 | 路径 | 主要覆盖 |
| :--- | :--- | :--- |
| `server` | `server/src/test/kotlin` | 路由、认证、服务编排、上游解析、健康检查、指标 |
| `shared` | `shared/src/commonTest/kotlin` | API 封装、DTO 行为、存储逻辑、连接模式分发、本地 backend |
| `shared` | `shared/src/jvmTest/kotlin` | 需要 JVM 环境的真实或近真实集成验证 |
| `composeApp` | `composeApp/src/commonTest/kotlin` | ViewModel、状态逻辑、首页聚合、展示规则 |

## 推荐本地测试命令

```bash
./gradlew :server:test :shared:jvmTest :composeApp:jvmTest
```

按模块单跑：

```bash
./gradlew :server:test
./gradlew :shared:jvmTest
./gradlew :composeApp:jvmTest
```

单类示例：

```bash
./gradlew :server:test --tests "cn.edu.ubaa.ApplicationTest"
./gradlew :server:test --tests "cn.edu.ubaa.grade.GradeRoutesTest"
./gradlew :shared:jvmTest --tests "cn.edu.ubaa.api.ApiFactoryDispatchTest"
./gradlew :composeApp:jvmTest --tests "cn.edu.ubaa.ui.JudgeViewModelTest"
```

`shared:allTests` 不适合搭配 `--tests` 做单类过滤；需要单类过滤时使用具体平台任务，例如 `:shared:jvmTest`。

## 关键测试地图

| 领域 | 测试 |
| :--- | :--- |
| server 启动/指标/健康 | `ApplicationTest`, `ApplicationMetricsTest`, `HealthSupportTest` |
| server 认证/会话 | `AuthRoutesTest`, `AuthServiceConcurrencyTest`, `AuthConfigTest`, `JwtTest`, `SessionManagerMetricsTest` |
| server 业务路由 | `ScheduleRoutesTest`, `ExamRoutesTest`, `GradeRoutesTest`, `BykcRoutesTest`, `CgyyRoutesTest`, `SpocRoutesTest`, `JudgeRoutesTest`, `YgdkRoutesTest` |
| shared 连接模式 | `ApiFactoryDispatchTest`, `ConnectionRuntimeTest`, `LocalAuthServiceBackendTest`, `LocalCookieStoreTest` |
| shared 业务 API | `LocalScheduleApiBackendTest`, `LocalCgyyApiBackendTest`, `LocalSpocApiBackendTest`, `LocalJudgeApiBackendTest`, `JudgeApiTest`, `UpdateServiceTest`, `NetworkUtilsTest` |
| composeApp 首页/认证 | `AuthViewModelInitializeAppTest`, `AuthViewModelTest`, `HomeTodoTest`, `HomeBootstrapCoordinatorTest` |
| composeApp 业务 UI | `GradeScreenLogicTest`, `JudgeViewModelTest`, `JudgeAssignmentDisplayTest`, `CgyyViewModelTest`, `ClassroomViewModelTest`, `SpocViewModelTest`, `YgdkViewModelTest` |

真实上游 Judge 集成测试默认不应在普通本地/CI 跑。需要时显式设置 `UBAA_REAL_JUDGE_TEST=true`，并提供对应凭据/环境，相关测试包括 `shared/src/jvmTest/.../LocalJudgeRealIntegrationTest.kt` 和 `server/src/test/.../JudgeRealIntegrationTest.kt`。

## 质量任务

| 任务 | 命令 | 说明 |
| :--- | :--- | :--- |
| 自动格式化 | `./gradlew spotlessApply` | 使用 ktfmt 统一 Kotlin/Gradle KTS 风格 |
| 格式检查 | `./gradlew spotlessCheck` | CI/本地格式 gate |
| Android Lint | `./gradlew lint` | 当前对应 Android lint |
| 覆盖率报告 | `./gradlew koverHtmlReport` | 根项目聚合覆盖率报告 |

## CI 现状

### `.github/workflows/test.yml`

当前 CI 重点是多平台编译/装配检查，主要任务包括：

- `:androidApp:assembleDebug`
- `:shared:compileKotlinMetadata`
- `:composeApp:compileKotlinJvm`
- `:server:compileKotlin`
- `:composeApp:compileKotlinWasmJs`
- `:composeApp:compileKotlinJs`
- `:composeApp:compileKotlinIosArm64`
- Windows 上的 `:composeApp:compileKotlinJvm`

### `.github/workflows/format.yml`

- push 到任意分支时运行 `spotlessApply`，若产生格式化变更会由 `github-actions[bot]` 自动提交并推回。
- pull request 时运行 `spotlessCheck`，作为格式 gate。

## 测试策略建议

1. 契约变更优先补 `shared` API/DTO/错误映射测试。
2. 新增后端接口必须补对应 route/service 测试。
3. UI 行为变化至少补 ViewModel 或展示规则测试，避免仅靠手测。
4. direct/server relay 都会影响用户体验的功能，要覆盖 `ApiFactory` 分发和 Local backend。
5. 真实上游测试只作为明确开关下的补充，不替代可重复的 mock 测试。
