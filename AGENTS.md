# How to use Crypto Framework

SportWatch codelab for `@ohos.security.cryptoFramework`. One page with three buttons: SHA256 and MD5 digests of the fixed text "cryptoFramework", and 16 random bytes. Results are shown as comma-separated decimal bytes. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS, compatible 5.0.0(12), no target set (`build-profile.json5`) |
| System modules | `@ohos.security.cryptoFramework`: `createMd`, `update`, `digest`, `createRandom`, `generateRandomSync` |
| Permissions | None |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Digest and random handlers, `stringToUint8Array` helper |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Result text and buttons |
| `entry/src/main/js/MainAbility/i18n/` | Default template strings (`hello`, `world`); no page uses them |

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing in DevEco Studio before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Check the results on a SportWatch or the emulator; the Previewer is for layout only.

## Conventions

- Digest order is `createMd`, `update`, then `digest` inside the `update` callback.
- `stringToUint8Array` keeps one byte per character, so it is correct for ASCII text only.
- MD5 is here to show the API; do not use it for security.
- `index.hml` binds `onswipe="goHome"`, but the page has no `goHome` method.
- Lite JS only: no `@kit.*` imports and no ArkUI components. `@ohos.*` modules work only when the SportWatch supports them; check the API reference first.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Titles of how-to repos use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
