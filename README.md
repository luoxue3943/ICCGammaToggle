# ICC Gamma Toggle

> A Windows desktop utility that applies gamma calibration from an ICC or ICM profile to the primary display and restores the startup gamma ramp with a hotkey.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-426B8D?style=flat-square)
![Win32 API](https://img.shields.io/badge/Win32%20API-0078D4?style=flat-square)
![Pillow](https://img.shields.io/badge/Pillow-46648B?style=flat-square)
![pystray](https://img.shields.io/badge/pystray-46648B?style=flat-square)
![MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**English** | [简体中文](./README_zh.md)

---

## ✨ Features

- Apply a profile's Video Card Gamma Table (VCGT) to the primary display and toggle back to the startup gamma ramp.
- Switch with a global hotkey, the window button, or the system tray.
- Save the profile path, hotkey, UI language, and close-to-tray preference. Optionally launch at sign-in for the current Windows user.

## 🚀 Installation

Use Windows 10 or 11 and Python 3.10 or later with Tkinter. From the repository directory, install the two external dependencies and launch the app.

```powershell
python -m pip install pystray pillow
python ICC_Gamma_Toggle.py
```

## ⌨️ Usage

1. Choose an `.icc` or `.icm` file containing a tabular VCGT.
2. Click **Set Hotkey**, then hold a modifier and press and release a supported key, such as **Ctrl+F5**. Press **Esc** during capture to clear the binding.
3. Press the hotkey or click **Enable Filter**. Toggle again to restore the baseline.
4. With close-to-tray enabled, closing the window keeps the hotkey active. Double-click the tray icon to reopen the window. The tray menu can toggle the filter or exit the app.

## 🔧 How it works

[ICC_Gamma_Toggle.py](./ICC_Gamma_Toggle.py) reads the tabular `vcgt` tag, accepts one or three channels with 8- or 16-bit samples, and interpolates each RGB curve to 256 entries. The app sends the resulting ramp to GDI through `SetDeviceGammaRamp` and registers its hotkey through Win32 `RegisterHotKey`. Tkinter provides the window, while pystray and Pillow provide the tray integration and icon.

The app reads the baseline at startup. If Windows cannot return it, the app uses an identity ramp. Turning the filter off restores that baseline, and normal exit attempts the same restoration if the filter is active. Settings live in `icc_toggle_config.json` beside the script. The optional sign-in setting uses the current user's Windows Run entry.

## ⚠️ Compatibility

The tool changes the primary display's gamma ramp while leaving its Windows ICC profile association in place. It requires a tabular `vcgt` tag. HDR behavior is undefined. Display drivers, Remote Desktop, or exclusive fullscreen apps can also affect whether the ramp takes effect. Windows may [report success without applying the ramp](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-setdevicegammaramp).

## 📜 License and author

[MIT](./LICENSE) · [Luoxue](https://github.com/luoxue3943)

The embedded globe icon's Myna UI attribution is included in the source.
