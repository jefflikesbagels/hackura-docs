# Run the utility and install Hackura

[Getting started](README.md) / [Laptop setup](Laptop-setup.md) / [Head unit](Head-unit.md) / **4 of 4**

Start with a **verified owner package**, a **MATCH** report and the laptop connected to the parked car. If you see **No app staged**, return to [package preparation](Laptop-setup.md#prepare-your-package).

## Install or update

1. On the head unit, open **Settings → Connections → Android Auto**, select your phone and choose **Disable** so the factory receiver won’t compete with Hackura. Leave the phone unplugged.
2. On Windows, select **Install / Update**. On Linux, run `bash hackura.sh install`. To repeat verification, connection and compatibility in one pass on Linux, use `bash hackura.sh auto` instead. Both paths ask for confirmation.
3. Review the package label and prompt. The installer copies the app, checks the installed APK, grants access to secure settings and enables Hackura’s accessibility service for automatic startup. Confirm only if you accept those changes.
4. Wait for **Hackura … is installed**. An earlier message saying the app was copied or verified is only an intermediate step.

<!-- Screenshot 10 · Install confirmation with the build label. -->
<!-- Screenshot 11 · Final installed message and startup status. -->

If an error appears after copying the APK, some changes may already have occurred. Run **Check car** or `bash hackura.sh check` before retrying. A signing mismatch requires the original signing identity for an in-place update. Uninstalling can erase settings.

## First phone connection

1. Disconnect the laptop, restore the original USB mode and power the car off and back on.
2. If the head unit shows a **Non authorized** warning, read it. **Dismiss** leaves the app installed. **Remove all** can remove it.
3. From Home, swipe left to right to open **All apps**. Find **Hackura** and add it to Home.
4. Connect your phone by USB. With Hackura running and the car parked, hold **Sideview**. Open **Phone & devices**, select your phone and choose **Make main phone**.
5. Check that Android Auto fills the display and audio works. For wireless use, pair the phone with the car over Bluetooth first, then enable **Wireless Android Auto** in Hackura and test a fresh connection.

<!-- Photo 12 · Hackura in All apps. -->
<!-- Photo 13 · Phone & devices and Make main phone with device names hidden. -->
<!-- Photo 14 · Successful projection with no personal destinations visible. -->

## Remove Hackura

Keep the same installer folder and its local settings. Disconnect the phone and [reconnect the laptop in ADB mode](Head-unit.md). Choose **Uninstall** or run `bash hackura.sh uninstall`. Review the prompt and wait for completion. Disconnect the laptop, restore USB mode and re-enable the factory Android Auto setting for your phone. Restart the head unit and check factory projection.

[Back to getting started](README.md)
