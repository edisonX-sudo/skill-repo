# Flutter 线上回滚方案第一阶段

> **版本**：V1.0  
> **日期**：2026-06-10  
> **适用范围**：`glA_ios_v2` iOS 宿主 + `GLYun_android_V2` Android 宿主 + `flutter_shared` 混合栈  
> **阶段定位**：长期维护的第一阶段线上止损方案，兜底到宿主已有原生页面，不引入上一版 Flutter 稳定页产物。  
> **当前基线**：以 `FlutterSwitchManager`、`GLFlutterBoostManager` 和业务入口层拦截为准。

---

## 1. 核心结论

第一阶段只做一件事：**在宿主打开 FlutterBoost 页面之前做开关和引擎状态拦截，失败时回到已有原生页面**。

> **iOS 排队补充口径**：`GLFlutterBoostManager.isInitializing == true` 时允许排队等待 FlutterBoost 初始化完成，但排队入口必须绑定来源页面和原生兜底。初始化失败、FlutterBoost 打开失败或来源页面已离开时，不能出现无响应或串栈打开。

当前第一阶段已经覆盖的 iOS 入口：

| 业务 | Flutter 路由 | iOS 入口 | 原生兜底 | 当前状态 |
| --- | --- | --- | --- | --- |
| 我的组织 | `flutter_mine_org_list` | `MineFeatViewController` 暗黑主题入口 | `MineOrgNewViewController` | 已接入 |
| 流量充值 | `flutter_data_recharge_home` | `FeatServiceMainViewModel` 服务首页入口 | `ServiceDataRechargeHomeViewController` | 已接入 |
| 在线延保 | `flutter_extend_warranty_home` | `FeatServiceMainViewModel` 服务首页入口 | `ExtendWarrantyViewController` | 已接入 |

当前第一阶段已经覆盖的 Android 入口：

| 业务 | Flutter 路由 | Android 入口 | 原生兜底 | 当前状态 |
| --- | --- | --- | --- | --- |
| 我的组织 | `flutter_mine_org_list` | `DarkMyFragmentV2` 暗黑主题入口 | `MyOrganizationActivityV2` | 已接入 |
| 流量充值 | `flutter_data_recharge_home` | `DarkServiceFragV2` 暗黑服务首页入口 | `DataRechargeActivityV3` | 已接入 |
| 在线延保 | `flutter_extend_warranty_home` | `DarkServiceFragV2` 暗黑服务首页入口 | `WarrantyExtendedActivity` | 已接入 |

当前第一阶段**没有**做的能力：

- 没有按 `routeConfigs[].enabled` 做路由级开关。
- 没有按 `minVersion` 做版本级控制。
- 没有按 `grayScale` 做白名单或百分比灰度。
- 没有本地异常计数、首帧超时、Dart 异常自动标记降级。
- 没有上一版 Flutter 稳定页兜底。
- 没有把所有流量充值来源统一切到 Flutter，非服务首页来源仍保留原生。

第一阶段会维护较长时间，后续新增 Flutter 入口必须先按本文档补齐兜底映射，避免“Flutter route 已注册”和“生产宿主已切入口”混在一起。

---

## 2. 第一阶段边界

### 2.1 职责分工

| 层级 | 第一阶段职责 | 禁止事项 |
| --- | --- | --- |
| iOS / Android 宿主 | 读取远端 `flutterRouteConfigs`、判断是否允许打开 Flutter、引擎状态兜底、跳转原生页面 | 不在 Flutter 页面内部决定原生兜底页面 |
| `flutter_shared` | 维护 Flutter 页面、路由名、路由注册、页面参数解析和业务实现 | 不感知具体宿主兜底页面 |
| FlutterBoost | 只负责容器打开和页面承载 | 不承接业务开关判断 |
| 后端 ODM 配置 | 下发 `flutterRouteConfigs` 字符串 | 不假设第一阶段客户端已支持路由级灰度 |

### 2.2 当前生效开关

第一阶段 iOS / Android 客户端只读取 `flutterRouteConfigs.enabled` 总开关。

```text
# 作用：第一阶段线上止损只看总开关，关闭后所有已接入入口回原生。
# 边界：routeName 和 userId 当前传入但未参与判断。
enabled = true  -> 已接入入口允许继续检查 Flutter 引擎状态
enabled = false -> 已接入入口直接走原生兜底
配置缺失/空字符串/JSON 解析失败/enabled 缺失 -> 直接走原生兜底
```

`routeConfigs`、`minVersion`、`fallbackVersion`、`grayScale` 可以保留在配置结构里，作为后续第二阶段或增强版本兼容字段，但**第一阶段客户端不会按这些字段做判断**。

---

## 3. 远端配置口径

### 3.1 配置来源

配置字段来自 ODM 全局配置：

```text
# 作用：说明 Flutter 回滚配置在接口响应中的位置。
# 边界：字段缺失时客户端保留旧缓存，不主动清空，避免接口缺字段造成误关。
data.odmConfig.flutterRouteConfigs
```

iOS 当前缓存入口：

| 场景 | 文件 | 说明 |
| --- | --- | --- |
| 已登录冷启动 / 全局配置刷新 | `GinlongCloud/Main/AppDelegate.m` | `/system/config/global/v2` 成功返回后缓存 |
| 登录 / 注册后全局配置 | `GinlongCloud/Classes/Root/Register/ViewModels/RegisterViewModel.m` | `/system/config/global` 成功返回后缓存 |

Android 当前缓存入口：

| 场景 | 文件 | 说明 |
| --- | --- | --- |
| 全局配置落本地 | `app/src/main/java/com/ginlongcloud/utils/MMKVUtils.kt` | `saveAppOdmInfo` 缓存 `odm.flutterRouteConfigs` |
| 本地开关读取 | `app/src/main/java/com/ginlongcloud/flutter/FlutterSwitchManager.kt` | 从 MMKV 读取 `flutter_route_configs` 并解析 `enabled` |

### 3.2 第一阶段推荐配置

第一阶段推荐最小配置如下：

```jsonc
{
  // 作用：第一阶段只读取总开关 enabled；routeConfigs 用于记录已接入页面和后续兼容。
  // 边界：当前 iOS / Android 不按 routeConfigs 做单路由开关、灰度或版本控制。
  "enabled": true,
  "routeConfigs": [
    {
      "routeName": "flutter_mine_org_list",
      "enabled": true,
      "fallbackVersion": "native"
    },
    {
      "routeName": "flutter_data_recharge_home",
      "enabled": true,
      "fallbackVersion": "native"
    },
    {
      "routeName": "flutter_extend_warranty_home",
      "enabled": true,
      "fallbackVersion": "native"
    }
  ],
  "message": ""
}
```

字段说明：

| 字段 | 第一阶段是否生效 | 说明 |
| --- | --- | --- |
| `enabled` | 是 | 总开关，唯一生效的远端控制字段 |
| `routeConfigs[].routeName` | 否 | 只作为配置记录和后续兼容，当前客户端不匹配路由 |
| `routeConfigs[].enabled` | 否 | 当前客户端不支持单独关闭某个 Flutter 页面 |
| `fallbackVersion` | 否 | 当前固定回原生页面，不按该字段动态选择 |
| `grayScale` | 否 | 当前客户端不支持白名单和百分比灰度 |
| `message` | 否 | 可用于后端记录关闭原因，客户端当前不展示 |

### 3.3 线上开关操作

```text
# 作用：线上快速止损操作口径。
# 边界：第一阶段是全局 Flutter 入口止损，不能只关闭单个路由。
需要开启当前已接入 Flutter 入口 -> enabled = true
需要回滚所有已接入 Flutter 入口 -> enabled = false
需要只关闭流量充值或在线延保 -> 第一阶段客户端不支持，必须发版增强路由级判断
```

---

## 4. Android 当前落地入口

### 4.1 我的组织

| 项 | 内容 |
| --- | --- |
| Flutter 路由 | `flutter_mine_org_list` |
| 宿主入口 | `app/src/main/java/com/ginlongcloud/fragment/dark/DarkMyFragmentV2.kt` |
| 打开方式 | `GLFlutterBoostManager.pushFlutterPageOrFallback(activity, ROUTE_MINE_ORG_LIST, args, sourceActive, fallback)` |
| 兜底页面 | `MyOrganizationActivityV2` |
| 入口边界 | 暗黑主题“我的组织”入口接开关；经典主题入口继续原生，不接开关 |

判断流程：

```text
# 作用：Android 我的组织第一阶段回滚流程。
# 边界：只在宿主入口打开 Flutter 前判断，Flutter 内部子流程不单独回滚。
点击暗黑主题我的组织
  -> FlutterSwitchManager.canOpen("flutter_mine_org_list", userId)
  -> false：start MyOrganizationActivityV2
  -> true：继续检查 GLFlutterBoostManager 引擎状态
  -> 引擎已初始化：push flutter_mine_org_list
  -> 引擎初始化中：绑定来源 Fragment/Activity 和 MyOrganizationActivityV2 fallback 后入队
  -> 引擎未初始化且不在初始化中：start MyOrganizationActivityV2
  -> 初始化超时或 Flutter Activity 打开失败：start MyOrganizationActivityV2
  -> 排队期间来源页已离开：取消本次打开，不再串栈补开
```

### 4.2 流量充值

| 项 | 内容 |
| --- | --- |
| Flutter 路由 | `flutter_data_recharge_home` |
| 宿主入口 | `app/src/main/java/com/ginlongcloud/fragment/dark/DarkServiceFragV2.kt` |
| 打开方式 | `GLFlutterBoostManager.pushFlutterPageOrFallback(activity, ROUTE_DATA_RECHARGE_HOME, args, sourceActive, fallback)` |
| 兜底页面 | `DataRechargeActivityV3` |
| 入口边界 | 当前只覆盖暗黑服务首页“流量充值”入口；经典服务页继续原生兜底 |

Flutter 参数：

```jsonc
{
  // 作用：流量充值首页首屏定位参数。
  // 边界：Android 暗黑服务首页入口不携带具体电站或采集器，Flutter 使用默认空值。
  "hideNativeNavBar": true
}
```

判断流程：

```text
# 作用：Android 暗黑服务首页流量充值第一阶段回滚流程。
# 边界：经典服务首页和其他业务场景直接打开原生流量充值页，不经过该 Flutter 开关。
点击暗黑服务首页流量充值
  -> FlutterSwitchManager.canOpen("flutter_data_recharge_home", userId)
  -> false：start DataRechargeActivityV3
  -> true：继续检查 GLFlutterBoostManager 引擎状态
  -> 引擎已初始化：push flutter_data_recharge_home
  -> 引擎初始化中：绑定来源 Fragment/Activity 和 DataRechargeActivityV3 fallback 后入队
  -> 引擎未初始化且不在初始化中：start DataRechargeActivityV3
  -> 初始化超时或 Flutter Activity 打开失败：start DataRechargeActivityV3
  -> 排队期间来源页已离开：取消本次打开，不再串栈补开
```

### 4.3 在线延保

| 项 | 内容 |
| --- | --- |
| Flutter 路由 | `flutter_extend_warranty_home` |
| 宿主入口 | `app/src/main/java/com/ginlongcloud/fragment/dark/DarkServiceFragV2.kt` |
| 打开方式 | `GLFlutterBoostManager.pushFlutterPageOrFallback(activity, ROUTE_EXTEND_WARRANTY_HOME, args, sourceActive, fallback)` |
| 兜底页面 | `WarrantyExtendedActivity` |
| 入口边界 | 当前只覆盖暗黑服务首页“在线延保”入口；经典服务页继续原生兜底 |

Flutter 参数：

```jsonc
{
  // 作用：在线延保首页首屏定位参数。
  // 边界：Android 暗黑服务首页入口不携带具体电站，Flutter 使用默认空值。
  "hideNativeNavBar": true
}
```

判断流程：

```text
# 作用：Android 暗黑服务首页在线延保第一阶段回滚流程。
# 边界：订单、支付、详情等子流程以当前入口容器链路为准。
点击暗黑服务首页在线延保
  -> FlutterSwitchManager.canOpen("flutter_extend_warranty_home", userId)
  -> false：start WarrantyExtendedActivity
  -> true：继续检查 GLFlutterBoostManager 引擎状态
  -> 引擎已初始化：push flutter_extend_warranty_home
  -> 引擎初始化中：绑定来源 Fragment/Activity 和 WarrantyExtendedActivity fallback 后入队
  -> 引擎未初始化且不在初始化中：start WarrantyExtendedActivity
  -> 初始化超时或 Flutter Activity 打开失败：start WarrantyExtendedActivity
  -> 排队期间来源页已离开：取消本次打开，不再串栈补开
```

Android 与 iOS 的主要差异：

- Android 当前 `GLFlutterBoostManager.pushFlutterPage` 使用 `CachedEngineIntentBuilder` 直接启动容器。
- Android 标准回滚入口在 `isInitializing == true` 时允许短暂排队；入队请求必须绑定弱 Activity、来源有效性校验和原生 fallback。
- Android 只在初始化中排队；未初始化且不在初始化中时直接回原生兜底，不主动重新拉起初始化。
- Android 来源页失效时取消本次打开和兜底，避免在用户切走后补开 Flutter 或原生 Activity。
- 第一阶段止损原则仍一致：远端总开关 + 引擎状态检查/初始化中短排队 + 原生页面兜底。

---

## 5. iOS 当前落地入口

### 5.1 我的组织

| 项 | 内容 |
| --- | --- |
| Flutter 路由 | `flutter_mine_org_list` |
| 宿主入口 | `GinlongCloud/Classes/Feat/TabBar/Mine/Controller/MineFeatViewController.m` |
| 打开方式 | `GLFlutterBoostManager pushFlutterPage:arguments:sourceViewController:fallbackHandler:` |
| 兜底页面 | `MineOrgNewViewController` |
| 入口边界 | 暗黑主题“我的组织”入口接开关；经典主题入口继续原生，不接开关 |

判断流程：

```text
# 作用：我的组织第一阶段回滚流程。
# 边界：只在宿主入口打开 Flutter 前判断，Flutter 内部子流程不单独回滚。
点击暗黑主题我的组织
  -> FlutterSwitchManagerCanOpen("flutter_mine_org_list", userId)
  -> false：push MineOrgNewViewController
  -> true：继续检查 FlutterBoost 引擎状态
  -> 引擎未初始化且不在初始化中：push MineOrgNewViewController
  -> 引擎可用：push flutter_mine_org_list
  -> 引擎初始化中：绑定 MineFeatViewController 和 MineOrgNewViewController fallback 后入队
  -> 初始化失败或 FlutterBoost open 失败：push MineOrgNewViewController
  -> 排队期间来源页已离开：取消本次打开，不再串栈补开
```

### 5.2 流量充值

| 项 | 内容 |
| --- | --- |
| Flutter 路由 | `flutter_data_recharge_home` |
| 宿主入口 | `GinlongCloud/Classes/Feat/TabBar/Service/ViewModel/FeatServiceMainViewModel.m` |
| 打开方式 | `GLFlutterBoostManager pushFlutterPage:arguments:sourceViewController:fallbackHandler:` |
| 兜底页面 | `ServiceDataRechargeHomeViewController` |
| 兜底方法 | `AppRouteToVCManager routeToDataRechargeHomeVCWithStationId:@"" collectorSn:@""` |
| 入口边界 | 当前只覆盖服务首页“流量充值”入口 |

Flutter 参数：

```jsonc
{
  // 作用：流量充值首页首屏定位参数。
  // 边界：服务首页入口不携带具体电站或采集器，默认传空字符串。
  "stationId": "",
  "collectorSn": "",
  "hideNativeNavBar": true
}
```

判断流程：

```text
# 作用：服务首页流量充值第一阶段回滚流程。
# 边界：其他业务场景直接打开原生流量充值页，不经过该 Flutter 开关。
点击服务首页流量充值
  -> canOpenFlutterRoute("flutter_data_recharge_home")
  -> false：routeToDataRechargeHomeVCWithStationId("", "")
  -> true 且引擎已初始化：push flutter_data_recharge_home
  -> true 且引擎初始化中：绑定当前可见 VC 和原生充值 fallback 后入队
  -> 初始化失败或 FlutterBoost open 失败：routeToDataRechargeHomeVCWithStationId("", "")
  -> 排队期间来源页已离开：取消本次打开，不再串栈补开
```

非服务首页流量充值入口当前仍保持原生，例如：

- 首页 SIM 到期弹窗。
- 电站图表空态的充值按钮。
- 采集器详情流量入口。
- 5.0 服务页和 5.0 首页相关入口。
- 消息中心或其他历史入口。

这些入口不是遗漏，它们在第一阶段不纳入 Flutter 切换范围。后续如果要切 Flutter，必须先补充对应参数、兜底路径和回滚验证。

### 5.3 在线延保

| 项 | 内容 |
| --- | --- |
| Flutter 路由 | `flutter_extend_warranty_home` |
| 宿主入口 | `GinlongCloud/Classes/Feat/TabBar/Service/ViewModel/FeatServiceMainViewModel.m` |
| 打开方式 | `GLFlutterBoostManager pushFlutterPage:arguments:sourceViewController:fallbackHandler:` |
| 兜底页面 | `ExtendWarrantyViewController` |
| 兜底方法 | `routeToController:@"ExtendWarrantyViewController"` |
| 入口边界 | 当前覆盖服务首页“在线延保”入口 |

Flutter 参数：

```jsonc
{
  // 作用：在线延保首页首屏定位参数。
  // 边界：服务首页入口不携带具体电站，默认传空字符串。
  "stationId": "",
  "hideNativeNavBar": true
}
```

判断流程：

```text
# 作用：服务首页在线延保第一阶段回滚流程。
# 边界：订单、支付、详情等子流程以当前入口容器链路为准。
点击服务首页在线延保
  -> canOpenFlutterRoute("flutter_extend_warranty_home")
  -> false：routeToController("ExtendWarrantyViewController")
  -> true 且引擎已初始化：push flutter_extend_warranty_home
  -> true 且引擎初始化中：绑定当前可见 VC 和在线延保 fallback 后入队
  -> 初始化失败或 FlutterBoost open 失败：routeToController("ExtendWarrantyViewController")
  -> 排队期间来源页已离开：取消本次打开，不再串栈补开
```

---

## 6. Flutter 路由和生产入口不要混淆

`flutter_shared/lib/navigation/route_registry.dart` 是 Flutter 正式路由注册表，但“已注册 route”不等于“生产入口已切 Flutter”。

当前服务相关 Flutter route：

| Flutter 路由 | 注册状态 | iOS 是否有第一阶段生产入口拦截 | Android 是否有第一阶段生产入口拦截 | 说明 |
| --- | --- | --- | --- | --- |
| `flutter_data_recharge_home` | 已注册 | 是 | 是 | 服务首页入口已切 Flutter，失败回原生 |
| `flutter_extend_warranty_home` | 已注册 | 是 | 是 | 服务首页入口已切 Flutter，失败回原生 |
| `flutter_order_list` | 已注册 | 否 | 否 | 当前未发现独立 FlutterBoost 入口拦截 |
| `flutter_order_detail` | 已注册 | 否 | 否 | 当前未发现独立 FlutterBoost 入口拦截 |

维护原则：

- 只有原生宿主可以直接打开的页面，才算生产入口。
- 生产入口必须在宿主入口层接 `FlutterSwitchManager` 和引擎状态兜底。
- Flutter 内部子流程继续由 Flutter 容器内导航控制，不单独接原生兜底。
- 如果未来要让订单列表或订单详情成为原生可直接打开入口，需要按本文档补齐兜底映射后再接宿主入口。

---

## 7. 第一阶段统一判断逻辑

第一阶段统一原则：

```text
# 作用：第一阶段 Flutter 入口放行原则。
# 边界：平台引擎状态细节允许不同，但业务入口必须先判开关和引擎状态，失败回原生。
1. FlutterSwitchManager(routeName, userId) == true
2. GLFlutterBoostManager 平台引擎状态允许打开 Flutter
3. 以上均满足才打开 Flutter
4. 任一条件不满足，直接打开原生兜底页
```

iOS 当前公共判断在 `FeatServiceMainViewModel` 中表现为 `canOpenFlutterRoute:`，我的组织入口内联同样逻辑。

Android 标准回滚入口由业务入口调用 `FlutterSwitchManager.canOpen(routeName, userId)` 和 `GLFlutterBoostManager.pushFlutterPageOrFallback(...)` 组合完成。`GLFlutterBoostManager.canOpenFlutterPage()` 只表示“当前是否可立即打开 Flutter”，不代表标准回滚入口完整判断。

```text
# 作用：iOS 第一阶段 Flutter 入口放行条件。
# 边界：初始化中只允许通过带 sourceViewController 和 fallbackHandler 的 API 入队；完全未初始化时回原生。
1. FlutterSwitchManagerCanOpen(routeName, userId) == true
2. GLFlutterBoostManager.isInitialized == true
   或 GLFlutterBoostManager.isInitializing == true
3. 已初始化时直接打开 Flutter
4. 初始化中时通过 pushFlutterPage:arguments:sourceViewController:fallbackHandler: 入队
5. 入队请求必须具备原生 fallback、来源页校验、同路由去重
6. 初始化失败或 FlutterBoost open 失败时执行 fallback
7. 来源页已离开时取消本次跳转，不补开 Flutter，也不串栈打开原生页
8. 任一放行条件不满足，直接打开原生兜底页
```

```text
# 作用：Android 第一阶段 Flutter 入口放行条件。
# 边界：Android 只在初始化中短排队；未初始化且不在初始化中仍直接回原生。
1. FlutterSwitchManager.canOpen(routeName, userId) == true
2. GLFlutterBoostManager.isInitialized == true 时直接打开 Flutter
3. GLFlutterBoostManager.isInitializing == true 时通过 pushFlutterPageOrFallback 入队
4. 入队请求必须具备 WeakReference<Activity>、sourceActive 校验、同 route 去重和 fallback
5. 初始化超时或 Flutter Activity 打开失败时执行 fallback
6. 来源页已离开时取消本次跳转，不补开 Flutter，也不串栈打开原生页
7. 开关关闭、配置异常、未初始化且不在初始化中时，直接打开原生兜底页
```

`FlutterSwitchManagerCanOpen` 当前逻辑：

```text
# 作用：解析本地缓存的 flutterRouteConfigs，并判断总开关。
# 边界：routeName/userId 当前未使用；解析失败默认回原生，保证故障时保守兜底。
读取 NSUserDefaults[kFlutterRouteConfigsDefaultsKey]
  -> 空：false
  -> JSON 解析失败：false
  -> enabled 是 Boolean：返回 boolValue
  -> enabled 是 String："true" 或 "1" 返回 true
  -> 其他情况：false
```

Android `FlutterSwitchManager.canOpen` 当前逻辑：

```text
# 作用：解析 MMKV 缓存的 flutterRouteConfigs，并判断总开关。
# 边界：routeName/userId 当前未使用；解析失败默认回原生，保证故障时保守兜底。
读取 MMKV["flutter_route_configs"]
  -> 空：false
  -> JSON 解析失败：false
  -> enabled 是 Boolean：返回 boolValue
  -> enabled 是 Number：非 0 返回 true
  -> enabled 是 String："true" 或 "1" 返回 true
  -> 其他情况：false
```

## 7. iOS 初始化中排队标准

`GLFlutterBoostManager.isInitializing == true` 是 iOS 和 Android 的主要差异点。iOS 可以排队，是为了避免冷启动时 FlutterBoost 正在初始化但用户点击入口被误回原生；但排队必须按以下规则实现。

| 规则 | 要求 | 目的 |
| --- | --- | --- |
| 兜底闭环 | 使用 `pushFlutterPage:arguments:sourceViewController:fallbackHandler:` | 初始化失败或打开失败时回经典页 |
| 来源页绑定 | 入队时传入发起跳转的 `UIViewController` | 用户切走后不跨页面补开 Flutter |
| 执行前校验 | 执行 pending action 前确认来源页仍是当前可见页 | 避免串栈和错误导航层级 |
| 同路由去重 | 标准回滚入口同 route 初始化期只保留最后一次 | 避免重复点击后连续打开多个 Flutter 容器 |
| 旧 API 兼容 | 旧 `pushFlutterPage:arguments:` 保持兼容，不强行改全量入口 | 降低对其他 Flutter 页面打开链路的影响 |

推荐调用形态：

```objc
// 作用：标准回滚入口打开 Flutter，失败时回原生经典页。
// 边界：sourceVC 已离开当前可见页面时，排队动作会取消，不再补开 Flutter 或原生页。
UIViewController *sourceVC = [GlobalUI currentViewController];
[[GLFlutterBoostManager sharedInstance] pushFlutterPage:routeName
                                              arguments:arguments
                                   sourceViewController:sourceVC
                                        fallbackHandler:^{
    // 执行当前业务的原生兜底页面。
}];
```

禁止写法：

```objc
// 作用：示例错误写法。
// 问题：初始化中只入队，没有 fallback；初始化失败时用户点击可能无响应。
[[GLFlutterBoostManager sharedInstance] pushFlutterPage:routeName arguments:arguments];
```

---

## 8. 新增 Flutter 入口接入清单

后续新增任何生产 Flutter 入口，必须先补齐以下内容：

1. 在 `flutter_shared/lib/navigation/route_names.dart` 定义 routeName。
2. 在 `flutter_shared/lib/navigation/route_registry.dart` 注册正式 route 和 DebugPreset。
3. 明确 route params 契约，参数缺失必须有兜底默认值。
4. 在宿主入口打开 Flutter 前调用对应平台的 `FlutterSwitchManager`。
5. 在宿主入口检查 `GLFlutterBoostManager` 引擎状态。
6. 明确原生兜底控制器或兜底方法。
7. Android 标准回滚入口使用 `pushFlutterPageOrFallback`，iOS 标准回滚入口使用带 `fallbackHandler` 的打开方法。
8. 初始化中排队时必须绑定来源页或来源容器，来源页已离开时取消本次打开。
9. 初始化超时、初始化失败或 Flutter 容器打开失败时必须执行原生兜底。
10. 同一路由初始化期重复点击必须去重或入口节流。
11. 在本文档对应平台“当前落地入口”表格新增映射。
12. 明确哪些历史入口仍保持原生，避免误判覆盖范围。
13. 验证 `enabled = true` 能打开 Flutter，`enabled = false` 能回原生。
14. 验证配置缺失、空字符串、非法 JSON 时默认回原生。
15. 验证 `enabled = true` 且引擎初始化中时，初始化成功只打开一次 Flutter，初始化失败或超时能回原生。

不得只注册 Flutter route，不接宿主入口回滚；也不得只在 Flutter 页面内部做兜底跳转。

---

## 9. 验证用例

### 9.1 通用验证

| 场景 | 预期 |
| --- | --- |
| `flutterRouteConfigs` 缺失 | 已接入入口回原生 |
| `flutterRouteConfigs` 为空字符串 | 已接入入口回原生 |
| `flutterRouteConfigs` 非法 JSON | 已接入入口回原生 |
| `enabled = false` | 已接入入口全部回原生 |
| `enabled = true` 且引擎已初始化 | 已接入入口打开 Flutter |
| `enabled = true` 且引擎正在初始化 | 标准回滚入口入队等待 |
| `enabled = true` 且引擎初始化中，随后初始化成功 | 只打开一次 Flutter |
| `enabled = true` 且引擎初始化中，随后初始化失败或超时 | 执行业务原生兜底页 |
| `enabled = true` 且 Flutter 容器打开失败 | 执行业务原生兜底页 |
| `enabled = true` 且引擎初始化中，用户切走来源页 | 取消本次打开，不补开 Flutter，也不串栈打开原生页 |
| `enabled = true` 且引擎初始化中，同入口连续点击 | 只保留一次待打开请求 |
| `enabled = true` 但引擎未初始化且不在初始化中 | 已接入入口回原生 |

### 9.2 业务验证

| 平台 | 业务 | `enabled = true` | `enabled = false` |
| --- | --- | --- | --- |
| iOS | 我的组织 | 暗黑主题入口打开 `flutter_mine_org_list` | 暗黑主题入口打开 `MineOrgNewViewController` |
| iOS | 流量充值 | 服务首页入口打开 `flutter_data_recharge_home` | 服务首页入口打开 `ServiceDataRechargeHomeViewController` |
| iOS | 在线延保 | 服务首页入口打开 `flutter_extend_warranty_home` | 服务首页入口打开 `ExtendWarrantyViewController` |
| Android | 我的组织 | 暗黑主题入口打开 `flutter_mine_org_list` | 暗黑主题入口打开 `MyOrganizationActivityV2` |
| Android | 流量充值 | 暗黑服务首页入口打开 `flutter_data_recharge_home` | 暗黑服务首页入口打开 `DataRechargeActivityV3` |
| Android | 在线延保 | 暗黑服务首页入口打开 `flutter_extend_warranty_home` | 暗黑服务首页入口打开 `WarrantyExtendedActivity` |

### 9.3 回归风险点

- 总开关关闭会影响所有已接入 Flutter 入口，不能用于单路由止损。
- 非服务首页流量充值入口仍是原生，测试时不要用这些入口判断 Flutter 是否开启。
- 配置字段缺失时会保留旧缓存；需要彻底改变线上状态时，应下发合法 JSON 并显式设置 `enabled`。
- `routeConfigs` 中写了某个 route 的 `enabled = false`，第一阶段客户端也不会按单路由关闭。
- Android 目前只覆盖暗黑服务首页的流量充值 / 在线延保入口；经典服务页继续原生，不作为 Flutter 开关验证入口。
- 初始化中排队不是无条件打开；来源页、Fragment 或 Activity 已失效时会取消本次跳转，避免串栈。
- 旧直接打开 API（如 `pushFlutterPage` / `pushFlutterPage:arguments:`）仅保留兼容，不代表新增生产入口可以跳过 fallback。

---

## 10. 后续增强方向

第一阶段长期维护期间，不默认引入以下能力；确需引入时按核心路由/生产配置变更处理，先给风险、回滚方案和 diff 预览。

| 能力 | 价值 | 风险 |
| --- | --- | --- |
| 路由级开关 | 可单独关闭某个 Flutter 页面 | 需要改 `FlutterSwitchManager` 解析和判断优先级 |
| 版本级控制 | 可屏蔽低版本客户端 | 需要统一版本比较规则 |
| 白名单/百分比灰度 | 可分批放量 | 需要稳定 hash 和用户 ID 口径 |
| 本地异常降级 | 单用户快速自救 | 需要健康上报、异常计数和恢复策略 |
| Flutter 稳定页兜底 | 原生退出后仍可回滚 Flutter | 需要维护稳定版页面目录和路由 |

当前第一阶段默认策略仍是：**远端总开关 + 引擎状态检查 + 原生页面兜底**。
