# RankAS-ACT

纯 ACT 版 FF14 国服狩猎悬浮窗（A 车 / S 车独立双窗口）+ 内置自动特征码偏移扫描的真 `<flag>` 坐标链接转换。  
不依赖卫月（Dalamud），不需要自己搭建外网服务器，全部功能打进单个 `RankAS.ACT.dll`。

## 主要功能

- **A 车 / S 车两个独立悬浮窗**：左右并排弹出，可分别开关、定位、缩放；后端按模块分片合并保存，两边操作互不覆盖，主题/宏/触发人预填等设置自动同步。
- **卫月原版紧凑 ImGui 风格**：支持经典深色、澄澈蓝、典雅白三套主题。
- **内置真 `<flag>` 自动偏移扫描**：连接游戏进程时按 PE 特征码自动定位消息解析与分线偏移，国服小更新通常无需重编插件。
- **完整狩猎车与点位工具**：雀巢实时同步与 A 怪击杀核对、47 图交互式狩猎地图、S 车带车倒计时与排队/分流胶囊、点位中心（狭缝 / 挂机 S / 奇里格 / SS 前置 18 图）、11 组中文 S 怪触发计数器、HHT/HHS 分享码导入导出。
- **远程签名自动更新**：启动后后台检查本仓库 `act-manifest.json`，发现新版只做提示，点击下载后强制校验大小、`SHA-256` 与 `RSA-3072` 数字签名，退出 ACT 时或点重启自动替换旧 DLL（车表和设置在 `%APPDATA%\ACT\RankAS-Helper\`，升级不丢失）。

## 安装与使用

1. 前提：电脑已安装并启用了 `FFXIV_ACT_Plugin` 与 `OverlayPlugin`（需一键直接发聊天、多行宏与 SS 自动播报再开 `PostNamazu` 鲶鱼精邮差，不开会自动改为复制到剪贴板）。加载顺序无强制要求，放在鲶鱼精前面或后面都会通过本机端口自动连通。
2. 从 [Releases](https://github.com/Laficia/RankAS-ACT/releases/latest) 下载 `RankAS-Helper-ACT-<版本>-SingleFile.zip`，解压后将 `RankAS.ACT.dll` 放到固定文件夹并在 ACT 插件列表中启用。
3. 若之前装过旧版 `LiteralMapLink.ACT.dll`，请先移除以免重复注入。
4. 切到 ACT 的「RankA/S Helper」标签页，点击 **「一键添加 A+S 双悬浮窗（推荐）」**。
5. 需要将坐标自动转为游戏内可点击蓝链时，点击「加载并启用真链接转换」（请勿与卫月同类功能同时开启）。

## 开发者发版流程

```powershell
# 1. 打包并编译唯一单文件 RankAS.ACT.dll
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build-release.ps1

# 2. 用本机离线私钥签名并生成 act-manifest.json
powershell -NoProfile -ExecutionPolicy Bypass -File tools\sign-release.ps1 -Version 2.2.0 -Notes "更新说明"
```

将 `dist\act-manifest.json` 推到本仓库 `main` 分支，并将 `dist\RankAS.ACT.dll`、`dist\RankAS-Helper-ACT-<版本>-SingleFile.zip` 上传到对应的 Release 标签 `v<版本>`。  
（签名私钥仅作者离线保存，仓库与 DLL 内只包含公钥。）

## 上游许可

基于 img02/HuntHelper（MIT）、Laficia/RankAS-Helper、Asvel/ffxiv-literal-map-link（AGPL-3.0）及 MinHook。详见 `assets/` 下许可文件。
