# 测试与质量

## 测试目录

| 模块 | 路径 | 主要覆盖 |
| :--- | :--- | :--- |
| `server` | `server/src/test/kotlin` | 路由、认证、服务编排、健康检查、指标 |
| `shared` | `shared/src/commonTest/kotlin` | API 封装、DTO 行为、存储逻辑 |
| `composeApp` | `composeApp/src/commonTest/kotlin` | ViewModel 与状态逻辑 |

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
./gradlew :shared:jvmTest --tests "cn.edu.ubaa.api.AuthServiceTest"
./gradlew :composeApp:jvmTest --tests "cn.edu.ubaa.ui.AuthViewModelTest"
```

## 质量任务

| 任务 | 命令 | 说明 |
| :--- | :--- | :--- |
| 自动格式化 | `./gradlew spotlessApply` | 使用 ktfmt 统一 Kotlin/Gradle KTS 风格 |
| 格式检查 | `./gradlew spotlessCheck` | CI/本地格式 gate |
| Android Lint | `./gradlew lint` | 当前对应 Android lint |
| 覆盖率报告 | `./gradlew koverHtmlReport` | 根项目聚合覆盖率报告 |

## CI 现状（`.github/workflows/test.yml`）

当前 CI 重点是多平台编译/装配检查，主要任务包括：

- `:androidApp:assembleDebug`
- `:shared:compileKotlinMetadata`
- `:composeApp:compileKotlinJvm`
- `:server:compileKotlin`
- `:composeApp:compileKotlinWasmJs`
- `:composeApp:compileKotlinJs`
- `:composeApp:compileKotlinIosArm64`

## 测试策略建议

1. 契约变更优先补 `shared` API/DTO 测试。
2. 新增后端接口必须补对应 route/service 测试。
3. UI 行为变化至少补 ViewModel 状态测试，避免仅靠手测。
