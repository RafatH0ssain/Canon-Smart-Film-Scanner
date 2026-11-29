# Setting up a real camera

The app talks to the camera over Canon's Camera Control API (CCAPI), which is plain HTTP over
Wi-Fi or wired LAN. USB is only used once, to switch CCAPI on.

## Turning on CCAPI

1. Request access on Canon's [developer site](https://developercommunity.usa.canon.com/). It's
   free, but it takes a few days to get approved.
2. Run Canon's activation tool with the camera plugged in over USB. Keep the tool and Canon's API
   reference outside this repo; they're licensed to you and can't be shared. `.gitignore` and the
   build script both guard against that.
3. In the camera's Wi-Fi menu, add a Camera Control API connection and join the same network as
   the computer running the app.

The camera's Wi-Fi screen then shows a URL like `http://192.168.0.80:8080/ccapi`.

## Pointing the app at it

```bash
cp config.example.yaml config.yaml
```

Set `camera.base_url` to the host and port from that URL, without `/ccapi`:

```yaml
camera:
  base_url: "http://192.168.0.80:8080"
```

`config.yaml` is git-ignored because it has your camera's address in it. Every setting can also
come from an environment variable, like `CSFS_CAMERA_BASE_URL`.

## Checking it works

```bash
python -m csfs.tools.dump_endpoints   # what the camera supports (my R7 reports 102 endpoints)
python -m csfs.tools.check_liveview   # pulls a few live-view frames through the real parser
```

`check_liveview` needs the camera on its shooting screen, not a menu, or it says live view
hasn't started.

## Things that tripped me up

- Only one device can be connected at a time, so close Canon's phone app first.
- On a Mac, allow Local Network access when it asks, or nothing connects and it looks like a
  network fault.
- With the lens cap on, live view is black, and white once inverted. Nothing's broken.
- The camera lists 100 files per request. The app reads every page, so a full card folder is
  fine, but older versions missed new shots once a folder passed 100 files.
- A CR3 takes 20 to 30 seconds to come down over Wi-Fi. The app shows a counter while it waits.
- On connect, the app switches to electronic shutter, single shot, one-shot AF and no auto
  power-off, and tells you it did. Set `capture.prepare_camera_for_scanning: false` to stop that.
  If the lens is switched to MF, it leaves AF alone.
