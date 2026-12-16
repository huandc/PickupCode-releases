<div align="center">

# PickupCode · 取件助手

**本地优先的 Android 取件码整理工具**<br>
从短信中识别取件码，管理待取件，支持二维码分享/扫码与相册选图。

[![Latest release](https://img.shields.io/github/v/release/huandc/PickupCode-releases?style=for-the-badge&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=2456C5)](https://github.com/huandc/PickupCode-releases/releases/latest)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)

[**下载最新版本**](https://github.com/huandc/PickupCode-releases/releases/latest) · [历史版本](https://github.com/huandc/PickupCode-releases/releases)

</div>

---

## 下载

| 文件 | 用途 |
| :--- | :--- |
| `PickupCode-*-release.apk` | 正式签名包，**推荐安装** |
| `PickupCode-*-debug.apk` | 调试包，仅用于排查问题 |
| `SHA256SUMS` | 安装包完整性校验 |

> 正式包与调试包签名不同，无法相互覆盖安装。

## 安装

- 支持 **Android 8.0（API 26）及以上**。
- 首次安装如遇提示，请允许浏览器或文件管理器安装未知来源应用。
- 切换签名或从调试包改用正式包时，请先备份并卸载旧版本；卸载会清空本地记录。

## 校验

```sh
sha256sum -c SHA256SUMS
# macOS
shasum -a 256 -c SHA256SUMS
```

<details>
<summary>正式包签名指纹</summary>

```text
11:B7:45:89:18:41:47:EF:D2:00:01:B2:DB:5F:D4:07:58:5A:E3:19:B9:51:CD:DC:F4:3D:ED:EA:1E:B3:74:42
```

可用 `apksigner verify --print-certs <apk>` 查看并核对。
</details>

---

<div align="center">
<sub>仅发布安装包与发布说明 · 本地优先，不上传数据</sub>
</div>
