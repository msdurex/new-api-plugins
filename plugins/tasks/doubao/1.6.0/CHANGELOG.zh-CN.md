---
changelogVersion: 1
plugin: "doubao"
version: "1.6.0"
locale: "zh-CN"
---
# Changelog

## [1.6.0]

### Added

- Seedance 2.5 Flash 支持生成 `480p` 和 `720p` 视频。
- Seedance 2.6 支持 `720p`、`1080p` 和 `4k`，Seedance 2.6 Flash 支持 `480p`、`720p` 和 `1080p`。
- 三款模型在自动选择时长时均按最长 30 秒预扣，完成后按方舟返回的实际 Token 数结算。

### Migration

- 为每款新模型支持的各档分辨率设置 Token 单价，分别填写带参考视频和不带参考视频的价格。
- 在豆包或火山引擎渠道中添加需要开放的模型 ID。
