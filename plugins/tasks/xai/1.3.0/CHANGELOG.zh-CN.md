---
changelogVersion: 1
plugin: "xai"
version: "1.3.0"
locale: "zh-CN"
---
# Changelog

## [1.3.0]

### Added

- 通过图片接口调用 `grok-imagine-image-2.0`，每次最多生成十张图。
- 编辑单张图片，或在一次编辑中组合最多五张参考图。
- 按分辨率和质量设置输出图片单价，并按张计收参考图费用。

### Migration

- 如需提供图片服务，请在任务计费中设置六档输出单价和参考图单价，再将 `grok-imagine-image-2.0` 添加到 xAI 渠道。
