# Changelog

All notable changes to this project will be documented in this file.

## [0.17.4](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.17.3...v0.17.4) (2026-11-29)


### Bug Fixes

* **ci:** commit the release re-lock through the API so it is signed ([#167](https://github.com/KRoperUK/dimplex-controller-py/issues/167)) ([c956cda](https://github.com/KRoperUK/dimplex-controller-py/commit/c956cdacb5c78a38fc90a5f03cff7d3139db6831))

## [0.17.3](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.17.2...v0.17.3) (2026-11-15)


### Bug Fixes

* assume UTC for naive datetimes ([#165](https://github.com/KRoperUK/dimplex-controller-py/issues/165)) ([9df202a](https://github.com/KRoperUK/dimplex-controller-py/commit/9df202a44f7925f4be1c5818970c7f06c050b8fa))

## [0.17.2](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.17.1...v0.17.2) (2026-11-03)


### Bug Fixes

* type the copy selector as ScheduleProfile, not TimerMode ([#162](https://github.com/KRoperUK/dimplex-controller-py/issues/162)) ([b4d6da3](https://github.com/KRoperUK/dimplex-controller-py/commit/b4d6da3fb992e63a055770f4442a1f1b2397ac7e))

## [0.17.1](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.17.0...v0.17.1) (2026-11-03)


### Bug Fixes

* thread the TimerMode profile selector through schedule writes ([#159](https://github.com/KRoperUK/dimplex-controller-py/issues/159)) ([add29c1](https://github.com/KRoperUK/dimplex-controller-py/commit/add29c1937657e7a8271144b5663738b047a3c86))

## [0.17.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.16.0...v0.17.0) (2026-10-31)


### Features

* add UserHeatingProfile client for saved heating profiles ([#156](https://github.com/KRoperUK/dimplex-controller-py/issues/156)) ([a6f96d0](https://github.com/KRoperUK/dimplex-controller-py/commit/a6f96d0e6dbbda0e1303581dcd1784ba2db09c0f))


### Bug Fixes

* **ci:** auto re-lock the release PR so releases stop reddening main ([#154](https://github.com/KRoperUK/dimplex-controller-py/issues/154)) ([dee55c9](https://github.com/KRoperUK/dimplex-controller-py/commit/dee55c9d7e458dafb0121aa08d5f6b8f3b72b758)), closes [#153](https://github.com/KRoperUK/dimplex-controller-py/issues/153)

## [0.16.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.15.1...v0.16.0) (2026-10-28)


### Features

* support StatusTwo schedule-profile writes ([#150](https://github.com/KRoperUK/dimplex-controller-py/issues/150)) ([269cb4d](https://github.com/KRoperUK/dimplex-controller-py/commit/269cb4d340e49ea097c33e582dd67c2c6665f087))


### Bug Fixes

* treat GetTimerModeDetails TimerMode as a profile selector ([#152](https://github.com/KRoperUK/dimplex-controller-py/issues/152)) ([31ecaeb](https://github.com/KRoperUK/dimplex-controller-py/commit/31ecaebb5640ebd04759edce9c2f74e5ad1832fe)), closes [#149](https://github.com/KRoperUK/dimplex-controller-py/issues/149)

## [0.15.1](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.15.0...v0.15.1) (2026-10-26)


### Bug Fixes

* accept any 2xx and validate write inputs ([2b4a55e](https://github.com/KRoperUK/dimplex-controller-py/commit/2b4a55e8eef92ec5612f5ec5ae55858b483d5a26)), closes [#141](https://github.com/KRoperUK/dimplex-controller-py/issues/141)
* map .NET null datetimes to None ([f61fbf6](https://github.com/KRoperUK/dimplex-controller-py/commit/f61fbf6087db730dc0bea2975772122f8525f651)), closes [#140](https://github.com/KRoperUK/dimplex-controller-py/issues/140)
* single-flight auth, null datetimes, and validated writes ([#142](https://github.com/KRoperUK/dimplex-controller-py/issues/142)) ([790c395](https://github.com/KRoperUK/dimplex-controller-py/commit/790c3952644344d6a4e01196fabfed7e634c11d0))
* single-flight token refresh in AuthManager ([ede146e](https://github.com/KRoperUK/dimplex-controller-py/commit/ede146e34d514ec755426d4b789de09379e2e68a)), closes [#139](https://github.com/KRoperUK/dimplex-controller-py/issues/139)

## [0.15.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.14.0...v0.15.0) (2026-10-18)


### Features

* **hot-water:** ASHW cylinder support validated on an EDL200UK-630RF ([#130](https://github.com/KRoperUK/dimplex-controller-py/issues/130)) ([f631e2f](https://github.com/KRoperUK/dimplex-controller-py/commit/f631e2f2599ea8a74f373dfd76aa19875d4459f1))
* **telemetry:** add reported_energy, the evidence-based counterpart to energy_meter ([#133](https://github.com/KRoperUK/dimplex-controller-py/issues/133)) ([9eb9e6c](https://github.com/KRoperUK/dimplex-controller-py/commit/9eb9e6ccc7d4e855133c5c15578bff9d68ee47d6))


### Bug Fixes

* **deps:** relax the pydantic and aiohttp floors to what the code needs ([#131](https://github.com/KRoperUK/dimplex-controller-py/issues/131)) ([0677a59](https://github.com/KRoperUK/dimplex-controller-py/commit/0677a5964d30658bb2797b1f9640e71f0359f4f5))

## [0.14.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.13.1...v0.14.0) (2026-10-17)


### Features

* **exceptions:** classify DimplexApiError as transient (5xx/429) or hard (4xx) ([#125](https://github.com/KRoperUK/dimplex-controller-py/issues/125)) ([7bbbb8a](https://github.com/KRoperUK/dimplex-controller-py/commit/7bbbb8a0a9807710c9072e2531c2850d170a0265))
* **exceptions:** classify DimplexApiError as transient or hard ([7bbbb8a](https://github.com/KRoperUK/dimplex-controller-py/commit/7bbbb8a0a9807710c9072e2531c2850d170a0265))


### Bug Fixes

* **models:** accept integer ErrorCode/WarningCode in ApplianceStatus ([#127](https://github.com/KRoperUK/dimplex-controller-py/issues/127)) ([92ae506](https://github.com/KRoperUK/dimplex-controller-py/commit/92ae50668ae45bb4db8c411fdcd0632a858a103f))
* **telemetry:** exclude untimestamped points from lifetime total ([e20361d](https://github.com/KRoperUK/dimplex-controller-py/commit/e20361dad28d88aa4cd5a775152ea05bb819f0dc)), closes [#120](https://github.com/KRoperUK/dimplex-controller-py/issues/120)
* **telemetry:** exclude untimestamped points from the lifetime energy total ([#123](https://github.com/KRoperUK/dimplex-controller-py/issues/123)) ([e20361d](https://github.com/KRoperUK/dimplex-controller-py/commit/e20361dad28d88aa4cd5a775152ea05bb819f0dc))


### Documentation

* **telemetry:** document the seconds-vs-ms epoch boundary assumption ([4a13e64](https://github.com/KRoperUK/dimplex-controller-py/commit/4a13e64323b3d0fccc245dc4a7a22f7747ed7736)), closes [#121](https://github.com/KRoperUK/dimplex-controller-py/issues/121)
* **telemetry:** document the seconds-vs-ms epoch boundary assumption ([#121](https://github.com/KRoperUK/dimplex-controller-py/issues/121)) ([#126](https://github.com/KRoperUK/dimplex-controller-py/issues/126)) ([4a13e64](https://github.com/KRoperUK/dimplex-controller-py/commit/4a13e64323b3d0fccc245dc4a7a22f7747ed7736))

## [0.13.1](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.13.0...v0.13.1) (2026-09-16)


### Bug Fixes

* give Away its own 7-18 °C bounds instead of the shared 7-30 carousel ([4a96f69](https://github.com/KRoperUK/dimplex-controller-py/commit/4a96f6967669cf7a6dd20b30b8e8c7fd3ed2b976))
* give Away its own 7–18 °C bounds instead of the shared 7–30 carousel ([#101](https://github.com/KRoperUK/dimplex-controller-py/issues/101)) ([4a96f69](https://github.com/KRoperUK/dimplex-controller-py/commit/4a96f6967669cf7a6dd20b30b8e8c7fd3ed2b976))


### Documentation

* state plainly that this library is unofficial and reverse-engineered ([#99](https://github.com/KRoperUK/dimplex-controller-py/issues/99)) ([ed9b7cc](https://github.com/KRoperUK/dimplex-controller-py/commit/ed9b7ccb723993688cc227f1f8d96169dcf7ce02))

## [0.13.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.12.0...v0.13.0) (2026-09-15)


### Features

* add dedicated setpoint, setback and hot-water-cylinder endpoints ([#96](https://github.com/KRoperUK/dimplex-controller-py/issues/96)) ([204c965](https://github.com/KRoperUK/dimplex-controller-py/commit/204c965ad816c8ceecd2a4214133871926652dd5))


### Bug Fixes

* correct EApplianceModes flag values and mode write payloads ([#95](https://github.com/KRoperUK/dimplex-controller-py/issues/95)) ([78cc0fb](https://github.com/KRoperUK/dimplex-controller-py/commit/78cc0fb0bdea2f9b5ce379b3b133cde908adf784))
* remove PII from test fixtures ([d533544](https://github.com/KRoperUK/dimplex-controller-py/commit/d5335446c5e775f1b17619d0521058b649c767e9))


### Documentation

* add decompiled API reference (Dimplex Control APK 2.26.0) ([3cb96d8](https://github.com/KRoperUK/dimplex-controller-py/commit/3cb96d8114076cee9c269b2dc71e800ba778bbf2))
* decompiled API reference (Dimplex Control APK 2.26.0) ([#89](https://github.com/KRoperUK/dimplex-controller-py/issues/89)) ([3cb96d8](https://github.com/KRoperUK/dimplex-controller-py/commit/3cb96d8114076cee9c269b2dc71e800ba778bbf2))
* normalise README badges on shields.io ([#86](https://github.com/KRoperUK/dimplex-controller-py/issues/86)) ([d8a7bd1](https://github.com/KRoperUK/dimplex-controller-py/commit/d8a7bd10d21de6fe551008621a9b9339681e861a))
* reconcile openapi.yaml and API reference with decompiled APK 2.26.0 ([#97](https://github.com/KRoperUK/dimplex-controller-py/issues/97)) ([adf5ad7](https://github.com/KRoperUK/dimplex-controller-py/commit/adf5ad7784d657df1524e0d98e7f1074677defdc)), closes [#94](https://github.com/KRoperUK/dimplex-controller-py/issues/94)

## [0.12.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.11.0...v0.12.0) (2026-07-13)


### Features

* expose on_token_update callback through DimplexControl constructor ([#80](https://github.com/KRoperUK/dimplex-controller-py/issues/80)) ([2402554](https://github.com/KRoperUK/dimplex-controller-py/commit/2402554b26c69fc2c6fba17d62185220931caa12)), closes [#70](https://github.com/KRoperUK/dimplex-controller-py/issues/70)


### Bug Fixes

* correct CI badge workflow filename and use shields.io ([#78](https://github.com/KRoperUK/dimplex-controller-py/issues/78)) ([5a21930](https://github.com/KRoperUK/dimplex-controller-py/commit/5a21930b519e9e7de114bf2c0c675850c8b9eb7d))

## [0.11.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.10.1...v0.11.0) (2026-07-13)


### Features

* bound all requests with a configurable timeout and harden 200-body decoding ([#69](https://github.com/KRoperUK/dimplex-controller-py/issues/69)) ([f705871](https://github.com/KRoperUK/dimplex-controller-py/commit/f705871b00469d4478225b77db2fda3a180778b8))


### Documentation

* overhaul API reference, README, and getting-started ([#77](https://github.com/KRoperUK/dimplex-controller-py/issues/77)) ([720a149](https://github.com/KRoperUK/dimplex-controller-py/commit/720a149c02beb06b1d73d52e4e7fd19d63ad33f9))

## [0.10.1](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.10.0...v0.10.1) (2026-07-13)


### Bug Fixes

* document and test the empty-overview (HTTP 200) return value ([#67](https://github.com/KRoperUK/dimplex-controller-py/issues/67)) ([642dde3](https://github.com/KRoperUK/dimplex-controller-py/commit/642dde3de4e882699ebe9f26b845b8871a9d11cd))

## [0.10.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.9.0...v0.10.0) (2026-07-13)


### Features

* add dimplex CLI for hubs, status, energy, control ([520219c](https://github.com/KRoperUK/dimplex-controller-py/commit/520219c718d3ff726b7195fc932483691837b1a2)), closes [#48](https://github.com/KRoperUK/dimplex-controller-py/issues/48)
* appliance capability matrix ([#55](https://github.com/KRoperUK/dimplex-controller-py/issues/55)) ([e2b0bf7](https://github.com/KRoperUK/dimplex-controller-py/commit/e2b0bf717c0ebbcc67325bc7b966b74b8014bc13))
* centralized HTTP retry with backoff for idempotent GETs ([2711950](https://github.com/KRoperUK/dimplex-controller-py/commit/2711950bed05378f09fae064a75c84aec4c054da)), closes [#49](https://github.com/KRoperUK/dimplex-controller-py/issues/49)
* dimplex CLI for smoke tests ([#59](https://github.com/KRoperUK/dimplex-controller-py/issues/59)) ([520219c](https://github.com/KRoperUK/dimplex-controller-py/commit/520219c718d3ff726b7195fc932483691837b1a2))
* HTTP retry and rate-limit backoff ([#57](https://github.com/KRoperUK/dimplex-controller-py/issues/57)) ([2711950](https://github.com/KRoperUK/dimplex-controller-py/commit/2711950bed05378f09fae064a75c84aec4c054da))
* safe schedule read/write helpers for timer periods ([b373360](https://github.com/KRoperUK/dimplex-controller-py/commit/b3733607143270bb4874d6a0e94626864baaac2b)), closes [#50](https://github.com/KRoperUK/dimplex-controller-py/issues/50)
* schedule helpers for timer periods ([#58](https://github.com/KRoperUK/dimplex-controller-py/issues/58)) ([b373360](https://github.com/KRoperUK/dimplex-controller-py/commit/b3733607143270bb4874d6a0e94626864baaac2b))


### Bug Fixes

* keep T1 and T2 energy registers separate ([#62](https://github.com/KRoperUK/dimplex-controller-py/issues/62)) ([d5436f4](https://github.com/KRoperUK/dimplex-controller-py/commit/d5436f4d877a31e4e906b5004e7c3fa6859ffcf9))


### Documentation

* compatibility matrix and power/setback research ([#61](https://github.com/KRoperUK/dimplex-controller-py/issues/61)) ([8aec41d](https://github.com/KRoperUK/dimplex-controller-py/commit/8aec41d7c76b030a9f923ad52eb4952945aee4ac))
* HA compatibility matrix and power/setback research notes ([8aec41d](https://github.com/KRoperUK/dimplex-controller-py/commit/8aec41d7c76b030a9f923ad52eb4952945aee4ac)), closes [#54](https://github.com/KRoperUK/dimplex-controller-py/issues/54)

## [0.9.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.8.0...v0.9.0) (2026-07-13)


### Features

* structured auth errors and raise AuthManager coverage ([#45](https://github.com/KRoperUK/dimplex-controller-py/issues/45)) ([c737cfe](https://github.com/KRoperUK/dimplex-controller-py/commit/c737cfe1054e4f3f5d923520906e7eb316aba845))

## [0.8.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.7.0...v0.8.0) (2026-07-13)


### Features

* product catalogue API, auth coverage, and dotenv hygiene ([812eb20](https://github.com/KRoperUK/dimplex-controller-py/commit/812eb200085726926390c92f76afc92b7dc70590))
* product catalogue API, auth coverage, dotenv hygiene ([#43](https://github.com/KRoperUK/dimplex-controller-py/issues/43)) ([812eb20](https://github.com/KRoperUK/dimplex-controller-py/commit/812eb200085726926390c92f76afc92b7dc70590))

## [0.7.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.6.1...v0.7.0) (2026-07-13)


### Features

* energy summaries, control helpers, and public token surface ([#41](https://github.com/KRoperUK/dimplex-controller-py/issues/41)) ([9b56840](https://github.com/KRoperUK/dimplex-controller-py/commit/9b56840ce0e5c42555435e33de64cf4e003e20ea))

## [0.6.1](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.6.0...v0.6.1) (2026-07-12)


### Bug Fixes

* handle ST energy telemetry and required report payload ([#31](https://github.com/KRoperUK/dimplex-controller-py/issues/31)) ([7a3714b](https://github.com/KRoperUK/dimplex-controller-py/commit/7a3714bcf5d601f11b858f004e21dd049159ff36))

## [0.6.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.5.0...v0.6.0) (2026-07-09)


### Features

* extend models and telemetry for additional sensor data ([#30](https://github.com/KRoperUK/dimplex-controller-py/issues/30)) ([daf92dc](https://github.com/KRoperUK/dimplex-controller-py/commit/daf92dc16fe19cf3cedd78e7b4e257c4bf56c5a6))


### Documentation

* overhaul README and add comprehensive documentation ([#28](https://github.com/KRoperUK/dimplex-controller-py/issues/28)) ([b998615](https://github.com/KRoperUK/dimplex-controller-py/commit/b998615766702ab53b9a53b99357f446e5444b31))

## [0.5.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.4.1...v0.5.0) (2026-07-09)


### Features

* add TsiEnergyReport endpoint + telemetry parser ([#16](https://github.com/KRoperUK/dimplex-controller-py/issues/16)) ([c125f19](https://github.com/KRoperUK/dimplex-controller-py/commit/c125f190bbafa337262707d9d7bbf00fd5f12900))
* initial ([#1](https://github.com/KRoperUK/dimplex-controller-py/issues/1)) ([074baac](https://github.com/KRoperUK/dimplex-controller-py/commit/074baac298688997d807a4f6e577a894639ac61c))
* release ([#6](https://github.com/KRoperUK/dimplex-controller-py/issues/6)) ([265dc4d](https://github.com/KRoperUK/dimplex-controller-py/commit/265dc4dbd8ed3d11103365bb0767c2fb325e0482))
* robust headless B2C login ([#13](https://github.com/KRoperUK/dimplex-controller-py/issues/13)) ([a7d5064](https://github.com/KRoperUK/dimplex-controller-py/commit/a7d506466bf9177b1f850bb53678479a2c74f030))
* robust headless B2C login with proper cookie handling ([a7d5064](https://github.com/KRoperUK/dimplex-controller-py/commit/a7d506466bf9177b1f850bb53678479a2c74f030))


### Bug Fixes

* parse T1/TS energy telemetry keys from Dimplex cloud API ([#22](https://github.com/KRoperUK/dimplex-controller-py/issues/22)) ([4af7472](https://github.com/KRoperUK/dimplex-controller-py/commit/4af74722b6a7a350c0626ca2aa0841153d3d3abe))
* prettier ignore changelog ([#9](https://github.com/KRoperUK/dimplex-controller-py/issues/9)) ([d91ac64](https://github.com/KRoperUK/dimplex-controller-py/commit/d91ac64651c14c1ee53e627795e7563d120f47b7))
* PyPI publish workflow — use release/v1, verbose logging, correct env URL ([#24](https://github.com/KRoperUK/dimplex-controller-py/issues/24)) ([db472e9](https://github.com/KRoperUK/dimplex-controller-py/commit/db472e9c7697c2af97b56d3b65756023cd50eae8))
* regenerate poetry.lock for yanked virtualenv ([#11](https://github.com/KRoperUK/dimplex-controller-py/issues/11)) ([93ca460](https://github.com/KRoperUK/dimplex-controller-py/commit/93ca460c654fce40366edd6f50b4db7bec36acdd))
* regenerate poetry.lock to resolve yanked virtualenv 20.37.0 ([93ca460](https://github.com/KRoperUK/dimplex-controller-py/commit/93ca460c654fce40366edd6f50b4db7bec36acdd))
* remove unused imports causing ruff lint failure ([#14](https://github.com/KRoperUK/dimplex-controller-py/issues/14)) ([7e97c30](https://github.com/KRoperUK/dimplex-controller-py/commit/7e97c30a4169e7379718bcebb355ad42e79e474c))
* ruff format ([#15](https://github.com/KRoperUK/dimplex-controller-py/issues/15)) ([ea24ad8](https://github.com/KRoperUK/dimplex-controller-py/commit/ea24ad8da60e13929bd6db33078057fdf3f39e11))
* use release/v1 tag and correct pypi environment URL ([db472e9](https://github.com/KRoperUK/dimplex-controller-py/commit/db472e9c7697c2af97b56d3b65756023cd50eae8))


### Documentation

* add readme badges ([#4](https://github.com/KRoperUK/dimplex-controller-py/issues/4)) ([fc82d23](https://github.com/KRoperUK/dimplex-controller-py/commit/fc82d23da54176f35e35fb8e24270ddc3446ba97))

## [0.4.1](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.4.0...v0.4.1) (2026-07-09)


### Bug Fixes

* parse T1/TS energy telemetry keys from Dimplex cloud API ([#22](https://github.com/KRoperUK/dimplex-controller-py/issues/22)) ([4af7472](https://github.com/KRoperUK/dimplex-controller-py/commit/4af74722b6a7a350c0626ca2aa0841153d3d3abe))

## [0.4.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.3.0...v0.4.0) (2026-07-08)


### Features

* add TsiEnergyReport endpoint + telemetry parser ([#16](https://github.com/KRoperUK/dimplex-controller-py/issues/16)) ([c125f19](https://github.com/KRoperUK/dimplex-controller-py/commit/c125f190bbafa337262707d9d7bbf00fd5f12900))

## [0.3.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.2.1...v0.3.0) (2026-06-22)


### Features

* robust headless B2C login ([#13](https://github.com/KRoperUK/dimplex-controller-py/issues/13)) ([a7d5064](https://github.com/KRoperUK/dimplex-controller-py/commit/a7d506466bf9177b1f850bb53678479a2c74f030))
* robust headless B2C login with proper cookie handling ([a7d5064](https://github.com/KRoperUK/dimplex-controller-py/commit/a7d506466bf9177b1f850bb53678479a2c74f030))


### Bug Fixes

* regenerate poetry.lock for yanked virtualenv ([#11](https://github.com/KRoperUK/dimplex-controller-py/issues/11)) ([93ca460](https://github.com/KRoperUK/dimplex-controller-py/commit/93ca460c654fce40366edd6f50b4db7bec36acdd))
* regenerate poetry.lock to resolve yanked virtualenv 20.37.0 ([93ca460](https://github.com/KRoperUK/dimplex-controller-py/commit/93ca460c654fce40366edd6f50b4db7bec36acdd))
* remove unused imports causing ruff lint failure ([#14](https://github.com/KRoperUK/dimplex-controller-py/issues/14)) ([7e97c30](https://github.com/KRoperUK/dimplex-controller-py/commit/7e97c30a4169e7379718bcebb355ad42e79e474c))
* ruff format ([#15](https://github.com/KRoperUK/dimplex-controller-py/issues/15)) ([ea24ad8](https://github.com/KRoperUK/dimplex-controller-py/commit/ea24ad8da60e13929bd6db33078057fdf3f39e11))

## [0.2.1](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.2.0...v0.2.1) (2026-02-18)


### Bug Fixes

* prettier ignore changelog ([#9](https://github.com/KRoperUK/dimplex-controller-py/issues/9)) ([d91ac64](https://github.com/KRoperUK/dimplex-controller-py/commit/d91ac64651c14c1ee53e627795e7563d120f47b7))

## [0.2.0](https://github.com/KRoperUK/dimplex-controller-py/compare/v0.1.0...v0.2.0) (2026-02-17)


### Features

* release ([#6](https://github.com/KRoperUK/dimplex-controller-py/issues/6)) ([265dc4d](https://github.com/KRoperUK/dimplex-controller-py/commit/265dc4dbd8ed3d11103365bb0767c2fb325e0482))

## 0.1.0 (2026-02-17)


### Features

* initial ([#1](https://github.com/KRoperUK/dimplex-controller-py/issues/1)) ([074baac](https://github.com/KRoperUK/dimplex-controller-py/commit/074baac298688997d807a4f6e577a894639ac61c))


### Documentation

* add readme badges ([#4](https://github.com/KRoperUK/dimplex-controller-py/issues/4)) ([fc82d23](https://github.com/KRoperUK/dimplex-controller-py/commit/fc82d23da54176f35e35fb8e24270ddc3446ba97))

## [1.0.0] - 2026-02-17

### Added
- Initial stable release of dimplex-controller Python client
- Full async/await support with aiohttp for non-blocking operations
- **Authentication**: Azure B2C login flow with automatic token refresh
- **Hub Management**: List and access all hubs associated with your account
- **Zone and Appliance Discovery**: Browse zones, appliances, and their details
- **Real-time Status**: Fetch current room temperature, setpoints, comfort status, boost/away modes
- **Control Operations**:
  - Set operation modes (Manual, Timer, Frost Protection)
  - Activate/deactivate Boost mode with custom duration and temperature
  - Activate/deactivate Away mode with custom settings
  - Toggle EcoStart and Open Window Detection
  - Program heating schedules (Timer Periods with day/time/temperature)
- **Comprehensive Models**: Pydantic-based data models for type safety and validation
- **Error Handling**: Dedicated exception types for auth, API, and connection errors
- **Full Test Suite**: Unit tests with mocked API responses

### Technical Details
- Python 3.10+ support
- Uses Pydantic 2.0+ for data validation
- Dependencies: aiohttp, beautifulsoup4, python-dotenv
- Fully typed with type hints throughout
