# RankAS-ACT

纯 ACT 版 FF14 国服狩猎悬浮窗（A/S 独立双窗 + 双翼快捷悬浮条 + S 怪触发悬浮窗）+ 内置自动特征码偏移扫描的真 `<flag>` 坐标链接转换。  
不依赖卫月（Dalamud），不需要自建外网服务器，全部功能打进单个 `RankAS.ACT.dll`。

## 主要功能

- **S 怪触发悬浮窗（`/overlay/s-trigger`）**：独立可关闭的紧凑数字微卡，覆盖 2.0～7.0 全部 47 张 S 怪地图。支持聊天日志自动计数（击杀、采集、舍弃堆叠、HQ 制造，45 分钟自动过期并持久化）、危命连次/互斥/95 级占位追踪、努纽努维 1 小时无失败倒计时、天外天垓附近 10m 小异亚人数清点、ET/月相窗口提示，以及 S 怪击杀自动清零。
- **A/S 独立双窗与双翼快捷悬浮条**：主窗左右并排弹出，另可单独开启 `RankA QuickBar` / `RankS QuickBar`；支持固定常用宏到底部停靠栏，精简右键菜单支持撤回、S 车添加/修改触发人和三档透明切换；堵车模式下换图首只自动显示「等待」并改发等待宏，A 车转站自动计算下一转站目标。
- **点位中心与狩猎工具**：点位中心整合为「狭缝点位 / 挂机点位（含奥山奇里格）/ SS 前置」三标签页，先秒出计时再后台补点并缓存 15 分钟；全模块统一熊站服务器排序（陆行鸟 → 猫小胖 → 莫古力 → 豆豆柴）；A 车打开录制时会从雀巢历史一次性补全仍存活的旧点（4A 默认 7.5 小时，其他默认 24 小时，排除已击杀），每 30 秒仍只刷实时接口，并防止 30 分钟内刚击杀的 A 怪复活；内置 A 车自动播报（80%/30%）、动态 `<水晶坐标>` 转站宏、47 图狩猎地图，以及兼容原版/魔改版 HHT 与 Arank 的分享码导入导出。
- **内置真 `<flag>` 自动偏移扫描**：连接游戏进程时按 PE 特征码自动定位消息解析与分线偏移，国服小更新通常无需重编插件。
- **卫月原版紧凑样式与远程签名更新**：经典深色、澄澈蓝、典雅白三套主题；启动后后台检查本仓库 `act-manifest.json`，发现新版只做提示，下载后强制校验大小、`SHA-256` 与 `RSA-3072` 数字签名，退出 ACT 时或点重启自动替换旧 DLL（车表和设置在 `%APPDATA%\ACT\RankAS-Helper\`，升级不丢失）。

> 说明：纯 ACT 版不控制游戏内角色移动与自动传送，因此不包含卫月版的巡逻补全、奖励结算补发与整图打完自动传送；当前客户端若未适配 FATE 内存布局，危命类触发卡片会自动切为手动模式，保留 `−/+` 与重置操作。

## 安装与使用

1. 前提：电脑已安装并启用了 `FFXIV_ACT_Plugin` 与 `OverlayPlugin`（需一键直接发聊天、多行宏与 SS 自动播报再开 `PostNamazu` 鲶鱼精邮差，不开会自动改为复制到剪贴板）。加载顺序无强制要求，放在鲶鱼精前面或后面都会通过本机端口自动连通。
2. 从 [Releases](https://github.com/Laficia/RankAS-ACT/releases/latest) 下载 `RankAS-Helper-ACT-<版本>-SingleFile.zip`，解压后将 `RankAS.ACT.dll` 放到固定文件夹并在 ACT 插件列表中启用。
3. 若之前装过旧版 `LiteralMapLink.ACT.dll`，请先移除以免重复注入。
4. 切到 ACT 的「RankA/S Helper」标签页，点击 **「一键添加 A+S 双悬浮窗（推荐）」**；需要快捷条或 S 怪触发窗时点击旁边的「A 快捷条」「S 快捷条」「S 触发窗」。
5. 需要将坐标自动转为游戏内可点击蓝链时，点击「加载并启用真链接转换」（请勿与卫月同类功能同时开启）。

## 开发者发版流程

```powershell
# 1. 打包并编译唯一单文件 RankAS.ACT.dll
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build-release.ps1

# 2. 用本机离线私钥签名并生成 act-manifest.json
powershell -NoProfile -ExecutionPolicy Bypass -File tools\sign-release.ps1 -Version 2.6.0 -Notes "更新说明"
```

先将 `dist\RankAS.ACT.dll`、`dist\RankAS-Helper-ACT-<版本>-SingleFile.zip` 上传到对应的 Release 标签 `v<版本>` 并发布，再将 `dist\act-manifest.json` 推到本仓库 `main` 分支。  
（签名私钥仅作者离线保存，仓库与 DLL 内只包含公钥。）

## 上游许可

基于 img02/HuntHelper（MIT）、Laficia/RankAS-Helper、Asvel/ffxiv-literal-map-link（AGPL-3.0）及 MinHook。详见 `assets/` 下许可文件。
