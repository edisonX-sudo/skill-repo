# Flutter Shared / Hybrid 架构基线精简版

> 本文件是 Skill 内部 reference，从仓库根目录 `common.md` 提炼而来。原始文档不在本次精简范围内。使用本文件时，优先服务于快速页面开发、原生页面迁移和 Hybrid 边界判断。

## 1. 一句话结论

当前项目基线是：

- 生产 iOS / Android 宿主负责正式 FlutterBoost / Add-to-App 容器、正式 runtime、正式 bridge、原生导航和系统能力。
- `flutter_shared` 负责共享页面、共享业务能力、route 常量、route registry、host 抽象、runtime store、网络层、主题、轻量国际化和通用组件。
- `flutter-shell-app` 负责本地开发调试、Mock runtime、Mock API、debug presets、页面预览和运行时切换。
- 正式 route source of truth 收敛到 `flutter_shared/lib/navigation/route_registry.dart`。
- shell 是 consumer，只能转发 shared 的正式 route descriptor；内部子页面预览使用构造函数和 mock params，不建立第二份生产 route list。

## 2. 什么时候读本文件

- 不确定页面应该放在 `flutter_shared`、shell 还是原生宿主。
- 不确定某个页面是否应该注册正式 FlutterBoost route。
- 需要判断 runtime、host bridge、native navigation、平台插件应该由谁负责。
- 迁移原生页面前，需要确认 Hybrid 架构边界和不可碰的生产宿主职责。
- 做架构审查、代码 review 或避免 shell / shared 职责串层。

## 3. 三层职责边界

### 3.1 生产 Hybrid 宿主

生产宿主只做容器和宿主能力，不承载 Flutter 页面业务实现。

必须由生产宿主负责：

- 初始化 Flutter 引擎和 FlutterBoost / Add-to-App 容器。
- 通过 routeName + arguments 打开 Flutter 页面。
- 提供正式 `runtimeContext`。
- 实现正式 `MethodChannel` / `EventChannel`。
- 承接 Flutter 跳原生页面、刷新原生列表、标题同步、权限、系统能力。
- 管理原生页面栈与 Flutter 页面栈协同。

不要把生产宿主能力复制进 shell；shell 只能 mock。

### 3.2 `flutter_shared`

`flutter_shared` 是共享业务核心和页面 owner。

应该放在 shared：

- 页面 UI、页面 controller、route params。
- 业务域共享 api、models、permissions、mappers。
- `navigation/route_names.dart` 和 `navigation/route_registry.dart`。
- host 抽象契约，例如 runtime、bridge、event、navigator。
- runtime store、网络层、主题、轻量国际化、通用组件。
- 页面参数解析、关键状态和迁移逻辑测试。

shared 不应该直接依赖具体 iOS / Android 实现；只能依赖抽象 host contract。

### 3.3 `flutter-shell-app`

shell 是本地开发壳，不替代生产宿主。

shell 可以做：

- 启动本地 Flutter App。
- 注入 `HostEnvironment`。
- 提供 `MockRuntimeContextSource`、`ShellHostBridge`、`ManualEventSource`。
- 启动本地 Mock API server。
- 展示 shell route list。
- 通过 DebugPreset 打开共享页面。
- 切换 locale、token、baseUrl、深色模式、国内/国际版等 runtime。

shell 不应该：

- 复制 shared 页面实现。
- 复制生产 route registry。
- 把 mock bridge 带入生产环境。
- 替代生产宿主的 FlutterBoost 容器职责。

## 4. 路由边界

### 4.1 正式 FlutterBoost route

满足下面条件时，才注册到 `flutter_shared/lib/navigation/route_registry.dart`：

- iOS / Android 原生宿主可以直接打开该 Flutter 页面。
- 该页面是业务入口页，而不是同一 Flutter 容器内的中间步骤。
- 页面参数能形成明确稳定的 route params 契约。
- 需要被 shell、iOS、Android 共同消费。

当前正式入口示例：

- `flutter_alarm_detail`
- `flutter_mine_org_list`

### 4.2 Flutter 内部子流程

满足下面条件时，使用 Flutter `Navigator + MaterialPageRoute`：

- 页面只在同一个 Flutter 容器内部跳转。
- 页面属于搜索、创建、详情、选择器、成功页等子流程。
- 原生宿主不需要直接打开该子页面。
- 子页面参数只在当前流程内有效。

`mine_org` 搜索、创建、成员详情、组织详情、Logo 选择、成功页属于内部子流程，不注册正式 route。

### 4.3 shell 预览

shell 如需单独预览内部子页面：

- 直接调用页面构造函数。
- 使用 mock params / mock controller / mock runtime。
- 不新增生产 route。
- 不修改 `route_registry.dart`。

## 5. 共享契约

迁移或新增页面时，优先确认这些契约是否已有，不要临时新建平行实现：

- route names：`flutter_shared/lib/navigation/route_names.dart`
- route registry：`flutter_shared/lib/navigation/route_registry.dart`
- runtime：`AppRuntimeStore`、`RuntimeContextSource`
- host 环境：`HostEnvironment`
- host 调用：`HostBridge`
- host 事件：`HostEventSource`
- 原生导航：`HostNavigator`
- 标题同步：`PageTitleSync`
- 网络：`ApiClient` 基于 `AppRuntimeStore` 获取 runtime

## 6. 平台插件策略

页面层不要直接依赖平台插件实现。

推荐边界：

- shared 定义抽象接口或调用语义。
- 生产宿主提供正式实现。
- shell 提供 mock 或空实现。
- 真正跨平台、纯 Flutter 可控的能力，才放到 shared 直接实现。

涉及相册、权限、定位、蓝牙、文件、推送、原生页面跳转等能力时，先确认是否已有 host contract。

## 7. 页面迁移判断

迁移原生页面前先问：

1. 这个页面是否是原生可直接打开的 Flutter 入口？
2. 是否需要注册正式 FlutterBoost route？
3. 页面内部子流程是否只需 Flutter `Navigator`？
4. 原生页面已有的字段、接口、权限、弹窗、Toast、成功页和刷新链路是否完整盘点？
5. 是否已有可复用 `Global*` / `Feat*` 组件？
6. 是否需要新增 host method / host event / native navigation contract？
7. 是否需要新增国际化词条和测试 ID？

没有完成这些判断前，不要直接开始堆 UI。

## 8. 常见禁止项

- 不在 shell 中复制 shared 页面实现。
- 不为 shell 单独维护一份生产 route list。
- 不把内部子页面注册成正式 FlutterBoost route。
- 不在页面层直接调用具体原生实现。
- 不在接口层默认控制页面级全局 Loading。
- 不在业务页面复制全局卡片、按钮、弹窗、Toast、搜索框、Loading、空态。
- 不为了“以后可能需要”提前引入复杂 Clean Architecture 或全局策略枚举。
- 不修改核心路由、原生宿主、CI/CD 或生产配置后直接落地；必须先给风险、回滚和 diff 预览。

## 9. 验证建议

按改动范围选择验证：

- Dart 代码：`dart analyze` 或 `flutter analyze`。
- shared package：优先跑 shared 相关 test。
- 页面迁移：验证首屏成功、首屏失败、空态、下拉刷新、分页失败、操作 Loading、返回刷新、页面销毁。
- 路由变更：验证 shell 打开、生产 route params、内部 Navigator 返回、原生返回一致性。
- 组件变更：验证浅色/深色、国内/国际版、长文案、多语言、极端空数据。

如果验证无法运行，明确说明原因和剩余风险。
