---
changelogVersion: 1
plugin: "doubao"
version: "1.6.0"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.6.0]

### Added

- Seedance 2.5 Flash now supports video generation at `480p` and `720p`.
- Seedance 2.6 supports `720p`, `1080p` and `4k`. Seedance 2.6 Flash supports `480p`, `720p` and `1080p`.
- All three models reserve up to 30 seconds when the duration is automatic. The gateway settles the charge using the token count Ark returns.

### Migration

- Set a token price for each supported resolution on each new model, with separate rates for requests with and without reference video.
- Add the model IDs you want to offer to your Doubao or VolcEngine channel.
