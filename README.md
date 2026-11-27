# 童话海岸：梦想小镇 — iOS 壳

这是一个 WKWebView 壳，把网页版游戏《童话海岸：梦想小镇》包成 iOS 应用。

- 应用名：童话海岸：梦想小镇
- Bundle ID：`com.fairytale.coast.town`
- 版本：1.0 (1)
- 最低系统：iOS 15.0，iPhone + iPad
- 游戏文件在 `TongHuaHaiAn/web/`（`index.html` + `three.min.js` + `assets/*.wav`），全部离线可用
- App 图标：主角近景肖像（第六版定稿），主图在 `TongHuaHaiAn/icon-master.png.b64`（base64），CI 里用 `sips` 派生各尺寸

## 构建

GitHub Actions（`.github/workflows/build-ipa.yml`）：推送到 `main` 即在 macOS runner 上用 Xcode 编译**未签名**的 Release 包（`CODE_SIGNING_ALLOWED=NO`），打成 `.ipa`，上传为 workflow artifact；同时把 IPA 按 512KB 切块、base64 后推到 `dist` 分支（附 `manifest.txt` 与 `build-status.txt`），便于取回。

## 安装（用户自己签名）

这个 IPA 是**未签名**的，不能直接安装。签名办法（二选一）：

1. **AltStore / Sideloadly**：用自己的 Apple ID 签名后安装到 iPhone／iPad（免费 Apple ID 签名有效期 7 天，需定期刷新；付费开发者账号 1 年）。
2. **Mac + Xcode**：把 `.app` 解压出来，用 Xcode 的 Devices and Simulators 安装，或用 `codesign` + `xcodebuild` 重新签名。

更新安装时请用同一个签名，否则系统会拒绝覆盖安装。
