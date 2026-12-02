# StarshipPad

<p align="center">
  <img src="ios-assets/AppIcon.png" width="128" height="128" alt="StarshipPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 16+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-16%2B-0A84FF?logo=apple">
  <img alt="Metal renderer" src="https://img.shields.io/badge/renderer-Metal-5E5CE6">
  <img alt="Starship source port" src="https://img.shields.io/badge/game%20code-Starship%20source%20port-FF9F0A">
  <img alt="Experimental" src="https://img.shields.io/badge/status-experimental-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build StarshipPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the StarshipPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Star Fox 64 on iPhone and iPad, through the Starship source port with native Metal rendering.**
StarshipPad brings touch flight controls, controller support, Files-based setup
and separate phone and tablet layouts to Star Fox 64. Supply your own supported
copy of the game.

StarshipPad turns the complete [Starship](https://github.com/HarbourMasters/Starship)
source port by Harbour Masters into a native iOS and iPadOS app. Import your own
Star Fox 64 ROM through Files, then fly by touch or with a compatible
controller, with no keyboard required. This repository holds the mobile
integration, maintained source patches, tests and reproducible build scripts.
It contains no Star Fox 64, ROM, extracted Nintendo assets or playable
ROM-derived archive.

> [!NOTE]
> **AI disclosure:** StarshipPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns StarshipPad's workflow, not the authorship of its upstream projects.

<a id="get-started"></a>
## Get StarshipPad

Releases publish no app. StarshipPad is compiled from the Starship
decompilation, so each release holds only a PadMint recipe and checksums, and
[PadMint](https://github.com/chrissotraidis/padmint) makes your own copy.

You need an Apple Silicon Mac with Xcode, [Homebrew](https://brew.sh), your own
supported Star Fox 64 ROM, and AltStore Classic, SideStore or Sideloadly.
Install the build libraries once, in Terminal:

```sh
brew install cmake ninja pkgconf sdl2 glew nlohmann-json libzip \
  tinyxml2 libogg libvorbis
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose StarshipPad. PadMint builds the app from this repository's
   [latest release](https://github.com/chrissotraidis/starshippad/releases/latest)
   and saves an unsigned IPA in your Downloads folder.
3. Install the IPA with your sideloading tool, then add your ROM as described
   under [First flight](#first-flight).

Keep the IPA you made for yourself.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's GitHub Cloud Build steps](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed).

**Updating:** run PadMint again for the newer release and install the new copy
over the old one with the same tool and Apple ID, and your saves stay.

### First flight

StarshipPad never downloads or bundles game data. Use a supported US
Star Fox 64 1.0 or 1.1 ROM to create the base local archive. Supported
Japanese, European, Spanish and Chinese ROMs are optional voice-pack inputs.

1. Launch StarshipPad once so iOS creates its Files-visible folder.
2. Open **Files → On My iPhone/iPad → StarshipPad**.
3. Move your supported `.z64`, `.v64`, or `.n64` file into that folder. The
   filename does not matter.
4. Return to StarshipPad and choose **Rescan**.
5. Keep the app foregrounded while it creates the private local archive.
6. Press the on-screen Start control when the title screen appears.

Supported regional inputs are routed to the Voice Pack path instead of being
treated as an unsupported base ROM. Extraction and generated data stay in the
app container. **Settings → Language → Voice Pack** scans only for a supported
regional ROM and installs it in the background. It never rebuilds the US base
archive.

## Current status

StarshipPad 0.2.3 (build 9) is the current release. On a TV or monitor
connected to an iPad, the game now comes up the right way up and fills the
screen, and the TV no longer stays black when the game goes full screen. In
November 2026 it was installed over the previous build on an iPad Pro, with
saves kept, and played on a 1280×720 TV with a controller.

Development builds have been signed, installed and played on an iPhone 14 and
a 12.9-inch iPad Pro. The iPad controls work well in hands-on testing. The
experimental phone layout is usable and keeps its own configuration, and the
compact settings screen has a readable scale, larger touch targets and direct
swipe scrolling.

| Area | Current result |
|---|---|
| Native app | arm64 iOS/iPadOS 16+ app builds through pinned Starship and LibUltraShip |
| Rendering | Metal gameplay renders in Simulator and on the physical iPhone and iPad test devices |
| Setup | Files import accepts supported `.z64`, `.v64`, and `.n64` files under any name |
| Extraction | Threaded in-app Torch extraction, responsive progress, cached relaunch |
| Regions | US base path plus JP/EU/Spanish/CN Voice Pack routing |
| Touch | Complete default flight deck plus opt-in phone and tablet layouts |
| Lifecycle | Background pause and config flush pass in Simulator. In-place device updates preserve local app data |
| Controllers | Stale ownership, held-input release, stable ports, foreground reconciliation and touch fallback are regression-tested. The physical-controller matrix remains open |
| Packaging | ROM-free port archive, unsigned IPA, forbidden-file and signed-package gates |

Still open:

- Phone control comfort. The far-right Menu-over-Start phone default has passed
  Simulator checks and still needs physical-device acceptance.
- Speaker, headphone, Bluetooth and interruption audio on a device.
- Controller models, reconnect and rumble on hardware.
- Thermals, sustained performance, and end-to-end regional Voice Pack
  extraction.

There is no App Store or TestFlight build. See the
[evidence ledger and open hardware gates](docs/remaining-work.md) and
[future work](docs/future-work.md).

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public IPA. StarshipPad is compiled from the Starship
decompilation, so PadMint builds your own on an Apple Silicon Mac or on
GitHub's free Mac. See [Get StarshipPad](#get-started).

</details>

<details>
<summary><strong>Does this repository include Star Fox 64?</strong></summary>

No. You must provide your own legally acquired supported ROM. Do not open
issues requesting game data or download links.

</details>

<details>
<summary><strong>Can it play other N64 games?</strong></summary>

No. StarshipPad is a native source-port integration of Star Fox 64, and
unrelated Nintendo 64 ROMs can't be substituted for supported Star Fox 64 data.

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

The left grip has bank-left Z, a full D-pad and an analog flight stick. The
right grip has R and Pause, the A/B/Z face cluster and the yellow C diamond
(View up, Brake down, Boost left, Talk right). A fires (hold to charge), B drops
a bomb, and a double tap on Z or R does a barrel roll. `•••` stays available
when gameplay controls are hidden. **Settings → Controller → Touch Controls**
turns the overlay off and on, and disabling **Analog Touch** switches the stick
to an eight-way fallback. To rearrange controls, enable **Experimental Custom
Touch Layout** and choose **Customize Touch Layout**. Phone and tablet layouts
are stored separately. See the [controls guide](docs/CONTROLS.md).

</details>

<details>
<summary><strong>Are these the HarkinianPad touch controls?</strong></summary>

Yes. StarshipPad ports the same native UIKit button and stick overlay,
safe-area and pass-through behavior, persistent menu button and menu-visibility
lifecycle from [HarkinianPad](https://github.com/chrissotraidis/harkinianpad).
Its labels and bindings are adapted for Starship, and its stick adds a
continuous SDL virtual-controller path for precision aiming.

</details>

<details>
<summary><strong>Does it support physical controllers?</strong></summary>

Yes, through Apple's GameController framework and SDL. Pair an iOS-recognized
MFi, Xbox, PlayStation or other extended gamepad and launch the game. A
controller assigned to Player 1 hides the touch controls while **Auto-hide
Touch Controls with Controller** is on, and **Settings → Controller → Show
Touch Controls** brings them back. Rebind buttons under **Settings →
Controller → Controller Mapping**. No controller model has been physically
verified in this repository yet, so gameplay, reconnect and rumble remain open.

</details>

<details>
<summary><strong>Is physical-device audio confirmed?</strong></summary>

No. SDL audio initialization is proven in Simulator, but speaker, headphone,
Bluetooth, interruption, and route-change behavior require physical hardware.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/starshippad/issues/new) with
your device and OS version, the StarshipPad version and build, touch or the
controller model you used, and the steps that led to the problem. StarshipPad
keeps a rolling log at `logs/Starship.log` in its Files folder. Review it and
attach it, along with the Apple crash report (`.ips`) if the app closed. Report
sensitive vulnerabilities as described in [Security](SECURITY.md).
StarshipPad-specific issues belong here, not in Starship, LibUltraShip, Torch
or their forks.

Never attach or request game data. That includes ROMs, generated `.o2r`
archives, saves, certificates and provisioning profiles.

## Build and contribute

Development uses a Mac with Xcode and the Homebrew libraries above. The compile
never reads your ROM. In a clean checkout:

```sh
scripts/check-repo-safety.sh
scripts/build-ios.sh --simulator
```

Signed device builds, packaging, the controller test protocol and the project
map are in the build instructions.

[Build instructions](docs/BUILDING.md) · [Contribution guide](CONTRIBUTING.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md) ·
[Touch control design](docs/touch-controls-design.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for StarshipPad and its sibling projects, such as KartPad, BlueWake
and MeleePad. Ask about setup, building with PadMint and installing, share how
it runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/starshippad/issues)
with your device, its OS version and the steps that led to it.

## License

StarshipPad's original software and integration work are open source under the
[MIT license](LICENSE). Upstream Starship is distributed under the CC0
public-domain dedication, and every other third-party component retains its own
license and copyright. Gameplay screenshots, Nintendo game data, and trademarks
are outside StarshipPad's MIT license. Optional modification packs are not
included and require their own permission. Details are in the
[asset and trademark notice](docs/ASSET_AND_TRADEMARK_NOTICE.md), the
[dependency inventory](docs/LICENSES.md), and the
[notices distributed with the app](THIRD_PARTY_NOTICES.md).

## Legal

StarshipPad is an unofficial, fan-made project. It is not affiliated with,
endorsed by, or sponsored by Nintendo, HarbourMasters, Starship, LibUltraShip
or Torch. Star Fox 64 and related names and marks are trademarks of Nintendo
(and their respective owners). This repository contains no game data, ROMs, or
extracted assets. To use it, you need your own legally obtained copy of the
game, and you build it yourself on your own machine. Please don't share game
files or builds made from them.
