# Changelog

All notable changes to this project are recorded here, following
[Keep a Changelog](https://keepachangelog.com/) and
[Semantic Versioning](https://semver.org/).

## [Unreleased]

Current version: 0.1.0, not yet tagged. An OpenWrt port for the ASUS RT-AC86U,
also sold as the RT-AC2900, and `asus-rescue`, the Linux tool that flashes it.

### Added

- `asus-rescue probe` finds a router in rescue mode without writing to it.
- `asus-rescue flash` uploads an image through rescue mode. It refuses an
  image whose SHA256 differs from the one stated, before it sends a packet,
  and reports success only when the router does. `--dry-run` shows the plan.
- `port-update watch` runs the owner's checks every 15 minutes, also with
  updates off. A check that starts or stops failing is logged once and handed
  to every script in `/etc/port-update/channels/`.
- A patch series that adds the RT-AC86U to OpenWrt main, and `openwrt-build`,
  which builds the image from the OpenWrt, `packages` and `luci` commits
  pinned in `flake.lock`.
- A check that the series applies to the pinned OpenWrt tree and that its
  kernel patches sit under the kernel version the board's target builds.
- `hardware-test`, which checks a running router over SSH.
- A Firmware workflow that builds the image on a GitHub runner, keeps it with
  its checksums as an artifact, and opens an issue when the build fails.
- The image carries WireGuard, the cake shaper with `sqm-scripts`, `pbr`,
  `iperf3` and the USB-serial drivers `cp210x`, `ch341` and `cdc-acm`, since
  no kernel module can be installed from OpenWrt's feed afterwards.
- `iw-full` replaces `iw`, so the radio firmware's power targets can be
  read, and a hardware test checks that a configured transmit power caps
  every chain.
- The image carries banIP and its LuCI page, switched off until configured.
  Its `doh` feed stops devices reaching encrypted DNS servers by address,
  which ad blocking by name cannot.
- A device whose MAC address is in the firewall IP set `isolated` gets an
  address and answers what other devices start, and reaches nothing: no
  internet, no DNS, no router, no other device. A hardware test checks it
  with two clients on the bridge.
- `port-update` updates a router from this repository's releases, off until
  switched on: to the newest release a few days old, signed with the release
  key the image trusts, in a quiet night window. It keeps the image it ran,
  notes what works before the update, with any checks the owner adds as files
  on the router, and flashes the old image back when the update loses any of
  it. The Firmware workflow signs every build of `main` and publishes it as
  a release. Each image names its commit in `/etc/port_release`.
  `port-update check` names the release a router waits for and the day it
  falls due.
- The README installs from a signed release as well as from a build of your
  own, says which key a router trusts, and how a fork publishes its own
  releases.

### Changed

- The series no longer raises the `PKG_RELEASE` of OpenWrt's packages, so an
  upstream bump no longer breaks the patches after it. The image follows
  OpenWrt main past the removal of `brcmsmac`.

### Fixed

- A router takes a newer release wherever GitHub lists it. `port-update`
  read the release list as newest first and stopped at the release it runs,
  so a newer release listed below that one, or on a later page, was never
  taken. It now orders the releases by their publish date and reads every
  page of the list.
- `openwrt-build` copies every file of the pinned trees that changed, also
  one whose size stayed the same. Every file in the Nix store carries the
  same time, so a rebuild after the pins moved kept such a file stale and
  could mix the old and the new tree.
- A router downloads releases from GitHub. uclient looked for the end of
  each header line inside a 4096 byte read buffer, and GitHub's download
  redirect carries a 4203 byte line, so every release download timed out.
  uclient now reads header lines up to 16 KiB, with OpenWrt's own fix.
- uclient follows a redirect to a relative address on 64-bit targets. It
  passed its lengths to `calloc_a()` as `int`, which leaves stale upper bits
  there, so the allocation asked for about 508 GiB and the redirect ended
  with HTTP error 302.
- A router built from uncommitted changes no longer takes itself for the
  published release of the same commit. `port-update` read such a build as
  that release, so it would have kept the published image as its way back,
  an image the router never ran. Such a build now has no published release,
  so it updates only once it holds an image of its own to go back to.
- An update that leaves nothing working at all is flashed back. `port-update`
  compared what worked before and after with BusyBox `grep -f`, which takes
  an empty list for a match of every line, so an update after which nothing
  was up read as one that lost nothing.
