# PickupCode Releases

PickupCode（取件助手）的公开下载仓库。这里仅存放已发布的安装包、`SHA256SUMS` 与发布说明，不包含应用源码、密钥、签名材料或构建日志。应用源码仓库为私有。

- 最新版本：[latest Release](https://github.com/huandc/PickupCode-releases/releases/latest)
- 全部版本：[Releases](https://github.com/huandc/PickupCode-releases/releases)
- 应用内“关于 → 版本更新”会直接打开最新 Release 页面；应用本身不联网。

## 下载

每个 Release 通常包含：

- `PickupCode-<version>-release.apk`：正式签名包，推荐安装。
- `PickupCode-<version>-debug.apk`：调试包，仅用于排查问题；签名不同，不能覆盖安装正式包。
- `SHA256SUMS`：安装包的 SHA-256 校验值。

## 校验

在下载文件所在目录执行：

```sh
sha256sum -c SHA256SUMS
```

macOS 可使用：

```sh
shasum -a 256 -c SHA256SUMS
```

## 安装提示

- 支持 Android 8.0（API 26）及以上。
- 首次安装未知来源 APK 时，系统可能要求允许当前浏览器或文件管理器安装应用。
- 正式包签名证书 SHA-256 指纹：`11:B7:45:89:18:41:47:EF:D2:00:01:B2:DB:5F:D4:07:58:5A:E3:19:B9:51:CD:DC:F4:3D:ED:EA:1E:B3:74:42`。请与 `apksigner verify --print-certs` 的结果核对。
- 若设备上已安装不同签名的旧版本（例如调试包或历史未签名包），Android 无法覆盖安装；请先备份并卸载旧版本再安装（卸载会丢失本地数据）。
- 应用本地优先、不申请网络权限，不上传短信或图片。详细隐私说明与版本变化见各 Release 说明。
