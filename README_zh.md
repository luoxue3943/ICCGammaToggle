# ICC Gamma Toggle

> 一个 Windows 桌面工具，可将 ICC 或 ICM 配置文件中的 Gamma 校准应用到主显示器，并通过全局快捷键恢复启动时的 Gamma 曲线。

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-426B8D?style=flat-square)
![Win32 API](https://img.shields.io/badge/Win32%20API-0078D4?style=flat-square)
![Pillow](https://img.shields.io/badge/Pillow-46648B?style=flat-square)
![pystray](https://img.shields.io/badge/pystray-46648B?style=flat-square)
![MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

[English](./README.md) | **简体中文**

---

## ✨ 功能

- 将配置文件的 VCGT（显卡 Gamma 表）应用到主显示器，也可恢复程序启动时的 Gamma 曲线。
- 支持通过全局快捷键、窗口按钮或系统托盘切换。
- 保存配置文件路径、快捷键、界面语言和关闭到托盘偏好，可选在当前 Windows 用户登录时启动。

## 🚀 安装

使用 Windows 10 或 11，以及带 Tkinter 的 Python 3.10 或更新版本。在仓库目录安装两个外部依赖并启动。

```powershell
python -m pip install pystray pillow
python ICC_Gamma_Toggle.py
```

## ⌨️ 使用

1. 选择一个包含表格型 VCGT 的 `.icc` 或 `.icm` 文件。
2. 点击「设置快捷键」，按住修饰键，再按下并松开支持的按键，例如 **Ctrl+F5**。在录入状态按 **Esc** 可清除绑定。
3. 按快捷键或点击「手动开启滤镜」应用校准。再次切换即可恢复基准。
4. 启用关闭到托盘后，关窗时快捷键仍可用。双击托盘图标可打开窗口，托盘菜单可切换滤镜或退出。

## 🔧 实现原理

[ICC_Gamma_Toggle.py](./ICC_Gamma_Toggle.py) 读取表格型 `vcgt` 标签，接受单通道或三通道的 8 位、16 位采样，并将每条 RGB 曲线插值为 256 个采样点。程序通过 GDI 的 `SetDeviceGammaRamp` 写入校准表，使用 Win32 的 `RegisterHotKey` 注册快捷键。界面由 Tkinter 提供，托盘和图标使用 pystray 与 Pillow。

程序启动时读取当前 Gamma 曲线作为恢复基准，读取失败时使用线性表。关闭滤镜时会恢复该基准，正常退出时如果滤镜还开着，也会尝试恢复。配置保存在脚本所在目录的 `icc_toggle_config.json`，登录启动通过当前用户的 Windows Run 注册表项实现。

## ⚠️ 兼容性

工具修改主显示器的 Gamma 曲线，Windows 中关联的 ICC 配置文件保持原样。配置文件须包含表格型 `vcgt` 标签。此 API 在 HDR 模式下的行为未定义，显示驱动、远程桌面和独占全屏应用也可能影响校准效果。Windows 有时会[返回写入成功，但没有实际应用曲线](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-setdevicegammaramp)。

## 📜 许可与作者

[MIT](./LICENSE) · [珞雪](https://github.com/luoxue3943)

内嵌地球图标的 Myna UI 署名和许可保留在源码内。
