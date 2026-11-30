# Changelog

## [3.0.0](https://github.com/ionic-team/capacitor-file-viewer/compare/v3.0.0-beta.0...v3.0.0) (2026-11-30)


### Bug Fixes

* **android:** avoid implicit parent project property lookup deprecated in Gradle 9 ([#55](https://github.com/ionic-team/capacitor-file-viewer/issues/55)) ([238b8e2](https://github.com/ionic-team/capacitor-file-viewer/commit/238b8e28cec345fce089a4a6a3e0e700b2ee235d))
* **android:** bump ionfileviewer-android to 2.0.0 ([#56](https://github.com/ionic-team/capacitor-file-viewer/issues/56)) ([b201508](https://github.com/ionic-team/capacitor-file-viewer/commit/b201508764d34ce1264ab1bfa76033ddfbd36beb))
* migrate to GA ([9bbfa71](https://github.com/ionic-team/capacitor-file-viewer/commit/9bbfa71f499076ccec93789c8a0f85966c1968d6))


### Miscellaneous Chores

* release 3.0.0 ([d1a146b](https://github.com/ionic-team/capacitor-file-viewer/commit/d1a146b8a1eb64e78b33aba4463c1bbf7749f20c))

## [3.0.0-beta.0](https://github.com/ionic-team/capacitor-file-viewer/compare/v2.1.0...v3.0.0-beta.0) (2026-11-17)


### ⚠ BREAKING CHANGES

* Upgrade AGP to 9.4.1 and Gradle to 9.8.2 ([#47](https://github.com/ionic-team/capacitor-file-viewer/issues/47))
* This version includes support for Capacitor 9, which requires a major version bump.
* Align plugin baselines with core ([#34](https://github.com/ionic-team/capacitor-file-viewer/issues/34))
* Capacitor major version update requires major version update on the plugin.
* Plugin implementation ([#1](https://github.com/ionic-team/capacitor-file-viewer/issues/1))

### Features

* Bump major version to 3 ([e1b6d14](https://github.com/ionic-team/capacitor-file-viewer/commit/e1b6d1434a23dd4d46d7813037c61ac41dd91cae))
* Capacitor 8 support ([47720e8](https://github.com/ionic-team/capacitor-file-viewer/commit/47720e873525a1a12e10c743ac378ccd3f852d4d))
* Plugin implementation ([#1](https://github.com/ionic-team/capacitor-file-viewer/issues/1)) ([59895eb](https://github.com/ionic-team/capacitor-file-viewer/commit/59895eb2c06ca2123ae66187a39d84402bbccb39))
* Upgrade AGP to 9.4.1 and Gradle to 9.8.2 ([#47](https://github.com/ionic-team/capacitor-file-viewer/issues/47)) ([f180531](https://github.com/ionic-team/capacitor-file-viewer/commit/f18053191d2548a05e501384b837791e3ab37ec7))
* use 9.0.0-alpha.6 dependency ([#37](https://github.com/ionic-team/capacitor-file-viewer/issues/37)) ([92ece1d](https://github.com/ionic-team/capacitor-file-viewer/commit/92ece1dbd43df6aa2ddd07becffd3ac9ab896f59))


### Bug Fixes

* **android:** AGP 9.0 no longer supporting `proguard-android.txt` ([#27](https://github.com/ionic-team/capacitor-file-viewer/issues/27)) ([0524bf4](https://github.com/ionic-team/capacitor-file-viewer/commit/0524bf4cf6670e4d3ad3eaa31cb37d7bca7c8fad))
* **android:** only apply kotlin-android plugin if not already applied ([#32](https://github.com/ionic-team/capacitor-file-viewer/issues/32)) ([d9befb0](https://github.com/ionic-team/capacitor-file-viewer/commit/d9befb09d748ec50b97f7939b3a48e95b13a95bc))
* **android:** use 'propName = value' assignment syntax in build.gradle files ([4b967f4](https://github.com/ionic-team/capacitor-file-viewer/commit/4b967f49917dc703b962d15926875090b31fe070))
* export package.json to fix cap sync issues ([#11](https://github.com/ionic-team/capacitor-file-viewer/issues/11)) ([bb9b222](https://github.com/ionic-team/capacitor-file-viewer/commit/bb9b2221abaaa3ea9aee8e81ce913df45146967b))
* **ios:** bridge not initialized error message ([#36](https://github.com/ionic-team/capacitor-file-viewer/issues/36)) ([a283608](https://github.com/ionic-team/capacitor-file-viewer/commit/a2836084d821de8e87288617c0ce82e124a95d78))
* **ios:** openDocumentFromUrl when extension is unresolvable ([#39](https://github.com/ionic-team/capacitor-file-viewer/issues/39)) ([36d2a42](https://github.com/ionic-team/capacitor-file-viewer/commit/36d2a42e87655339f924cb651df8df6c9ef18884))
* **ios:** Opening local files without file:// ([#14](https://github.com/ionic-team/capacitor-file-viewer/issues/14)) ([ea3cab2](https://github.com/ionic-team/capacitor-file-viewer/commit/ea3cab2a3f92fe739d3009bbcaa27cb41209f759))
* **ios:** Simplify SPM usage for native library ([#13](https://github.com/ionic-team/capacitor-file-viewer/issues/13)) ([d4f3d78](https://github.com/ionic-team/capacitor-file-viewer/commit/d4f3d7860ee4ecedaf23bd702426ba543f2407af))
* **ios:** update native lib to latest version ([#42](https://github.com/ionic-team/capacitor-file-viewer/issues/42)) ([0aa2ed5](https://github.com/ionic-team/capacitor-file-viewer/commit/0aa2ed584f0e269bb92275dcb2bac31b1f42e6c1))
* **ios:** Use capacitor-swift-pm from 7.0.0 instead of specific version ([#8](https://github.com/ionic-team/capacitor-file-viewer/issues/8)) ([4d6e8e4](https://github.com/ionic-team/capacitor-file-viewer/commit/4d6e8e4cd678a9d8a556ed3e05031182a368ecb7))
* set capacitor peerDependency to &gt;= 7.0.0 ([#10](https://github.com/ionic-team/capacitor-file-viewer/issues/10)) ([64ac69d](https://github.com/ionic-team/capacitor-file-viewer/commit/64ac69ddea1af3d96b7ded4efed4d436200896a7))


### Miscellaneous Chores

* Align plugin baselines with core ([#34](https://github.com/ionic-team/capacitor-file-viewer/issues/34)) ([2f6e26b](https://github.com/ionic-team/capacitor-file-viewer/commit/2f6e26b2ea26fed4937b2803c0ad7d97b7e26f08))
* release 3.0.0-beta.0 ([8f34152](https://github.com/ionic-team/capacitor-file-viewer/commit/8f341524f29d134d5c66856c9979343a0cb2ed0d))
