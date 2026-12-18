# Connect to the head unit

[Getting started](README.md) › [Laptop setup](Laptop-setup.md) › **3 of 3**

Park the vehicle and keep the infotainment system powered. Leave both the phone and laptop unplugged. Use the terminal you prepared during [laptop setup](Laptop-setup.md#check-your-setup).

## 1. Select ADB mode

1. Press and hold **Back + Home + Sideview** together until the diagnostic menu appears.
2. Release the buttons. Select the **bottom option** to open the settings list.
3. Hold the same three buttons again. Select **USB Mode** in the top-left corner.
4. Write down the current USB mode, usually **CARPLAY**. Select **ADB** and leave the other diagnostic settings alone.

If the buttons or menus differ from this sequence, stop. Avoid guessing which diagnostic option to use.

<!-- Photo 04 | Close-up of Back, Home and Sideview. -->
<!-- Photo 05 | First diagnostic screen showing the bottom option. -->
<!-- Photo 06a | USB Mode in the top-left corner. -->
<!-- Photo 06b | CARPLAY and ADB choices before changing the selection. -->

## 2. Authorize the laptop

Connect the laptop to the vehicle’s **Android Auto / CarPlay data port** and return to the Home screen. Run the following command.

```text
adb devices
```

If **Allow USB debugging?** appears on the head unit, approve only the laptop you just connected. For a one-time check, leave **Always allow** unchecked. Run `adb devices` again.

<!-- Photo 07 | Projection port and nearby console landmarks. -->
<!-- Photo 08 | Debugging prompt with the fingerprint hidden. -->

Continue only when there’s one entry with the status **device**. The first column identifies the device. Keep it private.

| Result | What to do |
| --- | --- |
| List is empty | Recheck ADB mode, the projection port and the cable. Try a known data cable. |
| `unauthorized` | Return to Home and look for the approval prompt. Reconnect the cable if needed. |
| `offline` | Wait for the display to finish starting up, reconnect and repeat the check. |
| `no permissions` | Check your Linux host’s USB permissions. See [NixOS setup](Laptop-setup.md#nixos) if applicable. |
| Several entries | Unplug other devices and close emulators before continuing. |

If you stop here, [restore the USB mode](#4-restore-phone-projection) before leaving the car.

## 3. Read the head unit details

These commands read three values. Run them one at a time and record each result.

```text
adb shell getprop ro.product.device
adb shell getprop ro.build.version.release
adb shell wm size
```

| Command ending | What it tells you | Example from the RDX profile |
| --- | --- | --- |
| `ro.product.device` | Device code | `gen1CBD_HS` |
| `ro.build.version.release` | Android version | `5.1.1` |
| `wm size` | Physical display resolution | `Physical size: 1920x720` |

Record any differences as shown. If the screen command prints two sizes, use the **Physical size** line. These examples describe the reference vehicle. They don’t establish compatibility with another car.

<!-- Screenshot 09 | Three commands and their results, with identifying information cropped. -->

## 4. Restore phone projection

1. Disconnect the laptop.
2. Hold **Back + Home + Sideview**, select the bottom option, then hold the three buttons again.
3. Open **USB Mode** and restore the setting you recorded in step 1.
4. Return to Home. Reconnect your phone to the projection port and confirm it works as it did before.

**CARPLAY controls both Android Auto and Apple CarPlay** on the documented RDX units. If Android Auto worked before and now the phone only charges, check that you restored **CARPLAY**. There is no separate Android Auto option in this menu.

[← Laptop setup](Laptop-setup.md) · [Back to getting started](README.md)
