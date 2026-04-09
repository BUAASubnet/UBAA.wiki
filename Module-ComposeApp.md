# composeApp 模块指南

`composeApp` 是主跨平台 UI 模块，覆盖 Desktop/Web/iOS/Android 共享界面与状态逻辑。

## 关键入口

| 入口 | 路径 | 职责 |
| :--- | :--- | :--- |
| 顶层状态机 | `App.kt` | Splash -> 登录 -> 主应用切换、更新检查、会话恢复 |
| 主导航壳层 | `ui/navigation/MainAppScreen.kt` | 导航栈、顶栏/底栏/侧栏、各功能 ViewModel 组织 |
| 导航控制器 | `ui/navigation/NavigationController.kt` | 栈式导航状态 |

## 页面与功能域

`ui/screens` 下按域组织：`auth`、`schedule`、`exam`、`bykc`、`signin`、`cgyy`、`classroom`、`evaluation`、`spoc`、`ygdk`、`menu`。

## ViewModel 模式

常见结构：

1. `UiState`（不可变状态）
2. `StateFlow` 对外暴露
3. 调用 `shared` API 拉数据
4. Screen 只消费状态与发事件

## 新增页面/功能流程

1. 新建 `XxxViewModel.kt` + `XxxScreen.kt`
2. 在 `AppScreen` 枚举加入页面标识
3. 在 `MainAppScreen` 挂载导航跳转和渲染分支
4. 在 `menu` 页加入入口（若是一级功能）
5. 为 ViewModel 增加 `commonTest` 测试

## 平台壳层边界

- Android 壳层只在 `androidApp/MainActivity.kt` 承载 `App()`
- iOS 壳层只在 `iosApp/ContentView.swift` 嵌入 Compose VC
- 跨平台业务/UI 逻辑优先放 `composeApp`
