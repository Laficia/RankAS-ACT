# RankAS-ACT

FF14国服狩猎带车插件，只用于记录点位，无任何自动化行为

> S触发小助手会更新act版，届时S触发窗口会关闭，目前为临时使用。

## 主要功能

- 用于 A/S 车点位记录功能。

## 开发者发版流程

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build-release.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File tools\sign-release.ps1 -Version 2.13.8 -Notes "简短说明"
```

先上传 Release `v<版本>` 附件，再覆盖上传 `main` 分支的 `act-manifest.json` 和 `README.md`。
