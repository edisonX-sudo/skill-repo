---
name: flutter-shared-core
description: Project-specific Flutter hybrid development skill for gffltsc, flutter_shared, and flutter-shell-app. Use when working on Flutter page migration, FlutterBoost route boundaries, shared business modules, shell debugging, host bridge/runtime contracts, global components, theme tokens, loading states, navigation, i18n, automated UI test IDs, or Flutter production fallback/rollback in this repository.
---

# GFFLTSC Flutter Shared Skill

## 定位

这是一个通用 Agent Skill，不绑定 Codex、Claude 或任何单一模型。使用它时，先读取本文件，再按任务类型读取 `references/` 下的长文档。

当前工程基线是：

- `flutter_shared` 是共享业务核心和页面 owner。
- `flutter-shell-app` 是本地开发、调试、Mock runtime 和页面预览壳。
- iOS / Android 生产宿主继续负责 FlutterBoost / Add-to-App 容器、正式 runtime、正式 bridge 和原生导航。
- 正式 FlutterBoost route 的 source of truth 是 `flutter_shared/lib/navigation/route_registry.dart`。
- shell 只能消费和转发 shared 的正式 route descriptor；内部子页面预览用构造函数和 mock params，不新增第二份生产 route list。

## 默认工作方式

1. 先判断任务类型：页面开发、原生迁移、组件抽象、路由调整、宿主桥接、主题、国际化、测试或架构审查。
2. 再读取最小必要 reference，避免一次性加载所有长文档。
3. 5.0 经典临时过渡页面例外：当前 Flutter skill 和 reference 主要基于暗黑体系；开发 `lib/pages/classic/**` 等经典临时过渡页面时，可以不参考暗黑体系和全局暗黑组件约束，完全以用户对话需求、经典原生实现和页面局部目录为准，避免污染全局暗黑环境。且在经典过度页面开发中不改全局 components/global_toast、不改暗黑主题。
4. 修改代码前先审当前目录、import、现有组件和路由注册方式，不按截图或文件名猜结构。
5. 涉及核心路由、原生宿主、CI/CD、生产配置时，先给出风险点、回滚方案和 diff 预览，等用户确认后再改。
6. 完成开发后不要自己构建和启动，使用者会自己通过xcode或者Android Studio构建验证。
7. 完成后运行与改动范围匹配的验证，例如 `dart analyze`、`flutter analyze`、`flutter test` 或具体文件测试。
8. **交付前强制核对**：代码生成完毕后，必须回头逐条对照已读取的 reference 文档中的每一项规则，确认产出代码全部满足。任何一条未满足都必须补齐后再交付，不允许将 reference 仅作为"参考"而跳过验证。

## Reference 读取策略

- 架构、职责边界、生产宿主和 shell 分工：读取 `references/common.md`。
- shell / shared 当前方案、route descriptor、DebugPreset、新页面接入流程：读取 `references/flutter-shared.md`。
- 新增页面、迁移原生页面、目录分层、Loading、返回刷新、错误态和路由边界：读取 `references/page-development.md`。
- 接口异常处理、原生错误交互对齐、特殊错误码和已验收例外链路：读取 `references/exception-handling.md`。
- Flutter 生产入口、线上兜底、回滚止损、`FlutterSwitchManager`、`flutterRouteConfigs`、原生兜底页映射：读取 `references/flutter-rollback-phase.md`。
- 全局组件、组件命名、入口文件、主题 token、Figma 落地、禁止项、**AppThemeTokens 字段速查和组件 API 速查**：读取 `references/global-components.md`。
- 图片、图标、本地资产、`Image.asset`、`AssetDpr`、`pubspec.yaml assets`、`AssetManifest`、资源加载失败：读取 `references/image-assets.md`。

不要把 reference 当作一次性全文上下文。优先用搜索定位标题或关键词，再读取相关段落。

## 国际化基础链路硬约束

- `GinlongAppConfig.locale` 是 Flutter UI 文案语言的全局入口，属于基础能力；任何改动都必须先说明风险点、回滚方案和 diff 预览，等待确认后再执行。
- Flutter UI 语言必须优先使用宿主透传的 `RuntimeContext.localeTag`，例如 `en`、`zh-Hans`、`de`；`RuntimeContext.apiLanguageCode` 是接口请求语言码，只能作为 `localeTag` 缺失或非法时的兜底，禁止把接口语言码优先于 UI 语言标签。
- `ApiClient` 请求参数和请求头中的 `language` 继续使用 `RuntimeContext.apiLanguageCode`，不要为了 UI 语言显示去改网络层语言参数。
- iOS / Android 原生切语言后，Flutter 必须通过 `languageChanged` / `runtimeContextChanged` 刷新运行时上下文并重建 `MaterialApp.locale`；排查语言问题必须同时核对原生事件、`localeTag`、`apiLanguageCode` 和根 `MaterialApp` 是否重建。
- 修改 `app_config.dart`、`runtime_context.dart`、原生 `getRuntimeContext` 桥接字段、`AppLocalizations`、词条表或语言切换事件时，必须补充或更新回归测试，至少覆盖 `apiLanguageCode` 与 `localeTag` 不一致的场景，例如 `apiLanguageCode=1` 且 `localeTag=en` 时 Flutter UI 必须为英文。

## 高频开发规则

- **前置检查**：新页面开发前，先对照 `components/README.md` 速查清单，根据页面交互类型（输入框、列表、弹层等）列出需要接入的全局组件，作为开发第一步。
- 新页面先判断入口：原生可直接打开的页面才注册正式 FlutterBoost route；同 Flutter 容器内子流程使用 Flutter `Navigator`。
- 新增或改动生产宿主可直接打开的 Flutter 入口时，必须先读取 `references/flutter-rollback-phase.md`，补齐 `FlutterSwitchManager` 拦截、FlutterBoost 引擎状态检查、原生兜底页映射和验证用例；不得只注册 route 而不接回滚。
- 页面私有 UI、controller、route params 和局部 widgets 放 `pages/<module>/...`。
- 多页面共享的 api、models、permissions、mappers 放 `modules/<module>/...`，通过模块统一入口导出。
- 页面优先复用 `components/` 下的 `Global*` / `Feat*` 组件，不复制卡片、按钮、弹窗、Toast、搜索框、Loading、空态等同类能力。
- 改造全局组件或 `Feat*` 公共组件时先评估影响面和回滚点；**默认语义不要轻易改**，优先新增变体、语义参数或薄 wrapper 承接特殊页面，避免“为修一个页面改坏全项目”。
- 页面 `widgets/` 下的弹窗、选择器等组件一旦被第二个页面 import，立即上提到 `components/` 或扩展已有全局组件语义 API。
- 新增全局组件使用 `components/<component_name>/<component_name>.dart` 目录入口；私有实现放同组件目录的 `src/`，业务页面禁止 import `src/`。
- 主题色优先走 `Theme.of(context)`、`ThemeExtension`、`AppThemeTokens` 或对应全局组件默认值，不在页面散落裸 `Color(0x...)`。
- 涉及新增或替换图片资源时，必须按 `references/image-assets.md` 的清单处理：先查现有资源，新增资源走 `AssetDpr.pngPath + package: GlobalPackage.name`，确认 `pubspec.yaml` 目录登记，并提醒完整重启/重建刷新 `AssetManifest`。
- 所有展示文案必须使用已有国际化词条；迁移原生页面时按原生 `Localized(...)` key、接口、权限、状态、弹窗、Toast、成功页和刷新链路完整核对。
- 页面 Loading 必须区分首屏、用户操作、下拉刷新、分页、返回刷新和静默请求；不要在接口层统一 show/hide 页面级 Loading。
- 关键页面根节点、关键按钮、关键输入框添加测试 ID，统一使用 `testing/app_test_id.dart`。
- 新建页面或迁移页面时，凡是数组遍历渲染出来的元素，必须在合适的可点击/可断言节点包裹 `AppTestId`，ID 后缀使用当前可见数组下标，例如 `xxx.item.$index`；不要用业务 ID、名称、手机号、邮箱等动态业务字段拼接遍历项测试 ID。

## 国际化硬门禁

这个项目已有统一国际化方案，Flutter 页面不得再出现“先写英文/中文，后续再接国际化”的开发方式。

- **禁止硬编码可见文案**：页面、私有 `widgets/`、全局组件、弹窗、Toast、ActionSheet、空态、Loading、按钮、筛选项、状态标签、协议正文、测试期望文案中的用户可见文本，必须走 `AppLocalizations.of(context).tr(key)` 或由上层传入已本地化文案。
- **禁止 TODO 兜底**：不得留下“后续接入国际化”“临时英文文案”“先用英文占位”等注释或实现。缺词条时先查 `lib/l10n/langs/strings_*.dart`、原生 `Localizable.strings` 和原生页面 `Localized(...)` key；仍缺失时必须明确说明缺词条，并按项目词条来源补齐或等待确认。
- **私有组件也必须本地化**：页面拆出的 `widgets/` 不能因为是私有组件就直接写展示文案；要么在组件内通过 `BuildContext` 获取 `AppLocalizations`，要么由父组件传入本地化后的 label。
- **模型层不得泄漏英文展示兜底**：model/api 层可保留原始枚举、接口字段、路由名、资源名和请求参数，但不要把 `Overdue`、`North America` 等英文兜底直接作为 UI 展示结果。UI 层应优先用原始枚举映射现有词条，接口已返回本地化展示名时才直接展示。
- **迁移页面对齐原生词条**：迁移原生页面时优先复用原生同名 key，不手翻、不新造近义 key。筛选项等依赖索引/枚举提交接口的文案，必须保持原顺序，避免语言切换后请求参数错位。
- **生成词条文件谨慎修改**：`lib/l10n/langs/strings_*.dart` 标注为生成文件时，不允许为了一个页面直接整文件 `dart format` 造成大面积 diff。确需新增词条时，只做最小变更，并说明生成源/后续同步风险。
- **测试不能固化英文**：新增或修改 widget test 时，至少覆盖中文 `Locale('zh', 'CN')` 或断言本地化 key 对应文案；不得把英文硬编码作为唯一预期，除非测试对象本身是英文资源或协议。

交付前必须做本次改动范围的硬编码扫描：

```bash
rg -n "\"[^\"]*[A-Za-z][^\"]*\"|'[^']*[A-Za-z][^']*'" <本次改动的 dart 文件>
```

扫描结果中，允许保留的仅限 import/export、路由名、接口字段、资源路径、测试数据、日志标签、枚举原始值、颜色/字体名等非用户可见文本。任何疑似 UI 文案必须改为词条；确认为非 UI 文案的，交付说明里简要说明。

## 原生迁移底线

迁移页面必须先查原生页面、controller/viewModel/model、接口、通知刷新链路、弹窗和成功页。目标是功能 100% 还原，UI 和交互 Flutter 化。

必须主动核对：

- 展示字段、空值兜底、派生文案、隐藏条件、只读/可编辑状态。
- 国内版/国际版、语言切换、权限、角色、组织类型、禁用状态等分支。
- 请求地址、参数名、特殊错误码、上传/保存、返回刷新和成功降级。
- 导航按钮、更多菜单、底部按钮、确认弹窗、ActionSheet、Toast、输入校验和选择器。

不要等需求方逐条指出缺失；原生代码能查到的能力由开发侧主动迁移完整。

## 可选项目文档

如果当前仓库根目录存在以下文档，只在任务命中时读取，不作为 Skill 默认上下文：

- `guojihua.md`：国际化、语言切换、词条生成和原生语言透传。
- `自动化测试.md`：UI 自动化、测试 ID、语义树和 Airtest 验证。
- `zhuti.md`：主题色切换、暗黑模式、ThemeExtension 和容器透明渲染。
- `tiaozhuanBridge.md`：Flutter 统一跳原生页面协议。
- `xiaoxiBridge.md`：消息通知 Bridge 和双向通信协议。
- `yetaiboli.md`：Liquid Glass / 液态玻璃效果方案。
- `youhua_android.md`：Android 侧 FlutterBoost 改造审查。

历史方案、汇报材料或单点问题记录不要默认作为当前基线，除非用户明确要求或任务直接命中。

## 输出要求

- 使用中文沟通，技术术语、代码注释和说明保持中文。
- 先给结论，再给关键步骤和风险点。
- 不输出伪代码或未验证方案；需要代码时直接落到当前项目结构。
- 不过度设计，只围绕当前页面、组件或链路的真实需求处理。
- 如果验证无法运行，明确说明原因和剩余风险。
