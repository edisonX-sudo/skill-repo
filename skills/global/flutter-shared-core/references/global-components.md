# 全局组件规范执行版

> 本文件是 Skill 内部 reference，用于新增、复用和改造 `flutter_shared/lib/components/` 下的全局组件。内容保留组件目录、命名、主题 token、核心组件职责、引用约束和禁止项，不作为历史改造记录。

## 1. 核心结论

全局组件统一按“独立目录 + 同名入口文件”组织：

```text
flutter_shared/lib/components/
  global_button/
    global_button.dart
    开发文档.md
    组件功能文档.md
  global_dialog/
    global_dialog.dart
    开发文档.md
    组件功能文档.md
  global_action_sheet/
    global_action_sheet.dart
    开发文档.md
    组件功能文档.md
    src/
      global_action_sheet_base.dart
      global_action_sheet_content.dart
  global_toast/
    global_toast.dart
    开发文档.md
    组件功能文档.md
  global_navigation_bar/
    global_navigation_bar.dart
    开发文档.md
    组件功能文档.md
    src/
      global_navigation_action_menu.dart
```

后续新增组件默认使用这套结构和边界，不做第二套入口、第二套壳、第二套同类样式。

## 2. 适用目标

全局组件只承载跨业务、跨页面复用的基础 UI 能力。业务页面可以组合全局组件，但不要在业务目录里复制同类容器、按钮、弹窗、底部弹窗、Toast、搜索框、导航栏、Loading 或空态。

新增页面必须优先复用现有 `Global*` / `Feat*` 组件。确需扩展时，优先扩展语义 API，不在页面内临时拼视觉。

## 3. 命名与目录约束

- 文件名使用 `snake_case.dart`，类名使用 `PascalCase`。
- 全局组件使用独立文件夹，入口文件与目录同名，例如 `global_dialog/global_dialog.dart`。
- 公共入口固定为 `components/<component_name>/<component_name>.dart`。
- 禁止新增或保留 `components/global_dialog.dart` 这类顶层兼容导出文件。
- 组件私有实现统一放在当前目录的 `src/` 下，只能由同组件内部引用。
- 业务页面禁止 import 组件目录下的 `src/` 文件。
- 单组件目录只承载一个主职责；如果一个目录同时承载 dialog、picker、card 等独立能力，应拆成多个组件目录。
- 每个全局组件目录维护两份文档：`开发文档.md` 和 `组件功能文档.md`。
- 跨业务基础组件使用 `Global` 前缀，例如 `GlobalCard`、`GlobalButton`、`GlobalDialog`、`GlobalSearchInput`、`GlobalNavigationBar`。
- Feat 视觉体系专用组件保留 `Feat` 前缀，例如 `FeatDarkBackground`、`FeatGlassCard`。
- 页面私有组件放在页面自己的 `widgets/` 目录，使用业务前缀；一旦两个以上业务页面复用，应上提到 `components/` 并改为 `Global` 或 `Feat` 前缀。

## 4. 主题与 Figma Token

- 全局组件默认从 `Theme.of(context)` 或 `ThemeExtension` 读取颜色，不直接硬编码业务色。
- 语义色统一从 `AppThemeTokens.of(context)` 读取，不在页面散落 `Color(0x...)`。
- 与主题无关的尺寸、圆角、字体、固定 Figma 值优先从 `AppFigma*` 生成 token 读取。
- 自定义主题色链路：`AppFigmaColorModes` → `AppThemeTokens.light/dark` → `ThemeData.extensions` → `AppThemeTokens.of(context)`。
- 新增自定义主题色前，先判断它是跨主题语义色还是固定设计常量。跨主题语义色进 Figma Variables 和 `AppThemeTokens`；固定尺寸、圆角、字体不进 `ThemeExtension`。
- 卡片背景优先读取 `theme.cardTheme.color ?? theme.cardColor`。
- 页面背景优先使用 `FeatDarkBackground` 或主题背景，不在页面根节点重复写背景图、渐变或暗色底。
- 边框、分割线、文本色优先使用主题、`AppThemeTokens` 或对应全局组件默认值。
- 玻璃二级控件通过 `AppDarkGlassTheme.solisLight/solisDark` 注入；全局组件只读 `AppDarkGlassTheme.of(context)`，不要在页面复制玻璃颜色、描边和阴影。

当前 `AppThemeTokens` 关键语义：

| 分类 | 用途 |
|---|---|
| `Brand/*` | 主按钮、选中态、链接态、品牌强调色 |
| `Global/*` | 全局灰阶、白色、透明黑 |
| `Surface/*` | 页面、卡片、弹窗、分割线、按钮底色 |
| `Text/*` | 文本层级 |
| `Status/*` | 状态、告警等级、标签语义色 |
| `Power/*` | 图表/指标展示色，只在 UI 层消费 |

## 5. 抽象原则

- 先抽“完整复用单元”，再抽“视觉碎片”。如果设计稿复用的是 `Card + Cell`、`Sheet + Header + Buttons`，组件边界必须覆盖完整复用单元。
- 全局组件 API 优先表达业务语义，例如 `selected`、`showArrow`、`tone`、`rows`、`buttons`。
- 改全局组件前先判断是“补特殊场景”还是“重定义默认语义”。**默认语义已有线上调用时，优先保持不变**，通过新增变体、语义参数或 wrapper 承接特殊页面；只有确认全量调用都应一起变化时，才允许改默认行为。
- 不要把 `padding`、`fontSize`、`borderColor` 这类样式参数直接暴露给业务页面。
- 业务页面只负责数据、权限、文案、跳转和回调，不负责重复拼装全局样式。
- 发现两个页面复制同一段布局、交互或视觉壳时，优先判断是否应升级为全局组件。
- 一个变体只在单一业务出现且没有复用迹象时，允许业务目录保留薄 wrapper；wrapper 只能做数据适配和流程组合，不能重写公共样式。
- 新增全局组件前，必须先确认现有 `Global*` / `Feat*` 是否能通过扩展语义 API 覆盖；只有职责明显不同，才新增新组件。

## 6. Figma 维度约束

- 只开放有真实设计依据的维度，不按对称美感补字段。
- 某个状态在 Figma 中没有对应变体时，不为了统一性强行补公共字段。
- 某些状态彼此互斥时，组件内部约束，不能同时暴露给业务页。
- 只有部分变体存在前置或后置 icon 时，只在对应变体开放该能力。

示例：

- `selected` 与 `greyText` 互斥时，必须在组件内部处理。
- 某个按钮变体没有 Disable 变体，不额外暴露 `enabled` 开关。
- 某个按钮只有 trailing icon 的真实设计，不在其他变体里补齐同名能力。

## 7. 组件职责

### GlobalCard

`GlobalCard` 是普通内容卡片，默认对齐原生卡片容器：

```dart
// 作用：承载普通内容卡片；边界：不负责业务状态；潜在坑点：不要再包一层装饰卡片。
GlobalCard(
  padding: const EdgeInsets.all(12),
  child: Column(children: rows),
)
```

适用：信息卡片、表单卡片、列表卡片、错误/加载卡片。

禁止：

- 新增页面私有 `_buildCard` / `MineOrgCard` 复制同一套样式。
- 在 `GlobalCard` 外再包一层装饰性卡片。
- 把毛玻璃、复杂阴影、业务按钮状态塞进 `GlobalCard`。

### GlobalDetailCard

`GlobalDetailCard` 是详情页信息卡片，必须是数据驱动组件。业务页面只传标题、字段、值和业务回调，不维护行样式、左右布局、行高、右箭头、点击态、头像、徽标等 UI 细节。

```dart
// 作用：声明详情行数据；边界：组件内部负责行样式；潜在坑点：业务页不要传自定义 Row 绕过统一样式。
GlobalDetailCard(
  title: title,
  rows: [
    GlobalDetailCardRow(
      label: label,
      value: value,
      onTap: onTap,
      showArrow: true,
    ),
  ],
)
```

适用：告警详情、组织资料、设备详情、用户资料等“左 label + 右 value / icon / arrow / badge”的详情信息卡片。

强制要求：

- 业务页面只传 `GlobalDetailCardRow` 数据，不直接写 `Row`、`Text`、`Padding`、`InkWell`、`Icon`、`Image.network` 拼详情行。
- 详情行右对齐、宽度撑满、单行省略、长文本上下布局、点击态、箭头颜色、编辑图标、头像占位和 badge 样式统一收口在组件内。
- 如有新视觉能力，先给 `GlobalDetailCardRow` 增加语义字段，例如 `badge`、`avatarUrl`、`valueTone`。
- 模型字段缺失时不要在 UI 组件内编造数据，应补齐模型解析或明确降级展示。

### FeatGlassCard

`FeatGlassCard` 是早期通用毛玻璃卡片，保留兼容但不作为新增代码首选。

新增代码选择：

- 全局弹窗、导航栏菜单、overlay：使用 `GlobalLiquidGlassSurface`。
- 深色二级控件、搜索框、按钮外壳、紧凑玻璃控件：使用 `FeatDarkGlassSurface` 或已封装组件。
- 普通内容卡片：使用 `GlobalCard`。
- 详情信息卡片：使用 `GlobalDetailCard`。

禁止把 `FeatGlassCard` 当作万能容器继续扩散。

### GlobalLiquidGlassSurface

`GlobalLiquidGlassSurface` 是全局浮层玻璃底座，主要承接 `GlobalDialog`、`GlobalNavigationBar.showActionMenu` 等低频 overlay。

使用原则：

- 只用于低频 overlay，不用于长列表 item。
- 默认参数来自 `GlobalLiquidGlassDefaults`，业务页面不要随意覆盖 fill、blur、shadow。
- 需要对齐新 iOS 玻璃 token 时，先更新默认 token，再让调用方自然继承。

### GlobalActionSheet

`GlobalActionSheet` 是全局底部弹窗组件族，承接 Figma `ActionSheet_*` 系列。

结构边界：

- `src/global_action_sheet_base.dart`：底座能力，包括自定义 `PopupRoute`、遮罩、键盘避让、路由卸载等待、液态玻璃壳、最大高度、安全区。
- `src/global_action_sheet_content.dart`：业务内容能力，包括标题、关闭按钮、列表、按钮区、选中标识。
- `global_action_sheet.dart`：公共入口、导出和 `showGlobalActionSheet` 快捷方法。

```dart
// 作用：展示统一底部弹窗；边界：业务只传内容和动作；潜在坑点：不要在页面重写 showModalBottomSheet。
await showGlobalActionSheet<MyType>(
  context: context,
  builder: (sheetContext) => GlobalActionSheet(
    title: title,
    child: GlobalActionSheetList<MyType>(
      items: items,
      onSelected: (item) => Navigator.of(sheetContext).pop(item.value),
    ),
    buttons: [
      GlobalActionSheetButton(
        text: confirmText,
        onPressed: onConfirm,
      ),
    ],
  ),
)
```

使用原则：

- 业务页面只传数据模型和动作，不手写 `showModalBottomSheet + Column + Container`。
- 底座层禁止接收业务字段、列表数据、按钮数据；业务层禁止重新实现 route、键盘避让、玻璃壳和遮罩。
- 业务专属流程保留在业务目录，用 `GlobalActionSheet`、`GlobalActionSheetList`、`GlobalActionSheetButton` 组合。
- 新增底部弹窗变体时先判断是“底座能力”还是“业务内容能力”。
- 禁止把未落地业务的 block 预先塞进入口文件。

### GlobalToast

`GlobalToast` 是全局轻提示组件族，承接 `Common`、`Loading`、`Success`、`Error` 和 `Horizontal`、`Vertical`、`Square` 变体。

```dart
// 作用：展示全局轻提示；边界：不承载确认交互；潜在坑点：loading 持续展示时必须手动关闭。
showGlobalToast(
  context: context,
  message: message,
  type: GlobalToastType.success,
)
```

适用：表单校验、操作成功、接口失败、加载中等不需要用户确认的轻量反馈。

使用原则：

- 业务页面只传文案、状态语义和必要展示时长，不手写 `OverlayEntry`、`SnackBar`、玻璃背景和状态 icon。
- loading 需要手动关闭时，传 `duration: Duration.zero`，业务流程结束后调用 `hideGlobalToast()`。
- 禁止为页面差异暴露颜色、padding、fontSize、圆角等样式参数；确有新形态时先扩 `GlobalToastType` 或 `GlobalToastLayout`。

### FeatDarkGlassSurface

`FeatDarkGlassSurface` 是深色二级控件玻璃底座，依赖 `AppDarkGlassTheme`。

适用：搜索框、二级按钮、轻量信息容器。

使用原则：

- 列表高频场景优先关闭 `showBackdropBlur`。
- 不在页面里手写同类 `BackdropFilter + CustomPainter`。
- 新增玻璃参数先进入 `AppDarkGlassTheme`，不要散落到页面。

### GlobalBreadcrumb

`GlobalBreadcrumb<T>` 是横向滚动面包屑，只负责层级展示、箭头分隔和末级高亮。

```dart
// 作用：展示层级路径；边界：只管路径 UI；潜在坑点：业务 wrapper 只能做模型适配。
GlobalBreadcrumb<MyNode>(
  items: levels,
  labelBuilder: (node) => node.name,
)
```

适用：组织、设备、区域等跨页面层级路径。

业务目录可以保留薄 wrapper，例如 `MineOrgBreadcrumb`，只做模型适配和 token 注入，不复制布局实现。

### GlobalNavigationBar

`GlobalNavigationBar` 是混合栈页面的通用导航栏，默认对齐原生 `FeatCustomNavigationView` 的返回按钮、标题居中、右侧操作区样式。

```dart
// 作用：展示统一导航栏；边界：页面只传业务动作；潜在坑点：右上角菜单不要在业务页私有实现。
GlobalNavigationBar(
  title: title,
  onBack: () => Navigator.of(context).maybePop(),
  rightItems: [
    GlobalNavBarButtons.info(onTap: onInfo),
    GlobalNavBarButtons.spacing(),
    GlobalNavBarButtons.more(onTap: onMore),
  ],
)
```

右上角通用动作菜单使用 `GlobalNavigationBar.showActionMenu`，默认按操作项内容自动撑开，最大宽度 320pt；内容总宽不超过 320pt 时完整展示，超过 320pt 后长文案单行省略。

```dart
// 作用：展示导航栏右上角动作菜单；边界：只传动作列表；潜在坑点：不要在页面自定义同类弹层。
final selected = await GlobalNavigationBar.showActionMenu<MyAction>(
  context: context,
  actions: [
    GlobalNavigationMenuAction<MyAction>(
      title: title,
      value: action,
      iconBuilder: (_, color) => icon,
    ),
  ],
);
```

使用原则：

- 页面只维护业务动作和确认逻辑，不复制弹层、毛玻璃、定位、分割线和文字溢出处理。
- 默认菜单按内容撑开，仅受 320pt 最大宽度约束；除非设计稿明确调整，不要在业务页面自定义宽度。
- 旧 `FeatNavigationBar` 命名只作为兼容入口，新代码使用 `GlobalNavigationBar`、`GlobalRoundIconButton`、`GlobalNavBarButtons`。

### 列表分页刷新体系

所有列表页必须使用以下全局组件实现下拉刷新和分页加载，禁止手写 `RefreshIndicator`、`ScrollEndNotification` 判断或自定义加载指示器。

```dart
// 完整接入示例
GlobalRefreshableScrollView(
  onRefresh: () => controller.loadFirstPage(showLoading: false),
  childBuilder: (scrollController) => PagedLoadMoreListener(
    loadState: controller.loadState,
    loading: controller.loading,
    triggerOffset: pagedLoadMoreDefaultTriggerOffset,
    onLoadMore: controller.loadMore,
    child: ListView(
      controller: scrollController,
      physics: const BouncingScrollPhysics(
        parent: AlwaysScrollableScrollPhysics(),
      ),
      children: [
        ...items,
        PagedListFooter(
          loadState: controller.loadState,
          loading: controller.loadingMore,
          errorMessage: errorMessage,
          onLoadMore: controller.loadMore,
          loadMoreLabel: l10n.tr('v2_inverter_details_more'),
          noMoreDataLabel: l10n.tr('v2_no_more_msg'),
          retryLabel: l10n.tr('v2_retry'),
        ),
      ],
    ),
  ),
)
```

组件职责：

| 组件 | 路径 | 职责 |
|---|---|---|
| `GlobalRefreshableScrollView` | `components/global_refresh_header/` | 下拉刷新容器，Lottie 动画对齐 iOS 原生 |
| `PagedLoadMoreListener` | `pagination/paged_load_more_listener.dart` | 上拉加载监听，含节流、方向判断、短列表兜底 |
| `PagedListFooter` | `pagination/paged_list_footer.dart` | 底部状态（Lottie 加载中 / 没有更多 / 重试） |
| `PagedLoadState` | `pagination/paged_load_state.dart` | 分页状态枚举和 `computePagedLoadState` 计算函数 |

Controller 必须暴露 `PagedLoadState loadState` 字段，使用 `computePagedLoadState()` 在请求成功后计算状态。

禁止：

- 使用 `RefreshIndicator` 替代 `GlobalRefreshableScrollView`。
- 手写 `NotificationListener<ScrollNotification>` 判断滚动到底。
- 自定义 `CircularProgressIndicator` 作为加载更多指示器。

## 8. 引用约束

- `flutter_shared` 内业务页面通过相对路径引用目录入口，例如 `../../../components/global_dialog/global_dialog.dart`。
- 宿主工程通过 package import 引用目录入口，例如 `package:flutter_shared/components/global_button/global_button.dart`。
- 禁止引用 `components/<name>.dart` 顶层文件。
- 禁止业务页面引用任何组件目录下的 `src/` 文件。
- 使用全局组件前必须确认需求边界：如果要求“引用全局组件后只填数据”，组件 API 必须数据驱动，不能让业务页面继续维护样式和交互。
- 新增或改造全局组件时，先对照至少两个调用页面，确认组件覆盖完整业务语义，而不是只抽一层外壳。
- 如果两个页面使用同一个全局组件但视觉不一致，优先调整全局组件 API 和内部实现，而不是在业务页面打补丁。
- 全局组件超过 300 行且承载多个职责时，下一次功能变更优先拆分内部私有组件或私有 route / painter 文件。
- 新增裸 `Color(0x...)`、`Colors.white`、固定字体或固定间距前，先确认是否已有 token 或组件默认值可以表达。

新增全局组件前先搜索：

```bash
rg -n "class Global|class Feat" flutter_shared/lib/components
```

## 9. Figma 落地约束

- 设计稿里多个节点属于同一组件族时，先抽共享壳，再抽变体内容。
- 复用 Figma token 时，优先落到 `AppThemeTokens`、`AppDarkGlassTheme` 或对应组件 defaults。
- 设计稿里的 title、row、button、divider、safe area 等重复结构，要在组件内统一。
- 新增 Figma 变体前先判断是现有组件的语义扩展、现有组件的组合使用，还是职责不同的新组件。
- 只有职责不同的新组件才允许新增独立组件目录。

## 10. 变更检查

新增或调整全局组件后必须完成：

1. 搜索现有组件，确认不是重复造轮子。
2. 明确组件边界，确认调用方只传数据和动作，不传重复样式。
3. 按目录入口规则新增文件，并同步改完所有 import。
4. 如果改动来自 Figma，至少确认一个真实业务页面完成接入。
5. 补充或更新组件测试；涉及公共壳、导航、弹窗时必须有 widget test。
6. 执行格式化、分析和相关测试。

```bash
dart format <changed dart files>
dart analyze <changed dart files>
flutter test <related widget tests>
```

涉及视觉基础组件时，至少确认：

- `flutter_shared/lib/pages/alarm/alarm_detail`
- `flutter_shared/lib/pages/mine_org`

如果改动影响：

- 共享玻璃底座：同时检查 `GlobalDialog`、`GlobalNavigationBar.showActionMenu`、`GlobalActionSheet`。
- 按钮体系：同时检查 `GlobalButton` 直接调用方和依赖按钮的复合组件。
- 目录结构：同时检查 `flutter_shared` 内相对 import、宿主工程 package import、测试 import。

## 11. 禁止项

- 禁止新增顶层兼容导出文件。
- 禁止业务页面 import 组件 `src/`。
- 禁止在业务页面复制全局组件已有的壳、divider、button row、row cell、glass surface。
- 禁止为了“灵活”直接暴露任意 `Widget child`、`builder`、`Color`、`EdgeInsets` 逃生口，除非组件职责本身就是容器类组件。
- 禁止把页面特有状态管理、接口请求、权限判断塞进全局组件。
- 禁止把一次性业务命名写进全局组件，例如 `MineOrg*`、`Alarm*`。
- 禁止新增未接入真实页面、未跑 analyzer、未补最小验证的全局组件。

## 12. AppThemeTokens 字段速查

生成代码时必须使用下表中的精确字段名，不要猜测或缩写。

| 分类 | 字段名 | 用途 |
|---|---|---|
| Brand | `brandPrimary` | 品牌主色、选中态、链接态 |
| Brand | `brandPrimaryAlpha10` | 品牌主色 10% 透明度背景（替代 `brandPrimary.withOpacity(0.1)`） |
| Global | `globalWhite` | 全局白色 |
| Global | `globalGrey20` | 灰阶 20% |
| Global | `globalGrey40` | 灰阶 40% |
| Global | `globalGrey60` | 灰阶 60% |
| Global | `globalBlackAlpha20` | 黑色 20% 透明度 |
| Surface | `surfaceScaffold` | 页面底色 |
| Surface | `surfaceCardFill` | 卡片/容器填充色 |
| Surface | `surfaceFill` | 通用填充色 |
| Surface | `surfaceCardStroke` | 卡片/容器描边色 |
| Surface | `surfaceAppBar` | 导航栏底色 |
| Surface | `surfaceDivider` | 分割线色 |
| Surface | `surfaceDialogFill` | 弹窗填充色 |
| Surface | `surfaceButtonSecondaryFill` | 次按钮/标签底色 |
| Surface | `surfaceButtonTertiaryFill` | 三级按钮/禁用底色 |
| Text | `textPrimary` | 主文本色 |
| Text | `textSecondary` | 次文本色 |
| Text | `textHint` | 提示/占位文本色 |
| Text | `textDisabled` | 禁用文本色 |
| Status | `statusSuccess` | 成功色 |
| Status | `statusWarning` | 警告色 |
| Status | `statusAlert` | 告警/错误色 |
| Status | `statusInfo` | 信息色 |
| Status | `statusAlarmCritical` / `statusAlarmCriticalBg` | 严重告警前景/背景 |
| Status | `statusAlarmMajor` / `statusAlarmMajorBg` | 重要告警前景/背景 |
| Status | `statusAlarmMinor` / `statusAlarmMinorBg` | 次要告警前景/背景 |
| Power | `powerPv` | 光伏指标色 |
| Power | `powerBatteryDischarge` | 电池放电指标色 |
| Effect | `buttonFxPrimary` | 主按钮效果（EffectSpec） |
| Effect | `buttonFxSecondary` | 次按钮效果 |
| Effect | `buttonFxSecondaryOrange` | 橙色次按钮效果 |
| Effect | `cardFxGlobalCard` | 卡片效果 |

**易错映射**（禁止使用左侧名称）：

| 错误名称 | 正确名称 |
|---|---|
| `surfacePrimary` | `surfaceCardFill` |
| `surfaceStroke` | `surfaceCardStroke` |
| `surfaceSecondary` | `surfaceButtonSecondaryFill` |
| `surfaceTertiary` | `surfaceButtonTertiaryFill` |

**透明度处理**：优先使用预设 token（如 `brandPrimaryAlpha10`、`globalBlackAlpha20`），避免运行时 `withOpacity`。Flutter 3.27+ 使用 `withValues(alpha:)` 替代已废弃的 `withOpacity`。

## 13. 关键组件 API 速查

### GlobalNavBarButtons

只有以下五个工厂方法，不存在 `textAction`、`custom` 等方法：

```dart
GlobalNavBarButtons.back({VoidCallback? onTap})
GlobalNavBarButtons.close({VoidCallback? onTap})
GlobalNavBarButtons.info({VoidCallback? onTap})
GlobalNavBarButtons.more({VoidCallback? onTap})
GlobalNavBarButtons.spacing()  // 按钮间距 6pt
```

导航栏右侧需要文字按钮时，直接在 `rightItems` 中放自定义 `GestureDetector + Text` widget。

### GlobalPageLoading

页面级 Loading 是**函数式 API**，不是 widget：

```dart
// 命令式：手动控制
showPageLoading(context, owner: myOwner);
hidePageLoading(owner: myOwner);

// 声明式：绑定 controller 状态自动管理（推荐）
GlobalPageLoadingBinder(
  listenable: controller,
  visible: () => controller.pageLoading,
  child: pageContent,
)
```

禁止使用 `const GlobalPageLoading()` 或把 Loading 当 widget 放进 widget tree。

### GlobalEmptyState

```dart
// 必传 message，不存在无参构造
GlobalEmptyState(
  message: '暂无数据',           // required
  actionText: '重试',            // 可选，与 onActionPressed 成对
  onActionPressed: onRetry,      // 可选，与 actionText 成对
)
```

不存在 `onRetry` 参数。`actionText` 和 `onActionPressed` 必须同时传入或同时不传。

### GlobalActionSheet 列表

```dart
showGlobalActionSheet<T>(
  context: context,
  builder: (sheetContext) => GlobalActionSheet(
    title: title,
    child: GlobalActionSheetList<T>(
      items: [
        GlobalActionSheetItem(title: '...', value: value, selected: true),
      ],
      onSelected: (item) => Navigator.of(sheetContext).pop(item.value),
    ),
  ),
)
```

列表项类名是 `GlobalActionSheetItem`，不存在 `GlobalActionSheetListItem`。
