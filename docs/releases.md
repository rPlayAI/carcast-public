# Release notes

Only the latest build of each app is available for download.

## CarCast for Windows 1.0.1, preview — December 2026

[Download the installer](https://github.com/rPlayAI/carcast-public/releases/tag/windows-1.0.1) (`CarCast-Setup-1.0.1-x64.exe`).

- **Wired and wireless CarPlay**: reliable USB CDC-NCM CarPlay (including iOS 27) and wireless CarPlay over Bluetooth with Windows Mobile Hotspot or shared Wi-Fi, with a **Connection Mode** selector (*Auto (USB first)*, *Wireless (allow USB charging)*, and *USB only*).
- **CarPlay Ultra**: renders the iPhone's CarPlay Ultra instrument-cluster theme (speedometer, tachometer, gear, fuel, range and temperatures, with simulated vehicle data) alongside the main CarPlay screen.
- **AirPlay alongside CarPlay**: optional screen mirroring and pushed video running alongside CarPlay (on by default).
- **Music fix**: with video playback on, CarPlay music could go silent a few seconds after it started.
- **Protocol Inspector (preview)**: shows the last 20 messages of a session.
- **Windows 11 or Windows 10 (64-bit).** Unsigned preview installer (Windows SmartScreen may warn). Preview build: it stops working on 2027-03-23.

## iCarCast for iPad 1.0 (26) — January 2027

[Download the IPA](https://github.com/rPlayAI/carcast-public/releases/tag/ios-ipad-1.0-26) (iPadOS 15 and later, to sideload). Receiver only; the full iCarCast for iPhone and iPad is on [TestFlight](https://testflight.apple.com/join/mgpX2urq).

- **CarPlay over Bluetooth LE (experimental)**: starts CarPlay without an app on the iPhone, on iPhones where iOS has the feature turned on.
  Current iOS versions keep it off. See the [user guide](icarcast-user-guide.md#carplay-over-bluetooth-le-experimental).
- **Hang fix**: a possible hang when a CarPlay music stream closes.
- **Music fix**: with video playback on, CarPlay music could go silent a few seconds after it started.

- [Older iPads, iPadOS 12.2 to 14](https://github.com/rPlayAI/carcast-public/releases/tag/ios-ipad-legacy-1.0-19): `iCarCast-iPad-ios12.2-1.0-19.ipa`. Experimental, not yet tested on an
  iPadOS 12–14 iPad; please report your iPad model and version. No browser screen on iPadOS 12.

## CarCast for macOS 1.0 (8), preview — December 2026

[Download the DMG](https://github.com/rPlayAI/carcast-public/releases/tag/macos-1.0-8).

- **New in build 8**: fixes a possible hang when a CarPlay music stream closes.
- **Wired and wireless CarPlay** in a window, with the instrument cluster, Siri, calls and CarPlay video playback.
- **AirPlay alongside CarPlay** (optional, off by default): an iPhone on iOS 27 can screen-mirror while CarPlay runs, and apps can push video. Turn it on in the CarPlay tab.
- **CarPlay Ultra** gauges with simulated car data (optional, off by default).
- **More reliable connections**: wireless CarPlay connects and reconnects on macOS 27, and closing the CarPlay window really ends the session.
- **Music fix**: with video playback on, music could go silent a few seconds after it started.
- **Protocol Inspector (preview)**: shows the last 20 messages of a session.
- **macOS 13 or later, Apple silicon or Intel.** Signed and notarized. Preview build: it stops working on 2027-03-22.

## Android 0.3.28 — December 2026

[Download the APK](https://github.com/rPlayAI/carcast-public/releases/tag/android-0.3.28).

- **Music fix**: with video playback on, CarPlay music could go silent a few seconds after it started.
- **Test build**: it stops working 90 days after it was built (2027-03-22). Newer builds will be posted here.

## iCarCast for iPad 1.0 (15) — November 2026

**For iPad only: the receiver end.** The iPad becomes the wireless CarPlay screen; it has no Connect or This iPhone,
so the iPhone still uses iCarCast from TestFlight and taps **Connect**. Sideload with AltStore, SideStore or Sideloadly.

## Android 0.3.27 — November 2026

- **AirPlay alongside CarPlay**: an iPhone on iOS 27 can screen-mirror while CarPlay runs; the mirror shows picture-in-picture over CarPlay, with its sound. Off by default: Settings › AirPlay › "AirPlay alongside CarPlay".
- **…and pushed video** (optional): YouTube's AirPlay button plays the video full screen. Off by default (mirror only, no internet needed).
- **Two-finger touch**: pinch and rotate in Maps.
- **Fixes**: faster video recovery after a dropped frame; a crash when two audio streams ended together; a mirror session that never sends its screen is dropped.

## Android 0.3.25 — October 2026

- **Video fix for more tablets**: for a black CarPlay screen seen on a Samsung Galaxy Tab with Android 14 (please report whether it helps on your tablet). The video decoder now has room for a whole key frame, retries its setup if the tablet refuses a setting, and shows each frame as soon as it's decoded.

## Android 0.3.24 — October 2026

- **CarPlay Ultra**: CarCast draws the iPhone's Ultra instrument cluster (speedometer, tachometer and gauges, with simulated car data) on its cluster display. On by default; it turns on the instrument cluster too.
- **Fit this screen (portrait)**: CarPlay upright on the whole screen of an Android phone.
- **Now Playing card**: drag it anywhere on the screen; with Ultra it starts beside the cluster.
- **Larger cluster with Ultra**: 80% of the screen width by default (Settings › Display › On screen).
- **Works wired and wireless**: Ultra runs over USB and over Wi-Fi/Bluetooth.

## Android 0.3.17 — October 2026

- **Built-in car logos**: the same 114 logos as iCarCast (car brands, bicycle and motorcycle), in Settings › Car › Built-in logos. Your own image still works.
- **Driving position**: left- or right-hand drive; CarPlay puts its dock on the driver's side.
- **Night mode**: a dark CarPlay; it also switches a session that's already running.
- **Smaller and faster to install**: the APK is optimized, and installs in seconds on a head unit.

## iOS and iPadOS 1.0 — October 2026

First release for iPhone and iPad (iOS/iPadOS 15 or later), as an IPA for sideloading.

- **iPad and iPhone as a wireless CarPlay screen**, over Wi-Fi or the iPhone's Personal Hotspot.
- **This iPhone** (iPhone): CarPlay on the same iPhone.
- **Connect** (iPhone): starts CarPlay from this iPhone on another CarCast screen on the same Wi-Fi.
- Car name and logo, screen size, video playback and instrument cluster settings.
- **Back to CarPlay** from CarCast's own screen after tapping the car logo.

## Android 0.3.4 — October 2026

- **Return to Car**: the car icon in CarPlay opens the native screen, and *CarPlay* or the phone tile goes back.
- **OEM icon and label** for the car.
- **Instrument cluster**: a smaller window, a choice of content (map, app or turn card), ETA, and one or two cluster displays; the Now Playing card stays on top.
- **Wireless setup**: the hotspot channel is picked automatically, which fixes phones whose channel cannot be read; *Show* on password fields; clearer hotspot options; the setup wizard is a button.
- **Bluetooth control** of the mirrored iPhone over iAP2.
- **Share logs** in Settings.

## macOS 1.0.1

- Wired CarPlay over USB, with an instrument cluster window.
- Configurable vehicle: display presets, video in the car, knob or touch-only input, Now Playing, car logo.
- Mouse, keyboard and on-screen knob control.
- Protocol Inspector.
