# 图片资源处理规范

## 核心结论

`flutter_shared` 内新增或引用图片资源时，必须按项目现有资源体系处理，不临时拼路径、不绕过 `AssetDpr`，也不要用代码绘制替代明确给出的位图资源。

标准链路：

```dart
// 作用：按设备像素比选择 2x/3x 包内资源；边界：pathUnderAssets 不带 assets/、@2x/@3x 和 .png；潜在坑点：新增资源后必须完整重启/重建刷新 AssetManifest。
final dpr = MediaQuery.devicePixelRatioOf(context);
Image.asset(
  AssetDpr.pngPath(dpr, 'icons/clear_text'),
  package: GlobalPackage.name,
  width: 20,
  height: 20,
  fit: BoxFit.contain,
)
```

## 新增图片前置检查

1. 先查是否已有同类资源，避免重复新增：

```bash
# 作用：查找现有图片资源；边界：只看 flutter_shared 包内资源；潜在坑点：同名不同目录可能有不同视觉语义。
find flutter_module/flutter_shared/assets -maxdepth 2 -type f | sort
rg -n "Image\\.asset|AssetDpr\\.pngPath|package: GlobalPackage\\.name" flutter_module/flutter_shared/lib --glob '*.dart'
```

2. 确认资源属于哪个目录：

- `assets/global/`：全局通用图标、背景、空态等。
- `assets/icons/`：业务通用图标、结果页图标、输入框图标等。
- `assets/nav/`：导航栏和顶部操作图标。
- `assets/toast/`：Toast 图标。
- `assets/mine_org/`：组织模块私有资源。

3. 新增资源必须成对提供密度图：

```text
assets/icons/clear_text@2x.png
assets/icons/clear_text@3x.png
```

文件命名优先使用小写、下划线、无空格。已存在带空格资源可兼容引用，但新增资源不要继续扩散。

## pubspec 与路径规则

`flutter_shared/pubspec.yaml` 需要登记资源目录。当前常用目录已登记：

```yaml
flutter:
  assets:
    - assets/
    - assets/global/
    - assets/icons/
    - assets/nav/
    - assets/mine_org/
    - assets/toast/
    - assets/loading/
```

引用规则：

- 传给 `AssetDpr.pngPath` 的路径不带 `assets/`。
- 不手写 `@2x`、`@3x` 和 `.png`。
- 包内组件引用 `flutter_shared` 资源时必须传 `package: GlobalPackage.name`。
- 不直接写 `packages/flutter_shared/...`。
- 不使用绝对路径或本机路径。

正确：

```dart
// 作用：加载 flutter_shared 包内 2x/3x 图片；边界：仅适用于 png 密度图；潜在坑点：漏 package 会在宿主工程下按主包资源查找。
Image.asset(
  AssetDpr.pngPath(dpr, 'nav/ic_scan'),
  package: GlobalPackage.name,
)
```

错误：

```dart
// 错误：硬编码密度图，无法按设备像素比切换。
Image.asset('assets/icons/clear_text@2x.png')

// 错误：手写 packages 路径，绕过包资源解析。
Image.asset('packages/flutter_shared/assets/icons/clear_text@2x.png')

// 错误：新增资源后只热重载，AssetManifest 不会更新。
```

## 颜色与染色规则

- 设计给的是多色或灰色位图时，不传 `color`，保持原图色彩。
- 只有明确需要单色适配主题时，才传 `color` 和 `colorBlendMode: BlendMode.srcIn`。
- 不要为了临时修视觉把灰色资源换成白色同类资源。

示例：

```dart
// 作用：原样展示灰色清空图；边界：不参与主题染色；潜在坑点：传 color 会把资源整体染色。
Image.asset(
  AssetDpr.pngPath(dpr, 'icons/clear_text'),
  package: GlobalPackage.name,
  width: 20,
  height: 20,
)
```

```dart
// 作用：按主题色染色单色图标；边界：只用于设计允许染色的单色资源；潜在坑点：多色资源会被整体覆盖。
Image.asset(
  AssetDpr.pngPath(dpr, 'nav/ic_scan'),
  package: GlobalPackage.name,
  color: tokens.textHint,
  colorBlendMode: BlendMode.srcIn,
)
```

## AssetManifest 与重建规则

新增图片后，代码路径正确也可能报：

```text
Unable to load asset: "packages/flutter_shared/assets/icons/xxx@2x.png"
Exception: Asset not found
```

常见原因不是 `AssetDpr` 失效，而是当前运行包里的 `AssetManifest` 没刷新。

处理方式：

- `flutter run` 场景：停掉 App，重新 `flutter run`；不要只 hot reload。
- iOS Xcode 宿主场景：重新 Build 宿主，让 Flutter assets 重新拷进 App 包。
- Android 宿主场景：重新安装/运行宿主，必要时清理构建产物。
- 如果改了 `pubspec.yaml` 或资源仍缺失：在 `flutter_module/flutter_shared` 或实际 Flutter module 下执行 `flutter pub get`，必要时 `flutter clean` 后重建。

注意：

- Hot reload 不会可靠更新新增资源的 `AssetManifest`。
- 新资源文件未纳入版本控制时，别人或 CI 构建一定会丢资源。
- `flutter test` 能验证 widget 构建不报错，但真机/宿主仍需要重新打包资源。

## 验证清单

新增或替换图片后，交付前必须核对：

1. 文件存在且密度图完整：

```bash
# 作用：确认 2x/3x 文件存在；边界：只检查文件头；潜在坑点：路径拼写大小写要与代码完全一致。
file flutter_module/flutter_shared/assets/icons/clear_text@2x.png flutter_module/flutter_shared/assets/icons/clear_text@3x.png
```

2. `pubspec.yaml` 已登记目录。

3. 代码使用 `AssetDpr.pngPath` 和 `package: GlobalPackage.name`。

4. 原图展示时没有传 `color`。

5. 运行测试：

```bash
# 作用：验证组件构建和基础交互；边界：不能替代真机重建验证 AssetManifest。
flutter test <相关测试文件>
dart analyze <相关 dart 文件>
```

6. 告知调用方：新增资源后需要完整重启/重建宿主，不能只热重载。
