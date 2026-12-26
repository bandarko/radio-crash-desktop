# Radio Crash Desktop - Windows x64

Version 1.4.1 · For Windows 10/11, 64-bit x64 systems.

1. Extract the whole ZIP into its own folder, for example Documents/Radio Crash Desktop.
2. Run **RadioCrashDesktop.exe** and press Power or Play.

The package is portable and has no installer. Settings are saved in the user's AppData directory. An internet connection is required for playback. No external decoders are included.

This release is not Authenticode signed. Windows may warn about an unknown publisher. Download only from the Radio Crash website or the official GitHub repository and, if needed, compare the SHA-256 of the package file. Playback on Windows 10/11 has not been manually verified; do not read a successful build as a check of sound or hardware.

Click the existing **POWER** button: **OFF** stops the radio and leaves the application open, and **EXIT** closes the application completely. In standby the same menu offers **ON / EXIT**. You can also exit with **Alt+F4**. Minimizing leaves the radio playing.

The main receiver has no Windows title bar or outer border. Drag the upper aluminium part to move it, and use the right or bottom edge and the bottom right corner of the chassis to resize it. The extra Windows shadow that shifts the content origin is switched off. The Per-Monitor V2 DPI manifest and the shared click coordinates stay enabled. Manual confirmation on the old HP and a newer NVIDIA system is still needed.

To minimize, right-click the upper part of the chassis and choose **Minimize to tray · L/R meters**. Clicking the L/R meters in the notification area restores the window; Windows may place them in the hidden icons menu. Ctrl+M minimizes to the taskbar as usual; Settings → Minimize to tray makes it minimize to the tray.

Short instructions and release notes are in `PROCITAJ-ME.txt`. Required licenses and source links are collected in `LICENSES.txt`.

## Updates

Users of version 1.0.0 need one manual installation of 1.1.0. From 1.1.0 the player checks for new stable releases automatically. The check is also available in Settings and in the tray menu. To minimize, left-click the upper-left screw of the chassis.

## Analog skin

Settings > Receiver skin offers Analog VU - Silver Aluminium and Analog VU - Ivory Glass with a straight scale. The black VFD remains the default skin. The analog VU has a fixed classical response and a scale up to +3; only its own level setting can be changed. Digital settings are preserved separately. The ZIP contains the EXE, PROCITAJ-ME.txt and LICENSES.txt.

In 1.4.1, moving the chassis follows the physical mouse position directly, to avoid the animation stopping in the system move loop. This fix still awaits verification while dragging on a real Windows computer.
