# Alt Text Toolkit — Build & Usage Guide

## Files included
| File | Purpose |
|------|---------|
| `alt_tool_gui.py` | Main application (all 3 tools + GUI) |
| `build_exe.bat` | One-click build script (Windows) |
| `AltTextToolkit.spec` | PyInstaller spec (advanced/optional) |

---

## Requirements (on your Windows machine)

- Python 3.8+ installed and on PATH
- Microsoft Word installed (required by Image Extract & Alt Writer)
- Microsoft PowerPoint installed (required by Image Extract)

---

## How to build the EXE

### Option A — Quick (double-click)
1. Copy all three files into the same folder.
2. Double-click `build_exe.bat`.
3. Wait ~60 seconds.
4. Find `AltTextToolkit.exe` inside the `dist\` folder.

### Option B — Manual (command prompt)
```bat
pip install pyinstaller pillow openpyxl pywin32
pyinstaller AltTextToolkit.spec
```

---

## How to use the app

Launch `AltTextToolkit.exe`.  
Three buttons appear at the top; a live log fills the bottom.

### 01 — IMAGE EXTRACT
- Click **EXTRACT ▶**
- Browse to your `.docx` file and click Open.
- Word and PowerPoint will open automatically.
- Images without alt-text are saved as JPGs inside an `images\` folder next to your `.docx`.

### 02 — GRID MAKER
- Click **MAKE GRIDS ▶**
- Browse to the **folder** containing your extracted images.
- Up to 50 images are packed per grid, saved as `grid_01.jpg`, `grid_02.jpg` … inside a `grids\` subfolder.

### 03 — ALT WRITER
- Open your Word document in Word first.
- Click **WRITE ALT ▶**
- Browse to your `.xlsx` file (alt-text in Column B by default).
- Alt-text is injected into every image that currently has none.

---

## Notes
- All three operations run on a background thread; the GUI stays responsive and logs update in real time.
- Do not click in Word while Image Extract or Alt Writer are running.
- The EXE is Windows-only (uses win32com / pywin32).
