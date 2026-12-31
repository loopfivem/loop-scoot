# Changelog - LOOP Scoot

## 1.41.1

- Fixed the station menu, prompts and `loop` notifications not showing: the interface page was loading two files under their old names. Players could get stuck at a station.
- Fixed unlimited money with the collector job when rentals are free. You can no longer collect your own rental, and customer rentals now pay `Config.Collection.payPerRental` (`0` by default) instead of `payPerScooter`.
- Fixed ESX payments being refused ("money adapter unavailable") when the framework returns player methods through exports.
- Collected rentals no longer join the job fleet, so they do not respawn forever.
- Update: replace the resource folder and keep your own settings. If you keep your old `shared/collection_config.lua`, customer rentals pay `0`.
- Thanks to AnthoHansen for both reports.

## 1.41.0 - GitHub release

- Published on GitHub: https://github.com/loopfivem/loop-scoot
- New release check in the server console, turned off with `setr loop_scoot_versioncheck false`.
- License file is now the standard MIT text (`LICENSE`), third-party notes moved to `ASSETS.md`.

## 1.40.9 - public open-source release

- Released free and open source under the MIT license. No Asset Escrow, no encrypted file, no minified interface file.
- Removed the third-party work polo (models, textures, clothing metadata and manifest entries) and the clothing diagnostic command. The collector uniform now uses vanilla freemode components (see `Config.Collection.uniform`).
- Interface assets renamed: `web/loop-overlay.css` and `web/loop-overlay.js`, fonts `LS Loop Display` and `LS Loop Text`, CSS variables `--lo-*`, NUI messages `loop:*` (Lua and JavaScript sides).
- Removed the optional integration with an external base resource (notifications, progress bar, prompts, phone, rental contracts, key bridge). Standalone, ESX, QBCore, Qbox and ox paths are unchanged. `Config.NativePhone` is `false` by default; set `{ resource = 'your-phone' }` to use a phone that exports `isPhoneOpen` and opens the station dialog through the `open` export.
- Key mapping labels translated to English.
- Support and downloads: https://discord.gg/loopdev
