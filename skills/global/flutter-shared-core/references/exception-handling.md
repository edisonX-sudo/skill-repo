> 本文件是 Flutter 共享层接口异常处理的项目基线。命中网络异常、业务错误码、登录失效、403、原生错误交互对齐等任务时读取。本文件优先级高于通用经验，后续改异常逻辑前必须先对照。

# 异常处理基线

## 1. 对照来源

后续改 Flutter 异常处理时，必须先对照以下原生实现：

- `GinlongCloud/Base/BaseNetwork/BaseNetwork.m`
- `GinlongCloud/Utilites/URLRequestManager/URLRequestManager.m`
- `GinlongCloud/Utilites/Extensions/UIViewController+ShowAlertView.m`
- `GinlongCloud/Utilites/Extensions/NSObject+ShowError.m`
- `GinlongCloud/Utilites/iTools/GLFlutterBridgePlugin.m`

以及项目汇总文档：

- `docs/business/接口请求报错异常处理.md`

## 2. 共享协议层硬规则

### 2.1 业务成功判定不能回退

`ApiResponse` 不能只认 `code == 0`。必须继续按原生成功白名单处理：

- `0`
- `B0054`
- `B0053`
- `B0011`
- `B0055`
- `B0604`
- `R0000`
- `B0121`
- `B0132`
- `B0133`
- `B0600`

### 2.2 业务失败文案顺序不能回退

直接消费业务响应字典时，失败文案顺序必须是：

1. `message`
2. `msg`
3. `errorhappened`

Flutter 共享层必须继续同时保留 `msg` 和 `message`。

### 2.3 底层/HTTP 错误文案顺序不能回退

HTTP/底层错误必须继续按原生 `showError:` 规则解析：

1. 如果 `status == 403`，优先 `timeoutAndTry`
2. 否则 `NSLocalizedDescription`
3. 再 `msg`
4. 再 `message`
5. 最后 `errorhappened`

如果最终文案等于 `"Request failed: forbidden (403)"`，必须映射为 `v2_invalidUser`。

## 3. ApiErrorHandling 开关规则

### 3.1 只保留 silent / auto 两档

`ApiClient.post` / `postMultipart` 只允许两档错误策略：

- `ApiErrorHandling.silent`：默认值。普通业务/HTTP 错误不提示，原异常抛给页面；平台级错误仍由网络层兜底处理。
- `ApiErrorHandling.auto`：普通错误自动 Toast，平台级错误弹框/退登录或回根页；处理后统一抛 `ApiHandledException` 阻断业务链路。

禁止实现 `none` 或等价绕过档位。平台级 `Z0001 / forbidden / R0001` 永远不能被页面绕开。

### 3.2 ApiHandledException 边界

`ApiHandledException` 只解决一个问题：错误交互已经由 `net_client` 完成，但当前异步业务链路必须停止。

硬规则：

- 只能由 `net_client` 构造并抛出，API 模块和页面禁止构造。
- 页面/controller 捕获后只允许收尾 loading、分页回滚、保留旧数据或返回失败结果。
- 页面/controller 捕获后禁止再次 Toast、再次弹框、再次判断 `403/Z0001/R0001`。
- 全局未捕获错误入口必须静默 `ApiHandledException`，避免已处理错误继续上报或红屏。

### 3.3 allowBusinessCodes 规则

业务失败默认必须 throw。只有页面/模块明确要读取失败 `code` 做业务分支时，才允许在请求上传 `allowBusinessCodes`。

禁止用旧 `validateBusinessCode=false` 或等价方式放开全部业务失败。

## 4. 403 和登录失效规则

### 4.1 禁止把 HTTP 403 一律当登录失效

普通 `status == 403` 只能先映射 `v2_timeoutAndTry`。

只有 forbidden / token invalid 语义，才允许进入登录失效链路。

`request time out` 这种服务端时间差场景，不允许直接退登录。

### 4.2 默认特殊错误交互规则

`Z0001 / forbidden / R0001` 默认必须由 `net_client` 调用 `ApiErrorInteractionHandler`：

- 普通错误：`silent` 原样抛给页面，`auto` 自动 Toast
- `Z0001 / forbidden`：确认框 -> `OK` -> 宿主退出登录
- `R0001`：确认框 -> `OK` -> 回当前 Flutter 导航根页

页面层不能再自己重新定义“这个错误该弹框还是该 Toast”。

## 5. 页面 catch 规范

如果 controller/page 直接调用模块 API，并且错误会展示给用户，必须遵守：

1. 先捕获 `ApiHandledException`，只做 loading、分页、按钮状态或旧数据保留。
2. 普通错误只允许通过 `apiDisplayMessage(error)` 读取文案，禁止 `toString()`、硬编码或私有判断 503/超时/403。
3. 页面不得再调用 `ApiErrorInteractionHandler.handleIfNeeded(...)`。
4. 页面不得再直接写”403 就跳登录””网络错误统一弹固定文案”这类私有规则。

标准模板：

```dart
try {
  // 发起接口请求
} on ApiHandledException {
  // 平台级已处理；只收尾 loading、分页回滚、保留旧数据，不再 Toast 或弹框
} on ApiDescribedException catch (error) {
  // 普通错误统一用共享文案工具，禁止私有规则
  errorMessage = apiDisplayMessage(error);
} finally {
  loading = false;
  notifyListeners();
}
```

`auto` 档调用方原则上不写 `catch` 业务错误；只允许 `finally` 收 loading。一旦需要 `catch` 设置错误态、分页回滚或读取结果，就说明该请求应该用 `silent`。

### 5.1 错误文案辅助方法

共享工具方法统一从 `lib/net/api_error_utils.dart` 导出：

```dart
// 判断是否已由网络层处理；页面 catch 后只做状态收尾，不再 Toast
bool isApiHandledError(Object error)

// 提取可展示文案；ApiHandledException 返回空串避免重复展示
String apiDisplayMessage(Object error)
```

使用规则：

- 页面 catch 后优先走 `on ApiHandledException` 类型拦截，只有无法分类型时才用 `isApiHandledError` 作为后备判断。
- 文案统一用 `apiDisplayMessage(error)`，禁止 `error.toString()`、硬编码或私自判断错误类型拼文案。
- 禁止在 API 模块层调用或引用 `ApiHandledException`。

## 6. 工具类例外边界

以下类型不属于共享网络异常交互规则，不要强行统一成网络错误弹窗：

- `timezone_utils` 这类多级数据源降级
- `media_utils` 这类本地媒体权限/相册失败
- 页面自身的业务成功提示、删除确认、拨号确认、协议弹层

这些属于本地能力降级或页面专属交互，不等于共享异常策略缺失。

## 7. API 层假兜底规则

API 模块层返回值必须反映真实结果，禁止用空值掩盖失败：

| 接口类型 | 规则 |
|---|---|
| 详情/预览/校验模型 | 失败必须 throw 或返回 `Future<Model?>`，禁止 `Model.empty()` / `fromJson({})` 兜底 |
| 列表/分页 records 字段 | 字段为空可归一成空列表，但整个请求失败必须 throw |
| 提交/删除/更新 | 保持 `Future<void>`，失败必须 throw |
| 关键返回值（orderId、文件名、跳转地址等） | 为空直接 throw，禁止返回 `''` |
| `allowBusinessCodes` 显式放行的失败码 | 可正常返回 `ApiResponse`，页面读取 `code/data` 做业务分支 |

## 8. 改造前自检清单

改异常处理前，至少自检以下几点：

1. 有没有改动 `ApiResponse` 的成功判定或 `msg/message` 解析顺序。
2. 有没有把普通 `403` 错误误改成直接退登录。
3. 有没有在页面层绕开 `net_client`，自己重新定义特殊错误交互。
4. 有没有把 `ApiHandledException` 放到 API 模块或页面里构造。
5. 有没有把本地能力失败错误误并入共享网络异常策略。
