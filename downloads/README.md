Adds an optional dashboard to Deo’s Framework 16 LED Matrix Manager. The bottom-left volume meter and bottom-right battery meter each use two LEDs per 10% and one inner LED for the additional 5%. Muting dims the volume meter and V icon while retaining the volume level. The top half supports drawings, text, and animations.

### Run on Windows

1. Download and extract `framework16-dashboard-win-x64.zip`. The .NET runtime is included.
2. Quit any running copy of Deo’s manager from the tray, then launch `DeoLedMatrixManager.exe` from the extracted folder.
3. In the editor, enable **Dashboard meters** for the side with your spacer.

The Windows x64 build compiled successfully and all 116 automated tests passed. Live Windows audio and the physical spacer still need testing on a Framework 16.
