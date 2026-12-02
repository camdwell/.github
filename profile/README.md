# Camdwell

**Your cameras, on one screen, on your own disk.**

Camdwell finds the IP cameras on your network, shows them all together, records them and lets you look back through the day. There is no account, no cloud and no monthly fee: your video goes from your cameras to your own devices and nowhere else.

![The Camdwell camera wall in a browser](https://raw.githubusercontent.com/camdwell/camdwell/main/docs/wall.jpg)

## Get it

| | |
|---|---|
| **Linux server** (web page, any device on your network) | [Latest release](https://github.com/camdwell/camdwell/releases/latest) |
| **Proxmox** (one line creates a container) | [Instructions](https://github.com/camdwell/camdwell#proxmox) |
| **Mac app** (macOS 14 or later, Apple silicon) | [Latest release](https://github.com/camdwell/camdwell/releases/latest) |
| **iPhone and iPad app** (public beta) | [Join on TestFlight](https://testflight.apple.com/join/R3EPhBHa) |

## What it does

- Finds cameras for you (ONVIF, UPnP, Bonjour) and signs in with the login you already use
- Live wall straight from the cameras, with nothing re-encoded
- Recording to your own disk, with a timeline to look back
- Movement marked on the timeline; people and animals recognised on your own hardware
- Pan, tilt and zoom, with the camera's saved positions
- Sound, live and recorded
- Watching away from home through your own server or private network

Works with cameras and recorders that speak ONVIF or RTSP. Tested so far on Hikvision, Uniview and generic ONVIF models.

## Learn more

- [Website](https://camdwell.com)
- [Guide](https://github.com/camdwell/camdwell/wiki): installing, adding cameras, camera settings, troubleshooting
- [Disk calculator](https://camdwell.com/calculator.html): how big a disk your cameras need
- [Source code](https://github.com/camdwell/camdwell), written in Swift with no third-party code, under the AGPL v3 licence

## Help it along

Camdwell is under development. The most useful thing you can do is [tell us how your camera behaves](https://github.com/camdwell/camdwell/issues/new/choose), whether it works or not. A star on the [repository](https://github.com/camdwell/camdwell) helps others find it.
