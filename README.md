# SoundMix

**Native macOS app that folds multichannel audio, up to a 9.1.6 bed, into stereo
for headphones or speakers.**

SoundMix sits between your player and your output device. It takes decoded
multichannel PCM from a virtual loopback device, mixes it down with a
configurable matrix or a binaural fold, applies EQ and a true-peak limiter, and
plays the result on any stereo device.

```text
Player ──► BlackHole 16ch ──► SoundMix ──► Headphones / speakers
           multichannel PCM   downmix · EQ · limiter   stereo
```

SoundMix is a native, single-process rebuild of
[peqdb/macos (Downmix Renderer)](https://github.com/peqdb/macos), with a
graphical interface, device volume controls, an interactive EQ editor and
built-in updates.

> **Note:** SoundMix processes PCM that is already decoded. It does not decode
> Dolby Atmos or any other proprietary bitstream; your player must do that.

![Downmix panel](Screenshots/Downmix.png)

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Install](#install)
- [Set up audio](#set-up-audio)
- [Updates](#updates)
- [Screenshots](#screenshots)
- [Build from source](#build-from-source)
- [Tests](#tests)
- [Packaging and releases (maintainers)](#packaging-and-releases-maintainers)
- [Project layout](#project-layout)
- [Thanks](#thanks) · [License](#license)

## Features

### Downmix

- **Input layouts:** 9.1.6, 7.1.4, 7.1.2, 7.1, 5.1.4, 5.1.2, 5.1, 4.0 quad, 3.1,
  3.0, 2.1 and 2.0 stereo.
- **Four matrix recipes:**
  - *Original parity (ADC2 direct)* — matches Downmix Renderer, for comparison.
  - *Reference fold (−3 dB)* — a conventional fold.
  - *Immersive fold (depth-weighted)* — surround and height levels weighted by depth.
  - *Lt/Rt (matrix-encoded)* — for a surround decoder downstream.
- **Binaural headphone rendering:** a synthesized head-related filter bank gives
  bed channels directional cues. No HRTF download; no head tracking or SOFA import.
- **LFE handling:** discard, pass direct, or Butterworth low-pass.
- **Headroom:** see worst-case gain, uncorrelated gain, automatic trim
  (manual, peak-safe L1 or power-preserving L2) and total gain before you start.
- **True-peak limiter:** 4× oversampled peak detection with look-ahead.

### EQ Studio

- **Interactive PEQ editor** for Global, Speaker L and Speaker R EQ. Drag bands
  or type values, audition changes during playback, then **Apply** to save them
  to the profile. Imports and exports REW / Equalizer APO PEQ text.
- **PEQdB measurement search** by brand, model and variant. Matching L/R
  measurements fill both ears. Needs a network connection.
- **AutoTune** builds peaking filters that bring a measurement toward a target.
  The **Bands** menu sets how many it may use: 8–20 or Unlimited (default 10).
  Refine the result by hand.
- **Bundled target curves** that work offline, among them Harman IE 2019,
  IEF Preference 2025, PEQdB Diamond β and Moondrop VDSF.
- **Response comparison:** import measurements from AutoEQ, oratory1990,
  squig.link or REW and see the measured, EQ and predicted curves together.
- **Portable profiles:** save, export and import EQ settings with their
  measurements and targets.

Use measurements and targets from compatible rigs. A target curve does not
convert a measurement from one rig to another.

### Devices

- Core Audio input and output selection, with notices when a device disappears.
- Input and output volume sliders where the device supports them. They change
  the device's **system** volume, so other apps hear the change too.
- **Monitor** panel for live levels and **Log** panel for errors.

## Requirements

| Need | Details |
|---|---|
| macOS | 14 Sonoma or later |
| Virtual loopback device | e.g. [BlackHole 16ch](https://existential.audio/blackhole/), to carry audio from your player |
| Output device | Anything with at least two channels: headphones, DAC, audio interface |
| Microphone permission | macOS asks for it for any audio input, virtual devices included. SoundMix requests it on first **Start**. |

Input and output must run at the same sample rate. SoundMix asks the input
device to match the output and shows an error if the device refuses.

## Install

1. Download the latest DMG from
   [GitHub Releases](https://github.com/oleggohman/SoundMix/releases).
2. Quit SoundMix if it is running.
3. Open the DMG and drag **SoundMix.app** to **Applications**.

Release builds are Developer ID signed and notarized by Apple.

## Set up audio

1. Install BlackHole 16ch. In **Audio MIDI Setup**, set its channel layout to
   match your source. For a 9.1.6 bed, use channels 1–16 in the order below.
2. Send your player's decoded output to BlackHole.
3. In SoundMix **Devices**, pick BlackHole as input, your headphones or speakers
   as output, and the layout that matches the source.
4. In **Downmix**, pick a matrix recipe for speakers or the binaural fold for
   headphones. Check the headroom and limiter settings.
5. Press **Start** and allow microphone access when asked.

Canonical 16-channel input order:

```text
 1  L     Front Left            9  Lw    Wide Left
 2  R     Front Right          10  Rw    Wide Right
 3  C     Centre               11  Ltf   Top Front Left
 4  LFE   Low-frequency        12  Rtf   Top Front Right
 5  Ls    Side Left            13  Ltm   Top Middle Left
 6  Rs    Side Right           14  Rtm   Top Middle Right
 7  Lrs   Rear Left            15  Ltr   Top Rear Left
 8  Rrs   Rear Right           16  Rtr   Top Rear Right
```

Smaller layouts use a subset of these channels. Choosing a layout does not turn
a stereo source into multichannel audio.

## Updates

SoundMix checks for a new release once a day, or on demand with
**File › Check for Updates…**. The update window shows the new version and its
release notes, with **Install Update**, **Skip This Version** and
**Remind Me Later**. **Install Update** downloads the release, verifies its
signatures, replaces the app and relaunches it. Nothing installs without your
confirmation.

Builds 87 and older have no updater; their banner only opens the release page.
Install a newer release by hand once; later updates install from inside the app.

## Screenshots

| Devices | Downmix |
|---|---|
| ![Devices panel](Screenshots/Devices.png) | ![Downmix panel](Screenshots/Downmix.png) |

| Output EQ | PEQ editor |
|---|---|
| ![Output EQ](Screenshots/OutputEQ.png) | ![PEQ editor](Screenshots/PEQ_Editor.png) |

| PEQdB measurement search | Monitor |
|---|---|
| ![PEQdB measurement search](Screenshots/PEQdbSearch.png) | ![Monitor panel](Screenshots/Monitor.png) |

## Build from source

You need a Swift 6 toolchain (Xcode or Command Line Tools), the macOS SDK and
Python 3 (used to prepare the bundled target curves).

```bash
cd SoundMix
./build.sh
open build/SoundMix.app
```

`build.sh` calls `swiftc` directly: no Xcode project, no package manager, no
network. Sparkle is vendored in `SoundMix/Vendor/Sparkle/`. The app is built for
the build machine's architecture, not as a universal binary.

Each build increments the tracked `SoundMix/BUILD_NUMBER` file. The marketing
version lives in `SoundMix/VERSION`.

## Tests

Run from `SoundMix/`:

```bash
./run-tests.sh                # DSP checks
./run-offline-tests.sh        # File rendering and clock-drift checks
./run-realtime-tests.sh       # Concurrency and resampling checks
./run-device-volume-tests.sh  # Mocked volume writes; reads real devices only
```

The automated checks do not replace listening tests on your own devices.
Offline file rendering exists for testing only; the app UI does not offer it.

## Packaging and releases (maintainers)

### Local DMG

```bash
cd SoundMix
./build-dmg.sh               # build, then package
./build-dmg.sh --skip-build  # package the app already in build/
```

The DMG is written to `SoundMix/dist/SoundMix-<version>-build-<number>.dmg`.
The script checks the version and build number, refuses to overwrite an
existing DMG, and creates the local annotated tag `v<version>-build-<number>`
if it is missing. Make sure that tag points at the commit you built.

DMGs packaged locally are ad-hoc signed. With `UPLOAD_RELEASE=1` the script
also runs `gh release create --draft` (needs an authenticated GitHub CLI). The
release stays a draft because it has no `appcast.xml` yet: published as the
latest release without one, it would break every installed copy's update check.

### Signing updates

Updates use [Sparkle](https://sparkle-project.org) with an EdDSA key whose
public half is built into the app.

- **Once:** from `SoundMix/`, run `Vendor/Sparkle/bin/generate_keys`. It keeps
  the private key in your login Keychain and prints the public key; put it in
  `Resources/Info.plist` as `SUPublicEDKey`. Back up the private key with
  `Vendor/Sparkle/bin/generate_keys -x <file>` and store the file outside the
  repository. If the key is lost, installed copies cannot verify any later
  update. `build-dmg.sh` refuses to package an app without the public key.
- **Each release:**
  1. `build.sh` signs with `--timestamp=none`, which is not notarizable.
     Re-sign the app with a secure timestamp (`codesign --timestamp`).
  2. Notarize and staple the DMG. Stapling changes its bytes, so do it before
     the next step.
  3. Run `./make-appcast.sh dist/SoundMix-<version>-build-<n>.dmg <notes.md>`.
     It checks that the Keychain key matches the app's `SUPublicEDKey`, signs
     the DMG, writes `dist/appcast.xml` and verifies the signature.
  4. Upload the DMG and `appcast.xml` to the same GitHub release, then publish
     it. The app reads the feed from the latest release.

## Project layout

| Path | Contents |
|---|---|
| [`SoundMix/Sources/SoundMixCore/`](SoundMix/Sources/SoundMixCore/) | DSP: matrices, binaural fold, biquads, limiter, AutoTune, PEQ parsing, metering |
| [`SoundMix/Sources/SoundMixEngine/`](SoundMix/Sources/SoundMixEngine/) | Core Audio engine, devices, volume, ring buffer, offline renderer |
| [`SoundMix/Sources/SoundMixApp/`](SoundMix/Sources/SoundMixApp/) | SwiftUI interface and app model |
| [`SoundMix/Tests/`](SoundMix/Tests/) | Test runners used by the `run-*-tests.sh` scripts |
| [`SoundMix/Resources/SoundMix.help/`](SoundMix/Resources/SoundMix.help/) | Bundled user guide |
| [`SoundMix/Vendor/Sparkle/`](SoundMix/Vendor/Sparkle/) | Vendored Sparkle framework and tools |
| [`Targets/`](Targets/) | Source target curves, copied into the app at build time |
| [`SoundMix/README.md`](SoundMix/README.md) | EQ usage in depth, DSP architecture, versioning, comparison with Downmix Renderer |
| [`SoundMix/VERIFICATION.md`](SoundMix/VERIFICATION.md) | Recorded live-audio measurements and test conditions |
| [`SECURITY.md`](SECURITY.md) | Security policy and how to report a problem |

## Thanks

- [peqdb/macos](https://github.com/peqdb/macos) — the original Downmix Renderer.
- [PEQdB](https://peqdb.com) — headphone and earphone measurement database.
- [Sparkle](https://sparkle-project.org) — the update framework.

## License

[ISC](LICENSE)
