# [2.11.0] - 16.12.2026

### ⚠ Breaking Changes

- Update FastMCP Server provider to v2.1.22 (by @trudenboy in [#5175](https://github.com/music-assistant/server/pull/5175))
- Update MSX Bridge provider from v1.4.9 to v1.6.2 (by @trudenboy in [#5868](https://github.com/music-assistant/server/pull/5868))
- Bump `aiosendspin` to 12.0.0 and remove legacy device management (by @maximmaxim345 in [#8397](https://github.com/music-assistant/server/pull/8397))
- Guest accounts can no longer control players and queues (by @MarvinSchenkel in [#8437](https://github.com/music-assistant/server/pull/8437))

Read all about this release in our [release blog](https://www.music-assistant.io/blog/2026/12/16/music-assistant-2-11/), or see the [release notes](https://github.com/music-assistant/server/releases/tag/2.11.0) for the full list of changes.


# [2.10.16] - 10.12.2026

## ⚠️ Important Notes

This release fixes security issues in orjson, the JSON library Music Assistant uses, that were publicly disclosed today ([details](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)). Please update as soon as possible.

---

## 📦 Stable Release

_Changes since [2.10.15](https://github.com/music-assistant/server/releases/tag/2.10.15)_

### 🐛 Bugfixes

- Use the patched meteorjson fork in place of orjson (by @marcelveldt in [#8883](https://github.com/music-assistant/server/pull/8883))

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@marcelveldt


# [2.10.15] - 02.12.2026

## ⚠️ Important Notes

This is the last patch release of 2.10! Version 2.11 lands on December 16th, and we're throwing a release party at 21:00 CET. Keep an eye on the socials to join.

---

## 📦 Stable Release

_Changes since [2.10.14](https://github.com/music-assistant/server/releases/tag/2.10.14)_

### 🐛 Bugfixes

- Keep a WiiM seek from jumping ahead by the previous stream's position (by @GoatsAndMonkeys in [#7271](https://github.com/music-assistant/server/pull/7271))
- Give each self-titled album its own folder in Local files (by @OzGav in [#8294](https://github.com/music-assistant/server/pull/8294))
- Fix WebDAV setup failing for a share served at the server root (by @OzGav in [#8295](https://github.com/music-assistant/server/pull/8295))
- Turn Smart Fades off on systems below its recommended hardware (by @marcelveldt in [#8369](https://github.com/music-assistant/server/pull/8369))
- Back off when refreshing the SoundCloud access token fails (by @MarvinSchenkel in [#8434](https://github.com/music-assistant/server/pull/8434))

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@GoatsAndMonkeys, @MarvinSchenkel, @OzGav, @marcelveldt
