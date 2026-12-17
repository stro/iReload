# iReload

**Interior ballistics for handloaders.** 

Enter a cartridge, a bullet, a powder, and a charge, and iReload predicts
the chamber pressure, the muzzle velocity, and how the powder burns, before you go to the range. Back from the range,
record what your chronograph measured and see how the load compares.

iReload is made for handloaders who already work from published load data. It helps you understand a load, plan a
charge ladder, and notice pressure trouble early. It does not replace the powder and bullet makers' published data.

Website: https://ireload.net

## What it does

- Simulates a load: pressure and velocity along the barrel, peak pressure against the cartridge's maximum, muzzle
  velocity and energy.
- Charge ladders: a series of charges at once, with the pressure and velocity of each.
- Comes with over 1,000 calibers (C.I.P. and SAAMI dimensions and pressures), over 3,100 bullets from 18 makers, and
  over 400 powders, about 150 of them with models fitted to their makers' published loads.
- Records measurements shot by shot, typed in or imported from Labradar, Garmin Xero, MagnetoSpeed, Caldwell, and
  ProChrono exports.
- A load library with each load's history, a gun database, printable load reports, and results export as CSV, JSON,
  or XML.
- Shares loads with your other computers running iReload on the local network.
- Opens and exports load files of Gordon's Reloading Tool (GRT), imports GRT's database and QuickLOAD's data, and
  runs GRT plugins.
- No account, no advertising, no tracking: your data stays on your computer.

## Download

The newest version for each platform. Until the first release, 1.100, these are development versions (betas).

| Platform | Download |
|---|---|
| Windows 10 and 11 | [Setup program](https://ireload.net/downloads/latest/windows) · [zip](https://ireload.net/downloads/latest/windows-zip) |
| Windows 7 SP1 and 8.1, 64-bit | [Setup program](https://ireload.net/downloads/latest/windows7-x64) (installs the .NET Framework 4.8 if needed) · [zip](https://ireload.net/downloads/latest/windows7-x64-zip) |
| Windows 7 SP1 and 8.1, 32-bit | [Setup program](https://ireload.net/downloads/latest/windows7) (installs the .NET Framework 4.8 if needed) · [zip](https://ireload.net/downloads/latest/windows7-zip) |
| macOS, Apple Silicon | [Installer](https://ireload.net/downloads/latest/macos-arm64) · [zip](https://ireload.net/downloads/latest/macos-arm64-zip) |
| macOS, Intel | [Installer](https://ireload.net/downloads/latest/macos-x64) · [zip](https://ireload.net/downloads/latest/macos-x64-zip) |
| Linux x64 | [tar.gz](https://ireload.net/downloads/latest/linux-x64) |
| Linux ARM64 | [tar.gz](https://ireload.net/downloads/latest/linux-arm64) |
| Android | [APK](https://ireload.net/downloads/latest/android), for phones without Google Play (see [Mobile](#mobile)) |

Every version, with its release notes and SHA-256 checksums: https://ireload.net/downloads/ (and this
repository's Releases).

The macOS packages are signed with a Developer ID and notarized by Apple, so macOS opens them without a warning.
iReload checks for a newer version once a day (you can turn this off in the preferences).

## Mobile

iReload for phones and tablets is in beta testing through Google Play and Apple's TestFlight. It syncs
loads, your own entries, and your guns with iReload on your computer over your own network, and sends nothing anywhere
else.

To join the Android beta (Android 7.0 or newer):

1. Join the testers' group, [ireload@googlegroups.com](https://groups.google.com/g/ireload) (Join group), with the
   Google account your phone or tablet uses.
2. Open [the beta's page on Google Play](https://play.google.com/apps/testing/net.ireload) with that account and
   choose Become a tester.
3. Install iReload from [Google Play](https://play.google.com/store/apps/details?id=net.ireload). Play updates it like
   any other app.

To join the iPhone and iPad beta (iOS and iPadOS 15.0 or newer):

1. Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) from the App Store.
2. On the iPhone or iPad, open [the iReload beta's invitation](https://testflight.apple.com/join/4aBJ9x8F) and choose
   Accept, then Install. TestFlight updates it when a new beta comes out.

## Safety

Reloading is at your own risk. A simulation is an estimate: real pressures depend on your components, lots, and gun.
Always start with the published starting load, work up carefully, and watch for pressure signs.

## Privacy

iReload keeps your loads, guns, settings, and databases on your devices. It uses the network only for the features
listed in the [privacy policy](https://ireload.net/privacy/): the update check, caliber datasheets you choose to
download, sharing within your local network, and measurements you choose to submit.

## License

iReload is free for noncommercial use under the Creative Commons Attribution-NonCommercial 4.0 International
license ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)): you may share and adapt it, with credit, for
noncommercial purposes. It comes with no warranty: its results are computer predictions, not load data. See
[LICENSE](LICENSE) for the details and the disclaimer, and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for the
components it includes.

## Questions

The [FAQ](https://ireload.net/faq/) answers the common ones. Anything else: st@sttek.com

---

iReload is not affiliated with Gordon's Reloading Tool, QuickLOAD, C.I.P., or SAAMI. Their names are used only to
describe compatibility and data sources.

© 2026 STTEK
