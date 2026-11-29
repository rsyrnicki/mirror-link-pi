# Changelog

## Unreleased

- The phone locks itself 15 s after it lost the Pi (`lock_when_lost`). With
  `screen_off` its screen is dark but the phone is awake and unlocked, and when the car
  switches off the phone can take minutes to notice: touches in a pocket reached it
  (one dialled the emergency number). A small watcher started on the phone pings the
  Pi and, once it's gone, ends the mirroring and sends KEYCODE_SLEEP.
- New `wifi_mode = "client"`: the Pi joins the phone's hotspot instead of running its
  own Wi-Fi. The phone keeps its mobile internet, and the Pi connects by itself as soon
  as the hotspot is on (retrying every 5 s). Wireless debugging can't be on while the
  phone is a hotspot, so this mode uses adb's fixed port 5555 (`adb tcpip 5555` once);
  on the hotspot the Pi tries only that port. In daily use since November 2026: turn on
  the hotspot, and the phone is on the car screen a few seconds later. See
  docs/phone-mode.md.
- After a phone restart (port 5555 closed again) the Pi turns the port back on itself,
  without the laptop: it falls back to its own Wi-Fi, the car screen says what to do
  (join that Wi-Fi, Wireless debugging on), and once connected the Pi runs
  `adb tcpip 5555`. From the next start the phone's hotspot is enough again.
- `update-pi.sh` and `collect-logs.sh --pi` say that they run without sudo (with sudo
  they looked for the SSH key in root's home and gave a misleading error).
- The Pi checks its power supply every second during the first minute after a start
  and writes any under-voltage alarm to the card at once. Several starts in the car
  ended ~22 s after power-on (when the Wi-Fi hotspot comes up) without a trace; this
  shows whether the car's USB port sagged before cutting out.
- mDNS discovery also listens on port 5353: the phone's announcement of its debugging
  (and pairing) port never arrived in any session, likely because Android answers by
  multicast, which the query's own port doesn't receive. If it works, the Pi knows the
  port within a second of the toggle (logged as `phone_mdns`); if not, the scan still
  finds it.
- `collect-logs.sh --pi --clear`: after copying, delete the sessions on the Pi (keeps
  the running one; numbering continues).
- Settings the Pi doesn't know (or in the wrong section, e.g. `dpi` under `[usb]`) are
  no longer ignored silently: the session notes and the log show a CONFIG WARNING
  naming the section they belong in. The example `mlpi.toml` now says that the phone
  settings go into the `[phone]` section at the end of the file.
- `collect-logs.sh --pi`: `latest.zip` is now the last drive, not the session of the
  laptop start the logs are being fetched from (that one is still in `zips/`).
- `update-pi.sh` sets the Pi's clock from the laptop (the Pi has none; session times
  were days off) and no longer floods the terminal with tar timestamp warnings.
- adb connects give up after 3 s instead of 8 (some open ports on the phone hang).
- The Bluetooth-audio variant `s6-audio-home-bt` is opt-in only (rotation never picks
  it, it's never kept as the winner): on the VW MIB2 Standard it blocked the phone's
  normal Bluetooth connection ("a connection with the same device already exists").
- Fixed: an update cut short by a power cut left the scrcpy server on the Pi empty, and
  later updates kept that copy (phone mode then fails with "Aborted"). Every update now
  brings the laptop's checksum-verified copy (`fetch-scrcpy-server.sh` downloads it if
  needed) and warns if the Pi's copy is damaged; the status line names the server's
  own error when it exits instead of starting.
- `update-pi.sh --card /dev/sdX`: update the card in the laptop when the Pi can't be
  reached over USB. Updates are now flushed to the card before the Pi reboots, so a
  power cut right after an update can't leave empty files behind.
- Fixed: a startup race put some sessions on the root file system instead of the data
  partition (the session was created ~2 s before the data partition's file check and
  mount finished). The session now waits for that mount; if the partition is missing,
  the session says so (`DATA-PARTITION-MISSING`).
- If MirrorLink-Pi isn't running 2 minutes after power-on, the Pi writes why to
  `mlpi-boot-problem.txt` on the boot partition (the journal is in RAM, so such a start
  left no trace before). A stuck session setup no longer holds back the USB gadget.
- `collect-logs.sh` also brings home `mlpi-boot-problem.txt` and sessions that landed on
  the root file system (`zips/rootfs-session-NNNN.zip`).
- Phone discovery: the port scan runs every 15 s instead of 30 s. Failed connects are
  logged with adb's own message; connects that hang give up after 5 s and get cleaned
  up, and the Pi's adb server is restarted after repeated hangs. (A scan with 2000
  parallel connects was tried and reverted: it missed open ports, once the debugging
  port for a whole drive.)

## 1.1.0 — 2026-10-02

Everyday use in the car: a launcher status bar, pairing on the car screen, Back and
Home buttons, and setup, updates and logs without taking the SD card out. Tested on
the same VW Polo (MIB2 Standard) and Samsung Galaxy A56.

### Phone mode
- Launcher status bar: the phone's clock, signal bars + network type (5G too), battery
  (with charging bolt), media keys (previous, play/pause, next), Do Not Disturb toggle
  and a toggle for the phone's own screen. Polled from the phone every 30 s with one adb
  call.
- Back and Home buttons on the phone video (`back_button`, `home_button`): the MIB2
  Standard sends no knob or hardware keys to MirrorLink at all.
- Pairing from the car screen: open "Pair device with pairing code" on the phone, type
  the code on the car's number pad (port found by mDNS, or typed). Shown automatically
  when the phone is on the Pi's Wi-Fi but doesn't accept the Pi, with a message saying
  which of the two it is (not found / not paired).
- Warning line on the launcher when the phone uses the Pi's Wi-Fi (no internet) as its
  default network, with the fix in `docs/phone-mode.md` (Samsung's "Internet may not be
  available" prompt). Checked every 2 minutes; "avoid bad Wi-Fi" is re-applied then too.
- The car's on-screen keyboard types into the phone (and fills in the pairing code).
  Not yet tried in the car.
- The car's rotary knob: a highlight on the launcher, scroll wheel in apps, for head
  units that send knob events (the MIB2 Standard doesn't).
- The phone is found with its screen off (Android ignores mDNS then): remembered adb
  port, and a port scan when mDNS stays silent. Only phones currently on the Wi-Fi are
  looked for; adb connections stuck "offline" are dropped.
- Experimental, not yet tried: Bluetooth audio auto-connect (variant
  `s6-audio-home-bt`, `[experiment] start_variant` for a trial with automatic fallback).

### Setup and maintenance
- `scripts/install-sd.sh /dev/sdX`: one command downloads Raspberry Pi OS Lite
  (checksum-verified), writes it and sets up everything. The login (`mlpi`/`mlpi`,
  hostname `mlpi`) is created offline, so first boot never waits at the user wizard.
- Over the USB cable, card stays in the Pi: updates (`scripts/update-pi.sh`) and logs
  (`scripts/collect-logs.sh --pi`).
- Power-cut protection: recordings and state on their own partition, system journal in
  RAM.
- Compatibility list (`docs/compatibility.md`), a GitHub issue template for reports, and
  `docs/how-it-works.md`.

### Fixed
- Media keys reached no app (they went to the virtual display); now sent to the app
  that is playing.
- The status bar could stop updating (a poll part without output discarded the whole
  result).
- The pairing page vanished mid-typing when the phone connected anyway; it now says that
  no pairing was needed.

## 1.0.0 — 2026-10-01

First release that works end to end in a car: a VW Polo's MIB2 Standard head unit
(`VW-Mibstd2`) shows a Samsung Galaxy A56's apps (Google Maps, Spotify, …) through a
Raspberry Pi Zero 2 W, with touch and a smooth picture.

**MirrorLink server (the Pi as the "phone")**
- USB CDC-NCM gadget, own DHCP server, SSDP, UPnP/SOAP (TmApplicationServer,
  TmClientProfile, eventing), MirrorLink VNC with context information, DAP stub.
- Protocol variants rotated per connection attempt until the car connects; the winner
  for the VW MIB2 is `s6-audio-home` (app list shaped like a Galaxy S6's).
- Status screen with touch echo, LED progress codes, per-boot session recording
  (events, journal, filtered and size-capped pcap), automatic pruning of old sessions.

**Phone mode**
- Pi Wi-Fi hotspot; the phone connects over Wireless debugging (adb), paired once from
  the laptop with `mlpi pair-phone`.
- scrcpy 4.1 server on an 800×480 virtual display, H.264 decoded on the Pi with
  libavcodec/libswscale via ctypes (portrait apps pillarboxed directly by libswscale).
- The Pi's own launcher: big tiles for favourite apps, all-apps pages, Home button
  (position configurable with `home_button`).
- Video kept live: frames that fall more than `max_lag` behind are dropped and a fresh
  keyframe is requested.
- Internet stays on mobile data: the hotspot offers no gateway, and the Pi sets
  Android's "avoid bad Wi-Fi" (`avoid_bad_wifi`).
- Wi-Fi power saving off on the hotspot (it caused multi-second stalls).

**Tools (laptop)**
- `prepare-sd.sh [--phone]` installs everything onto a stock Raspberry Pi OS Lite card;
  `collect-logs.sh` copies the sessions back and builds upload-sized zips.
- `mlpi report`: per-session summary incl. phone video rate and delay, Wi-Fi link,
  undervoltage/throttling, temperature, and whether the session ended cleanly.
- `mlpi simulate-car` (recorded VW handshake), `mlpi car-view` (live window that talks
  to the Pi exactly like the car), `mlpi phone-preview`, `mlpi probe-phone`.
