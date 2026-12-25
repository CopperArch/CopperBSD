# Changelog

The project version lives in `VERSION`. It updates by itself: every change
merged to `main` gets the next patch number from
`.github/workflows/bump-version.yml`, which also adds the change to this file.
A change that edits `VERSION` itself (for a bigger jump) is left as it is.

## 0.1.37 - 2026-12-25
- Dashboard: CPU, GPU and RAM details, new panel sizes; sync project/ from freebsd-media-setup

## 0.1.36 - 2026-12-20
- Sync project/ from freebsd-media-setup: Seerr naming cleanup (#30)

## 0.1.35 - 2026-12-20
- Sync project/ from freebsd-media-setup 72768f5: hourly heal wakes indexers the VPN rotation put into backoff (#29)

## 0.1.34 - 2026-12-18
- Sync project/ from freebsd-media-setup 7fd08d2: dashboard AI panes fall back to another free model when rate-limited

## 0.1.33 - 2026-12-17
- Sync project/: lock down the dashboard server, quieter heat alarms, jails kept off on purpose (#28)

## 0.1.32 - 2026-12-10
- Sync project/: a sudo/doas typo retried successfully is not a warning

## 0.1.31 - 2026-12-09
- Sync project/: delete replaced CAM copies from Radarr's recycle bin

## 0.1.30 - 2026-12-09
- Sync project/: search for better copies of CAM movies every 3 hours

## 0.1.29 - 2026-12-09
- Sync project/: remove imported files with no English audio, block Russian dub groups

## 0.1.28 - 2026-12-09
- Sync project/: daily routine quick runs wait for the full run; sturdier DuckDNS updates
- Update popup with what's new, Skip and Later; guided setup in project/

## 0.1.27 - 2026-12-04
- Sync project/: security check --accept covers your own account changes (#27)

## 0.1.26 - 2026-12-03
- Dashboard panes: right-click Copy/Paste menu (#26)

## 0.1.25 - 2026-11-26
- Build: install cmake-core instead of cmake (FreeBSD package renamed) (#25)

## 0.1.24 - 2026-11-26
- Sync project/ with freebsd-media-setup #31: replace black Jellyfin posters/episode thumbnails nightly (#24)

## 0.1.23 - 2026-11-20
- Sync project/ with freebsd-media-setup #30: English-dub-only fallback, Radarr language Any (#23)

## 0.1.22 - 2026-11-16
- Sync project/ from freebsd-media-setup ade520f: season ratings on poster badges (#22)

## 0.1.21 - 2026-11-16
- Sync project/ from freebsd-media-setup a3204b1: Jellyfin poster badges (#21)

## 0.1.20 - 2026-11-16
- Sync project/ from freebsd-media-setup 8a506fc: qBittorrent DHT restart + debounced peer alert (#20)

## 0.1.19 - 2026-11-13
- CI: copy the ISO back from the build VM resumably, with retries (#19)

## 0.1.18 - 2026-11-13
- Sync project: media-heal fake-release purge, cam-tag markers, IMAX upgrades; nightly run gets the API keys (#18)

## 0.1.17 - 2026-11-12
- Sync project: Dashboard: AI off now reaches the desktop user's tmux panes (#17)

## 0.1.16 - 2026-11-12
- Sync project: qBittorrent re-login on 403, longer dual-audio fallback timeout (#16)

## 0.1.15 - 2026-11-10
- Sync from upstream: English-dub fallback for foreign-original titles (#15)

## 0.1.14 - 2026-11-10
- Dashboard: "off" really stops the AI pane (#14)

## 0.1.13 - 2026-11-05
- Sync from upstream: nightly intrusion & malware check (#13)

## 0.1.12 - 2026-11-05
- Sync from upstream: qBittorrent peer check, English-only audio, reboot after kernel updates (#12)

## 0.1.11 - 2026-10-14
- Live ISO boots to the installer again; first boot, keyboard, desktops and CI boot test fixed (#11)

## 0.1.10 - 2026-10-14
- Nightly security & firewall check, and right-click paste in terminal panes (#10)

## 0.1.9 - 2026-10-13
- Dashboard: the terminal dock (Claude Code, Ask, system panes), as on Linux (#9)

## 0.1.8 - 2026-10-13
- project/UPSTREAM: point at merged freebsd-media-setup 0.6.8 (#8)

## 0.1.7 - 2026-10-13
- README: say what it does, list the features, add dashboard screenshots (#7)

## 0.1.6 - 2026-10-13
- Dashboard: real-time gauges and 10 s collection (#6)

## 0.1.5 - 2026-10-12
- Media stack proven on FreeBSD 15.1: VPN by default, working kill-switch, clean dashboard (#5)

## 0.1.4 - 2026-10-12
- Resync the media project with freebsd-media-setup 0.6.5 (#4)

## 0.1.3 - 2026-10-12
- Fix the ISO validation step failing on good builds (#3)

## 0.1.2 - 2026-10-12
- Dashboard rebuilt to match the Linux edition; update from GitHub; VPN naming (#2)

## 0.1.1 - 2026-10-12
- Rename state dir to ~/.dbmedia (#1)

## 0.1.0 - 2026-10-09
- First published version: FreeBSD 15.1 live ISO build, native Qt 6 graphical
  installer, five selectable desktops (KDE Plasma, GNOME, XFCE, Niri and
  MangoWC with QuickShell), the CopperArch media server baked in, and a native
  Qt dashboard.
