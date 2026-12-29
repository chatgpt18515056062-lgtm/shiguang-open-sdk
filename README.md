<div align="center">

# Shiguang Open Platform SDK · 拾光开放平台

**Two AI imaging products. One unified open integration. · 两款影像产品，一套开放接入。**

Embeddable AI scene photography & personal magazine customization SDK for partner H5 apps, WeChat Mini Programs, and native WebViews.

[![Release](https://img.shields.io/github/v/release/chatgpt18515056062-lgtm/shiguang-open-sdk?style=flat-square&color=007aff)](https://github.com/chatgpt18515056062-lgtm/shiguang-open-sdk/releases/latest)
[![Version](https://img.shields.io/badge/SDK-v1.2.0-111317?style=flat-square)](https://github.com/chatgpt18515056062-lgtm/shiguang-open-sdk/releases/latest)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-6e6e73?style=flat-square)](./LICENSE)

[Official Portal](https://www.miraclemoment.online/#/pages/shiguang/index) · [Integration Guide](./docs/INTEGRATION.md) · [Online Docs](https://www.miraclemoment.online/sgyx/docs/) · [Download SDK v1.2.0](https://github.com/chatgpt18515056062-lgtm/shiguang-open-sdk/releases/latest)

</div>

---

## Products / 双产品矩阵

| Product | Description | Live Demo (No Credentials Required) |
| :--- | :--- | :--- |
| **拾光印象 (Scene Imaging)** | Transform everyday photos into stylized scenes ready for framed prints, badges, and magnets. | [Try Demo](https://www.miraclemoment.online/sgyx/?channelId=demo&uid=guest) |
| **拾光相册 (Personal Magazine)** | Curate photo sets into print-ready lightweight hardcover personal magazines. | [Try Demo](https://www.miraclemoment.online/sgyx/album/) |

| 拾光印象 · Scene Imaging | 拾光相册 · Personal Magazine |
| :---: | :---: |
| ![Shiguang Impression](./assets/shiguang-impression.jpg) | ![Shiguang Album](./assets/shiguang-album.jpg) |

---

## Integration Principles / 接入原则

- **Unified Entry Signing**: One `HMAC-SHA256` entry signature spec across WeChat Mini Program `web-view`, H5 SDK, and native App WebView.
- **Bring Your Own Checkout**: Payments, product catalog, and shipping stay entirely inside the partner's own system.
- **Server-to-Server Fulfillment**: Retrieve print-ready artwork and confirm/reconcile orders via Partner REST APIs.
- **Demo Sandbox**: Test end-to-end UX instantly with demo URLs before requesting production credentials (`channelId` & `appSecret`).

See the complete 6-step developer guide in **[docs/INTEGRATION.md](./docs/INTEGRATION.md)** or download `shiguang-h5sdk-latest.zip` from **[Releases](https://github.com/chatgpt18515056062-lgtm/shiguang-open-sdk/releases/latest)**.

## License

Shiguang Open Platform SDK and its backend services are proprietary (`All Rights Reserved`, see [LICENSE](./LICENSE)). This repository hosts public SDK releases, documentation, and partner feedback.
