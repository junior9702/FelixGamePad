# Felix GamePad

Turn an Android phone into a controller for a Windows PC.

**Developer:** Felix Digital Technologies, Kenya  
**Android package:** `com.felix.gamepad`  
**Current release:** v1.0 (APK release asset to be attached)

## Features

- On-screen virtual joystick with smooth directional movement.
- Customizable controller buttons, positions, and sizes.
- Save controller layout preferences on the phone.
- USB connection to the Windows receiver over the local network/USB networking path.
- Android app launcher icon and PLAY, CONNECT, and CUSTOMIZE screens.

## Requirements

- Android 8.0 (API 26) or newer.
- Windows PC for the companion receiver.
- For PC controller emulation, the receiver uses the ViGEmBus virtual gamepad driver and the Python `vgamepad` package.

## Download

Get the Android APK from the [GitHub Releases page](https://github.com/junior9702/FelixGamePad/releases).

Only install APKs published from this official repository. Android may ask you to allow installation from your browser or file manager.

## Windows receiver

The Windows companion receiver is maintained separately from the Android APK. The current receiver uses UDP port **26760** and creates a virtual Xbox 360 controller through `vgamepad`.

Bluetooth support between the Android app and the Windows receiver is not yet complete. Do not assume Bluetooth PC gameplay is supported in this version.

## Security

Never share or commit Android release keystores, signing passwords, API keys, or personal access tokens.

## Project status

This is an early public release. Compatibility can vary by Windows game and its controller-input settings. Some games may need their controller mode set to XInput.
