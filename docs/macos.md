# CarCast for macOS

[← CarCast overview](../README.md)

![CarPlay on macOS with CarCast](../screenshots/macos-carplay-home.png)

*CarPlay from an iPhone 12 on **iOS 27.2** in a CarCast window on macOS. rPlayFling and rPlayTV are third-party CarPlay apps shown alongside the built-in ones; the side bar has the Home, Back and knob controls, plus screenshot and recording buttons.*

**Download:** [CarCast for macOS 1.0 (8), preview](https://github.com/rPlayAI/carcast-public/releases/tag/macos-1.0-8) (DMG, signed and notarized; Apple silicon or Intel, macOS 13 or later; stops working on 2027-03-22; the Protocol Inspector shows the last 20 messages).

- **Wired CarPlay over USB.** Connect an iPhone with a cable and CarPlay starts in a window. The Mac has to trust the iPhone first: open it in Finder and tap **Trust** on the iPhone.
- **Wireless CarPlay.** Pair the iPhone with the Mac over Bluetooth, then use **Connect** in CarCast; CarPlay runs over Wi-Fi.
- **Configurable vehicle.**
  - Screen size, resolution and display presets.
  - Car name and OEM icon.
  - Touch, knob or touchpad input.
- **Instrument cluster.** A second display for the cluster stream (maps and turn-by-turn cards).
- **Audio.** Media, navigation prompts, Siri and phone calls.
- **Video in the car.** Video from supported apps plays on the CarPlay screen.
- **CarPlay Ultra.** CarCast draws the iPhone's Ultra instrument cluster (speedometer, tachometer and gauges) with simulated car data. Off by default: turn on *Vehicle data* and *CarPlay Ultra gauges* in the CarPlay tab.
- **AirPlay alongside CarPlay.** The Mac also shows up as an AirPlay receiver, so an iPhone can mirror its screen while CarPlay runs, and apps can push video to it. Off by default; see [AirPlay](#airplay).
- **Protocol inspector.** Logs the phone ↔ head-unit conversation in readable form (iAP2 messages, AirPlay control requests, stream setup). The usual question this answers is why a phone or app behaves differently in the car.

## AirPlay

1. In CarCast, open the **CarPlay** tab, scroll to **AirPlay** and turn on **AirPlay alongside CarPlay**.
2. On the iPhone, on the same Wi-Fi as the Mac, open Control Center › **Screen Mirroring** and choose CarCast. If the first try doesn't connect, try again.

- **With CarPlay running**, the mirror shows picture-in-picture over the CarPlay window; double-click it for a bigger one. This needs iOS 27 or later: earlier versions of iOS drop one of the two.
- **Without CarPlay**, the mirror opens in its own window.
- **Pushed video** is a second option below it, also off by default: an app's AirPlay button (YouTube, for example) then plays the video on the Mac, which needs internet.

## Protocol Inspector

![CarCast Protocol Inspector](../screenshots/macos-protocol-inspector.png)

*Every message in the session, decoded: the iAP2 control messages (identification, authentication, vehicle status, Now Playing) and the AirPlay HTTP/RTSP requests and responses. You can filter by channel, search, and view the parsed fields and raw bytes of each message.*

## The app

| Home | CarPlay |
|---|---|
| ![Home](../screenshots/macos-app-home.png) | ![CarPlay settings](../screenshots/macos-app-carplay.png) |
| **Control** | **Knob** |
| ![Control](../screenshots/macos-app-control.png) | ![Knob](../screenshots/macos-app-knob.png) |

- **Home:** starts and stops the receiver.
- **CarPlay:** sets up the head unit that CarCast presents to the phone.
  - Display preset.
  - Video in the car.
  - Instrument cluster.
  - Knob or touch-only input.
  - Now Playing.
  - Vehicle data and CarPlay Ultra gauges.
  - AirPlay alongside CarPlay.
  - Car logo.
- **Control:** sets how the Mac's mouse and keyboard drive the iPhone (relative mouse, absolute mouse or touch).
- **Knob:** an on-screen rotary controller for head units without a touchscreen, also usable from the keyboard.

Requirements: a Mac with Apple silicon or Intel (macOS 13 or later), an iPhone with CarPlay enabled, and a USB cable or Bluetooth and Wi-Fi.
