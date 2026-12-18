# Set up the laptop

[Getting started](README.md) / **2 of 4** / [Head unit](Head-unit.md) / [Install](Install.md)

Do this on Wi-Fi before visiting the car. Open the **hackura/t400b-cross-platform** branch of your local RDX-ReverseEngineering-public checkout or extract its ZIP. Open a terminal in the folder containing `Hackura-Installer.cmd`, `hackura.sh` and `shell.nix`. Use a writable folder outside cloud sync.

## Windows 10 or 11

Double-click **Hackura-Installer.cmd**. Windows PowerShell and the included Windows ADB files handle the connection. The window should open and report no car while disconnected. Close it before copying any package files.

<!-- Screenshot 02 · Windows installer with the connection row and package row visible. -->

## Linux

Install PowerShell 7 and Android platform-tools through your distribution or use the Nix shell below. Run the following from the utility folder.

```bash
bash hackura.sh setup
```

Look for both PowerShell and Android Debug Bridge versions. This checks the tools already on your path. If either is missing, resolve that before connecting the laptop. The installer does not need a JDK or Android Studio.

## NixOS

With a configured nixpkgs channel, run these commands in the utility folder.

```bash
nix-shell
bash hackura.sh setup
```

Keep using this shell for all later commands. It supplies Bash, coreutils, PowerShell and Android tools from nixpkgs. If your system uses flakes without a nixpkgs channel, use `nix shell nixpkgs#powershell nixpkgs#android-tools` instead of `nix-shell`.

If ADB later reports **no permissions**, review the [NixOS ADB setup guide](https://wiki.nixos.org/wiki/Android#ADB_setup) for your release. USB access is managed by the host. Avoid running the installer as root.

<!-- Screenshot 03 · Nix shell showing the two version lines. -->

## Optional development checks

Run `pwsh -NoProfile -File tests/Smoke.ps1` or use `powershell.exe` in Windows PowerShell. Under Bash, run `bash tests/launcher.sh`. On Linux, run `bash tests/linux.sh` to exercise the installer with simulated head units. These tests require no vehicle.

## Prepare your package

Skip this section for compatibility checks. Otherwise copy the entire **app** folder from your own trusted prior build into **installer**. Confirm these paths exist directly under the utility folder.

```text
installer/app/hackura.apk
installer/app/build.json
installer/app/known-builds.json
```

On Windows, run the following in PowerShell.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File installer/Hackura-Installer.ps1 -Action Verify
```

On Linux, run `bash hackura.sh verify`. Look for **Verified package** and your build label. Verification checks the APK checksum and confirms the build label matches the entry in `known-builds.json`. It cannot establish who created the package. If verification fails, stop and recover the matching files from your private backup.

[Next → Connect the head unit](Head-unit.md)
