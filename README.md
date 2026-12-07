# TapTap Desktop

The TapTap desktop app for Windows and Mac. Download the latest version from **[Releases](https://github.com/Blackbucks-Education/taptap_desktop_updater/releases/latest)** (open **Assets** at the bottom of the release).

| Your computer | Download |
|---|---|
| Windows 10 / 11 | `TapTap_<version>_x64-setup.exe` |
| Mac with Apple Silicon (M1, M2, M3, M4 or newer) | `TapTap_<version>_aarch64.dmg` |
| Mac with Intel (macOS 11 Big Sur or newer) | `TapTap_<version>_x64.dmg` |

Not sure which Mac you have? Click the Apple menu → **About This Mac**. **Chip: Apple M…** means Apple Silicon; **Processor: Intel…** means Intel.

You only install once: after that the app updates itself.

## Installing

The app isn't signed with a paid Apple or Microsoft certificate yet, so both systems show a warning the first time. This is expected. Follow the steps below once; after that it opens normally.

### Windows

1. Run the `.exe` you downloaded.
2. Windows shows **"Windows protected your PC"**. Click **More info**, then **Run anyway**. This only happens on the first install; updates don't show it.

   <img src="images/windows-run-anyway.png" alt="Windows protected your PC: click Run anyway" width="420">
3. Finish the installer. It installs for your user only, so no admin password is needed.
4. On first launch TapTap shows a **Device check** screen. There's no popup on Windows: TapTap uses the camera and mic directly, and the screen shows ✓ when both work.

**Camera blocked?** Click **Open camera settings** on the Device check screen and make sure **Camera access** and **Let desktop apps access your camera** are both on. Then click **Check again**.

### Mac

1. Open the `.dmg` and drag **TapTap** into **Applications**.
2. Open TapTap from Applications. macOS says it **"cannot verify the developer"** (or "Apple could not verify TapTap is free of malware"). Click **Done** (or **OK**). Don't click **Move to Bin**.
3. Open **System Settings → Privacy & Security**, scroll down to the line about TapTap being blocked, and click **Open Anyway**. Enter your Mac password if asked.
4. Open TapTap again and click **Open** in the dialog.
5. On first launch TapTap shows a **Device check** screen. macOS asks for **camera** and **microphone** access. Click **Allow** for both.

Right-clicking the app and choosing Open doesn't work on recent macOS. Use **Open Anyway** as in step 3.

**Clicked "Don't Allow" by mistake?** On the Device check screen, click **Open camera settings** (or **Open microphone settings**) and turn TapTap on. Then quit TapTap with **Cmd+Q** and open it again; macOS only applies the change after a restart.

**"TapTap is damaged and can't be opened"?** You have an older build. Delete it and install the latest one.

**"TapTap can't be opened" on an Intel Mac?** You downloaded the Apple Silicon file. Use `TapTap_<version>_x64.dmg`.

## Device check

Press **Ctrl+Shift+D** (Windows) or **Cmd+Shift+D** (Mac) to open the Device check again. It's disabled during a test.

## Updates

TapTap checks for updates when it opens and every hour after that, and downloads them in the background. When an update is ready, a card at the bottom right says **"New version x.y.z is ready"** and counts down from 60 seconds. Save anything you're typing; TapTap then restarts itself into the new version and shows **"TapTap is updated to x.y.z"**. Click **Update now** to skip the wait.

TapTap never updates during a test: the countdown waits until the test is over.

If you're on version 0.4.1 or older, you'll see the old **"Restart now"** banner one last time. Click it to get the automatic updates.
