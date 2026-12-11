---
description: Launch an existing local Android emulator or iOS simulator (android|ios)
---

The user's argument is: $ARGUMENTS

Allowed values are exactly `android` or `ios` (case-insensitive), nothing else.
If the argument is missing, has extra words, or is any other value, print only `Usage: /device android|ios` and stop. Run no commands.

Otherwise, use the shell tool on this local machine to start an EXISTING virtual device. Do not create devices, install anything, or build/launch any app. Do not edit files.

**android**
1. Locate the tools: `emulator` and `adb` from PATH, else under `$ANDROID_HOME` or `$ANDROID_SDK_ROOT` (`emulator/emulator`, `platform-tools/adb`), else `~/Library/Android/sdk`. If missing, report that the Android SDK was not found and stop.
2. Run `adb devices`. If an emulator (`emulator-*`) is already in state `device`, report it and stop (reuse it).
3. Run `emulator -list-avds`. If empty, tell the user to create an AVD in Android Studio's Device Manager and stop.
4. Pick one AVD: the only one, otherwise the first listed (mention the others).
5. Start it detached so the command returns: `nohup emulator -avd <name> >/dev/null 2>&1 &`. Then check with `adb devices` after a few seconds (boot may continue) and report the AVD name and status.

**ios** (macOS with Xcode only)
1. Check `xcrun simctl help` works; otherwise report that Xcode / Command Line Tools are missing and stop.
2. Run `xcrun simctl list devices booted`. If one is booted, ensure the Simulator app is visible with `open -a Simulator`, report it, and stop (reuse it).
3. Run `xcrun simctl list devices available`. If none, tell the user to add a simulator runtime/device in Xcode and stop.
4. Pick one: prefer the most recent iOS runtime and an iPhone device; otherwise the first available (mention the others).
5. Run `xcrun simctl boot <UDID>` then `open -a Simulator`. Report the device name, UDID and runtime.

On any command failure, show the exact error and one likely fix. Keep the final answer short.
