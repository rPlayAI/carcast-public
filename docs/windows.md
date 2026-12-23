# CarCast for Windows

[← CarCast overview](../README.md)

![CarPlay on Windows 11 with CarCast](../screenshots/windows-desktop-carplay.png)

*CarPlay running live on Windows 11 with CarCast, alongside its companion toolbar with Home, Back, rotary knob controls, and screenshot/recording actions.*

**Download:** [CarCast for Windows 1.0.1, preview](https://github.com/rPlayAI/carcast-public/releases/tag/windows-1.0.1) (`CarCast-Setup-1.0.1-x64.exe`, Windows 11 or Windows 10 64-bit; unsigned installer — Windows SmartScreen may warn; stops working on 2027-03-23; the Protocol Inspector shows the last 20 messages).

- **Wired CarPlay over USB.** Connect an iPhone with a USB cable and CarPlay starts automatically in a dedicated window with low latency. Unlock the iPhone and tap **Trust** if prompted.
- **Wireless CarPlay.** Pair the iPhone with the PC over Bluetooth and connect over **Windows Mobile Hotspot** (direct 5 GHz AP, ideal when on hotel or public Wi-Fi) or a shared Wi-Fi router. Bluetooth automatically disconnects once CarPlay hands off to Wi-Fi.
- **Connection Mode selector.** Choose **Auto (USB first)** (default: USB takes precedence when plugged in and falls back to Wireless when unplugged), **Wireless (allow USB charging)** (runs Wireless Bluetooth/Wi-Fi CarPlay while the iPhone stays plugged into USB for power or logs), or **USB only**.
- **CarPlay Ultra and Instrument Cluster.** Supports CarPlay's secondary instrument-cluster display and renders **CarPlay Ultra** cluster gauge themes (speedometer, tachometer, gear, fuel, range and temperatures, with simulated vehicle data) in a dedicated `1920×720` cluster window.
- **CarPlay Video Playback.** Plays video handed off by supported CarPlay apps (including on iOS 27) with buffered audio.
- **AirPlay alongside CarPlay.** Optional co-existing AirPlay receiver for screen mirroring and pushed video from an app's AirPlay button while CarPlay is running. On by default; turn it off, or rename the receiver, on the Home tab. An iPhone needs iOS 27 or later to run CarPlay and mirror at the same time.
- **Protocol Inspector (preview).** Real-time diagnostics showing the last 20 messages of a session (iAP2 packets, RTSP exchanges, vehicle data and UI-sync telemetry).

## CarPlay Ultra

| CarPlay Ultra Cluster Gauges | CarPlay Ultra Apps |
|---|---|
| ![CarPlay Ultra cluster gauges on Windows](../screenshots/windows-carplay-ultra.png) | ![CarPlay Ultra app grid on Windows](../screenshots/windows-carplay-ultra-apps.png) |

*CarPlay Ultra on Windows 11: CarCast receives the iPhone's Ultra theme package and draws the speedometer, tachometer, gear, range and temperature gauges with simulated car data alongside the main CarPlay Ultra display.*

## The app

| Home | CarPlay Settings |
|---|---|
| ![Home](../screenshots/windows-app-home.png) | ![CarPlay settings](../screenshots/windows-app-carplay.png) |

| Desktop Overview | CarPlay Display |
|---|---|
| ![Desktop](../screenshots/windows-desktop-carplay.png) | ![CarPlay](../screenshots/windows-carplay-home.png) |

- **Home:** starts and stops the receiver, toggles CarPlay Ultra gauges, selects the USB/Wireless connection mode, and controls the co-existing AirPlay receiver.
- **CarPlay:** configures the display preset, video in the car, instrument cluster and CarPlay Ultra theme settings, touch/knob input, Now Playing, and car brand logo.
- **Control & Knob:** configures mouse/touch mapping and provides an on-screen rotary controller.
- **BT:** manages Bluetooth pairing and chooses between Windows Mobile Hotspot (5 GHz direct AP) and shared Wi-Fi for wireless CarPlay.

Requirements: a PC running Windows 11 or Windows 10 (64-bit), an iPhone with CarPlay enabled, and a USB cable or Bluetooth and Wi-Fi.

## Windows Installation

Download and run the self-contained installer **[`CarCast-Setup-1.0.1-x64.exe`](https://github.com/rPlayAI/carcast-public/releases/tag/windows-1.0.1)** (available under Releases). Because this preview installer is not code-signed, Windows SmartScreen may show a prompt — click **More info** → **Run anyway**. The setup wizard bundles all required runtime libraries (FFmpeg codecs, SDL2 audio/video, libimobiledevice, Wintun, UsbDk, Apple Bonjour) and creates desktop and Start Menu shortcuts.
