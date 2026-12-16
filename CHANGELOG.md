# Changelog

## [1.8.6](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.8.5...v1.8.6) (2026-12-16)


### Bug Fixes

* **low-code-logs:** fit overflow panel to toast width and keep it in sync ([#230](https://github.com/bastianrang-cf/cplace-browser-extension/issues/230)) ([9a789e7](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9a789e7c8064e3376abe0fac62fbbd14257a2940))

## [1.8.5](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.8.4...v1.8.5) (2026-12-07)


### Bug Fixes

* **deps:** override ws to ^8.23.0 to resolve GHSA-37g9-w4hg-h9qr ([#227](https://github.com/bastianrang-cf/cplace-browser-extension/issues/227)) ([3a7c646](https://github.com/bastianrang-cf/cplace-browser-extension/commit/3a7c646589cfb56774fe3080fc7f479045225fb5))

## [1.8.4](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.8.3...v1.8.4) (2026-12-01)


### Bug Fixes

* **deps:** update dev dependencies ([da16f95](https://github.com/bastianrang-cf/cplace-browser-extension/commit/da16f9571022c676ef0926d09703dee1efe5c351))

## [1.8.3](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.8.2...v1.8.3) (2026-11-18)


### Bug Fixes

* modern web + MV3 hardening (IME-safe Enter, session-map race, activeTab removal) ([#218](https://github.com/bastianrang-cf/cplace-browser-extension/issues/218)) ([9694324](https://github.com/bastianrang-cf/cplace-browser-extension/commit/96943246c9847cbc30c6223357800743ee17c4b2))

## [1.8.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.8.1...v1.8.2) (2026-09-30)


### Bug Fixes

* **low-code-logs,types-list:** handle 403 permission errors gracefully ([#202](https://github.com/bastianrang-cf/cplace-browser-extension/issues/202)) ([43f3f25](https://github.com/bastianrang-cf/cplace-browser-extension/commit/43f3f258c70a26716b403fe889c12aa888d70cb4))

## [1.8.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.8.0...v1.8.1) (2026-09-25)


### Bug Fixes

* **low-code-widget-edit:** center edit button in widget header ([#200](https://github.com/bastianrang-cf/cplace-browser-extension/issues/200)) ([68f36e2](https://github.com/bastianrang-cf/cplace-browser-extension/commit/68f36e2abbe4178e8b4dae51d8a7c3066e67e65c))

## [1.8.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.7.0...v1.8.0) (2026-09-24)


### Features

* **low-code-widget-edit:** edit button on embedded low-code widgets ([#198](https://github.com/bastianrang-cf/cplace-browser-extension/issues/198)) ([d1bb94e](https://github.com/bastianrang-cf/cplace-browser-extension/commit/d1bb94e6f2a52cc15c8b77b5589957549f8224f3))

## [1.7.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.6.2...v1.7.0) (2026-08-07)


### Features

* **low-code-logs:** mark toasts raised by the current user or workspace ([#184](https://github.com/bastianrang-cf/cplace-browser-extension/issues/184)) ([ba4d957](https://github.com/bastianrang-cf/cplace-browser-extension/commit/ba4d957602923e84d2541dc11e67fe85c2003228)), closes [#183](https://github.com/bastianrang-cf/cplace-browser-extension/issues/183)

## [1.6.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.6.1...v1.6.2) (2026-07-28)


### Bug Fixes

* support cplace 26.3+ repoName in system-info build identifiers ([#176](https://github.com/bastianrang-cf/cplace-browser-extension/issues/176)) ([9a28799](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9a2879990ffd23d0ba63962938a2acf861692fb5))

## [1.6.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.6.0...v1.6.1) (2026-07-13)


### Bug Fixes

* open jump-dialog targets in a new tab instead of a new window ([#170](https://github.com/bastianrang-cf/cplace-browser-extension/issues/170)) ([322986b](https://github.com/bastianrang-cf/cplace-browser-extension/commit/322986b227bbc5807bfb993c145c88790a4e8593))

## [1.6.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.5.0...v1.6.0) (2026-07-13)


### Features

* **types-list,workspace-list:** configurable jump modifiers + open in new tab ([#168](https://github.com/bastianrang-cf/cplace-browser-extension/issues/168)) ([247a62b](https://github.com/bastianrang-cf/cplace-browser-extension/commit/247a62b15752ffb6717f8f1698f698331ce7e03c))

## [1.5.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.4.1...v1.5.0) (2026-07-13)


### Features

* **workspace-list:** add searchable workspace list popup dialog ([#154](https://github.com/bastianrang-cf/cplace-browser-extension/issues/154)) ([#163](https://github.com/bastianrang-cf/cplace-browser-extension/issues/163)) ([59de154](https://github.com/bastianrang-cf/cplace-browser-extension/commit/59de154f178e32407a0e8ab7ce829ee9f4d181f3))


### Bug Fixes

* **types-list:** preselect current type on normal pages via #cplace data attribute ([#165](https://github.com/bastianrang-cf/cplace-browser-extension/issues/165)) ([7e7ce21](https://github.com/bastianrang-cf/cplace-browser-extension/commit/7e7ce211ead06910833c1dbfc84bc9ed40d55708))

## [1.4.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.4.0...v1.4.1) (2026-07-13)


### Bug Fixes

* Add activeTab parameter to API URL ([#160](https://github.com/bastianrang-cf/cplace-browser-extension/issues/160)) ([f41bb92](https://github.com/bastianrang-cf/cplace-browser-extension/commit/f41bb92be1a77cfa812cdc6f3adb24442a621731))

## [1.4.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.3.4...v1.4.0) (2026-07-09)


### Features

* **options:** show GitHub link and version in header ([#158](https://github.com/bastianrang-cf/cplace-browser-extension/issues/158)) ([4dcfa37](https://github.com/bastianrang-cf/cplace-browser-extension/commit/4dcfa37e520dcefebb2f64aa46c59495bb26f6e3))
* **types-list:** add searchable types list popup dialog ([#156](https://github.com/bastianrang-cf/cplace-browser-extension/issues/156)) ([9dfcc7a](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9dfcc7aa134b3a88da0abcdb61a3b4c75db18e56)), closes [#155](https://github.com/bastianrang-cf/cplace-browser-extension/issues/155)

## [1.3.4](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.3.3...v1.3.4) (2026-07-02)


### Bug Fixes

* **popup:** expand submenus inline instead of as reserved-width flyouts ([#151](https://github.com/bastianrang-cf/cplace-browser-extension/issues/151)) ([10f0715](https://github.com/bastianrang-cf/cplace-browser-extension/commit/10f07151a6532030400548833360daca5c64b8e5))

## [1.3.3](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.3.2...v1.3.3) (2026-07-02)


### Miscellaneous Chores

* release 1.3.3 ([#149](https://github.com/bastianrang-cf/cplace-browser-extension/issues/149)) ([1fd4671](https://github.com/bastianrang-cf/cplace-browser-extension/commit/1fd46710dc14e53c854dd3a4721d1835a4ffced2))

## [1.3.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.3.1...v1.3.2) (2026-07-01)


### Bug Fixes

* **popup:** reserve width for flyout submenus so they aren't clipped ([#143](https://github.com/bastianrang-cf/cplace-browser-extension/issues/143)) ([4b1b873](https://github.com/bastianrang-cf/cplace-browser-extension/commit/4b1b8732f53dd0e2bd964da268c9d1de770448fe))

## [1.3.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.3.0...v1.3.1) (2026-06-25)


### Bug Fixes

* render popup submenus as native flyouts to stop hover jump ([#141](https://github.com/bastianrang-cf/cplace-browser-extension/issues/141)) ([98658fd](https://github.com/bastianrang-cf/cplace-browser-extension/commit/98658fdb1381328245c3912a58fac8d6cf794c26))

## [1.3.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.2.0...v1.3.0) (2026-06-18)


### Features

* configurable keyboard shortcuts for module actions and snooze ([#134](https://github.com/bastianrang-cf/cplace-browser-extension/issues/134)) ([2c27a74](https://github.com/bastianrang-cf/cplace-browser-extension/commit/2c27a74f089a4c358208e73792b741355edb7966))
* **nav-links:** custom links and per-link keyboard shortcuts ([#136](https://github.com/bastianrang-cf/cplace-browser-extension/issues/136)) ([b4b187f](https://github.com/bastianrang-cf/cplace-browser-extension/commit/b4b187faac396732638892884e3a57140ecbfc93))

## [1.2.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.1.2...v1.2.0) (2026-06-12)


### Features

* **overlays:** theme batch-jobs, low-code-logs and system-info from cplace instance CSS vars ([#126](https://github.com/bastianrang-cf/cplace-browser-extension/issues/126)) ([d649302](https://github.com/bastianrang-cf/cplace-browser-extension/commit/d6493020529a7aeb5fbc30c774baa5abe4e82893))

## [1.1.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.1.1...v1.1.2) (2026-06-08)


### Bug Fixes

* Refine extension description in wxt.config.js ([c6ff803](https://github.com/bastianrang-cf/cplace-browser-extension/commit/c6ff803227838ab5eb48c1660d572077b798ce8e))

## [1.1.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.1.0...v1.1.1) (2026-06-08)


### Bug Fixes

* **popup:** make Navigation Links & Snooze work in Arc by resolving baseUrl via the per-tab popup URL ([#120](https://github.com/bastianrang-cf/cplace-browser-extension/issues/120)) ([0b26932](https://github.com/bastianrang-cf/cplace-browser-extension/commit/0b26932a75f92d5fe508f56a5b5bc601d0070ea1))

## [1.1.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.0.1...v1.1.0) (2026-06-08)


### Features

* unify popup submenus, open on hover, move snooze to bottom ([#114](https://github.com/bastianrang-cf/cplace-browser-extension/issues/114)) ([555ea63](https://github.com/bastianrang-cf/cplace-browser-extension/commit/555ea63ec3f3e959a2bfda4af793058271f9c4a5))


### Bug Fixes

* show Batch Jobs and Low-Code Logs immediately on page load ([#118](https://github.com/bastianrang-cf/cplace-browser-extension/issues/118)) ([8a4a981](https://github.com/bastianrang-cf/cplace-browser-extension/commit/8a4a981fceb40b5a9d6f98db54507f41e9d184e5)), closes [#109](https://github.com/bastianrang-cf/cplace-browser-extension/issues/109)

## [1.0.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v1.0.0...v1.0.1) (2026-06-02)


### Bug Fixes

* fix for git vars ([67ec63d](https://github.com/bastianrang-cf/cplace-browser-extension/commit/67ec63dfde5b7f6b579ed9b0107f59ae0abef4d5))

## [1.0.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.18.2...v1.0.0) (2026-06-02)


### Features

* add per-tenant snooze / soft-deactivate for modules ([#111](https://github.com/bastianrang-cf/cplace-browser-extension/issues/111)) ([7b56a4f](https://github.com/bastianrang-cf/cplace-browser-extension/commit/7b56a4fc8beecb4f09ea5879560bef859d608594)), closes [#110](https://github.com/bastianrang-cf/cplace-browser-extension/issues/110)


### Miscellaneous Chores

* release 1.0.0 ([36c30fd](https://github.com/bastianrang-cf/cplace-browser-extension/commit/36c30fd727de4c41816acf3523249716c5637288))

## [0.18.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.18.1...v0.18.2) (2026-05-22)


### Bug Fixes

* **low-code-logs:** roomier message, full-value flyout with deep links ([#107](https://github.com/bastianrang-cf/cplace-browser-extension/issues/107)) ([cf75164](https://github.com/bastianrang-cf/cplace-browser-extension/commit/cf751646b9ec89b479b0b0c9f5d9ce7c166aea19))

## [0.18.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.18.0...v0.18.1) (2026-05-22)


### Bug Fixes

* Increase max-width and width in module.css ([9ce4af4](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9ce4af4d878fd404c13691eef1078ee12ec0be93))

## [0.18.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.17.0...v0.18.0) (2026-05-22)


### Features

* **low-code-logs:** drop the "Open full log" footer link from toasts ([#104](https://github.com/bastianrang-cf/cplace-browser-extension/issues/104)) ([01a7187](https://github.com/bastianrang-cf/cplace-browser-extension/commit/01a718776f733e863ed94081362349eb277d6a0b))


### Bug Fixes

* **low-code-logs:** show the kebab filter popover instead of clipping it ([#103](https://github.com/bastianrang-cf/cplace-browser-extension/issues/103)) ([9b853fa](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9b853fa38ecc2823d88c1965be2cefa6323a0537))

## [0.17.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.16.1...v0.17.0) (2026-05-22)


### Features

* **low-code-logs:** toast notifications for new low-code log entries ([#101](https://github.com/bastianrang-cf/cplace-browser-extension/issues/101)) ([4acaaf7](https://github.com/bastianrang-cf/cplace-browser-extension/commit/4acaaf7e5bf80432556ba8592e9ed2186794a2a9))

## [0.16.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.16.0...v0.16.1) (2026-05-21)


### Bug Fixes

* **batch-jobs:** make overlay draggable and persist position ([#99](https://github.com/bastianrang-cf/cplace-browser-extension/issues/99)) ([7911925](https://github.com/bastianrang-cf/cplace-browser-extension/commit/7911925afa9d1ea800b62ddfe6c9fe1b643a9a03))

## [0.16.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.15.0...v0.16.0) (2026-05-20)


### Features

* **nav-links:** add 3 admin links and per-link visibility toggles ([#92](https://github.com/bastianrang-cf/cplace-browser-extension/issues/92)) ([8c774fb](https://github.com/bastianrang-cf/cplace-browser-extension/commit/8c774fb3f659fcb6eeb037aca1a852fdc546b367)), closes [#89](https://github.com/bastianrang-cf/cplace-browser-extension/issues/89)
* **options:** redesign options page with hero + sidebar layout ([#90](https://github.com/bastianrang-cf/cplace-browser-extension/issues/90)) ([6b7ef6d](https://github.com/bastianrang-cf/cplace-browser-extension/commit/6b7ef6d256e6bff02bf604b485b12e79a8a5ae4c))

## [0.15.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.14.2...v0.15.0) (2026-05-20)


### Features

* replace admin-access-highlight with generic domain-css feature ([#85](https://github.com/bastianrang-cf/cplace-browser-extension/issues/85)) ([0bedd68](https://github.com/bastianrang-cf/cplace-browser-extension/commit/0bedd68b6bfc715cdc7d95f2e8410acef3864012))

## [0.14.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.14.1...v0.14.2) (2026-05-19)


### Bug Fixes

* ship release ZIPs with stable manifest key ([#81](https://github.com/bastianrang-cf/cplace-browser-extension/issues/81)) ([56909b1](https://github.com/bastianrang-cf/cplace-browser-extension/commit/56909b10c5d73fc921c4a68edb8d4c24d5506e07))

## [0.14.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.14.0...v0.14.1) (2026-05-19)


### Bug Fixes

* condition for Chrome extension submission ([67c1561](https://github.com/bastianrang-cf/cplace-browser-extension/commit/67c15614b7d176988c8c9f243d079a173047c36f))

## [0.14.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.13.2...v0.14.0) (2026-05-19)


### Features

* centralize base URL / instance / tenant detection in the core ([#75](https://github.com/bastianrang-cf/cplace-browser-extension/issues/75)) ([9a6f3ea](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9a6f3eadb453bc95de74ca05a6137f4559c02d6c))


### Bug Fixes

* only include manifest key in development builds ([#78](https://github.com/bastianrang-cf/cplace-browser-extension/issues/78)) ([b4e9104](https://github.com/bastianrang-cf/cplace-browser-extension/commit/b4e9104ba12908944aeb6ee5c7ef4944856088f7))


### Performance Improvements

* share batch-jobs poll results across same-instance tabs via a baseUrl-keyed cache ([#77](https://github.com/bastianrang-cf/cplace-browser-extension/issues/77)) ([2c8f7e7](https://github.com/bastianrang-cf/cplace-browser-extension/commit/2c8f7e7ed69e3998c3092fc0bb235288a888d45b))

## [0.13.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.13.1...v0.13.2) (2026-05-18)


### Bug Fixes

* add activeTab permission so popup can read tab.url for nav links ([#73](https://github.com/bastianrang-cf/cplace-browser-extension/issues/73)) ([661dfba](https://github.com/bastianrang-cf/cplace-browser-extension/commit/661dfba014eb21621f49dc97d1294c9a186e3a2e))

## [0.13.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.13.0...v0.13.1) (2026-05-18)


### Bug Fixes

* merge enabled-module defaults in popup so new modules appear without reinstall ([#71](https://github.com/bastianrang-cf/cplace-browser-extension/issues/71)) ([f081b89](https://github.com/bastianrang-cf/cplace-browser-extension/commit/f081b894b13c43e1c6eab57f1f426f8d5bdb5b27))

## [0.13.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.12.2...v0.13.0) (2026-05-18)


### Features

* add Navigation Links popup submenu (closes [#67](https://github.com/bastianrang-cf/cplace-browser-extension/issues/67)) ([#68](https://github.com/bastianrang-cf/cplace-browser-extension/issues/68)) ([5a50f2a](https://github.com/bastianrang-cf/cplace-browser-extension/commit/5a50f2aa0496e109641739f1f987a40b64b57747))

## [0.12.2](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.12.1...v0.12.2) (2026-05-18)


### Bug Fixes

* use query param for badge color so release-please doesn't strip it ([#61](https://github.com/bastianrang-cf/cplace-browser-extension/issues/61)) ([cb183fd](https://github.com/bastianrang-cf/cplace-browser-extension/commit/cb183fde3949d9aae6ed8830f64d61aa5342150b))

## [0.12.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.12.0...v0.12.1) (2026-05-18)


### Bug Fixes

* skip non-directory entries when copying module assets ([#57](https://github.com/bastianrang-cf/cplace-browser-extension/issues/57)) ([d1c30e7](https://github.com/bastianrang-cf/cplace-browser-extension/commit/d1c30e77ce414e1e393cf2d6f8c6d99d860ceef3))

## [0.12.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.11.0...v0.12.0) (2026-05-17)


### Features

* add optional icon support to popup action buttons ([#54](https://github.com/bastianrang-cf/cplace-browser-extension/issues/54)) ([bac3b5d](https://github.com/bastianrang-cf/cplace-browser-extension/commit/bac3b5d34845ccde9c595a5333c3cae236c396da)), closes [#45](https://github.com/bastianrang-cf/cplace-browser-extension/issues/45)

## [0.11.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.10.0...v0.11.0) (2026-05-16)


### Features

* modules can register typed options displayed in the options page ([#50](https://github.com/bastianrang-cf/cplace-browser-extension/issues/50)) ([23cb989](https://github.com/bastianrang-cf/cplace-browser-extension/commit/23cb989e644a3b9d4b6a2633d34edec3bc207fbb)), closes [#43](https://github.com/bastianrang-cf/cplace-browser-extension/issues/43)


### Bug Fixes

* add missing color to version badge URL in README ([#48](https://github.com/bastianrang-cf/cplace-browser-extension/issues/48)) ([3afd154](https://github.com/bastianrang-cf/cplace-browser-extension/commit/3afd1542186ad7da0d16e303c06f6fb583d22fc3))
* **batch-jobs:** pause polling on hidden tabs, configurable interval, red error state ([#53](https://github.com/bastianrang-cf/cplace-browser-extension/issues/53)) ([7225482](https://github.com/bastianrang-cf/cplace-browser-extension/commit/7225482e7316d7c4efe8e6d0d3b0aa2d8a1653ae))
* restore PNG icon generation to fix Chrome icon load error ([#52](https://github.com/bastianrang-cf/cplace-browser-extension/issues/52)) ([ae9fe33](https://github.com/bastianrang-cf/cplace-browser-extension/commit/ae9fe3310478e1846c9574e0ea8d22e1c1126803))

## [0.10.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.9.1...v0.10.0) (2026-05-16)


### Features

* use SVG as default_icon and enable/disable per tab ([#47](https://github.com/bastianrang-cf/cplace-browser-extension/issues/47)) ([5b8f14a](https://github.com/bastianrang-cf/cplace-browser-extension/commit/5b8f14a9cfca40d15c73e6b9ccb35a99df29a839)), closes [#46](https://github.com/bastianrang-cf/cplace-browser-extension/issues/46)


### Bug Fixes

* **batch-jobs:** show workspace name from job title instead of tenant path ([#42](https://github.com/bastianrang-cf/cplace-browser-extension/issues/42)) ([58767b3](https://github.com/bastianrang-cf/cplace-browser-extension/commit/58767b39a8f78bc07785c8833c7ff68041e0d8e3)), closes [#41](https://github.com/bastianrang-cf/cplace-browser-extension/issues/41)

## [0.9.1](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.9.0...v0.9.1) (2026-05-15)


### Bug Fixes

* **batch-jobs:** retitle overlay and enrich list rows ([#38](https://github.com/bastianrang-cf/cplace-browser-extension/issues/38)) ([85f2deb](https://github.com/bastianrang-cf/cplace-browser-extension/commit/85f2deb72a9bf6b80f9cf713f0d053ac428fb58f)), closes [#35](https://github.com/bastianrang-cf/cplace-browser-extension/issues/35)
* **system-info:** text adjustments for build info display ([#37](https://github.com/bastianrang-cf/cplace-browser-extension/issues/37)) ([c0e46e1](https://github.com/bastianrang-cf/cplace-browser-extension/commit/c0e46e14f90f3a2ab00dab29fe8455075c294fd0)), closes [#36](https://github.com/bastianrang-cf/cplace-browser-extension/issues/36)

## [0.9.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.8.0...v0.9.0) (2026-05-15)


### Features

* add System Information module ([#33](https://github.com/bastianrang-cf/cplace-browser-extension/issues/33)) ([9c7b333](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9c7b3337cae31d71d057acc21c12800f6dffc4c7))


### Bug Fixes

* **batch-jobs:** correct request shape and rewrite row parsing ([#32](https://github.com/bastianrang-cf/cplace-browser-extension/issues/32)) ([660a94b](https://github.com/bastianrang-cf/cplace-browser-extension/commit/660a94b3b0dca510925ba765713d2b659e4221a5))

## [0.8.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.7.0...v0.8.0) (2026-05-15)


### Features

* auto-discover modules so adding one requires no core file edits ([#28](https://github.com/bastianrang-cf/cplace-browser-extension/issues/28)) ([48e3c50](https://github.com/bastianrang-cf/cplace-browser-extension/commit/48e3c50766f102fba3516e33319f864852437df6))
* externalize module CSS and generalize asset injection via flags ([#31](https://github.com/bastianrang-cf/cplace-browser-extension/issues/31)) ([9d4a3db](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9d4a3dbf382af26932e113dac730e24c403d4da0))

## [0.7.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.6.0...v0.7.0) (2026-05-15)


### Features

* add toggleable version badge module (default on) ([#26](https://github.com/bastianrang-cf/cplace-browser-extension/issues/26)) ([3c1865c](https://github.com/bastianrang-cf/cplace-browser-extension/commit/3c1865c5a24897528a2eece5151ee43c8f92da84))

## [0.6.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.5.0...v0.6.0) (2026-05-14)


### Features

* detect cplace version and show in tooltip and icon badge ([#23](https://github.com/bastianrang-cf/cplace-browser-extension/issues/23)) ([38beef8](https://github.com/bastianrang-cf/cplace-browser-extension/commit/38beef8f37b20b52cb80496e013cd6e31fa72fec))

## [0.5.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.4.0...v0.5.0) (2026-05-14)


### Features

* add Batch Jobs overlay module ([#11](https://github.com/bastianrang-cf/cplace-browser-extension/issues/11)) ([#18](https://github.com/bastianrang-cf/cplace-browser-extension/issues/18)) ([b5bab44](https://github.com/bastianrang-cf/cplace-browser-extension/commit/b5bab447893ed1312a40dfe554f669f6f8e3cdb7))


### Bug Fixes

* admin access highlight should not be enabled by default ([3e5f76a](https://github.com/bastianrang-cf/cplace-browser-extension/commit/3e5f76a2b8c71262ad593bdfac80ee38e25ee4a9))
* stable extension ID across builds ([#19](https://github.com/bastianrang-cf/cplace-browser-extension/issues/19)) ([170b22f](https://github.com/bastianrang-cf/cplace-browser-extension/commit/170b22f1dac7822d1dcf86250f316c9211c62ffd))

## [0.4.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.3.0...v0.4.0) (2026-05-14)


### Features

* add Firefox and Safari builds to release pipeline ([de6b58c](https://github.com/bastianrang-cf/cplace-browser-extension/commit/de6b58c201e4f7af594d008bfb3696eb904ccdc5))
* add Firefox and Safari builds to the package script ([25474e2](https://github.com/bastianrang-cf/cplace-browser-extension/commit/25474e2fa25b21dccaeb3cd44fca246396ac1e18))
* disable popup on tabs where cplace is not detected ([2e12088](https://github.com/bastianrang-cf/cplace-browser-extension/commit/2e120887ca67ecea3a7b5d27025e8d3098ee7b52))


### Bug Fixes

* replace inline script with external file to fix CSP violation ([fcbc8c2](https://github.com/bastianrang-cf/cplace-browser-extension/commit/fcbc8c261bdd63b4f232cfbcd2345e342d078911))
* replace inline script with external file to fix CSP violation ([#14](https://github.com/bastianrang-cf/cplace-browser-extension/issues/14)) ([61109bc](https://github.com/bastianrang-cf/cplace-browser-extension/commit/61109bcb08e0eb4a0906a25e93ab67f609aa7549))

## [0.3.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.2.0...v0.3.0) (2026-05-14)


### Features

* add Language Switcher module with extension popup action menu ([b110f65](https://github.com/bastianrang-cf/cplace-browser-extension/commit/b110f652f3b258320e4c1ade7f39c2cd3a8aad5b))
* Language Switcher module with extension popup action menu ([75cc85a](https://github.com/bastianrang-cf/cplace-browser-extension/commit/75cc85a9d70e42cc7b77c8b976c27f13460cbd8e))


### Bug Fixes

* border instead of outline for admin access highlight ([bd007a9](https://github.com/bastianrang-cf/cplace-browser-extension/commit/bd007a958dc835f29b3baf4dc850290308f57b58))
* cplace brand colors for icon ([e8cbdae](https://github.com/bastianrang-cf/cplace-browser-extension/commit/e8cbdae7e4d0a35578ba36f35ab4e1047b252972))

## [0.2.0](https://github.com/bastianrang-cf/cplace-browser-extension/compare/v0.1.0...v0.2.0) (2026-05-14)


### Features

* cplace detection extension with module system and release-please ([3d960e0](https://github.com/bastianrang-cf/cplace-browser-extension/commit/3d960e0a2e65bf29638d26e2467d416b937cc573))
* migrate to WXT framework and add Vitest test suite with PR CI ([49e3a05](https://github.com/bastianrang-cf/cplace-browser-extension/commit/49e3a05579b4e3bf751d5d2bd2b3cd669c7b0079))
* migrate to WXT framework with Vitest test suite and PR CI ([792d27a](https://github.com/bastianrang-cf/cplace-browser-extension/commit/792d27adddff42b4520e4251025d71477336c25a))
* scaffold cplace detection extension with modules and release-please ([9d169cf](https://github.com/bastianrang-cf/cplace-browser-extension/commit/9d169cf7effca3f611413da8ab021d14740ea4b0))
