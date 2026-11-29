# Canon Smart Film Scanner

[![tests](https://github.com/RafatH0ssain/Canon-Smart-Film-Scanner/actions/workflows/tests.yml/badge.svg)](https://github.com/RafatH0ssain/Canon-Smart-Film-Scanner/actions/workflows/tests.yml)

I scan my film negatives with a Canon R7 on a copy stand. Pressing the shutter by hand shook the
whole rig, and checking focus on grain on the camera's little screen was a pain. So this controls
the camera over Wi-Fi from my laptop instead, with the live view already inverted to a positive.
It only needs a plain `pip install`, no Canon SDK.

Wi-Fi turned out to be slow on my camera (about 4 fps), so I mostly use the
[USB version](https://github.com/RafatH0ssain/Canon-EDSDK-Film-Scanner) now. After scanning, I use
[Film Scan Darkroom](https://github.com/RafatH0ssain/Film-Scan-Darkroom) to crop and invert the roll.

## What it does

- Live view inverted to a positive. Black and white looks right; colour still comes out a bit cyan
  because the orange mask isn't handled yet (the saved files aren't affected)
- Focus peaking, a loupe to zoom into the grain, and a sharpness number to focus by, including
  one per corner so you can tell if the stand isn't level
- Focus and shutter from the laptop, with a short delay before each shot so the rig settles
- Downloads each full-resolution file to `captures/` as soon as it's taken

When it connects it switches the camera to electronic shutter, single shot, one-shot AF and no
auto power-off, and tells you it did. Set `capture.prepare_camera_for_scanning: false` if you'd
rather it left the camera alone.

## What you need

A Canon camera with Canon's Camera Control API (the R7, R6 II, R10, R5 and others), a macro lens
that gets close to 1:1, a copy stand, a negative holder and a backlight. The camera and the
computer need to be on the same network.

## Running it

It runs on a Mac or Linux. You need Python 3.10+:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -e .
python -m csfs.mock.mock_server   # fake camera, if you don't have one connected
python -m csfs.app.server
```

Then open http://127.0.0.1:8000 and press Connect.

A real camera needs Canon's Camera Control API turned on once, which takes a free sign-up with
Canon and their activation tool. [docs/CAMERA_SETUP.md](docs/CAMERA_SETUP.md) covers that, the
config, and the things that tripped me up. I run it on a headless Linux server and use it from
my laptop's browser over SSH; [docs/LINUX.md](docs/LINUX.md) covers that.

Keys: Space to capture, arrow keys to focus, I to invert, L for the loupe, P for peaking,
M for sharpness.

`python packaging/build_app.py` builds a double-clickable app on a Mac or Windows (needs
`pip install pyinstaller`). There's no Linux build yet.

## How it's made

The browser UI is plain HTML and JavaScript, served by a small FastAPI server that talks to the
camera over HTTP. Image work is numpy and Pillow; I dropped OpenCV because its wheel bundled a
GPL FFmpeg I never called.

| Folder | What's in it |
|---|---|
| `src/csfs/ccapi/` | the camera side: discovery, live view, focus, shutter, card contents |
| `src/csfs/app/` | the web server, the scanning session, and the browser UI |
| `src/csfs/processing/` | inversion, peaking, the loupe and the sharpness score |
| `src/csfs/mock/` | a fake camera that speaks enough CCAPI to run the whole app |
| `src/csfs/tools/` | `dump_endpoints` and `check_liveview`, for checking a real camera |
| `packaging/` | the PyInstaller build, which refuses to ship anything of Canon's |

## Testing it

The tests run the real client against the fake camera, so they need no camera:

```bash
pip install -e ".[dev]"
pytest
```

CI runs them on macOS, Linux and Windows. Against a real camera I use the two tools in
`src/csfs/tools/` and then a few captures.

## Licence

MIT.
