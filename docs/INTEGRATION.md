# 拾光开放平台接入说明（v1.2.0）

在线交互版：[https://www.miraclemoment.online/#/pages/shiguang/guide](https://www.miraclemoment.online/#/pages/shiguang/guide) · 完整文档：[https://www.miraclemoment.online/sgyx/docs/](https://www.miraclemoment.online/sgyx/docs/)

## 两款产品入口

- **拾光印象**：`https://www.miraclemoment.online/sgyx/`
- **拾光相册**：`https://www.miraclemoment.online/sgyx/album/`

## 接入原则

1. **支付与商品**：由合作方自有收银台与商品库完成，拾光不收取款项。
2. **收货信息**：由合作方收集；本平台按已确认意向交付制作所需文件。
3. **用户身份**：以合作方提供的 `uid` 为准；正式入口须由合作方服务端签发签名。

## 01 · 入口签名

演示渠道无须 `ts` / `sign`；正式渠道须附带签名，时间窗默认 10 分钟。

```text
印象：https://www.miraclemoment.online/sgyx/?channelId=YOUR_CHANNEL&uid={用户ID}&ts={秒}&sign={签名}
相册：https://www.miraclemoment.online/sgyx/album/?channelId=YOUR_CHANNEL&uid={用户ID}&ts={秒}&sign={签名}

sign = HMAC_SHA256(appSecret, channelId + "\n" + uid + "\n" + ts)
```

签名须在服务端计算，输出小写十六进制。多语言示例（Node.js / Java / Python）见 SDK ZIP 包内 `examples/`。

## 02 · 微信小程序 web-view（印象）

```text
https://www.miraclemoment.online/sgyx/?channelId=YOUR_CHANNEL&uid={用户ID}&ts={秒}&sign={签名}&checkoutPath=/pages/sg-checkout/index
```

- 小程序须为企业主体，业务域名添加 `www.miraclemoment.online`，校验 TXT 交由我方放置根目录。
- `appSecret` 不得写入小程序前端。
- 结算页读取 `intentId`，服务端调用 `GET /sgyx/api/partner/orders/:intentId` 取得印刷稿，收款成功后 `POST .../confirm`。

## 03 · H5 / SDK 打开

```js
ShiguangSDK.open({
  channelId, uid, ts, sign,
  onOrder(intent) { /* 进入合作方结算 */ },
  onClose() {},
  onEvent(name, payload) {}
});
```

## 04 · 原生 App WebView

直接加载已签发入口 URL，允许访问相册与相机；通过 `postMessage` / `ReactNativeWebView` / `webkit.messageHandlers.shiguang` 回传 `onOrder`：

```json
{ "source": "shiguang", "type": "order", "payload": { "intentId": "oi_..." } }
```

## 05 · 拾光相册入口

```text
https://www.miraclemoment.online/sgyx/album/?channelId=YOUR_CHANNEL&uid={用户ID}&ts={秒}&sign={签名}
```

## 06 · 服务端 API

基础路径 `/sgyx/api`。Partner 请求须带 `X-Channel-Id`、`X-Timestamp`（毫秒）、`X-Sign`：

```text
GET  /sgyx/api/partner/orders/:intentId
POST /sgyx/api/partner/orders/:intentId/confirm
POST /sgyx/api/partner/orders/:intentId/cancel
GET  /sgyx/api/partner/orders
GET  /sgyx/api/partner/export
GET  /sgyx/api/partner/reconciliation
```

签名算法：`HMAC_SHA256(appSecret, METHOD + "\n" + 完整路径 + "\n" + timestamp + "\n" + SHA256(body))`。
