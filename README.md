<!-- NAV_START -->
> **Navigation:** [🏠 Code (`main`)](https://github.com/souvik-dey-28/tcs-scientific-calculator-desktop/tree/main) | [📥 `downloads` Branch](https://github.com/souvik-dey-28/tcs-scientific-calculator-desktop/tree/downloads) | [📦 Releases & Assets](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1) | [🌐 Live Web / Download Center](https://souvik-dey-28.github.io/tcs-scientific-calculator-desktop/) | [📖 `DOWNLOAD.md`](https://github.com/souvik-dey-28/tcs-scientific-calculator-desktop/blob/main/DOWNLOAD.md) | [🚀 Unified Hub](https://github.com/souvik-dey-28/TCS-Scientific-Calculator)
>
> **Direct Assets (`v1.0.1`):** [⬇️ Setup (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) · [⬇️ Installer (.MSI)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) · [⬇️ Portable (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) · [⬇️ Chrome Extension (.ZIP)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) · [🌐 Open Web Calculator](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
<!-- NAV_END -->

# TCS Scientific Calculator (Windows PC — .NET 10 WPF)

Unified Windows PC edition named **TCS Scientific Calculator**, with a clean 3-file `dist\` release (`Setup .EXE`, `Installer .MSI`, and `Portable .EXE`).

## Download & Install Guide
Open [`dist/download.html`](./dist/download.html) in any browser — it has **3 download files**:
1. **Setup (`.EXE`)**: `dist\TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe`
   - Opens the installer wizard with checkboxes for **Create Desktop shortcut** (ON by default), **Create Start Menu shortcut** (ON by default), and **Enable Always on Top mode** (OFF by default; no extra Pin/On Top button in UI).
2. **Installer (`.MSI`)**: `dist\TCS-Scientific-Calculator-1.0.1-win-x64.msi`
   - Direct Windows Installer wizard with the same shortcut & Always-on-Top checkboxes and clean Control Panel uninstall.
3. **Portable (`.EXE`)**: `dist\TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe`
   - Single-file executable with **Always on Top** enabled by default (clean TCS UI, no extra Pin/On Top button).

### Official Tools (If Rebuilding from Source)
- **.NET 10 SDK**: https://dotnet.microsoft.com/download
- **WiX Toolset v5**: `dotnet tool install --global wix` and `wix extension add -g WixToolset.UI.wixext/5.0.2`

## Build, Test & Package Commands
```powershell
dotnet run --project Tests\EngineTests.csproj
dotnet run --project TCSScientificCalculator.csproj
.\build-release.ps1
```

## Folder Structure
```text
TCS Scientific Calculator/
├── TCSScientificCalculator.csproj  # .NET 10 WPF project (Product="TCS Scientific Calculator")
├── App.xaml / App.xaml.cs          # App startup & unhandled exception dialog
├── MainWindow.xaml / .cs           # TCS UI + optional Always on Top / Pin control
├── build-release.ps1               # Builds the 3 clean dist\ binaries (Setup, MSI, Portable)
├── Assets/
│   ├── Sprite.png                  # TCS header icon sprite sheet
│   └── app.ico                     # Application icon
├── Engine/
│   └── CalculatorEngine.cs         # C# port of oscZenoedited.js math engine
├── installer/
│   ├── Package.wxs                 # WiX v5 MSI installer (shortcut & AlwaysOnTop conditions)
│   ├── OptionsUI.wxs               # Custom WiX setup wizard with 3 checkboxes
│   ├── Bundle.wxs                  # WiX v5 Burn Setup.exe wrapper
│   └── License.rtf                 # Installer info text
├── Tests/
│   ├── EngineTests.csproj          # Unit test runner
│   └── Program.cs                  # 15 engine math tests
├── dist/
│   ├── download.html               # 3-button download page
│   ├── TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe
│   ├── TCS-Scientific-Calculator-1.0.1-win-x64.msi
│   └── TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe
├── README.md                       # Markdown guide
└── DOWNLOAD_AND_GUIDE.txt          # Plain-text download, structure & improvement guide
```

## Future Improvements
1. Sign `.exe` and `.msi` packages with an Authenticode certificate for SmartScreen-free web downloads.
2. Add optional keyboard input toggle and calculation history drawer.
3. Host `dist/` via GitHub Releases with automated GitHub Actions builds.



## Direct Downloads & Assets (`v1.0.1`)

- **All-in-One Download Portal**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/)
- **Live TCS Web Calculator**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
- **GitHub Releases (All Installers)**: [https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1)
- **This Repo's Releases (1.0.1)**: https://github.com/souvik-dey-28/tcs-scientific-calculator-desktop/releases/tag/v1.0.1

| Download | File Name | Direct Link |
| :--- | :--- | :--- |
| Live Web / Site | Hosted via GitHub Pages | [Open Live App / Page](https://souvik-dey-28.github.io/tcs-scientific-calculator-desktop/) |
| Windows Setup Wizard (`.EXE`) | `TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe` (`49.25 MB`) | [Download Setup .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) |
| Windows Installer (`.MSI`) | `TCS-Scientific-Calculator-1.0.1-win-x64.msi` (`48.46 MB`) | [Download .MSI](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) |
| Windows Portable Always-on-Top (`.EXE`) | `TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe` (`133.29 MB`) | [Download Portable .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) |
| Chrome Extension (`.ZIP`) | `tcs-scientific-calculator-chrome-extension.zip` (`30 KB`) | [Download Extension .ZIP](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) |
| Local Download Card (`.HTML`) | `download.html` | [Download HTML](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/download.html) |

> **Why installers are in Releases & `downloads` branch:** GitHub rejects commits containing files over `100 MB` (Portable `.EXE` is `133.29 MB`), so binaries are served directly through **GitHub Releases** and linked from [`downloads`](https://github.com/souvik-dey-28/tcs-scientific-calculator-desktop/tree/downloads) & [`DOWNLOAD.md`](./DOWNLOAD.md).