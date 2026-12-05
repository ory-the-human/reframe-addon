# reframe

reframe keeps your digital photo frames filled with your photo albums. This add-on runs the
reframe server in Home Assistant; its web UI opens in the sidebar.

## Getting started

1. Install the add-on and start it.
2. Open **reframe** in the sidebar.
3. On the **General** page, add your albums, then your frames.

Frames and other devices reach reframe at this machine's network address on port **1992**,
for example `http://192.168.1.10:1992`, which reframe uses by default. If frames can't reach
it (say, the machine has more than one network), set **Address frames use to reach this
server** in reframe's Settings.

## Options

- **Password on the network**: asked when reframe's web page is opened at port 1992 from
  another device. Leave it empty for no password there. The sidebar never asks for it:
  Home Assistant has logged you in.

## Home Assistant integration

The [reframe integration](https://github.com/ory-the-human/reframe-homeassistant) adds your
frames to Home Assistant as devices, and a dashboard card for Home Assistant frames. Once it's
installed, it finds reframe on the network (zeroconf) and Home Assistant offers to add it under
**Settings → Devices & services**; set it up with an API token made in reframe's **Settings →
API tokens**.

## Updates

Home Assistant offers new versions of the add-on. Updates for the app on kiosk frames are
offered in reframe.

## Backups

Home Assistant's backups include reframe's settings, albums and the frames' copies of the
photos, but not the thumbnails, which reframe makes again. reframe's own backups (Settings →
Backups) still work, for moving to or from a reframe server outside Home Assistant.

## Ports

The add-on uses the host's network: port 1992 must be free on this machine.
