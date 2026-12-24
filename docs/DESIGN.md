# DESIGN: the RT-AC86U port

The RT-AC86U is out of vendor and Asuswrt-Merlin support, and upstream
OpenWrt carries its SoC family but not this board. This file says how the
port is built so it stays correct, small and upstreamable: the shape
of the work, what it guarantees and the open decisions. Facts carry their
source. What does not work is in [`COMPATIBILITY.md`](./COMPATIBILITY.md);
building, checks and updates are in [`DEVELOPMENT.md`](./DEVELOPMENT.md).

## Principles

- Every change is a patch to the pinned OpenWrt tree, in the place and form
  upstream expects. The series stays in this repository until the port is
  finished (owner, 2026-11-13). Sending a patch upstream then still needs
  its own commit message and a Signed-off-by, which the series does not
  carry.
- Each patch has one job and names where it is meant to land: Linux, the
  `bcm63xx-cfe` repo, or OpenWrt. When upstream takes it, the copy here is
  dropped. The build and the flake check stop on a patch that applies in
  reverse, naming it as merged upstream, so a copy cannot outlive its merge.
  The flake check `openwrt-series-applies` copies the whole OpenWrt source on
  every run; that copy is the cost of the check.
- A fix is generic or it is not made. A board check inside a shared driver is
  a sign the cause is not understood yet.
- No diagnostics, experiments or cosmetics in the series. They are tools for
  finding a cause, not part of the port.
- The bootloader stays untouched. Rescue mode is the way back at every step;
  `asus-rescue probe` proved it on this unit.

## What the port guarantees

Each guarantee names what holds it. The tests in `tests/test_rescue.py` run
in the package build; the tests in `tests/hardware` run against a router.

- An image starts from one pinned OpenWrt commit and this patch series. The
  flake check `openwrt-series-applies` applies the series to the pin, and
  `test_firmware_comes_from_the_pinned_openwrt` compares the running
  router's OpenWrt revision with `flake.lock`.
- A flash goes through the router's own rescue mode over Ethernet:
  `test_discovery_packet_matches_vendor_bytes`,
  `test_write_packet_matches_vendor_bytes` and
  `test_upload_delivers_every_byte_in_order`.
- An image whose SHA256 differs from the one stated is refused before any
  packet is sent: `test_wrong_checksum_sends_nothing`.
- A flash is reported as done only on the router's own success status:
  `test_router_rejection_is_a_failure` and
  `test_missing_flash_result_is_a_failure`.
- A failure is named: `test_router_error_is_named` and
  `test_unexpected_reply_is_reported_not_dropped`.
- A patch upstream has merged leaves the series: `openwrt-series-applies`
  stops on it, and the `merged` case of `openwrt-apply-series-fixtures`
  holds that rule.
- A brcmfmac fix upstream merged after the backports release OpenWrt pins
  is carried as that commit, unchanged, under `patches/brcm/00N-vX.Y-…`,
  ahead of OpenWrt's and our own patches, which are refreshed on top of
  it; our patches are not written around its absence. When OpenWrt moves
  to a backports release that has it, the mac80211 build stops on it as
  already applied, and it leaves.
- The services the image adds change nothing until configured: `pbr` and
  `sqm-scripts` ship switched off, held by
  `test_added_service_ships_switched_off`. `adblock` ships with
  `adb_enabled` off and `https-dns-proxy` with no resolver and its forced
  DNS and canary domains off, held by `test_dns_services_ship_switched_off`;
  the `openwrt-shipped-defaults` check fails when upstream changes either
  default under them. `uhttpd` ships upstream's configuration with
  `redirect_https` on, so a LuCI login never crosses the LAN in clear
  text, held by `test_luci_over_http_redirects_to_https` and the same
  check; a sysupgrade keeps a unit's own `uhttpd` file, so a unit
  installed before this default needs the option set once. `miniupnpd` ships with `enabled` off, held by
  `test_added_service_ships_switched_off`, and `qosify` with its WAN
  interface and device disabled, held by `test_qosify_ships_shaping_nothing`.
  `banip` ships upstream's configuration with `ban_enabled` off, held by
  `test_banip_ships_switched_off`.
- A transmit power set for a radio caps every chain in its firmware:
  `test_configured_transmit_power_caps_every_chain`.
- A router updates itself only to an image whose checksum carries a
  signature from a key it trusts:
  `test_an_update_needs_a_trusted_signature_and_its_checksum`, and the image
  trusts the release key under the name `usign` looks it up by:
  `test_the_image_trusts_the_release_key_under_its_usign_id`. It downloads
  and verifies the newest release from its release source:
  `test_the_router_downloads_and_verifies_the_newest_published_release`. It
  takes the newest release old enough and never an older one than it runs,
  wherever the list puts it:
  `test_the_router_picks_the_newest_release_old_enough_and_newer_than_its_own`
  and `test_the_router_reads_every_page_of_the_release_list`, and its check names the release that falls due next and the day:
  `test_the_check_names_the_release_it_waits_for_and_when_it_is_due`.
  An update that loses what worked before is flashed back and never taken
  again: `test_the_check_watches_what_works_now`,
  `test_the_owners_checks_join_the_watch_and_report_what_fails` and
  `test_an_update_flashes_a_signed_release_and_goes_back_when_it_loses_a_check`.
  Between updates the owner's checks run on a schedule, and one that starts
  or stops failing is logged and handed to the owner's channels once:
  `test_a_check_that_starts_or_stops_failing_reaches_the_owner_once`.
  Each image names the commit it was built from in `/etc/port_release`:
  `test_the_image_names_the_commit_it_was_built_from`. A build from
  uncommitted changes is never taken for the published release of its commit:
  `test_a_build_from_uncommitted_changes_is_not_the_release_of_its_commit`.

## Hardware facts (this unit, stock boot log and dumps, 2026-11-10)

- SoC BCM4906, 2x Cortex-A53 at 1.8 GHz, 512 MiB RAM, CFE 1.0.1.0.
- NAND: Macronix 256 MiB, SLC, 128 KiB blocks, 2 KiB pages, BCH-4.
- Flash map: `cferom`/NVRAM 0x0-0x100000; firmware slots 0x100000-0x6000000
  and 0x6000000-0xbf00000; misc1 0xbf00000 (8 MiB); misc2 (jffs)
  0xc700000 (47 MiB); misc3 0xf600000 (1 MiB); data 0xf700000 (8 MiB); the
  last 1 MiB holds the bad block table. One bad block at 0x2d20000.
- Radios: two 4x4 BCM4366-family chips, 2.4 GHz (device 0x43c4) on PCIe
  core 0 and 5 GHz (0x43c5) on core 1; core 2 has no link. Source: the
  unit's NVRAM `devpath0=pcie/0/1`, `devpath1=pcie/1/1`, `0:devid`,
  `1:devid`, `0:aa2g`, `1:aa5g`.
- Radio calibration: per unit, in the `data` partition (0xf700000), a JFFS2
  starting 3.2 MiB in, file `.kernel_nvram.setting`, NUL-separated
  `key=value`; radio keys carry `0:` and `1:` prefixes. Country E0, regrev
  962.
- Transmit chains and beamforming, read from the radio firmware
  (2026-11-12): 2.4 GHz transmits on three chains (`txchain` 0xb, NVRAM
  `0:sw_txchain_mask=0xb`), 5 GHz on four (0xf), and both have
  beamforming on (`txbf` 1).
- Antenna gain, from FCC ID MSQ-RTACHN00, whose model letter of
  2017-04-13 names the RT-AC86U and RT-AC2900 among identical models:
  1.33 dBi at 2.4 GHz, 1.57 dBi at 5.2 GHz and 1.85 dBi at 5.8 GHz (RF
  exposure report 1720225R-RF-US-Exp). The second-source antennas filed
  in 2019 measure 1.25 to 1.29 dBi at 2.4 GHz and 1.58 to 1.60 dBi at
  5 GHz.
- Uncapped, the firmware targets 16.5 dBm per chain at 2.4 GHz and
  14.5 dBm at 5 GHz (`txpwr_target_max`). A transmit power set through
  nl80211, as `iw dev <ap> set txpower fixed` or LuCI does, caps every
  chain's target at that value: caps of 14 and 10 dBm read back as 14
  and 10 on each chain, and `auto` restores the uncapped targets
  (2026-11-12).
- MAC layout, as offsets from the base MAC at `cferom` 0x106a0 (checked
  against the label): LAN, WAN and 2.4 GHz base+0, 5 GHz base+4.
- RAM does not survive a warm reset: a pattern written to the reserved
  region at 0x17f10000 read back with half its bits flipped after
  `reboot` (test module, 2026-11-10). A crash log has to live in flash.
- The front 2.4 GHz and 5 GHz LEDs hang off GPIO 9 of each radio, not the
  SoC: stock NVRAM `led_2g_gpio` and `led_5g_gpio` are 255 and both radios
  carry `ledbh9=0x7`, so the radio firmware drives them. The firmware
  takes their duty cycle as the `leddc` iovar at runtime (upper half on
  time, lower half off time) and rejects the generic LED ioctls
  (2026-11-12).
- The BCM7038-style watchdog resets the whole SoC: with procd's pings
  stopped the unit rebooted about 25 s later (2026-11-12).
- Before patch 0021, about one boot in five to seven, cold or warm, failed
  inside the first probe of the `brcm-sf2` switch driver, before userspace
  (boot-LED checkpoints and misc3 records, 2026-11-10 to 12). With 0021
  one warm boot in 78 came back more than 110 s after going down
  (2026-11-12), a measure that misses a crash the watchdog recovers
  sooner. Counted by misc3 records instead, 8 of 90 warm resets of image
  49af869, which carries 0021, went through a crashed boot before coming
  up (2026-11-13, 30 each of `reboot`, a stopped watchdog and a
  deliberate panic). Every record shows the same
  synchronous external abort, ESR 0x96000210, and the seven readable ones
  name `bcm_sf2_crossbar_setup+0x10`. That is the read of `REG_CROSSBAR`,
  offset 0xc8 in the switch's `reg` block, and the first access to that
  block after `bcm_sf2_sw_rst()` resets the chip with `EN_CHIP_RST`. The
  kernel panics, and the watchdog brings the unit back. Some records come
  out garbled in flash. Patch 0023 sleeps 20 ms after that reset on the
  BCM4908: with it, 90 warm resets of the same kinds left no crash record,
  while each of the 30 deliberate panics among them left its own
  (2026-11-13). Three cold boots of the shipped image, power pulled for
  10 s, each reset the switch once, started both radios and left no
  crash record (2026-11-14). Without 0021
  but with 0023, 90 warm resets of the same kinds, rotated through idle,
  CPU, network and Wi-Fi load, left no crash record either (2026-11-13 and
  14), so 0023 is what stops the crash; without 0021 the switch is probed
  and reset three times per boot instead of once, which
  `test_switch_is_reset_once_per_boot` refuses, so 0021 stays. The
  shipped image of 2026-11-14, with both patches and radio firmware
  10.10.131.116, came through 45 more such resets with no crash record
  and the switch reset once per boot. A second run of 45 on the same
  driver crashed once, with an oops in brcmfmac's flowring enqueue after
  the firmware refused a flowring at bring-up, which patch 895 fixes;
  45 resets of the image with 895 left no crash record, and every
  `reboot` among them reached the next kernel within 15 s.
- A plain `reboot` took about 50 s from the command to the next kernel,
  against about 6 s for a watchdog reset (2026-11-13). At shutdown procd
  points its stdio at `/dev/ttyS0` instead of `/dev/console` and kills
  the console login; the hangup runs `bcm_uart_shutdown()`, which turns
  the console UART's transmitter off, and every console character then
  waits out the 10 ms timeout in `wait_for_xmitr()` with interrupts off.
  One shutdown traced that way logged NAND command timeouts, squashfs
  read errors and a failed UBI write before a soft lockup panic. Patch
  0024 keeps the console port transmitting: with it a `reboot` reached
  the next kernel 16 s after the command, and five reboots in a row came
  back with no crash record. Of 30 `reboot`s in the reset matrices of
  2026-11-14, 29 went from losing SSH to the next kernel in 7 to 16 s and
  one took 50 s, the old figure, with no crash record; what held that
  shutdown is open.
- Stock CFE RAM stage: `cferam.005`, 361932 bytes, image version HND3221458,
  SHA256 6427360d...4b12. It differs from the GT-AC5300 one in
  `bcm63xx-cfe` (355110 bytes).

## The pieces, where each lives, where it goes

The table covers the pieces carried by patches 0002 to 0006 and
[`openwrt/cferam.nix`](../openwrt/cferam.nix). The whole series is the patch
files in [`openwrt/patches`](../openwrt/patches), applied in file-name order.

| # | Piece | Lands in | Notes |
|---|---|---|---|
| 1 | DT binding `asus,rt-ac86u` | Linux `brcm,bcmbca.yaml` | Required before the DTS. |
| 2 | `bcm4906-asus-rt-ac86u.dts` | Linux `arch/arm64/boot/dts/broadcom/bcmbca` | Written fresh from the stock DTB and the facts above, in upstream style: LED `color`/`function`, MAC as an nvmem cell in `cferom` at 0x106a0. Carried here as a `patches-6.18` patch until merged. |
| 3 | PCIe nodes for BCM4908 | Linux `bcm4908.dtsi` | The driver supports `brcm,bcm4908-pcie` in 6.18; the SoC tree has no controller nodes, so no bcm4908 board has Wi-Fi upstream. Generic: GT-AC5300 and R8000P gain it too. |
| 4 | PCIe and Wi-Fi in the target | OpenWrt `target/linux/bcm4908` | Kernel config with `pcie-brcmstb` built in; `DEVICE_PACKAGES` with `kmod-brcmfmac`, `brcmfmac-firmware-4366c0-pcie`, `wpad-basic-mbedtls`. |
| 5 | Board CFE RAM | `openwrt/bcm63xx-cfe` as `asus,rt-ac86u/cferam.000` | Extracted from the official ASUS 386_52334 image by a pinned, hashed fetch; the backup is the cross-check, not the source. |
| 6 | Device entry | OpenWrt `image/Makefile`, `platform.sh`, `board.d/02_network` | `bcm4908img`, `bcm4908asus`, ASUS product ID and firmware numbers, LAN/WAN ports. |
| 7 | Radio calibration | OpenWrt `base-files/lib/preinit/81_brcmfmac_nvram` | After the overlay mounts and before modules load, the hook mounts `data` read-only and writes the `devpath` and numbered keys, and `dhdhdr=0` for each radio, as the board NVRAM, once; brcmfmac's multi-radio format picks each radio by PCIe domain. A firmware hotplug hook cannot work here: brcmfmac requests the board NVRAM without the user-mode fallback, so procd never sees the request. |

Where the rest of the series would go upstream, and what a submission still
needs, is in [`UPSTREAMING.md`](./UPSTREAMING.md).

## Left out of the reference fork, and why

Read from `5ocworkshop/openwrt` at `rtac86u-25.12.6`; used as a map of the
problems, not as code to copy.

- 403, 404, 405, 406, 408, 410, 426: boot-LED diagnostics and waypoints.
- 412, 424, 874: experiments; 874 showed no difference in the author's own
  tests.
- 872: Wi-Fi LED duty cycle, cosmetic and board-gated in a shared driver.
- 875: replays ASUS iovars at AP start and hard-codes country `CA`; kept as
  evidence of what the 2.4 GHz radio needs, to be solved generically or not
  at all.
- 425: board-gated PCIe "Merlin compatibility" window writes; tried only if
  the plain driver fails, and then fixed in the driver for the SoC.
- procd 910: a generic firmware-loader fix. This port hit the bug, and the
  series carries its own smaller fix for the same fault,
  [`0009-procd-abort-a-firmware-request-that-cannot-be-served.patch`](../openwrt/patches/0009-procd-abort-a-firmware-request-that-cannot-be-served.patch),
  shaped to go to procd on its own.

## Verification ladder

Each step is done and recorded before the next starts.

1. The image builds from the pinned tree with the series applied.
2. `asus-rescue flash` writes it; the router boots and answers SSH.
3. Ethernet: each port's link and its label; LAN and WAN traffic.
4. LEDs, buttons, USB.
5. PCIe links up on cores 0 and 1; both radios probe in brcmfmac.
6. Access point on each band; clients hold association and traffic.
7. `sysupgrade` to a second build.

The Firmware workflow, which runs step 1 on a GitHub runner and publishes
each clean build of `main` as a signed release, is outside the set of
workflows the fleet watch requires to be green, so its failure surfaces only
through the issue its report job opens.

## Decisions (maintainer, 2026-11-10)

- The DTS is written to Linux's standard, binding first, and carried here as
  a kernel patch; OpenWrt references it like every other bcm4908 board.
- Radio calibration is read at boot from the unit's own NVRAM in flash, never
  shipped as a file from one unit.
- The series stays private for now; it is still shaped for upstream, so the
  choice stays open.
- The way back to stock firmware is not exercised: the unit is not meant to
  run the ASUS firmware again, and rescue mode itself is proven by flashing
  OpenWrt through it.
- The old ASUS partitions (`misc1`, `misc2`, `misc3`) may be taken over,
  safely, with the 2026-11-10 flash backup as the copy; `cferom` and
  `data` stay untouched. `misc3` holds the kernel's panic records.

## Decisions (maintainer, 2026-11-12)

- The repository is public. The series stays shaped for upstream, so sending
  it upstream remains open.
- The image carries the kernel modules a router behind another router is
  expected to need, because none can be added after flashing: WireGuard for
  a VPN, cake with `sqm-scripts` against bufferbloat, `pbr` to send chosen
  devices through a tunnel, and the USB-serial drivers common Zigbee and
  Thread dongles use. Building every module and publishing them as a signed
  feed was left out: more build time and a signing key to keep, for modules
  nobody has asked for yet.
- The image also carries `https-dns-proxy` and `adblock` with their LuCI
  pages (2026-11-13). A flash keeps a service's settings but drops what
  `apk` installed, and after one flash `dnsmasq` still forwarded to a
  proxy that was gone, so the router had no DNS, not even to reinstall
  it. Both ship switched off through `openwrt/files`, OpenWrt's custom
  files, so a fresh install changes nothing until configured. Reinstalling
  after every flash and OpenWrt's attended sysupgrade, which builds images
  only for boards OpenWrt itself supports, were left out.
- The image also carries `banip` with its LuCI page (2026-12-11), for its
  `doh` feed: a client that reaches an encrypted DNS server by its address
  needs no DNS lookup, so a DNS block list cannot stop it. The feed blocks
  ports 80 and 443 to those addresses for traffic leaving through the
  devices banIP detects as WAN, which is the VPN tunnel when the default
  route runs through one, and banIP filters nothing the router sends
  itself, so the router's own encrypted DNS keeps working. Measured
  2026-12-11 with banIP 1.9.2-r6 from the feed on a running unit: from a
  LAN client, DoH queries straight to 1.1.1.1 and 8.8.8.8 answered
  before and failed after, and the same 77 of 82 common sites connected
  over HTTPS.
- The image also carries UPnP (`miniupnpd-nftables`) for game consoles,
  `qosify` for traffic priority, LuCI's dashboard and its Material theme
  (2026-11-13). `qosify` needs `kmod-sched-bpf` and `kmod-sched-flower`,
  which only the image can bring, and an eBPF program, which compiles
  with the LLVM nixpkgs puts in the build environment
  (`CONFIG_BPF_TOOLCHAIN_HOST`): a git build has no prebuilt BPF
  toolchain, and building LLVM inside OpenWrt costs hours. `qosify` and
  `sqm-scripts` each attach cake to the WAN, so switching `qosify` on
  means switching `sqm` off.
- The image isolates chosen clients (2026-11-17): a device whose MAC address
  is in the firewall IP set `isolated` may get an address and answer what
  another device starts, and nothing else, so a device that phones home is
  kept local without a Wi-Fi network of its own. The filter sits in a
  bridge table, which `kmod-nft-bridge` brings, because traffic between
  two devices on one network never reaches the routing firewall; frames
  between two stations of one access point pass the bridge too (measured
  2026-11-17: 20 pings between two stations of the 5 GHz access point,
  23 frames out and 22 back through the bridge's forward hook). The table
  filters only frames that can carry IP (IPv4, IPv6, VLAN-tagged) and lets
  every other frame pass, so ARP and the Wi-Fi key handshake (EAPOL) keep
  working: a list of the frames to let through misses one, and a station
  whose key handshake is dropped falls off Wi-Fi at its next rekey. Wi-Fi
  client isolation was left out: it isolates every client of a network,
  not a chosen one. `kmod-veth` is in the image so the hardware test can
  put two clients on the bridge.
- A router updates itself from this repository's releases (2026-11-24)
  until the board is in OpenWrt, where `owut` and the attended sysupgrade
  server can serve it; that server builds only for boards OpenWrt supports.
  `port-update` uses only OpenWrt's own parts: the sysupgrade image, `usign`
  for the signature, `sysupgrade` to flash. The workflow signs every build of
  `main` with a key kept as a repository secret, as OpenWrt's build servers
  sign its releases, so GitHub and the router are all an update needs. A
  maintainer signing each release after the hardware suite was left out: it
  needs a second machine on every release. What the suite would catch, the
  router checks on itself: before flashing it notes what works and after the
  update it waits for all of it, because a fixed list of checks would miss
  what one setup has and another lacks. The owner adds checks of their own as
  executable files on the router, held to the same before and after rule, so
  a VPN that was already down that night does not undo an update. The two flash slots give no way
  back: a UBI sysupgrade always writes `firmware` and leaves `backup` alone,
  and the CFE ROM offers the other image only on its serial console (its
  menu: "i - followed by 0 to boot to a previous fs image"; no source found
  for an automatic fallback, 2026-11-24). So the router keeps the image it
  ran on its overlay through the sysupgrade keep list, fetching the release
  it runs before its first update, and refuses an update without one; an
  image that does not boot at all needs rescue mode. It takes the newest
  release a few days old rather than the latest, which a daily build keeps
  younger than any delay. GitHub documents no order for its release list
  and serves it 30 to a page by default (REST docs, 2026-11-25); on
  2026-11-25 it listed four releases by tag name, the newest last. So the
  router orders the releases by publish date and reads every page. It ships off, every setting lives on the router,
  and it leaves once `owut` serves this board.
