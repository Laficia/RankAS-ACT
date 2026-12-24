# RankAS-ACT

纯 ACT 版 FF14 国服狩猎插件，全部功能打进单个 `RankAS.ACT.dll`，不依赖卫月，无需自建服务器。

## 主要功能

- **A / S 独立双窗 + 内部功能一体**：默认自动添加 `RankA Helper`（整合 A车 / 快捷条 / 狩猎地图 / 工具宏）与 `RankS Helper`（整合 S车 / 快捷条 / 点位中心 / 狩猎地图 / 工具宏）；各自右上角点 `×` 直接隐藏，在 ACT 插件页可一键开关或直达任意模块。
- **独立 S 怪触发计数器（默认开启，到图自动弹出）**：进入 21 张有计数 / 危命 / 1h 无失败 / 小异亚追踪项的对应地图自动弹出 `RankS Trigger`，离开自动隐藏；点 `×` 本图不再重复弹出。
- **狩猎地图自由切换**：打开默认定位玩家当前所在地图；提供自绘「版本 + 地图网格」切换浮层、上/下一张按钮与「回当前」按钮，解决透明窗原生下拉框无法操作的问题。
- **设置全部移至 ACT 插件页**：皮肤（默认澄澈蓝，可切经典深色 / 典雅白）、窗口与地图底图透明度滑块、录制与联动、发送方式、地图分线均在原生控件页调节并即时同步。
- **真 `<flag>` 默认自动启用**：自动绑定 ACT 解析插件（`FFXIV_ACT_Plugin`）所选的游戏进程，无需手动点击集成。
- **狩猎工具与远程更新**：A 车开录时从雀巢历史一次性补全存活旧点（4A 7.5 小时 / 其他 24 小时，排除已击杀，防 30 分钟内复活）；点位中心两阶段加载与 15 分钟缓存；兼容 HHT 与 Arank 分享码；远程更新支持 SHA-256 与 RSA-3072 签名校验。如更新失败，请开启网络代理后重试。

## 开发者发版流程

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build-release.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File tools\sign-release.ps1 -Version 2.8.0 -Notes "简短说明"
```

先上传 Release `v<版本>` 附件，再覆盖上传 `main` 分支的 `act-manifest.json` 和 `README.md`。
