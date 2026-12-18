# Set up your laptop

[Getting started](README.md) › **2 of 3** › [Head unit](Head-unit.md)

Do this on Wi-Fi before going to the car. Android Debug Bridge (ADB) lets the laptop communicate with the head unit over USB. You only need the command-line tools for this walkthrough.

Choose [Windows](#windows-10-or-11), [Linux](#linux) or [NixOS](#nixos), then [check your setup](#check-your-setup).

## Windows 10 or 11

1. Download **SDK Platform-Tools for Windows** from [Android Developers](https://developer.android.com/tools/releases/platform-tools).
2. Extract the ZIP. Open the folder containing `adb.exe` and the accompanying DLL files. Keep these files together.
3. In File Explorer, click the address bar, type `powershell` and press Enter.
4. Run this command to make ADB available in this PowerShell window.

```powershell
$env:Path = "$($PWD.Path);$env:Path"
```

Keep this window open. If you close it, repeat steps 3 and 4. The change lasts only for this session.

<!-- Screenshot 02 | File Explorer showing adb.exe and the PowerShell window. Crop the account name. -->

## Linux

If `adb version` already works, go to [Check your setup](#check-your-setup). Otherwise, use your distribution’s Android platform-tools package or download **SDK Platform-Tools for Linux** from [Android Developers](https://developer.android.com/tools/releases/platform-tools).

For the ZIP download, extract the archive and open a terminal in the directory containing `adb`. Run the following in that terminal.

```bash
export PATH="$PWD:$PATH"
```

Keep this terminal open. The path change ends when you close it.

## NixOS

Open a terminal and choose **one** command. With a configured nixpkgs channel, use the following.

```bash
nix-shell -p android-tools
```

If you use the Nix command with flakes enabled, use this instead.

```bash
nix shell nixpkgs#android-tools
```

Stay in the shell while working at the car. If you see **no permissions** after connecting, check the host USB access guidance in the [NixOS Android guide](https://wiki.nixos.org/wiki/Android#ADB_setup). Opening a shell supplies the tools. USB permissions depend on the host.

<!-- Screenshot 03 | Nix command and ADB version in the same terminal window. -->

## Check your setup

Run both commands in the same window, with the laptop disconnected from the car.

```text
adb version
adb devices
```

The first command should print **Android Debug Bridge version**. The second should print **List of devices attached**. An empty list is expected at this point. A first-run message about starting the ADB daemon is normal.

- **Command not found or not recognized** — Repeat the setup for your operating system in the current terminal.
- **Another device is listed** — Unplug other Android devices and close running emulators. Run `adb devices` again so you can recognize the new entry at the car.

Keep these instructions available offline. Take the laptop and cable to the parked vehicle.

[← Getting started](README.md) · [Next → Connect to the head unit](Head-unit.md)
