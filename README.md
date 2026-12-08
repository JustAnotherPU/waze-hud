<div align="center">

<img src="docs/media/carplay-car.png" alt="Waze on the CarPlay screen of the car, the turn card at the top left showing a left turn in 80 m" width="820">

<sub>Waze on the car's centre screen, a real capture, map and street name blurred.</sub>

# Waze HUD

**Waze's next turn on a BMW's head-up display, as BMW's own arrow, distance and street name.**<br>
The Waze map on the instrument cluster too, for the iDrive 7 head unit (MGU).

[![Latest release](https://img.shields.io/github/v/release/JustAnotherPU/waze-hud?label=release&color=1C69D4)](https://github.com/JustAnotherPU/waze-hud/releases/latest)
[![BMW iDrive 7 (MGU)](https://img.shields.io/badge/BMW-iDrive%207%20%28MGU%29-1C69D4)](#requirements)
[![MGU Store](https://img.shields.io/badge/install-MGU%20Store-555555)](#install)
[![GPL-3.0 licence](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

[Install](#install) · [Settings](#settings) · [Known limits](#known-limits) · [Guide](docs/GUIDE.md) · [Development](docs/DEVELOPMENT.md) · [Write-up](https://everythingpatched.com/posts/waze-hud/)

</div>

> [!IMPORTANT]
> Waze HUD is free and not for commercial use. Please don't sell it, charge for installing it, or bundle it in a paid product.

> [!WARNING]
> **Use at your own risk.** This project patches programs on your car's head unit. It is not affiliated with or endorsed by BMW AG, Apple, Google or Waze; their names are used only to say what it works with. It may affect your warranty. The HUD arrow is read from the screen's pixels and can be wrong, late or missing: follow Waze, not the HUD, and keep your eyes on the road.

Waze sends CarPlay no route guidance, so BMW's HUD shows no arrows for it. Waze HUD reads Waze's next turn from the CarPlay picture and sends it to the car's own navigation interface (SOME/IP `ProjectedModeGuiding`), the way CarPlay sends Apple Maps' and Google Maps' guidance. The CarPlay (or Android Auto) map shows on the instrument cluster at 15 frames a second. It installs from the [mgu Store](https://github.com/robertnisipeanu/mgu-store). The [write-up](https://everythingpatched.com/posts/waze-hud/) covers where it goes wrong.

| | |
|---|---|
| ![How it works: the cluster map and the HUD turn, from the phone to the car](docs/media/how-it-works.svg) | ![Waze's turn card, a right turn in 30 m, next to the HUD arrow and distance drawn from it](docs/media/hud-arrow.png) |
| The map goes to the cluster as video; the turn is read from the CarPlay screen and handed to BMW's HUD. | Waze's card, and the arrow the optional `image` backend draws, rendered offline. Not a photo of the HUD ([more](docs/GUIDE.md#the-hud-arrow)). |

## Features

| Area | What you get |
| --- | --- |
| HUD arrow | BMW's own arrow, distance and street name for Waze, sent by `hudguide` |
| Cluster map | The CarPlay (or Android Auto) map on the cluster, at 15 fps |
| Kept turn | With another app on top, the last turn stays, counting down with the vehicle speed |
| Route trace | A kept turn ends once the map shows it passed, or after 10 minutes |
| Next turn from the map | Plain left or right, no distance. Off by default |
| Logs | Saved from the app, downloaded from a phone on the car's hotspot |

Details: [docs/GUIDE.md](docs/GUIDE.md#whats-new-in-120).

## Requirements

- A BMW with iDrive 7 (MGU, ID7), the 12.3" centre screen (1920x720) and CarPlay (Android Auto for the cluster map only, where the car supports it).
- The 12.3" cluster coded `KI_KOMBI_VARIANT` 7, without the stock CarPlay cluster map. On other codings the app says `not supported on this car`.
- The mgu Store with `mgu-deploy` 0.7.11 or later, plus the Store source `robertnisipeanu/idrive-apps` for `cluster-render` 0.3.7 or later ([details](docs/GUIDE.md#install-notes)).

## Install

1. In the Store, add the source `robertnisipeanu/idrive-apps` and pick Releases, if it is not there. Type only `owner/repo`: the Store refuses a `:releases` at the end.
2. Add the source `JustAnotherPU/waze-hud` and pick Releases.
3. Install **Waze HUD**. The Store installs what it requires first: `cluster-render`, then the tool `jap-waze-on-cluster`.
4. Restart the head unit when the Store says so: the CarPlay patch takes effect at the next start.
5. Set **Instrument cluster > Central display area** to **Map view** and start a route in Waze.

The distance and the street need templates you make from your own copy of SF Pro; without them the arrow shows alone. Templates and the optional route calibration: [install notes](docs/GUIDE.md#install-notes).

## Settings

| Setting | Values |
| --- | --- |
| Central display area (car menu) | **Map view** shows the Waze map on the cluster |
| Enable map / Disable map | Applies or reverts the CarPlay patch |
| Android Auto | Its own patch, zoom (150-400 dpi), Google Maps' turn card shown or hidden |
| Hide BMW turn box | Ticked by default |
| Capture logs (5 min), Logs | A DLT capture; the Logs page saves an archive |
| `hud_backend` | `native` (default) or `image`, the drawn arrow |
| `hud_route_uv` | Empty by default; set by the route calibration |
| `hud_geo_next` | 0 by default; 1 turns on the next turn from the map |

The `hud_` keys go in `jap-waze-on-cluster.local.conf`. All rows and keys: [app README](apps/jap_waze_cluster/README.md), [tool README](native/jap-waze-on-cluster/README.md#hud-arrows).

## Tested on

| | |
|---|---|
| Car | One BMW X5 (G05), an iPhone running Waze over CarPlay |
| Head unit | MGU, firmware P18_23w44.2-1-3, `carplay` 22.28.3 |

Only the tested builds ([list](docs/GUIDE.md#tested-on)) are patched as installed; on another, **Enable map** needs a second press. The 1.2.0 code has run on this car since 2026-11-08 but has not been validated on a drive yet. Reports from other cars are welcome in the issues.

## Known limits

- Roundabouts and other non-arrow icons can show as a plain left or right turn. At roundabouts, follow Waze.
- Without Waze's card on the centre screen there is no arrow until the route calibration is done.
- Route features need a per-car calibration, checked only on frames from one car.
- Left-hand traffic is untested: roundabout exits may be drawn mirrored.
- Only one of this and robertnisipeanu's Waze on cluster can run ([what happens](docs/GUIDE.md#if-robertnisipeanus-waze-on-cluster-is-installed)).
- Any installed OAP app can ask the root helper to patch or restart. Install apps only from sources you trust.

Not tested yet: [list](docs/GUIDE.md#not-tested-yet). To remove: **Waze HUD**, then `jap-waze-on-cluster`, in the Store, which reverts the patches ([details](docs/GUIDE.md#remove-or-roll-back)).

## Development

Repository layout, build and tests: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Credits

- @robertnisipeanu: Waze HUD is a fork of the Waze on cluster tool in [idrive-apps](https://github.com/robertnisipeanu/idrive-apps), with the cluster map and the shared renderer `cluster-render`. [`NOTICE`](NOTICE) lists every change.
- Project Nayuki's QR code generator, for the Logs page.

## License

GPL-3.0-or-later ([`LICENSE`](LICENSE)), unless a file's SPDX header says otherwise, derived from [robertnisipeanu/idrive-apps](https://github.com/robertnisipeanu/idrive-apps) ([`NOTICE`](NOTICE) lists the changes). The MPL-2.0 parts and third-party files: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#license).

The code is GPL-3.0-or-later. The request at the top, no commercial use, is the author's wish and separate from the licence.
