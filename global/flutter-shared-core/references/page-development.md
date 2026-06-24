# 页面开发与原生迁移规范

> 本文件是 Skill 内部执行版 reference，用于快速开发 Flutter 页面和迁移原生页面。内容从原 `mine_org 页面结构方案` 提炼而来，保留目录边界、路由边界、Loading、错误处理和迁移核对规则。

## 1. 核心结论

页面开发默认采用：

```text
pages/<module>/*
modules/<module>/*
```

职责边界：

- `pages/<module>/<page>/`：页面、页面 controller、route params、页面局部 widgets。
- `modules/<module>/`：业务域共享 api、models、permissions、mappers、business rules。
- `net/`：网络基础设施，不承载具体业务接口。
- `components/`：跨业务复用的 `Global*` / `Feat*` 全局组件。

一句话：**页面管私有，模块管共享；不要为了目录近，把业务共享层塞回页面层。**

## 2. 开发前判断

开始写代码前先确认：

1. 页面入口：原生可直接打开的页面走正式 `route_registry`；同 Flutter 容器内子流程才使用局部 `Navigator`。
2. 目录边界：页面私有代码放 `pages/<module>/<page>/`；多页面共享能力放 `modules/<module>/`。
3. 组件复用：导航、卡片、按钮、弹窗、搜索、Loading、刷新、空态优先复用 `components/` 下的 `Global*` / `Feat*`。
4. 状态语义：controller 至少区分首屏请求、操作请求、下拉刷新、上拉分页、静默刷新。
5. 验证范围：首屏成功、首屏失败、成功空数据、下拉刷新、分页失败、返回刷新、页面销毁都要覆盖。

不要为了“以后可能需要”提前引入完整 Clean Architecture、接口层自动 Loading、全局请求队列或复杂策略枚举。

## 3. Figma 与 UI 约定

- Figma 链接可能选中背景或子节点；如果只拿到 `Background`、`Instance` 等局部信息，先用父级 metadata 和截图确认完整页面。
- UI 已提供本地资源时优先使用本地资源；新增资源目录必须同步声明到 `flutter_shared/pubspec.yaml`。
- 多倍图统一走 `AssetDpr.pngPath(...)`。
- 全局组件与关键 UI 尺寸冲突时，不为单页修改全局组件；优先在页面 `widgets/` 内做局部 wrapper，确认复用后再上提。
- Figma 出现多状态差异时，先回查原生逻辑和 runtime，例如国内版、国际版、权限、语言分支。
- 原生参考页与 Flutter 已有交互冲突时，优先对齐接口、字段、权限、词条和状态流，不默认照搬跳转方式。
- 裸色值要收敛到 `theme/`、`AppThemeTokens`、`AppDarkGlassTheme` 或对应全局组件默认值。
- **间距禁止硬编码**：所有 `SizedBox(height/width)`、`EdgeInsets`、`BorderRadius.circular`、`spacing`/`runSpacing` 中的间距值，必须使用 `AppFigmaSpacing.sXX`（位于 `theme/tokens/figma_spacing.dart`，通过 `theme/tokens/figma_tokens.dart` 导出）。禁止出现裸数字 2/4/8/12/16/20/24/32/48。不在 token 集合内的值（如 6、10、14、44）可保留裸数字，但应评估是否需要扩展 token。
- 每个页面根节点、关键按钮、关键输入框添加测试 ID，统一使用 `testing/app_test_id.dart`。

## 4. 原生迁移底线

迁移页面的底线是：**功能 100% 还原，UI / 交互 Flutter 化**。

实现前必须盘点：

- 原生页面、controller/viewModel/model。
- 成功页、弹窗、ActionSheet、Toast、确认框。
- 通知刷新链路、返回刷新链路、页面销毁链路。
- 接口地址、参数名、特殊错误码、上传/保存、成功降级。

核对清单：

- 字段不能漏：展示字段、空值兜底、派生文案、隐藏条件、只读/可编辑状态。
- 分支不能漏：国内版/国际版、语言切换、权限、角色、组织类型、禁用状态、是否有上级/负责人。
- 接口不能漏：请求地址、参数名、特殊错误码、上传/保存、返回刷新、成功降级。
- 接口 path 必须对齐原生 `URL(@"/xxx")` 的业务路径，不自行补 `/api-temp`、`/api` 等网关前缀；签名层剥前缀只影响签名串，不改变真实请求 URL。
- 接口参数必须逐项对齐原生 ViewModel：HTTP 方法、参数名、枚举值、请求体 key、响应 `data` 结构都要核对，不能只看接口能否返回。
- 操作不能漏：导航按钮、更多菜单、底部按钮、确认弹窗、成功页、Toast、输入校验、选择器、ActionSheet。
- 国际化不能漏：所有文案优先使用已有词条；时区等业务展示必须根据当前语言/接口语言切换。
- UI 可以升级：样式、布局、弹层、列表、按钮可以复用 Flutter 已沉淀组件，但不能删除原生已有业务能力。

需求方负责最终验收，不负责帮开发逐项核对。原生代码能查到的功能、字段、分支和交互，都必须由开发侧主动迁移完整。

## 5. 页面 Loading 约定

`GlobalPageLoading` 是页面级阻塞 Loading，只能由页面/controller 的请求语义驱动。不要放到 `net/ApiClient` 或具体 `modules/*_api.dart` 内默认自动触发。

新增页面默认用 `GlobalPageRequestHost` 组合页面 Loading、返回刷新和前台刷新策略，不在页面内直接拼 Overlay。

| 场景 | 是否显示 `GlobalPageLoading` | 处理方式 |
|---|---|---|
| 首屏接口请求，页面还没有可用数据 | 是 | controller 暴露 `pageLoading` 或 `loading`；成功和失败都必须关闭 |
| 保存、提交、删除、忽略、关联等用户主动操作 | 是 | controller 暴露 `actionLoading` / `saving` |
| 从子页面或原生页面返回后的刷新 | 是 | `GlobalPageRequestHost` 默认展示全局 Loading；接口请求仍调用 `showLoading: false` 保留旧数据 |
| App 回到前台刷新 | 否 | 只有有旧数据且业务需要时开启，并通过 `canResumeRefresh` 保护 |
| 下拉刷新 | 默认否 | 使用 `GlobalRefreshableScrollView`，维护 `refreshing` 或传 `showLoading: false` |
| 上拉分页 | 默认否 | 使用 `PagedLoadMoreListener` / footer 状态，维护 `loadingMore` |
| 权限补充、缓存、本地历史、后台预取 | 否 | 作为 `silent` 请求处理 |

实现要求：

- Loading 表示“请求进行中”，不是“请求未成功”；请求失败时必须关闭 Loading。
- 多种请求必须区分 `pageLoading`、`actionLoading`、`refreshing`、`loadingMore`、`silent`。
- 首屏成功返回空数组后关闭 Loading，并展示 `GlobalEmptyState`。
- 错误态和空态要拆开：请求失败展示错误页、错误卡片、Toast 或重试；请求成功但为空才展示空态。
- 下拉刷新和分页默认不触发全局 Loading。
- 返回刷新默认由 `GlobalPageRequestHost` 展示全局 Loading；前台刷新默认静默，失败只记录错误或轻提示，不能把已成功内容替换成空态。
- 页面销毁时必须兜底关闭自己打开的 Loading，避免 FlutterBoost 返回后 Overlay 残留。
- 业务页面统一 import 全局组件目录入口，不 import `src/`。

```dart
// 作用：统一绑定页面级 Loading 和返回刷新；边界：不负责接口请求；潜在坑点：globalLoadingVisible 不能包含刷新和分页。
GlobalPageRequestHost(
  listenable: controller,
  globalLoadingVisible: () =>
      controller.pageLoading || controller.actionLoading,
  refreshOnResume: true,
  refreshOnAppResume: true,
  showLoadingOnResumeRefresh: true,
  canResumeRefresh: () => controller.hasContent,
  onResumeRefresh: () => controller.loadFirstPage(showLoading: false),
  child: page,
)
```

```dart
// 作用：区分请求来源的 UI 策略；边界：只描述页面展示意图；潜在坑点：pullRefresh 和 loadMore 不能触发全局 Loading。
enum GlobalPageRequestSource {
  initial,
  resume,
  pullRefresh,
  loadMore,
  action,
  silent,
}
```

当前不要顺手新增 `GlobalLoadingPolicy`、不要全量迁移 `showLoading`、不要改接口层 Loading 策略。等页面数量和真实差异足够明显，再局部升级。

Flutter 内部 `Navigator.push` 子页面返回自动刷新，需要宿主把 `globalPageRequestRouteObserver` 挂到 `MaterialApp.navigatorObservers`。`flutter_boost` 主入口、原生生命周期和路由配置属于核心配置，改动前必须先给 diff 预览并确认。

## 6. 推荐目录结构

通用结构：

```text
flutter_shared/lib/
├── pages/
│   └── <module>/
│       └── <page>/
│           ├── <page>_controller.dart
│           ├── <page>_page.dart
│           ├── <page>_route_params.dart
│           └── widgets/
├── modules/
│   └── <module>/
│       ├── <module>.dart
│       ├── <module>_api.dart
│       ├── <module>_models.dart
│       ├── <module>_permissions.dart
│       └── <module>_mappers.dart
└── net/
    ├── net.dart
    ├── net_client.dart
    ├── net_response.dart
    └── net_signature.dart
```

模块入口文件用于降低 import 成本：

```dart
// 作用：统一导出业务模块能力；边界：只导出模块公开 API；潜在坑点：不要导出页面私有实现。
export '<module>_api.dart';
export '<module>_models.dart';
export '<module>_permissions.dart';
```

推荐依赖方向：

```text
pages -> modules -> net / utils / host
```

含义：

- `pages` 可以依赖 `modules`。
- `modules` 不允许反向依赖 `pages`。
- `modules` 可以依赖 `net`、`utils`、必要的 `host` 抽象。
- `net` 不知道任何业务模块。

## 7. 路由与导航边界

### 正式入口

所有可被原生宿主直接打开的 Flutter 页面，都必须登记到：

```text
flutter_shared/lib/navigation/route_names.dart
flutter_shared/lib/navigation/route_registry.dart
```

`ShellRouteRegistry` 只能转发 shared registry，不维护第二份页面列表。

### 同容器内部子流程

以下类型通常属于 Flutter 内部子栈：

- 列表页打开搜索页。
- 列表页打开详情页或选择器。
- 创建、编辑、成功页等同一业务流程内页面。

内部子流程必须满足：

- 不依赖原生容器创建新 FlutterBoost 页面。
- 不承担生产 routeName 契约。
- 返回行为只影响当前 Flutter 容器内部栈。
- 如要升级为正式入口，先补 route descriptor，再评估 FlutterBoost 返回栈风险。

### 禁止混用

不要在新增页面里直接复制 `MaterialPageRoute` 作为默认跳转方式。新增页面先判断是“正式 FlutterBoost 页面”还是“同容器子流程”，再决定接入 `route_registry` 还是内部 `Navigator`。

## 8. 各层职责

### `pages/<module>/*`

适合放：

- `xxx_page.dart`
- `xxx_controller.dart`
- `xxx_route_params.dart`
- 页面私有 `widgets/`
- 页面私有状态转换

不适合放：

- 多页面共享 models
- 多页面共享 api
- 多页面共享 permissions / policies
- 多页面共享 mappers

### `modules/<module>/*`

适合放：

- `<module>.dart`：模块统一导出入口。
- `<module>_api.dart`：业务接口封装。
- `<module>_models.dart`：业务模型 / types。
- `<module>_permissions.dart`：权限和业务规则。
- `<module>_mappers.dart`：DTO 到 model 转换。
- `<module>_constants.dart`：业务常量。

### `net/*`

适合放：

- `ApiClient`
- 通用 get/post/request 能力
- response wrapper
- signature/header/token/baseUrl 处理
- `ApiNetworkException`：统一封装底层网络异常，`toString()` 返回空字符串

不适合放具体业务接口，例如 `getLowOrg`、`orgUserList`、`findOrgByCode`。这些应该放在 `modules/<module>/<module>_api.dart`。

## 9. 错误处理约定

网络错误由 net 层统一拦截，业务层不感知底层异常细节：

1. `ApiClient` 捕获底层网络异常，统一转为 `ApiNetworkException`。
2. 业务异常类的 `toString()` 直接返回服务端用户可读消息。
3. Controller 层直接 `error.toString()`，不额外套错误转换工具。
4. UI 层展示规则：
   - `errorMessage` 非空且有内容：展示该消息。
   - `errorMessage` 为空字符串：使用 l10n 兜底，例如 `v2_net_error_msg`。
5. 错误提示方式优先使用 `GlobalToastType.error`。
6. 无数据 + 错误时，展示 `GlobalEmptyState` + 重试按钮。

新增业务模块的异常类必须覆写 `toString()` 返回用户可读消息，禁止暴露技术细节。

## 10. 上提判断标准

### 留在页面目录

只服务单个页面的文件留在：

```text
pages/<module>/<page>/
```

例如页面 controller、route params、页面私有 widgets、页面私有状态转换。

### 提升到模块目录

被同一业务域多个页面复用，或明显属于该业务域共享能力的文件，放到：

```text
modules/<module>/
```

例如 models、api、permissions、mappers、business rules。

### 提升到全局组件目录

跨多个业务模块复用的 UI 组件才放到：

```text
components/
```

不要因为“可能以后会复用”就提前全局化。页面 `widgets/` 下的弹窗、选择器等交互组件一旦被第二个页面 import，必须上提到 `components/` 或扩展已有全局组件语义 API。

## 11. 不建议的方案

### `pages/<module>/domain`

不建议作为当前基线。

原因：

- 会让 `pages` 同时承担页面层和业务共享层。
- 后续其他业务模块容易照抄，导致 `pages` 越来越重。
- 未来如果要抽到 `modules`，还会再搬一次。

### 完整 `data/domain/presentation` 分层

当前也不建议作为默认模板。

原因：

- 当前文件量还没大到需要完整 Clean Architecture 分层。
- 会增加理解成本。
- 会拖慢批量迁移速度。

后续如果某个业务模块明显膨胀，再在该模块内部局部升级即可。

## 12. 多业务类型共享页面模式

当多个业务场景 UI 结构高度相似（如确认订单页兼容流量充值和延保），优先用一个页面 + 枚举区分业务类型，而非复制两个页面：

- 在 `modules/<module>/<module>_models.dart` 中定义业务类型枚举（如 `OrderBizType`）。
- Controller 通过枚举走不同的接口调用和校验分支，UI 层通过枚举控制差异化展示。
- 路由参数中携带业务类型，上游页面传入即可。

判断标准：UI 结构相同、字段差异可通过条件控制、不超过 3 处核心分支。超过时拆为独立页面。

## 13. 业务接口异常与错误码

业务接口层（`modules/<module>/<module>_api.dart`）的异常处理模式：

- 网络层异常继续使用 `ApiNetworkException`（无用户可读消息）。
- 业务创建/提交类接口如果需要携带后端错误码，定义模块级异常类（如 `OrderCreateException`），包含 `code` 和 `message` 字段，`toString()` 返回用户可读消息。
- Controller 层通过 `catch` 区分异常类型，将错误码传递给 UI 层做特殊处理（如特定错误码映射到特定国际化词条）。

## 14. 验收清单

开发或迁移完成后至少确认：

- shell 能打开页面。
- 正式 route 参数解析正确。
- 首屏成功、失败、空态都有表现。
- 用户操作 Loading 和页面 Loading 不互相污染。
- 下拉刷新、分页、返回刷新逻辑正确。
- 页面销毁后无 Overlay、listener、controller 残留。
- 国际化词条和测试 ID 补齐。
- 浅色/深色、国内/国际版、多语言不破版。
- `dart analyze` / `flutter analyze` / 相关测试按范围通过。

如果验证无法完成，必须说明原因和剩余风险。

## 15. 迁移页面前置方案文档

迁移原生页面时，必须先产出方案文档再动手写代码。流程如下：

1. **获取 Figma 所有节点数据**：调用 `get_design_context` + `get_screenshot` 获取目标页面的完整设计上下文和截图，掌握 UI 全貌（包括所有变体、状态、子节点）。
2. **通读 iOS 原生代码**：完整阅读原生 Controller、ViewModel、Model、Cell/View，梳理全部业务逻辑、接口、状态、交互和分支。
3. **撰写方案文档**：将分析结果写入 `/flutter-shell-app/docs/pages/<页面名字>.md`，文件名使用中文页面名。文档必须包含：
   - 文件结构规划（pages / modules / widgets 分层）
   - 复用的现有全局组件清单及用法
   - 需要新增的页面私有组件（含完整视觉规格：颜色 token、字号、间距、圆角、阴影）
   - 模块层设计（枚举、模型、API 接口签名）
   - Controller 状态设计和 Loading 策略
   - 页面结构伪代码
   - 业务逻辑迁移核对清单（接口、字段、状态映射、交互操作、刷新链路逐条列出）
   - 主题 Token 使用映射表（每个 UI 元素对应的 AppThemeTokens 字段）
   - 路由与跳转方案
   - 国际化词条清单
   - 风险点与注意事项
4. **100% 对齐原则**：
   - UI 100% 对齐 Figma 暗黑设计稿，颜色、字号、间距、圆角、阴影不允许凭感觉写，必须从 Figma 节点数据提取。
   - 业务逻辑 100% 对齐 iOS 原生实现，字段、状态、分支、接口、交互不允许遗漏，原生代码能查到的功能必须主动迁移完整。
5. **方案文档完成后再开始编码**，编码过程中持续对照方案文档核对产出。
