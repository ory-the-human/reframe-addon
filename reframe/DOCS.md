# reframe

reframe keeps your digital photo frames filled with your photo albums. This add-on runs the
reframe server in Home Assistant; its web UI opens in the sidebar.

## Getting started

1. Install the add-on and start it.
2. Open **reframe** in the sidebar.
3. Add your albums under **Settings → Albums**, then add your frames.

Frames and other devices reach reframe at this machine's address on port **1992**, for
example `http://192.168.1.10:1992`. reframe works out that address by itself; if frames
can't reach it (say, the machine has more than one network), set **Address frames use to
reach this server** in reframe's Settings.

## Options

- **Password on the network**: asked when reframe's web page is opened at port 1992 from
  another device. Leave it empty for no password there. The sidebar never asks for it:
  Home Assistant has logged you in.

## Home Assistant integration

The [reframe integration](https://github.com/ory-the-human/reframe-homeassistant) adds your
frames to Home Assistant as devices, and a dashboard card for Home Assistant frames. Home
Assistant finds the add-on on the network: set it up from **Settings → Devices & services**,
with an API token made in reframe's **Settings → API tokens**.

## Updates

Home Assistant offers new versions of the add-on. Updates for the app on kiosk frames are
offered in reframe, as before.

## Backups

Home Assistant's backups include reframe's settings, albums and the frames' copies of the
photos, but not the thumbnails, which reframe makes again. reframe's own backups (Settings →
Backups) still work, for moving to or from a reframe server outside Home Assistant.

## Ports

The add-on uses the host's network: port 1992 must be free on this machine.
