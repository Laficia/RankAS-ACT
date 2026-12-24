# RankAS-ACT

纯 ACT 版 FF14 国服狩猎插件，全部功能打进单个 `RankAS.ACT.dll`，不依赖卫月，无需自建服务器。

## 主要功能

- **单一主悬浮窗 + 多模块切换**：启用插件默认自动添加到 OverlayPlugin（`http://127.0.0.1:18529/overlay`），顶部模块栏可一键切换 A车 / S车 / S触发 / 快捷条 / 点位中心 / 狩猎地图 / 工具宏；点 `×` 直接真隐藏，在 ACT 插件页顶部可快速开关或直达任意模块（也保留可选的单独小窗）。
- **设置全部移至 ACT 插件页**：皮肤主题（默认「澄澈蓝」，可切经典深色 / 典雅白）、背景与地图底图透明度滑块、录制与联动、发送方式、地图分线均在原生 WinForms 标签页里调节，修改即时同步到悬浮窗。
- **真 `<flag>` 默认自动启用**：连接游戏后自动启用并绑定 ACT 解析插件（`FFXIV_ACT_Plugin`）所选的游戏进程，无需手动点击集成；支持特征码自动定位偏移。
- **狩猎与触发工具**：A 车开录时一次性从雀巢历史补全仍存活旧点（4A 7.5 小时 / 其他 24 小时，排除已击杀，防 30 分钟内复活），每 30 秒只刷实时接口；S 怪触发微卡覆盖 47 张地图（自动计数、危命追踪、1h 无失败计时、小异亚 10m 去重）；点位中心两阶段加载与 15 分钟缓存；兼容 HHT 与 Arank 分享码。
- **远程更新**：后台检查 `act-manifest.json`，下载后校验 SHA-256 与 RSA-3072 签名。如更新失败，请开启网络代理后重试。

## 安装与使用

1. 确保已启用 `FFXIV_ACT_Plugin` 与 `OverlayPlugin`（需一键发聊天、多行宏与 SS 自动播报再开 `PostNamazu`，不开会自动复制到剪贴板）。
2. 从 [Releases](https://github.com/Laficia/RankAS-ACT/releases/latest) 下载 `RankAS-Helper-ACT-<版本>-SingleFile.zip`，解压后将 `RankAS.ACT.dll` 放进 ACT 插件列表并启用。
3. 主悬浮窗默认自动添加并显示（蓝色皮肤）；如需调整设置、开关窗口或切换模块，切到 ACT 的「RankA/S Helper」标签页即可。

## 开发者发版流程

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build-release.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File tools\sign-release.ps1 -Version 2.7.0 -Notes "简短说明"
```

先上传 Release `v<版本>` 附件，再覆盖上传 `main` 分支的 `act-manifest.json` 和 `README.md`。
