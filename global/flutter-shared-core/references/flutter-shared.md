# Flutter Shell App / Shared 工作流精简版

> 本文件是 Skill 内部 reference，从仓库根目录 `flutter-shared.md` 提炼而来。原始文档不在本次精简范围内。使用本文件时，优先服务于快速页面开发、shell 调试、页面迁移和 host 抽象接入。

## 1. 一句话结论

`flutter_shared` 是页面和业务能力 owner；`flutter-shell-app` 和生产 hybrid 宿主都是 consumer。

开发新页面或迁移原生页面时，默认流程是：

1. 页面实现放到 `flutter_shared`。
2. 正式入口注册到 shared `route_registry.dart`。
3. shell 通过 shared descriptor 或页面构造函数预览。
4. 生产宿主通过 FlutterBoost / Add-to-App 打开正式 route。
5. runtime、bridge、event、native navigation 通过 host 抽象注入，不让页面依赖具体原生实现。

## 2. 什么时候读本文件

- 新增 Flutter 页面入口。
- 迁移 iOS / Android 原生页面到 `flutter_shared`。
- 配置 shell 预览、DebugPreset 或 mock runtime。
- 判断 `RouteDescriptor`、`DebugPreset`、内部 Navigator 的边界。
- 新增或调整 `HostEnvironment`、`RuntimeContextSource`、`AppRuntimeStore`、`HostBridge`、`HostEventSource`。
- 验证 Hybrid Mode 与 Shell Mode 行为是否一致。

## 3. 当前落地能力

当前 shell/shared 链路已经具备：

- 独立 `flutter_shell_app`。
- 本地 path 依赖 `flutter_shared`。
- `ShellBootstrap` 启动流程。
- `ShellMockApiServer`。
- `ShellRuntimeController`。
- `ShellRouteRegistry`。
- shared `DebugPreset`。
- `ShellPageContainer`。
- `ShellHostBridge`。
- `MockRuntimeContextSource`。
- `ManualEventSource`。
- `HostEnvironment` 抽象注入。
- `AppRuntimeStore` runtime 状态收口。
- `HostNavigator` 原生跳转收口。
- `PageTitleSync` 标题同步收口。
- `ApiClient` 基于 `AppRuntimeStore` 获取 runtime。

当前正式业务入口：

- `flutter_alarm_detail`
- `flutter_mine_org_list`

## 4. 核心设计原则

### 4.1 shared 是 owner

页面、业务模块、route 常量、route registry、host 抽象、net/theme/l10n/components 都优先归属 `flutter_shared`。

shell 和生产宿主只提供运行环境和能力实现，不复制页面业务代码。

### 4.2 页面层不依赖具体 Native

页面不能直接依赖 iOS / Android 具体实现。需要原生能力时：

- 页面调用 shared 定义的 host 抽象。
- 生产宿主提供正式 adapter。
- shell 提供 mock adapter。

这样才能保证同一页面同时跑在 shell 和生产容器中。

### 4.3 正式 route 与内部子流程分开

正式 route：

- 原生宿主可直接打开。
- 注册到 `flutter_shared/lib/navigation/route_registry.dart`。
- shell 通过 shared descriptor 转发。

内部子流程：

- 同一 Flutter 容器内跳转。
- 使用 Flutter `Navigator`。
- shell 需要预览时直接构造页面。
- 不注册正式 route。

### 4.4 Shell metadata 与生产 route 解耦

shell 可以有预览标题、分组、preset、mock params 等 metadata，但这些不应该反向污染生产 route 协议。

生产 route 只关心：

- route name
- params contract
- page builder
- 宿主可打开边界

## 5. 推荐目录边界

### 5.1 `flutter_shared`

推荐结构：

- `components/`：跨业务全局组件。
- `host/`：host 抽象、bridge、runtime、event、navigator。
- `l10n/`：轻量国际化。
- `modules/`：业务域共享 api、models、permissions、mappers。
- `net/`：网络层。
- `pages/`：页面、controller、route params、局部 widgets。
- `theme/`：主题、token、dark glass theme。
- `utils/`：通用工具。
- `navigation/route_names.dart`：正式 route name。
- `navigation/route_registry.dart`：正式 route registry。

### 5.2 `flutter_shell_app`

推荐结构：

- `adapters/`：shell adapter。
- `bootstrap/`：启动流程。
- `dev_home/`：调试首页。
- `mock/`：mock API / mock data。
- `navigation/`：shell route list 转发。
- `runtime/`：runtime 控制。
- `shell/`：shell 容器和页面预览。

## 6. 核心抽象

### 6.1 `HostEnvironment`

作用：承载当前运行环境和 host 能力入口。

边界：

- shared 只依赖抽象。
- shell 注入 mock 实现。
- 生产宿主注入正式实现。

### 6.2 `RuntimeContextSource`

作用：提供 token、locale、baseUrl、region、theme、用户/组织上下文等运行时信息。

边界：

- 页面不直接读原生全局变量。
- `ApiClient` 通过 runtime store 获取请求所需上下文。
- 字段 required / optional / deprecated 需要文档化，后续可加 schema version。

### 6.3 `AppRuntimeStore`

作用：收口 runtime 状态，保证页面、网络层、主题和语言使用同一份上下文。

注意：

- shell 可动态切换 runtime。
- 页面刷新时要考虑 token、locale、baseUrl、国内/国际版变化。

### 6.4 `HostBridge`

作用：Flutter 调原生能力的统一入口。

注意：

- 当前仍是字符串 method 协议。
- 新增 method 时必须明确 method name、参数、返回值、错误码、降级策略。
- 不要在页面里散落 method 字符串。

### 6.5 `HostEventSource`

作用：原生向 Flutter 推送事件，例如刷新、通知、状态变化。

注意：

- 事件名、payload、生命周期和取消订阅要成契约。
- 页面销毁时必须解除监听或依赖统一生命周期封装。

## 7. 新页面接入标准流程

1. 判断是否是正式 FlutterBoost route。
2. 如果是正式 route，在 shared 增加 route name、route params、route descriptor 和 page builder。
3. 如果是内部子流程，只在页面内使用 `Navigator`，shell 预览直接构造页面。
4. 页面目录放 `pages/<module>/...`。
5. 多页面共享能力放 `modules/<module>/...`，通过模块入口导出。
6. 优先复用 `Global*` / `Feat*` 组件。
7. controller 区分首屏、操作、刷新、分页、静默请求。
8. 接入 runtime、host bridge、native navigation 时先查现有抽象。
9. 补齐国际化词条和关键测试 ID。
10. 在 shell 配置 preset 或 mock params，验证本地可打开。
11. 需要生产宿主接入时，先给风险、回滚方案和 diff 预览。

## 8. Shell 调试流程

开发或迁移页面时，shell 侧至少验证：

- 页面能通过 preset 或 route list 打开。
- mock runtime 下首屏成功。
- mock runtime 缺字段或接口失败时有兜底。
- locale、token、baseUrl、深色模式、国内/国际版切换后页面表现正常。
- 内部子页面返回后刷新逻辑正确。
- 页面销毁后 Loading、listener、timer、controller 不残留。

## 9. Hybrid Mode 与 Shell Mode

### 9.1 Hybrid Mode

生产宿主负责：

- FlutterBoost / Add-to-App 容器。
- 正式 route 打开。
- 正式 runtimeContext。
- 正式 MethodChannel / EventChannel。
- 原生导航和系统能力。

### 9.2 Shell Mode

shell 负责：

- 本地启动。
- mock runtime。
- mock bridge。
- mock event。
- mock API。
- debug preset。
- 内部子页面预览。

两个模式必须共享同一套 shared 页面实现。

## 10. 风险与控制

高风险改动：

- 修改 `route_registry.dart`。
- 修改生产宿主 FlutterBoost 初始化。
- 修改原生导航、MethodChannel、EventChannel。
- 修改 runtimeContext 字段语义。
- 修改 shared 全局组件默认行为。
- 修改网络层默认 token、baseUrl、locale 获取方式。

处理要求：

- 先说明风险点。
- 给出回滚方案。
- 给出 diff 预览。
- 等用户确认后再修改。

## 11. 验收标准

页面开发或迁移完成后，至少确认：

- shell 能打开页面。
- 正式 route 参数解析正确。
- 首屏成功、失败、空态都有表现。
- 用户操作 Loading 和页面 Loading 不互相污染。
- 下拉刷新、分页、返回刷新逻辑正确。
- 国际化和测试 ID 补齐。
- 浅色/深色、国内/国际版、多语言不破版。
- 页面销毁后无 Overlay、listener、controller 残留。
- `flutter analyze` / `dart analyze` / 相关测试按范围通过。

如果验证无法完成，必须说明原因和剩余风险。
