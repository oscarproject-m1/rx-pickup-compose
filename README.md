# rx-pickup-compose

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

A small Compose app that walks a customer through pick, check and result, with the state held in one ViewModel. Counter staff confirm the person collecting a controlled prescription matches the one on file.

> Work in progress. Things move around between releases.

## Features

- Jetpack Compose UI
- Single ViewModel holding one state
- Photo picker input
- State you can unit test

## Quick start

- [ ] `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.85 | similarity needed to count as the same customer |
| `Policy.LIVENESS` | 0.60 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 12 | seconds before the same customer can trigger again |
| `Policy.MAX_FAILS` | 2 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `CheckViewModel.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`

## Roadmap

- [x] Jetpack Compose UI
- [ ] Navigation to a history screen
- [ ] Dark theme tuned for the pickup counter
- [ ] Animated result states
- [ ] Screenshot tests

## Related

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

Part of a bigger sign-up flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).

## License

MIT. See `LICENSE`.
