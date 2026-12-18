# Connect the head unit

[Getting started](README.md) / [Laptop setup](Laptop-setup.md) / **3 of 4** / [Install](Install.md)

Keep the car parked with the infotainment system powered. Unplug your phone and leave the laptop disconnected until you select ADB. These steps follow the RDX controls described in the tester kits. Stop if your menus differ.

## Switch the USB port to ADB

1. Hold **Back + Home + Sideview** together. Sideview is the side-panel button.
2. When the diagnostic menu opens, select the **bottom option**.
3. Hold the same three buttons again. Select **USB Mode** at the top left.
4. Record the current selection, usually **CARPLAY**, then select **ADB**. Leave other diagnostic settings alone.

<!-- Photo 04 · Back, Home and Sideview labelled on the control panel. -->
<!-- Photo 05 · First menu with bottom option highlighted. -->
<!-- Photo 06 · USB Mode location and CARPLAY / ADB selector. -->

## Connect the laptop

Use the vehicle’s Android Auto / CarPlay **data port**. Connect the laptop and return to the head unit’s Home screen. In Windows, open the installer and choose **Check car**. In Linux, run `bash hackura.sh check`.

If the head unit asks to allow USB debugging, approve only your own laptop. Run the check again. Look for **Connected** or **Car connected**.

<!-- Photo 07 · Projection USB port in the console. -->
<!-- Photo 08 · Debugging prompt with fingerprint obscured. -->

| What you see | What to try |
| --- | --- |
| No device | Recheck USB Mode, the projection port and cable data support. |
| Unauthorized or offline | Unlock the display, reconnect and look for the approval prompt. |
| More than one device | Disconnect extra devices and close Android emulators. |
| No permissions | Check host USB access in [laptop setup](Laptop-setup.md#nixos). |

## Check the result

Select **Compatibility** or run `bash hackura.sh compat`. Open the newest file under `installer/reports/`.

- **MATCH** means every required item passed. Continue only with a verified package.
- **DIFF**, unreadable values or a missing report mean stop. Review the differing rows before asking for help. Keep raw logs private.

<!-- Screenshot 09 · Compatibility report showing MATCH and a sample row. -->

If you’re finished checking, disconnect the laptop and restore the original USB mode using the same menu. If you’re installing now, leave the laptop connected and phone unplugged.

[Next → Install and test Hackura](Install.md)
