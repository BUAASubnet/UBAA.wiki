# composeApp 模块指南

`composeApp` 是真正的跨平台 UI 模块，负责 Desktop / Web / iOS / Android 的共享界面与状态编排。

## 这一层负责什么

- 应用启动、会话恢复、登录页和主界面的切换
- 自定义导航栈、侧栏、底栏、主页聚合和功能页切换
- 各业务域的 ViewModel + Screen 组合
- 跨平台 UI 基础设施：主题、图片选择器、后退键适配、共用组件

## 文件清单

### 根入口与主题

| 文件 | 作用 |
| :--- | :--- |
| `App.kt` | 顶层状态机，负责 splash、登录恢复、更新检查、主界面进入 |
| `TestClock.kt` | 测试用时钟注入工具 |
| `ui/theme/Theme.kt` | Material 3 主题入口 |
| `ui/theme/Typography.kt` | 字体与排版配置 |

### 导航与壳层

| 文件 | 作用 |
| :--- | :--- |
| `ui/navigation/NavigationController.kt` | 轻量导航栈封装 |
| `ui/navigation/MainAppScreen.kt` | 主壳层，负责页面注册、侧栏、底栏、弹窗和功能入口 |
| `ui/navigation/HomeBootstrapCoordinator.kt` | 主页并行加载协调器，串起首页数据加载 |

### 公共 UI

| 文件 | 作用 |
| :--- | :--- |
| `ui/common/components/AppTopBar.kt` | 顶部栏及其操作按钮 |
| `ui/common/components/BottomNavigation.kt` | 底部导航栏 |
| `ui/common/components/Sidebar.kt` | 侧边栏导航 |
| `ui/common/util/PlatformImagePicker.kt` | 平台图片选择 / 拍照抽象 |
| `ui/common/util/BackHandlerCompat.kt` | `expect/actual` 返回键兼容 |
| `ui/common/util/BackHandlerCompat.notAndroid.kt` | 非 Android 平台的 no-op 实现 |

### 首页与菜单页

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/menu/HomeScreen.kt` | 首页仪表盘，展示今日安排、待办和快速入口 |
| `ui/screens/menu/HomeTodo.kt` | 汇总 BYKC、SPOC、CGYY、签到等待办项 |
| `ui/screens/menu/RegularFeaturesScreen.kt` | 常用功能入口页 |
| `ui/screens/menu/AdvancedFeaturesScreen.kt` | 高级功能入口页 |
| `ui/screens/menu/OtherScreens.kt` | 其他入口页和辅助页面 |

### 认证

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/auth/AuthViewModel.kt` | 登录状态、验证码、token 恢复、用户信息加载 |
| `ui/screens/auth/LoginScreen.kt` | 登录表单、验证码、记住密码、自动登录 |
| `ui/screens/auth/UserInfoScreen.kt` | 个人信息页和退出登录入口 |

### 课表与考试

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/schedule/ScheduleViewModel.kt` | 学期、周次、课表数据状态机 |
| `ui/screens/schedule/ScheduleScreen.kt` | 课表主屏幕和周次切换 |
| `ui/screens/schedule/CourseDetailScreen.kt` | 课程详情页 |
| `ui/screens/exam/ExamViewModel.kt` | 考试数据加载与分组 |
| `ui/screens/exam/ExamScreen.kt` | 考试时间线和未安排考试展示 |

### 博雅课程 BYKC

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/bykc/BykcViewModel.kt` | 选课、退选、签到、统计状态机 |
| `ui/screens/bykc/BykcHomeScreen.kt` | BYKC 首页 |
| `ui/screens/bykc/BykcCoursesScreen.kt` | 课程列表页 |
| `ui/screens/bykc/BykcCourseDetailScreen.kt` | 课程详情页 |
| `ui/screens/bykc/BykcChosenCoursesScreen.kt` | 已选课程页 |
| `ui/screens/bykc/BykcStatisticsScreen.kt` | 统计页 |
| `ui/screens/bykc/BykcTimeFormatters.kt` | 时间展示、按钮状态、考勤状态推导 |

### 课堂签到与空教室

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/signin/SigninViewModel.kt` | 今日签到列表和提交状态 |
| `ui/screens/signin/SigninScreen.kt` | 今日课程签到页 |
| `ui/screens/classroom/ClassroomViewModel.kt` | 空教室查询和筛选状态机 |
| `ui/screens/classroom/ClassroomQueryScreen.kt` | 空教室查询页 |

### CGYY 研讨室预约

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/cgyy/CgyyViewModel.kt` | 预约列表、表单、取消、锁码状态机 |
| `ui/screens/cgyy/CgyyUiCommon.kt` | 弹窗、状态卡、筛选 chip、通用展示组件 |
| `ui/screens/cgyy/CgyyHomeScreen.kt` | CGYY 首页 |
| `ui/screens/cgyy/CgyyReservePickerScreen.kt` | 场地/时段选择页 |
| `ui/screens/cgyy/CgyyReserveFormScreen.kt` | 预约表单页 |
| `ui/screens/cgyy/CgyyOrdersScreen.kt` | 订单列表页 |
| `ui/screens/cgyy/CgyyLockCodeScreen.kt` | 锁码输入/展示页 |

### SPOC

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/spoc/SpocViewModel.kt` | 作业列表、详情、搜索和刷新状态机 |
| `ui/screens/spoc/SpocAssignmentsScreen.kt` | 作业列表页 |
| `ui/screens/spoc/SpocAssignmentDetailScreen.kt` | 作业详情页 |

### 自动评教与阳光打卡

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/evaluation/EvaluationViewModel.kt` | 评教任务加载与提交状态机 |
| `ui/screens/evaluation/EvaluationScreen.kt` | 评教任务页 |
| `ui/screens/ygdk/YgdkViewModel.kt` | 打卡记录、表单、提交状态机 |
| `ui/screens/ygdk/YgdkHomeScreen.kt` | 打卡记录列表页 |
| `ui/screens/ygdk/YgdkClockinFormScreen.kt` | 打卡提交表单页 |

### 其他

| 文件 | 作用 |
| :--- | :--- |
| `ui/screens/splash/SplashScreen.kt` | 启动页 |

## 关键运行方式

- `App.kt` 先走 splash，再恢复登录态；需要登录时进入 `LoginScreen`，成功后再进入 `MainAppScreen`
- `MainAppScreen.kt` 是整个主壳层：它负责左侧导航、底部导航、页面注册、顶部操作和首页协调加载
- `HomeBootstrapCoordinator.kt` 会并行拉取首页需要的多个数据源，避免首页逐项串行等待
- `HomeTodo.kt` 会把 BYKC、SPOC、CGYY、签到等事项按时间窗和状态整理成统一待办
- `NavigationController.kt` 只处理应用内部的简易栈，不是通用导航框架
- `PlatformImagePicker.kt` 用 `expect/actual` 隔离平台差异，YGDK 表单依赖它做选图/拍照

## 页面改动时的落点

- 改登录或会话恢复：`App.kt` + `AuthViewModel.kt` + `LoginScreen.kt`
- 改主导航/壳层：`MainAppScreen.kt` + `NavigationController.kt` + `AppTopBar.kt` + `BottomNavigation.kt` + `Sidebar.kt`
- 改首页聚合：`HomeBootstrapCoordinator.kt` + `HomeTodo.kt` + `HomeScreen.kt`
- 改某个业务域：对应的 `ViewModel` + `Screen` + 相关辅助文件
- 改平台差异能力：优先放在 `ui/common/util/`，不要散落到业务页面里
