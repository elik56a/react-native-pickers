# Changelog

## [1.1.2](https://github.com/elik56a/react-native-pickers/compare/v1.1.1...v1.1.2) (2026-12-27)


### 🐛 Bug Fixes

* **calendar:** count a range's nights by calendar day, not by time of day ([#152](https://github.com/elik56a/react-native-pickers/issues/152)) ([b5caf63](https://github.com/elik56a/react-native-pickers/commit/b5caf634f4a406d52feaa6c7aef239e54e72b8a1))

## [1.1.1](https://github.com/elik56a/react-native-pickers/compare/v1.1.0...v1.1.1) (2026-12-13)


### 🐛 Bug Fixes

* **rating:** a cleared rating looks cleared, and stars are never text-selected ([#141](https://github.com/elik56a/react-native-pickers/issues/141)) ([8fe0c4b](https://github.com/elik56a/react-native-pickers/commit/8fe0c4b5c89392471147660dfd8102d41730930c))

## [1.1.0](https://github.com/elik56a/react-native-pickers/compare/v1.0.0...v1.1.0) (2026-12-13)


### ✨ Features

* **rating:** allowClear, a tap on the current rating clears it ([#137](https://github.com/elik56a/react-native-pickers/issues/137)) ([bd97c58](https://github.com/elik56a/react-native-pickers/commit/bd97c582c9fdb28374d1f36f06905e9c1fb8b6c8))


### 🐛 Bug Fixes

* type and label gaps found in the docs audit ([#138](https://github.com/elik56a/react-native-pickers/issues/138)) ([0ce04df](https://github.com/elik56a/react-native-pickers/commit/0ce04df0b44557eea1641dd4da4067a5e184b0ae))

## [1.0.0](https://github.com/elik56a/react-native-pickers/compare/v0.30.1...v1.0.0) (2026-11-09)


### ✨ Features

* **schedule:** add Timeline and Agenda, and announce 1.0 ([#120](https://github.com/elik56a/react-native-pickers/issues/120)) ([644e6ba](https://github.com/elik56a/react-native-pickers/commit/644e6ba91c9f1c4a3df6f41bba74fb6034422531))

## [0.30.1](https://github.com/elik56a/react-native-pickers/compare/v0.30.0...v0.30.1) (2026-11-01)


### 🐛 Bug Fixes

* **wheel:** turn a looping wheel the short way when its value changes ([#113](https://github.com/elik56a/react-native-pickers/issues/113)) ([2e66e64](https://github.com/elik56a/react-native-pickers/commit/2e66e6438bcf82aad0416e1794fb6c221bfbb6c2))

## [0.30.0](https://github.com/elik56a/react-native-pickers/compare/v0.29.0...v0.30.0) (2026-11-01)


### ✨ Features

* **calendar:** add ExpandableCalendar, a week that opens into its month ([#103](https://github.com/elik56a/react-native-pickers/issues/103)) ([0d976c7](https://github.com/elik56a/react-native-pickers/commit/0d976c7855100418d59cad8db7ce20f6a7f415e2))
* **currency:** add AmountField and CurrencyPicker ([#111](https://github.com/elik56a/react-native-pickers/issues/111)) ([c0711fb](https://github.com/elik56a/react-native-pickers/commit/c0711fbc8971788fca2f1cd135bc245832daee2d))
* **language:** add LanguagePicker with flags for app language settings ([#101](https://github.com/elik56a/react-native-pickers/issues/101)) ([d5b4d64](https://github.com/elik56a/react-native-pickers/commit/d5b4d64cd66a78371917f9552479f444e9041c53))
* **website:** redesign the home page ([#112](https://github.com/elik56a/react-native-pickers/issues/112)) ([fde7a32](https://github.com/elik56a/react-native-pickers/commit/fde7a328d216719b32efd061135d6dec61a7bf70))


### 🐛 Bug Fixes

* pointer cursor on drag controls and space in the time range row ([#110](https://github.com/elik56a/react-native-pickers/issues/110)) ([3404df0](https://github.com/elik56a/react-native-pickers/commit/3404df01b843fe564cc9d4884b6d44434a9371da))

## [0.29.0](https://github.com/elik56a/react-native-pickers/compare/v0.28.0...v0.29.0) (2026-11-01)


### ✨ Features

* **date:** presets for range calendars, such as Last 7 days ([#93](https://github.com/elik56a/react-native-pickers/issues/93)) ([284e1b2](https://github.com/elik56a/react-native-pickers/commit/284e1b2c5e2e81b9cbe8ca4838a00b926aa711a7))
* **otp:** error and helper text on OtpField ([e46301c](https://github.com/elik56a/react-native-pickers/commit/e46301cadaa9c9adc815f66dc1bc1b41649b3cc5))
* **select:** create new options from the search, such as tags ([#95](https://github.com/elik56a/react-native-pickers/issues/95)) ([24a6063](https://github.com/elik56a/react-native-pickers/commit/24a606356e812ce816ef6079cac5e4fe431e0514))
* **sheet:** error, helper text and required on fields, SelectPicker and PhoneField ([#89](https://github.com/elik56a/react-native-pickers/issues/89)) ([80ba41d](https://github.com/elik56a/react-native-pickers/commit/80ba41d73fe6dab25b31f71f7affefceca4c4676))
* **time:** add TimeRangePicker for opening hours, shifts and overnight ranges ([#98](https://github.com/elik56a/react-native-pickers/issues/98)) ([0a12881](https://github.com/elik56a/react-native-pickers/commit/0a12881798ddedfd414e9cc7d649fb4da141a66a))


### ⚡ Performance

* **calendar:** update day cells in place when the month changes ([a50a4d7](https://github.com/elik56a/react-native-pickers/commit/a50a4d79aa0b9f49745ce45ca4825b50e1b98a13))
* **sheet:** drag the sheet on the UI thread ([05572e0](https://github.com/elik56a/react-native-pickers/commit/05572e0bd70c59826b515373cc5ea180445b1092))

## [0.28.0](https://github.com/elik56a/react-native-pickers/compare/v0.27.0...v0.28.0) (2026-10-29)


### ✨ Features

* **action:** add ActionSheet and useActionSheet, plus migration guides for sheets and modals ([#87](https://github.com/elik56a/react-native-pickers/issues/87)) ([3965afc](https://github.com/elik56a/react-native-pickers/commit/3965afcd3c0c7cdb0c3e845e77f875e129c863f9))
* **action:** add Menu, a dropdown and long-press context menu of actions, plus migration guides ([#88](https://github.com/elik56a/react-native-pickers/issues/88)) ([c577980](https://github.com/elik56a/react-native-pickers/commit/c577980c48ac789fba36e93d3e01aa286877f093))
* **rating:** add Rating, a star rating to tap or drag, plus showcase screens for it and OtpField ([#85](https://github.com/elik56a/react-native-pickers/issues/85)) ([d8ba390](https://github.com/elik56a/react-native-pickers/commit/d8ba390e260030f04653448c89694abd5599a1d5))

## [0.27.0](https://github.com/elik56a/react-native-pickers/compare/v0.26.0...v0.27.0) (2026-10-29)


### ✨ Features

* **otp:** add OtpField, a verification code input with SMS autofill, plus migration guides ([#83](https://github.com/elik56a/react-native-pickers/issues/83)) ([de3ccad](https://github.com/elik56a/react-native-pickers/commit/de3ccad9c3b418cd47a8a926dd35b887538f2fe7))

## [0.26.0](https://github.com/elik56a/react-native-pickers/compare/v0.25.0...v0.26.0) (2026-10-29)


### ✨ Features

* **slider:** add Slider, with iOS's knob, Material 3's handle or a range input ([#81](https://github.com/elik56a/react-native-pickers/issues/81)) ([8f88b00](https://github.com/elik56a/react-native-pickers/commit/8f88b00aa88a7975f93d2801c2188544599bf9df))

## [0.25.0](https://github.com/elik56a/react-native-pickers/compare/v0.24.0...v0.25.0) (2026-10-29)


### ✨ Features

* **sheet:** an inline presentation that expands the picker under its field ([#79](https://github.com/elik56a/react-native-pickers/issues/79)) ([4bdbf56](https://github.com/elik56a/react-native-pickers/commit/4bdbf564fab62d867b55fcd6d6dd6cbf157fa8f7))

## [0.24.0](https://github.com/elik56a/react-native-pickers/compare/v0.23.2...v0.24.0) (2026-10-29)


### ✨ Features

* **emoji:** long-press an emoji for its skin tones ([#77](https://github.com/elik56a/react-native-pickers/issues/77)) ([a691b60](https://github.com/elik56a/react-native-pickers/commit/a691b603a73b609ee2335ab6529cfb03613ebd57))

## [0.23.2](https://github.com/elik56a/react-native-pickers/compare/v0.23.1...v0.23.2) (2026-10-29)


### 🐛 Bug Fixes

* **docs:** show the current npm download count on the home page ([#75](https://github.com/elik56a/react-native-pickers/issues/75)) ([969212d](https://github.com/elik56a/react-native-pickers/commit/969212d99b3e220958b96995ad703ddf54ea5db6))

## [0.23.1](https://github.com/elik56a/react-native-pickers/compare/v0.23.0...v0.23.1) (2026-10-29)


### 🐛 Bug Fixes

* **duration:** fit the Material number boxes on narrow screens ([#72](https://github.com/elik56a/react-native-pickers/issues/72)) ([f1147b1](https://github.com/elik56a/react-native-pickers/commit/f1147b10373f888c23d541b6596ac2a1a7124634))

## [0.23.0](https://github.com/elik56a/react-native-pickers/compare/v0.22.0...v0.23.0) (2026-10-29)


### ✨ Features

* **timezone:** add TimeZonePicker ([#69](https://github.com/elik56a/react-native-pickers/issues/69)) ([5a682a0](https://github.com/elik56a/react-native-pickers/commit/5a682a0258bbac1a674099f35d37077fc545396e))

## [0.22.0](https://github.com/elik56a/react-native-pickers/compare/v0.21.0...v0.22.0) (2026-10-29)


### ✨ Features

* **country:** add PhoneField ([#66](https://github.com/elik56a/react-native-pickers/issues/66)) ([43d6b87](https://github.com/elik56a/react-native-pickers/commit/43d6b87775b726750d639150f6152bb13c751bf8))

## [0.21.0](https://github.com/elik56a/react-native-pickers/compare/v0.20.0...v0.21.0) (2026-10-29)


### ✨ Features

* keyboard support on the web ([#64](https://github.com/elik56a/react-native-pickers/issues/64)) ([a0e17a2](https://github.com/elik56a/react-native-pickers/commit/a0e17a2d0fa3424d72c1554f2447681a1c65a5c5))

## [0.20.0](https://github.com/elik56a/react-native-pickers/compare/v0.19.1...v0.20.0) (2026-10-29)


### ✨ Features

* **example:** every component with its docs playground, and the showcase screens ([#60](https://github.com/elik56a/react-native-pickers/issues/60)) ([1f77194](https://github.com/elik56a/react-native-pickers/commit/1f7719470858fca43db2203f51098fa426b0181d))

## [0.19.1](https://github.com/elik56a/react-native-pickers/compare/v0.19.0...v0.19.1) (2026-10-29)


### 🐛 Bug Fixes

* **emoji:** pick without a delay, and keep the grid still while a dropdown closes ([#59](https://github.com/elik56a/react-native-pickers/issues/59)) ([48f4fbe](https://github.com/elik56a/react-native-pickers/commit/48f4fbe200f1e0c84d9c6408851e689b17df4368))

## [0.19.0](https://github.com/elik56a/react-native-pickers/compare/v0.18.0...v0.19.0) (2026-10-29)


### ✨ Features

* **color:** add ColorPicker, with iOS tabs, Material swatches or a web spectrum ([#57](https://github.com/elik56a/react-native-pickers/issues/57)) ([3c318dc](https://github.com/elik56a/react-native-pickers/commit/3c318dc07a3e997cb836e5081eb9a01aad9aa195))

## [0.18.0](https://github.com/elik56a/react-native-pickers/compare/v0.17.0...v0.18.0) (2026-10-28)


### ✨ Features

* add MonthPicker and WeekStrip ([#55](https://github.com/elik56a/react-native-pickers/issues/55)) ([15002b8](https://github.com/elik56a/react-native-pickers/commit/15002b8784be24a97ccf5f7a69224a4eee991dd0))

## [0.17.0](https://github.com/elik56a/react-native-pickers/compare/v0.16.0...v0.17.0) (2026-10-28)


### ✨ Features

* **duration:** add DurationPicker, with wheels, Material number boxes or web columns ([#53](https://github.com/elik56a/react-native-pickers/issues/53)) ([04ffbdd](https://github.com/elik56a/react-native-pickers/commit/04ffbdda17f46f8d5ab97f8db135971a4e07b195))

## [0.16.0](https://github.com/elik56a/react-native-pickers/compare/v0.15.2...v0.16.0) (2026-10-28)


### ✨ Features

* **country:** add CountryPicker, with flags, dialing codes and localized names ([#49](https://github.com/elik56a/react-native-pickers/issues/49)) ([#51](https://github.com/elik56a/react-native-pickers/issues/51)) ([c4b53f1](https://github.com/elik56a/react-native-pickers/commit/c4b53f1baaf79a93fd6f9d6e0f91ce7b5aa50960))

## [0.15.2](https://github.com/elik56a/react-native-pickers/compare/v0.15.1...v0.15.2) (2026-10-28)


### 🐛 Bug Fixes

* **select:** a dropdown opened from renderTrigger was as narrow as the trigger ([#48](https://github.com/elik56a/react-native-pickers/issues/48)) ([0cb61e5](https://github.com/elik56a/react-native-pickers/commit/0cb61e5809b2c5174e5b666ac1ad56dc1156fe9b))

## [0.15.1](https://github.com/elik56a/react-native-pickers/compare/v0.15.0...v0.15.1) (2026-10-28)


### 🐛 Bug Fixes

* **select:** searching in Greek, Cyrillic or Armenian matched every option ([#45](https://github.com/elik56a/react-native-pickers/issues/45)) ([935ac34](https://github.com/elik56a/react-native-pickers/commit/935ac345b7c960bc0096125d5cec72f0192e1e71))

## [0.15.0](https://github.com/elik56a/react-native-pickers/compare/v0.14.0...v0.15.0) (2026-10-28)


### ✨ Features

* **emoji:** update to Emoji 17, with 1,923 emojis ([#42](https://github.com/elik56a/react-native-pickers/issues/42)) ([b345440](https://github.com/elik56a/react-native-pickers/commit/b345440a14cc382e1e07b03950e6c60c5c298003))

## [0.14.0](https://github.com/elik56a/react-native-pickers/compare/v0.13.0...v0.14.0) (2026-10-28)


### ✨ Features

* **list:** scroll arrows for HorizontalList, and richer docs examples ([#37](https://github.com/elik56a/react-native-pickers/issues/37)) ([11b114e](https://github.com/elik56a/react-native-pickers/commit/11b114ee41b7bb9ae5ac9ded778a95e62b836082))

## [0.13.0](https://github.com/elik56a/react-native-pickers/compare/v0.12.0...v0.13.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* **emoji:** on iOS and Android the emoji category bar moves to the bottom. Set categoryBarPosition="top" to keep it on top.

### ✨ Features

* **emoji:** follow the iOS, Material and web designs in EmojiPicker and search fields ([#33](https://github.com/elik56a/react-native-pickers/issues/33)) ([7986db8](https://github.com/elik56a/react-native-pickers/commit/7986db8e8b9e4749d34d5e167fd1082c6ba1b442))

## [0.12.0](https://github.com/elik56a/react-native-pickers/compare/v0.11.1...v0.12.0) (2026-10-28)


### ✨ Features

* **list:** place HorizontalList icons on any side, colored like their label ([#31](https://github.com/elik56a/react-native-pickers/issues/31)) ([1217b1e](https://github.com/elik56a/react-native-pickers/commit/1217b1eed1e611147f3e8db3b664deb6c318f44b))

## [0.11.1](https://github.com/elik56a/react-native-pickers/compare/v0.11.0...v0.11.1) (2026-10-28)


### 🐛 Bug Fixes

* **date:** reset the draft when the mode changes while the sheet is closed ([#26](https://github.com/elik56a/react-native-pickers/issues/26)) ([62e5e0e](https://github.com/elik56a/react-native-pickers/commit/62e5e0eb2f266735c9051423355952b57c64ac5f))

## [0.11.0](https://github.com/elik56a/react-native-pickers/compare/v0.10.0...v0.11.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* Android and web apps get the Material and web designs by default. Set `<PickersProvider design="ios">` to keep the previous look everywhere.

### ✨ Features

* give each platform its own design: iOS, Material or web ([#24](https://github.com/elik56a/react-native-pickers/issues/24)) ([850ff9f](https://github.com/elik56a/react-native-pickers/commit/850ff9f74682734d2f9ef7ac99b45a4361e169cf))

## [0.10.0](https://github.com/elik56a/react-native-pickers/compare/v0.9.0...v0.10.0) (2026-10-27)


### ✨ Features

* **core:** add a platform prop to PickersProvider to preview iOS or Android behavior ([601c14d](https://github.com/elik56a/react-native-pickers/commit/601c14d9fa301a26bc8bd99f9a787657c1fa8edb))
* **list:** add HorizontalList, a segmented control or chips that scroll sideways ([601c14d](https://github.com/elik56a/react-native-pickers/commit/601c14d9fa301a26bc8bd99f9a787657c1fa8edb))
* **select:** search a server with loadOptions, and show a loader while options load ([601c14d](https://github.com/elik56a/react-native-pickers/commit/601c14d9fa301a26bc8bd99f9a787657c1fa8edb))

## [0.9.0](https://github.com/elik56a/react-native-pickers/compare/v0.8.0...v0.9.0) (2026-10-27)


### ✨ Features

* **sheet:** open picker fields in a dropdown on the web, and redesign the docs playground ([#20](https://github.com/elik56a/react-native-pickers/issues/20)) ([3f0c841](https://github.com/elik56a/react-native-pickers/commit/3f0c841030d37fbc54ac4adb70433dedd9525fd2))

## [0.8.0](https://github.com/elik56a/react-native-pickers/compare/v0.7.0...v0.8.0) (2026-10-26)


### ✨ Features

* **calendar:** add ranges mode for selecting multiple date ranges ([7dc2731](https://github.com/elik56a/react-native-pickers/commit/7dc2731b35fa0c01346b95a34a4b3117c948abf6))

## [0.7.0](https://github.com/elik56a/react-native-pickers/compare/v0.6.0...v0.7.0) (2026-10-26)


### ✨ Features

* add picker fields that open a sheet from a form field ([21b28c9](https://github.com/elik56a/react-native-pickers/commit/21b28c9726ae4173475721c130079538ad31f4da))

## [0.6.0](https://github.com/elik56a/react-native-pickers/compare/v0.5.0...v0.6.0) (2026-10-26)


### ✨ Features

* **core:** add Locale type for locale props ([0819580](https://github.com/elik56a/react-native-pickers/commit/0819580467e4d747eb8ba9ba816b8e7f2b212e49))

## [0.5.0](https://github.com/elik56a/react-native-pickers/compare/v0.4.1...v0.5.0) (2026-10-26)


### ✨ Features

* add per-feature subpath exports and ship llms-full.txt in the package ([c42928b](https://github.com/elik56a/react-native-pickers/commit/c42928b85ee37124afdc5db4a219701a5070edbf))

## [0.4.1](https://github.com/elik56a/react-native-pickers/compare/v0.4.0...v0.4.1) (2026-10-26)


### 🐛 Bug Fixes

* **time:** time sheets confirm the time shown on the wheels ([#7](https://github.com/elik56a/react-native-pickers/issues/7)) ([1757a47](https://github.com/elik56a/react-native-pickers/commit/1757a47966cdfbc8f7d2b5765bd2184388b632db))

## [0.4.0](https://github.com/elik56a/react-native-pickers/compare/v0.3.0...v0.4.0) (2026-10-26)


### ✨ Features

* **datetime:** add DateTimePicker and DateTimePickerSheet ([a2dfe27](https://github.com/elik56a/react-native-pickers/commit/a2dfe272cb11401a3657f65d65fe0374dc2da171))

## [0.3.0](https://github.com/elik56a/react-native-pickers/compare/v0.2.0...v0.3.0) (2026-10-25)

### ✨ Features

* every picker comes inline, as a bottom sheet, a centered modal or a dropdown via `presentation` ([#2](https://github.com/elik56a/react-native-pickers/issues/2)) ([f6484f9](https://github.com/elik56a/react-native-pickers/commit/f6484f9))
* hover tint and press ripple on everything pressable ([a853cce](https://github.com/elik56a/react-native-pickers/commit/a853cce))
* shared animation helpers, instant select and search hover ([dbb57cf](https://github.com/elik56a/react-native-pickers/commit/dbb57cf))
* **select:** drawn chevron that rotates on open, `renderChevron` prop ([ac055ce](https://github.com/elik56a/react-native-pickers/commit/ac055ce))
* **select:** type in the field to filter a dropdown ([3738de8](https://github.com/elik56a/react-native-pickers/commit/3738de8))
* **sheet:** drag or wheel the bottom sheet to full screen ([f5b5edb](https://github.com/elik56a/react-native-pickers/commit/f5b5edb))

### 🐛 Bug Fixes

* **sheet:** give `useSheetResize` an explicit return type ([c3b984e](https://github.com/elik56a/react-native-pickers/commit/c3b984e))
* **sheet:** the handle always drags, also on the web ([88d9926](https://github.com/elik56a/react-native-pickers/commit/88d9926))

## [0.2.0](https://github.com/elik56a/react-native-pickers/compare/v0.1.1...v0.2.0) (2026-10-25)

### ✨ Features

* "Dial" palette for the default theme ([bef2275](https://github.com/elik56a/react-native-pickers/commit/bef2275))

## [0.1.1](https://github.com/elik56a/react-native-pickers/compare/v0.1.0...v0.1.1) (2026-10-25)

### ✨ Features

* **wheel:** tap-to-type keyboard input on `WheelPicker` ([823d667](https://github.com/elik56a/react-native-pickers/commit/823d667))

### 🐛 Bug Fixes

* **calendar:** year grid ([3abbbc8](https://github.com/elik56a/react-native-pickers/commit/3abbbc8))
* **select:** `SelectPicker` setter typing ([3abbbc8](https://github.com/elik56a/react-native-pickers/commit/3abbbc8))
* **wheel:** looping wheels rendered blank on iOS until touched ([cc81f4a](https://github.com/elik56a/react-native-pickers/commit/cc81f4a))
* silence the nested-list warning ([823d667](https://github.com/elik56a/react-native-pickers/commit/823d667))

## 0.1.0 (2026-10-25)

### ✨ Features

* wheel, time, date, select and emoji pickers ([e8084c2](https://github.com/elik56a/react-native-pickers/commit/e8084c2))
