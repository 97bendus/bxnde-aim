# Changelog

## [0.2.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

## [0.2.1] - 2026-12-18

### Changed
- Requires bxnde-bridge 0.21.0 or newer.

### Fixed
- The aim could be switched on while dead or downed.
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

## [0.2.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-aim:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`, `grant`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

## [0.1.4] - 2026-12-18

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.

## [0.1.3] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

## [0.1.2] - 2026-12-16

### Changed
- Hungarian texts: the last English names are translated.

## [0.1.1] - 2026-12-15

### Changed
- Much lower client usage. When the aim is off, or you hold no gun, the script only checks a few times a second (0.00 ms in resmon).
- With a gun in hand, the every-frame loop only runs while you aim or shoot, and for 1.5 seconds after.
- A new lock target is searched 20 times a second instead of every frame.

## [0.1.0] - 2026-12-14

### Added
- First release.
- Aim lock: the camera pulls onto the closest target in a circle. Choose the aim point, strength and prediction.
- Sticky lock: the target is held until it dies, leaves the release circle or hides too long behind cover.
- Strong hold: while locked, the mouse cannot pull the camera away and there is no camera shake or recoil kick. Works with every camera distance.
- Silent aim: shots hit the target in its own circle without moving the camera. Hit chance, damage and through walls options.
- Access by Discord ID, ACE, framework group and the `bxnde-aim.use` ACE. Online player list with temporary give / take.
- FOV circle on screen with its own colours and a live preview on the panel.
- `/aim` and `/aim silent` to switch it on and off. The choice is remembered per player.
- In-game settings panel (`/aimconfig`) with a tutorial. Every page opens at the top, long menus fade at the bottom, 15 languages, automatic `bxnde_aim_settings` table.
- Server exports: GetSettings, OpenSettings, IsAllowed, SetAllowed, GetAllowedPlayers, RefreshAccess.
- Client exports: IsOpen, Close, IsAllowed, IsAimActive, IsSilentActive, SetAimActive, SetSilentActive, GetTarget.
- Events: `bxnde-aim:server:settingsSaved`, `bxnde-aim:server:accessChanged`, `bxnde-aim:client:accessChanged`, `bxnde-aim:client:toggled`, `bxnde-aim:client:targetChanged`, `bxnde-aim:client:silentShot`.
