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

## Running it

You need Python 3.11+ on a Mac or Linux, and a Canon camera with the Camera Control API (R7,
R6 II, R10, R5 and others).

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -e .
python -m csfs.mock.mock_server   # fake camera, if you don't have one connected
python -m csfs.app.server
```

Then open http://127.0.0.1:8000 and press Connect. Keys: Space to capture, arrows to focus,
I to invert, L for the loupe, P for peaking, M for sharpness.

Setting up a real camera is in [docs/CAMERA_SETUP.md](docs/CAMERA_SETUP.md), and running it on a
headless Linux server is in [docs/LINUX.md](docs/LINUX.md). `pytest` runs the tests against the
fake camera (`pip install -e ".[dev]"` first). `python packaging/build_app.py` builds a
double-clickable app on a Mac or Windows.

## Licence

MIT.
