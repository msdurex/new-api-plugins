---
changelogVersion: 1
plugin: "xai"
version: "1.3.0"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.3.0]

### Added

- Generate up to ten images per request with `grok-imagine-image-2.0` through the Images API.
- Edit an image or combine up to five reference images in a single edit.
- Price outputs by resolution and quality and charge separately for each reference image.

### Migration

- To offer the image model, set its six output prices and input image price in task pricing, then add `grok-imagine-image-2.0` to the xAI channel.
