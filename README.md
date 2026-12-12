# N Keyboard — Community Revival Fork

> **Modified fork notice:** This is a modified fork of
> [arunk140/nth-kbd](https://github.com/arunk140/nth-kbd), which is built over
> [FUTO Keyboard](https://gitlab.futo.org/keyboard/latinime). It is not the
> original project and is not affiliated with Nothing or FUTO. All original
> work belongs to its respective authors; this fork exists to revive
> maintenance after the last upstream release (v0.0.8, November 2024).

An Android keyboard app themed heavily for Nothing devices, based on the
privacy-focused FUTO Keyboard (itself a fork of AOSP LatinIME).

![Screenshot](https://github.com/user-attachments/assets/6c76aace-ea82-4c84-a981-69f109a8372d)
![Screenshot](https://github.com/user-attachments/assets/8e07a845-793c-4a21-a564-23b7f82e5c79)

## Features inherited from the original project

- Nothing-style themes: Dark, Light, and Dynamic (follows system dark mode)
- Translation panel
- Extra ASCII emoticons
- Updated font with wider language/character support
- Offline, privacy-focused typing inherited from FUTO Keyboard

## Status of this fork

Revival in progress. The plan, in order:

1. Prove the current code still builds (automated CI build on every change).
2. Update the build toolchain and Android target SDK.
3. Merge upstream FUTO Keyboard improvements while keeping the Nothing
   themes, translation panel, and ASCII emoticons.
4. Publish the first revival release once the APK is tested on a real device.

See [ROADMAP.md](ROADMAP.md) for details. No new release is published yet —
please do not treat CI artifacts as stable releases.

## Building

Clone with submodules (required for the voice-input models):

```bash
git clone --recursive https://github.com/itsAhmedMamdouh/nth-kbd.git
cd nth-kbd
./gradlew assembleStableDebug
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

You can also open the project in Android Studio and build it from there.
Requires JDK 17.

## License

This project is licensed under the
[FUTO Source First License 1.0-kb](LICENSE.md). In short: you may use,
modify, and redistribute it **free of charge for non-commercial purposes
only**; you must keep the license/copyright notices and FUTO's payment
functionality intact, and clearly state that your copy is modified.
