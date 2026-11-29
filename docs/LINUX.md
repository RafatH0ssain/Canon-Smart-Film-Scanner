# Running it on Linux

The app is a small web server, so it runs the same on Linux as on a Mac. I run it on a headless
Ubuntu server and use it from my laptop's browser. Tested on Ubuntu Server 26.04 with Python 3.14
against a real R7.

## Setup

```bash
sudo apt install python3-venv    # Ubuntu doesn't ship venv by default
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -e .
cp config.example.yaml config.yaml   # then set camera.base_url, see CAMERA_SETUP.md
python -m csfs.app.server
```

## Using it from another computer

The server only listens on `127.0.0.1`, because anyone who can reach it can fire your shutter.
To use it from a laptop, tunnel over SSH instead of opening a port:

```bash
ssh -L 8000:127.0.0.1:8000 you@server
```

Then open http://127.0.0.1:8000 on the laptop. Nothing needs opening in the firewall for the
camera either, since the server makes all the connections to it.

## Port clashes

The fake camera uses port 8080, which is a common port for other services. If something already
has it, change `mock.port` and `camera.base_url` in `config.yaml` to another port, like 8081.
The app checks whether something already answers on the mock's port, so without that change it
would try to talk to whatever is there.

## No packaged build

`packaging/build_app.py` stops on Linux. PyInstaller there pulls in system libraries, including
GPL-licensed readline, and the licence check doesn't yet recognise versioned names like
`libfoo.so.6`. Running from a checkout is easy enough that I haven't needed a build.
