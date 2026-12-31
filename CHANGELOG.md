# Changelog

Changes are recorded by release, newest first. Dates use YYYY-MM-DD.
This log starts with v0.3.5; earlier releases remain in GitHub Releases.

## [Unreleased]

## [0.3.12] - 2026-12-31

### Added

- Added the GM's **Manual Dice Entry** setting with **None** (default), **Critical only**, and **All**. Review pending damage with **Auto Apply** off and choose **Edit Result** on a result die to enter a value.

- Added the GM's **Damage roll hooks (Advanced)** option. **Compatibility** lets selected native damage hooks transform the roll before DWB presents results. **Default** keeps the standard DWB flow.

### Changed

- Recorded the published support forum and Forge item 3793 publication: approved build #1 on Live and ACTIVE/listed, verified by the coordinator on 2026-11-20. Independent Updater download testing remains outstanding. Documentation only; no binary or tag change.

- Aligned English/Turkish usage guides and Forge description with concrete whole-hit examples, complete settings/persistence details, reroll and critical-die guidance, and saved-layout workflow. Documentation only; v0.3.11 binaries are unchanged.

## [0.3.11] - 2026-11-20

### Fixed

- Package the MIT license as LICENSE.txt inside the extension to comply with Forge file-type rules; repository/source license remains LICENSE.

### Changed

- Reject unsupported extension-package file types during builds. Runtime/UI behavior is unchanged from v0.3.10; guides identify the screenshot and live-test provenance.


## [0.3.10] - 2026-11-20

### Added

- Forge listing and forum drafts, distribution guidance, and explicit compatibility/test boundaries.
- Product images and cover provenance for Forge publication.

### Fixed

- Read the native weapon ammo value by its full DB path and normalize serialized before-count metadata; ranged attacks no longer raise a number/string comparison error.

### Changed

- Refreshed the usage guides and current acceptance-test summary; kept historical evidence separate.
- Included Forge documentation and images in the clean source archive.

## [0.3.9] - 2026-11-17

### Added

- Auto Apply beside Roll applies validated damage as soon as the dice land. It starts enabled and remembers each user's last choice locally for the campaign.
- Confirm Hit shows whether Cancel leaves already-spent ammo spent or dismisses the request before the Workbench counts ammo.

### Fixed

- Confirmed ranged damage advances the native weapon ammo tracker once per shot if the attack or damage handler did not advance it.
- Critical damage doubles Better Combat Effects Gold's Sneak Attack dice once.

## [0.3.8] - 2026-11-03

### Fixed

- Roll and Reroll now publish validated dice totals to chat before Apply. Anyone who can see the throw can see its total; the roller always receives their own total, including private throws.
- Apply's native damage-roll message follows the throw's visibility instead of inheriting the host GM's hidden-roll setting. Unrelated native messages and target-defense policies remain unchanged.

## [0.3.7] - 2026-11-02

### Fixed

- Ordinary player throws and rerolls stay visible when the GM hides GM rolls or disables result messages. Show results to players (including Friendly) continues to govern native result messages, without hiding physical player dice. Explicit secret/tower rolls and hidden GM rolls retain their secrecy.

## [0.3.6] - 2026-10-20

### Added

- Auto-reroll thresholds in the die context menu, with selected-state indicators and saved-layout persistence.
- Private Undo audit messages for the GM and the request owner, listing discarded dice and results.
- An initially off x2 toggle beside Apply, using the native damage multiplier.

### Fixed

- Staged dice visibility now follows FG's Show results to players policy, while retaining hidden/tower and GM-roll privacy.
- Native reroll modes and die colors survive drops, critical copies and throw transport.
- Native discarded reroll attempts are validated and excluded from totals while retaining their order and history in result tooltips.

### Documentation

- Remove the mouse pointer and blue automation halo from the Critical damage-type screenshot.

## [0.3.5] - 2026-10-19

### Added

- A red native FG chat announcement on campaign load displaying the Damage Workbench version and logo.
- An original crimson die and anvil logo for chat and the usage guides.
- Explicit version coverage in both English and Turkish usage guides.
- A changelog and release checklist for this and future updates.

### Changed

- The source archive includes the changelog and current illustrated usage guides.
- Package builds check that the load-message version matches extension metadata.

[Unreleased]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.12...HEAD
[0.3.5]: https://github.com/alperozisik/FG-Damage-Workbench/releases/tag/v0.3.5

[0.3.6]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.5...v0.3.6

[0.3.7]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.6...v0.3.7

[0.3.8]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.7...v0.3.8

[0.3.9]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.8...v0.3.9

[0.3.10]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.9...v0.3.10

[0.3.12]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.11...v0.3.12
[0.3.11]: https://github.com/alperozisik/FG-Damage-Workbench/compare/v0.3.10...v0.3.11
