---
description: "Setting up iOS mirroring and control with Apple's developer mode, including the legacy Vysor app fallback."
---

# iOS Setup

Vysor mirrors and controls iPhone and iPad using Apple's developer mode.

## Requirements

- An iPhone or iPad running a supported version of iOS/iPadOS (currently iOS 27).
- The Vysor desktop app.
- A USB cable for the first connection.
- [Developer Mode](#enable-developer-mode) enabled on the device.
- On Windows, install [Apple Mobile Device Support](https://github.com/koush/AppleMobileDeviceSupport/releases/latest). macOS and Linux need no additional software.

## Enable Developer Mode

1. Connect the device to your computer, unlock it, and tap **Trust** if prompted.
2. On the device, open **Settings → Privacy & Security → Developer Mode** and turn it on.
3. Restart the device when prompted, then unlock it and confirm **Turn On** after the restart.

## Connect Your Device

1. Connect the device to your computer with a USB cable and unlock it.
2. If prompted, tap **Trust** on the device to trust the computer.
3. Select the device in the Vysor device list.
4. On the first connection, Vysor downloads and installs Apple's developer image. This can take a few minutes and requires an internet connection.
5. The device screen appears in the Vysor window. Use your mouse and keyboard to control it.

After the first USB connection, the device can be switched to wireless mirroring — see [Wireless Connections](/manual/wireless).

## Legacy iOS Capture

When to use Legacy iOS capture:

- Mirroring a camera app is not possible with regular iOS capture. Legacy mode allows camera app capture.
- Developer Mode is unavailable.
- The device is running iOS 26 or earlier.

Legacy Mode does not support:

- Control (touch, mouse, and keyboard)
- Copy and paste

Legacy capture is a fallback mode with limited support. It works over USB, or over Wi-Fi when the iPhone and computer are on the same network. To use it:

1. Make sure the Vysor app is installed on the iPhone or iPad.
2. Open the app and start its screen broadcast.
3. In the Vysor desktop app, open the device and go to **Settings → Image Settings**.
4. Turn on **Legacy iOS capture**, then save. Vysor reloads the device window and connects through the app.

If Vysor cannot connect, confirm the Vysor app is open and its screen broadcast is running.

## Notes

- iOS mirroring and control are available in the Vysor desktop app.
- The developer image is signed for the connected device and cached locally after installation.
- Camera and microphone access is limited while mirroring a physical device. Quit any apps on the device that use the camera or microphone before connecting. Lower-priority apps such as Camera and Voice Memos may record silence or empty video while mirrored, and launching higher-priority apps such as Phone or FaceTime stops the mirroring session. See Apple's [note on handling camera and microphone access conflicts on physical devices](https://developer.apple.com/documentation/xcode/interacting-with-your-app-in-device-hub#Handle-camera-and-microphone-access-conflicts-on-physical-devices).
