# LobsterHeadz — Windows 🦞

Windows version of the app (identical lobster overlays; Windows camera handling).
Everything needed to run on Windows lives in this folder.

## What's different from the root (Linux) version

`lobstercam.py` here opens the camera with a Windows-aware backend chain:
DirectShow (`CAP_DSHOW`) on the camera index, falling back to `CAP_ANY`,
then index 0. The root version uses V4L2 (`/dev/video*`) and is unchanged.
Everything else — tracking, overlays, animation — is the same.

## Requirements

- Windows 10/11 with a webcam
- Python **3.12 x64** — mediapipe 0.10.18 only ships `win_amd64` wheels
  (Python 3.9–3.12). On Windows ARM64 machines, install the x64 Python and
  let it run under Prism emulation.

## Install

```powershell
py -3.12 -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```

(If `py -3.12` isn't available, install Python 3.12 x64 from python.org
first, then use its full path to `python.exe` in place of `py -3.12`.)

## Run

```powershell
.venv\Scripts\python lobstercam.py
```

The camera feed opens in a window at 1920×1080 @ 30fps. Detected faces get
two lobsters, detected hands get a claw. Press **Q** in the window to quit.

### Options

```powershell
.venv\Scripts\python lobstercam.py --camera 1      # different webcam
.venv\Scripts\python lobstercam.py --no-claws      # face tracking only
.venv\Scripts\python lobstercam.py --image hat.png # custom overlay (256x256 PNG w/ alpha)
```