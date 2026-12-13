---
layout: default
title: iOS
parent: Installation
nav_order: 1
---
{: .label .label-blue }
**iOS**

{% include toc.md %}

UTM works on all devices running iOS 15 or higher if jailbroken. UTM can also be run [semi-tethered][9] on non-jailbroken devices. UTM runs untethered on some non-jailbroken devices with limited compatibility depending on your iOS version and device processor. See the list below for more details.

[Download from GitHub](https://github.com/utmapp/UTM/releases/latest){: .btn .btn-blue }

UTM SE is a stripped down version of UTM which does not support JIT and uses a slower interpreter for emulation. It can be used to run older operating systems such as DOS or stripped down operating systems such as Alpine Linux. It does not require any jailbreak to use and is available on the App Store as well as alternative marketplaces in supported locales. The latest beta can be found on TestFlight.

[ Download on the App Store](https://apps.apple.com/us/app/utm-se-retro-pc-emulator/id1564628856){: .btn .btn-blue }

[ Join the TestFlight](https://testflight.apple.com/join/scqwW9gJ){: .btn .btn-blue }

## Non-Jailbroken Devices

{: .note }
The last version of UTM that supports iOS 11-13 is [v3.2.4](https://github.com/utmapp/UTM/releases/tag/v3.2.4). The last version of UTM that supports iOS 14 is [v4.7.5](https://github.com/utmapp/UTM/releases/tag/v4.7.5).

UTM works with JIT when sideloading if you are semi-tethered. "Semi-tethered" means either tethered to a Mac/PC (e.g. AltJIT), to another iOS device with Wifi sharing, or to itself (e.g. [StikDebug][10]) through a on-device VPN profile. Follow [this guide][9] for more information on enabling JIT for side-loaded apps.

### AltStore Repository

[AltStore][4] is the recommended way to sideload UTM because it can receive updates and refresh app signing every 7 days.

1. Install [AltStore][4]
2. Add the source: [https://alt.getutm.app][5]
3. Download UTM from AltStore

### SideStore

[SideStore][12] is an alternative to AltStore that does not require a PC/Mac to refresh and is also recommended for sideloading UTM. You can use the same repository source as AltStore.

### TrollStore

If your device runs [TrollStore][11] (limited to certain devices on an older firmware version), then UTM can support additional features such as USB sharing and virtualization (currently limited to M1 iPads or newer). You can install via TrollStore by downloading the TrollStore compatible IPA (UTM.HV.ipa) on your device and opening it with TrollStore.

{: .note }
You cannot install the normal IPA (UTM.ipa) because it includes the `dynamic-codesigning` entitlements which TrollStore does not support.

### BeamIPA (macOS & Windows)

[BeamIPA][13] supports signing and installing `UTM.ipa` / `UTM-SE.ipa` onto iPhone and iPad from macOS or Windows 10/11 (free personal Developer App certificates supported; pair with AltJIT or [StikDebug][10] for JIT):

1. Install [BeamIPA][13] on macOS or Windows
2. Open [Install UTM in BeamIPA](https://beamipa.app/install?repo=utmapp/UTM) or drop `UTM.ipa` / `UTM-SE.ipa`
3. Sign and install to your device

### Other Methods

There are many "cloud" signing services do **not** work with UTM because they use the wrong kind of signing certificate. If you get a crash or a black screen while trying to start a VM, it is likely that your signing certificate was invalid.

You can check if you have the right signing certificate by going to `Settings -> General -> Profiles & Device Management`. If the certificate used for signing UTM is listed under `Developer App`, then it is good. If it is listed under anything else such as `Enterprise App`, then it is the wrong certificate.

{: .note }
UTM SE does not support JIT (will run much slower) but is compatible with all signing services.

## Jailbroken Devices

UTM requires AppSync Unified which can be found on [Karen's Repo][8]. You need to add both repositories to your package manager (Cydia, Sileo, Zebra, etc.) to install UTM.

1. Add [https://cydia.akemi.ai/][8] for AppSync Unified.
2. Add [https://cydia.getutm.app/][7] for UTM.

## Summary

| File | Description | Installation | JIT | Hypervisor | USB |
|------|------------|--------------|-----|-----------|-----|
| [UTM.deb](https://github.com/utmapp/UTM/releases/latest/download/UTM.deb) | Jailbroken iOS version | Open in Cydia, dpkg, or Sileo | Yes | Yes(1) | Yes |
| [UTM.ipa](https://github.com/utmapp/UTM/releases/latest/download/UTM.ipa) | Non-jailbroken iOS version (sideloading) | AltStore, etc (see guide) | Yes(2) | No | No |
| [UTM.HV.ipa](https://github.com/utmapp/UTM/releases/latest/download/UTM-HV.ipa) | Non-jailbroken iOS version (TrollStore) | TrollStore | Yes | Yes(1) | Yes |
| [UTM.SE.ipa](https://github.com/utmapp/UTM/releases/latest/download/UTM-SE.ipa) | Non-jailbroken iOS version (sideloading) | AltStore, enterprise signing, etc | No | No | No |

1. Hypervisor on iOS requires an M1 iPad or newer.
2. Enabling JIT may require a separate JIT enabler such as [StikDebug][10].

  [1]: https://github.com/utmapp/UTM/releases/latest
  [2]: https://dantheman827.github.io/ios-app-signer/
  [3]: https://discord.gg/UV2RUgD
  [4]: https://altstore.io
  [5]: altstore://source?url=https://alt.getutm.app
  [6]: https://repo.dynastic.co/package/altdaemon
  [7]: cydia://url/https://cydia.saurik.com/api/share#?source=https://cydia.getutm.app/
  [8]: cydia://url/https://cydia.saurik.com/api/share#?source=https://cydia.akemi.ai/
  [9]: https://docs.sidestore.io/docs/advanced/jit/
  [10]: https://apps.apple.com/us/app/stikdebug/id6744045754
  [11]: https://github.com/opa334/TrollStore
  [12]: https://docs.sidestore.io
  [13]: https://beamipa.app
