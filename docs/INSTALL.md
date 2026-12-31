# Install PULSE (Windows 11)

1. Open the [latest release](https://github.com/jakedsmith/Project-PULSE/releases/latest) and, under
   **Assets**, click **PULSE for Windows 11 (installer)**. The two "Source code" files that GitHub
   adds are not the app.
2. Open the downloaded file and follow the steps. PULSE installs for your Windows account only,
   so there is no administrator prompt.
3. Open **PULSE** from the Start menu.

**Update:** open **Settings**, and under **Updates** choose **Check for updates**, then
**Update now**. To be told about new versions, tick **Check once a day** and save. Downloading the
newest installer and opening it works too.

**Remove:** **Settings → Apps → Installed apps → PULSE → Uninstall** in Windows. Your settings and
history stay in `%LOCALAPPDATA%\PULSE`; delete that folder too if you don't want them.

## Why Windows warns you

Windows doesn't know who made PULSE, because it isn't signed with a paid certificate yet.

| What you see | What to do |
|---|---|
| Your browser says the file "isn't commonly downloaded" | Choose **Keep** in the downloads list |
| **Windows protected your PC**, about an **unrecognized app** | **More info**, then **Run anyway**. The box uses your Windows accent color, so it can be red |
| Any other wording, such as unsafe or malicious | Stop, and don't open the file |
| **Smart App Control** blocked it, with no way to continue | Windows [has no exception for a single app](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003). Leave Smart App Control on, because it protects your whole PC. PULSE can't run there until it is signed |

Only do this for a file you downloaded from PULSE's own releases page.

---

[Back to the README](../README.md)
