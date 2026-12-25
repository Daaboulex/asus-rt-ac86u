# Compatibility: what was tried, and the evidence

## The unit

The port is tested on one unit. Its label shows no hardware revision. NVRAM
reports `boardrev` 0x1102; how that maps to the R1.5 the reference fork was
tested on is unknown, so every hardware claim is checked on this unit. No
second unit and no other revision has been tried.

What was read from the unit, with the dates, is under "Hardware facts" in
[`DESIGN.md`](./DESIGN.md).

## Known limits

Each limit names its evidence. Where nothing in this repository measures it,
the line says so.

- The radios run Broadcom's closed firmware under the open `brcmfmac` driver;
  no open firmware exists for them. The image carries `kmod-brcmfmac` and
  `brcmfmac-firmware-4366c0-pcie-rt-ac86u`,
  `test_both_radios_start_their_firmware` checks that both start, and
  `test_radios_run_the_board_firmware_package` that they run that package.
- The radios do not run on a country's limits, the EU's included. Both
  radios' firmware runs Broadcom's worldwide locale `XT` and ignores the
  country `E0` and revision `962` in the unit's NVRAM. `brcmfmac` passes a
  configured country to the firmware only through a `brcm,ccode-map`, which
  this board does not have, and linux-firmware ships no CLM file for the
  4366c. A transmit power of 9 dBm on each radio
  (`uci set wireless.radio0.txpower=9`, the same for `radio1`) keeps the
  radios within the EU limits: 19.9 dBm EIRP at 2.4 GHz and 22.6 dBm on
  channels 36 to 48, counting the beamforming gain of three and four
  chains and the antenna
  gain under "Hardware facts" in [`DESIGN.md`](./DESIGN.md). On 2026-11-12
  the cap read back as 9 dBm on every chain of both radios through the
  firmware's `txpwr_target_max`. The image ships `iw-full` for that
  reading, and `test_configured_transmit_power_caps_every_chain` fails
  when any chain's target exceeds the configured transmit power. On
  2026-11-13 that test found both radios uncapped after a fresh boot:
  OpenWrt sets the power before it brings the interface up, and
  `brcmfmac` refused it there with `-EIO`, logged as `command failed: I/O
  error (-5)`, so the cap had only held after a Wi-Fi restart. Patch
  `884-wifi-brcmfmac-apply-a-transmit-power-set-before-bring-up` keeps the
  request and sends it to the firmware when the interface comes up. With
  it, the test passed after a fresh boot on 2026-11-13, every chain of
  both radios read 9 dBm, and the boot log held no such error.
- linux-firmware's 4366c0 build, 10.28.2, offers WPA2 with
  optional protected management frames, not WPA3: it has no SAE and no
  path for SAE frames, and in Linux 6.18 `brcmfmac` gives an access point
  SAE only through firmware offload (`idauth` and `sae`), which no 4366c0
  firmware has. ASUS's own firmware does not offer WPA3 on this model
  either; its radio firmware 10.10.122.20 lacks the `sae` tag. Asked for
  WPA2/WPA3 mixed on 10.28.2, the wifi scripts refuse the network with
  `AKM_NOT_SUPPORTED` (patches 0027 to 0029).
- WPA3-Personal works with firmware 10.10.131.116 (r811008, 2024), the
  newest published 4366c0 access point build: a search of the public GPL
  trees on 2026-11-14 found none later. It comes from Zyxel's DX5401-B0 GPL
  release (`rootfs/etc/wlan/dhd/4366c0/rtecdc.bin`), which only a mirror
  publishes. The image ships it as package
  `brcmfmac-firmware-4366c0-pcie-rt-ac86u`, fetched from that mirror at a
  pinned commit by its SHA-256 and installed under the board-specific name
  brcmfmac loads first, so other 4366 boards keep linux-firmware's 10.28.2.
  The firmware hands each received SAE Authentication frame to the host as
  a `WLC_E_AUTH` event and sends the host's reply through
  `WLC_SCB_AUTHENTICATE`; brcmfmac patch 886 routes both to and from
  hostapd, which runs SAE itself. It then holds the station's Association
  Request as a `WLC_E_ASSOC` event until the host answers through
  `WLC_SCB_ASSOCIATE`, which patch 894 does; without it the client's
  association times out and the firmware drops the station. In its host TX
  header mode, below, the firmware also sets the host-assisted LLC/SNAP
  flag, and without patch 887 every frame it sent, EAPOL included, left
  with a broken header; with the mode off the flag stays clear. Patch 889 puts
  the RSNXE hostapd builds into the beacons through the firmware's `rsnxe`
  iovar, so with OpenWrt's default `sae_pwe` of 2 the beacons announce
  hash-to-element. On 2026-11-14 a Linux client with wpa_supplicant
  joined all four networks, two on each band, with SAE
  (`auth_alg=sae`, MFP on), before and after a `wifi down` and `wifi up`;
  a client scan read element 244 with the H2E bit in all four beacons, and
  hostapd logged hash-to-element commits on both main networks. A WPA2
  client joined the same mixed networks. Restarting one access point used
  to stop the beacons of the other on the same radio, so a `wifi reload`
  that changed a setting hid a network while hostapd reported it enabled;
  patch 892 brings them back. The earlier build 10.10.131.81 (r796181,
  2021, asuswrt-merlin.ng `impl69`) answers the association itself but has
  no `rsnxe` iovar, so its beacons cannot announce hash-to-element, and a
  client that supports it is refused for not using it unless `sae_pwe` is
  0. Beacon protection (BIGTK) and Transition Disable are in no 4366c0
  firmware found.
- Firmware 10.10.131.116 as published sends 5 GHz beacons at its largest
  power backoff. The routine that sets the backoff of beacons and probe
  responses keeps the frame at least 10 dB under the transmit power cap;
  when the cap leaves less than that, as the EU cap of 9 dBm does, the
  difference goes negative in an unsigned byte, wraps, and is clamped to
  the largest backoff. On 2026-11-14 a monitor-mode capture on channel 36,
  reading the radiotap signal of every frame, found the 5 GHz beacons at -79
  to -82 dBm while data from the same access point read -59 dBm and probe
  responses wandered from -54 to -80 dBm; a client's idle signal, which
  follows the beacons, read -78 dBm. Clients judge a band by its beacons,
  so they kept to 2.4 GHz. No runtime setting reaches the backoff:
  `bcn_rotate`, `force_bcn_rspec`, `bcnprs_txpwr_offset` and `min_txpower`
  left the beacons where they were, and the firmware refuses a country
  change. The firmware package changes that one instruction, at offset
  0x3a554 of the file, to set the backoff to 0, so these frames go out at
  the cap; the same capture then read beacons and probe responses at -45.5
  dBm and the client's idle signal at -44 dBm, 10 dB under the 2.4 GHz
  beacons at that spot. 10.10.131.81 sent equally weak 5 GHz beacons; its
  code was not examined. 10.28.2 and 10.10.131.81 offer the identical
  channel and power table, 42 entries.
- Firmware 10.10.131.116 runs both radios in Broadcom's host TX header
  mode unless the board NVRAM says otherwise: it reads `dhdhdr`, `htxhdr`
  and `amsdufrag` and takes 1 for each that is absent, and logs the result
  on its console as `hnd_init: mutxmax -1 dhdhdr 1 htxhdr 1 amsdufrag 1`.
  Broadcom's own host driver hands the firmware a 768 KiB host buffer for
  that mode (`BCM_DHDHDR`, 3072 transmit headers of 256 bytes, in DHD's
  `dhd_msgbuf.c`); brcmfmac hands it an 8-byte scratch buffer. In the mode
  the 2.4 GHz radio fails under load. On 2026-11-14 a 157 MB download from
  the router to a client linked at 144 Mbit/s took 20 s at 7.8 MB/s while
  the radio's console logged `PHYTX error` and 19 d11 PSM watchdog resets;
  after one of them the radio sent that client nothing for 2.5 minutes,
  until the client left and rejoined. With `dhdhdr=0` for each radio, which
  the board NVRAM hook writes, the console reads `dhdhdr 0 htxhdr 0
  amsdufrag 0`, the shared flags lose bit 21, and on 2026-11-14 three runs
  of the same download logged no watchdog at 11.0 to 11.8 MB/s and two on
  5 GHz none at 45 to 46 MB/s. Which part of the mode fails, the transmit
  headers kept in host memory or the payload fetched from it, is open.
  10.28.2 has no such mode, and the router's log stream from 2026-11-10 to
  13 on it holds no watchdog. brcmfmac's multi-radio NVRAM format passes a
  radio only the keys numbered for it, so a key without a number never
  reaches the firmware. With the mode off the 2.4 GHz radio runs
  `vht_features` 7, the value patch 880 leaves, again: on 2026-11-14 two
  downloads of 157 MB to a client linked at 144 Mbit/s and the next 35
  minutes of use logged no watchdog, no transmit stall and no crash record.
- Protected management frames (802.11w) work, optional, on every network.
  The firmware builds the RSN element of beacons and probe responses
  itself from what brcmfmac passes, hostapd sends its own in message 3 of
  the 4-way handshake, and a client aborts with reason 17 when the two
  differ by a byte, which clients report as a wrong password. A handshake
  trace on 2026-11-13 showed two differences. hostapd left out the
  BIP-CMAC-128 management cipher field the firmware always writes, which
  hostapd patch
  `056-AP-write-the-default-management-group-cipher-when-the-driver-does-AP-MLME`
  now writes for drivers that do the AP MLME themselves. Given PSK and
  PSK-SHA256 with PMF, the firmware advertises
  only PSK-SHA256, so brcmfmac patch
  `885-wifi-brcmfmac-report-the-AKM-suites-an-access-point-offers`
  declares the AKMs the firmware advertises as given and the wifi scripts
  offer WPA-PSK alone. A Linux client then joined with `MFP:yes`, and with
  its own PMF off with `MFP:no`. Firmware 10.10.131.81 sometimes refuses
  the `bip` iovar with `BCME_NOTUP` when a radio comes back from a
  power-saving stop, which failed the radio's start until patch 891; it
  beacons BIP-CMAC-128 either way, and on 2026-11-13 sixteen disable and
  enable cycles kept all four networks up with BIP-CMAC-128 in their
  beacons.
- Each access point takes an address the scripts derive from the radio's
  own one, and a rebuild that re-adds only one of a radio's networks can
  hand the networks each other's addresses. A bridge address must lie
  outside that range, or a network on one bridge can carry the other
  bridge's address. Setting `macaddr` on an access point does not help.
  The radio's own address is held by the driver's default interface, so
  netifd refuses it as "in use". Each bring-up of a second network used
  to leave a firmware bsscfg behind: the firmware refuses every
  `interface_create` version, and brcmfmac's query for the version it
  takes created a bsscfg as a side effect. After a few `wifi down` and
  `wifi up` the firmware ran out, refused addresses
  (`Setting cur_etheraddr failed, -52`), beaconed from stale ones and
  dropped a radio. Since patch 890 a radio holds one bsscfg per access
  point: on 2026-11-13 six restarts kept both radios at bsscfgs 0 and 2,
  all four networks on their own addresses, and unloading the driver no
  longer oopses.
- A radar (DFS) channel cannot carry an access point. `brcmfmac` announces
  DFS offload but never reports the channel availability check starting or
  finishing, so hostapd cannot finish starting the access point. On
  2026-11-13, in two runs on channel 52, hostapd did not reach that check:
  its neighbour scan (`HT_SCAN`) was still running after 90 s, while on
  channel 36 it ends within 3 s.
  In Linux 6.18.62, `brcmfmac` sets `NL80211_EXT_FEATURE_DFS_OFFLOAD`
  whenever the firmware has 802.11h, calls neither `cfg80211_cac_event`
  nor `cfg80211_radar_event`, and leaves the firmware's `DFS_AP_STOP` and
  `DFS_AP_RESUME` events unhandled. Marking the check done in hostapd
  instead would transmit on a radar channel without proof of the check.
  `test_access_point_starts_on_a_radar_channel` is expected to fail, and
  fails the suite the day it passes.
- Routing runs on the CPU: OpenWrt has no hardware NAT offload for this SoC.
  No test in this repository measures throughput.
- A device that moves from behind a switch port to the router's Wi-Fi
  stays unreachable through that port for minutes. The `b53` and
  `bcm_sf2` drivers do not set `assisted_learning_on_cpu_port` (Linux
  6.18.60, and mainline in 2026-11), so the switch chip never learns that
  a Wi-Fi client sits behind the CPU and keeps the port it last saw the
  client on. On 2026-11-13, with LAN1 cabled into the upstream router's
  network and the router's own DHCP off, a client moved from that
  network's Wi-Fi to this router's got no DHCP answer for about ten
  minutes: the upstream offer came in on LAN1, `bridge fdb show` still
  listed the client on LAN1 as `self`, and the offer never reached the
  CPU. A LAN port bridged into another network invites this; a router
  that serves its own DHCP meets it only when a device moves from one of
  its LAN ports to its Wi-Fi.
- USB 3 storage reads slowly: an NVMe drive in an RTL9210 enclosure,
  linked at 5 Gbit/s under `uas`, read 35 to 44 MB/s with `dd` from the
  start of the drive, direct or cached, with the busy core waiting on
  I/O, not computing (2026-11-12 and 13). Deeper into the drive, `dd
  iflag=direct` reached 73 MB/s with 512 KiB requests and 78 MB/s with
  4 MiB, and a 4 KiB request took 0.17 ms. ASUS's firmware was reviewed
  at about 104 MB/s of USB 3 reads on this model. Under `usb-storage`
  instead of `uas` the enclosure failed `Read Capacity`. The cause is not
  known; the same drive has not been read on another host.
- A change rolled back by `uci apply` is restored in RAM first and reaches
  flash with the kernel's write-back, up to about 35 s later
  (`dirty_expire_centisecs` 3000, `dirty_writeback_centisecs` 500). On
  2026-11-12 a deliberate panic 31 s after a rollback brought the rejected
  firewall rule back at the next boot.
- The CPU temperature comes from the CPU cluster's thermal throttle
  unit: the low 10 bits of `therm_throttle_temp`, register 0x810621a0, at
  0x1a0 in the BIU control block of the URB block at 0x81060000
  (Broadcom's `4908_map_part.h`). On 2026-11-13 the whole register read
  0x800002BE to 0x800002C0 in 40 samples: bits 10 to 30 zero and bit 31
  set, a bit no Broadcom source names, and the unit's interrupt and
  threshold registers after it read zero. The BCM2711 sensor's valid
  bits 10 and 16 are zero here, so its driver does not fit. The vendor's
  GPL thermal driver reads the low 10 bits as (4133500 - 4906 * raw) / 10
  millidegrees, and patch
  `815-thermal-broadcom-add-a-bcm4908-thermal-sensor-driver` reports it
  the same way, as the thermal zone `cpu-thermal`, also shown in hwmon as
  `cpu_thermal`, which LuCI's dashboard files under CPU. On 2026-11-13 it
  read 66.0 C idle, 69.4 C after 10 s and 71.4 C after 60 s on both
  cores, and 66.0 C again a minute later
  (`test_cpu_temperature_rises_under_load`). The radios report no
  temperature.
- A crash log cannot live in RAM, because the unit's RAM does not survive a
  reset; the measurement is under "Hardware facts" in
  [`DESIGN.md`](./DESIGN.md). The kernel keeps its panic records in flash, on
  the vendor partition `misc3`: `test_panic_records_go_to_misc3` and
  `test_a_panic_reboots_and_leaves_a_record`. `misc3` holds 16 records of
  64 KiB, and a panic can only write into an empty one, because nothing
  can be erased during a panic (`mtdpstore.c`); a record's space comes
  back only when its file is deleted from `/sys/fs/pstore`. Nothing on
  the router deletes them yet, so after 16 panics a new one leaves no
  record. On 2026-11-13 the store was full and lost a panic; the 15 old
  records were copied off and deleted.
- A kernel module cannot be added after flashing. OpenWrt's package feed
  builds its modules against its own kernel build, and `apk` hides every one
  of them on this image: on 2026-11-12 the image's kernel package was
  `6.18.60~b63c2fab` and the feed's `6.18.60~868fdef7`, and
  `apk add --simulate kmod-wireguard` answered "no such package", while
  `iperf3`, which has no kernel module, installed. The image therefore
  carries WireGuard, the cake shaper with `sqm-scripts`, `qosify` with its
  `sched-bpf` and `sched-flower` modules, `pbr`, `iperf3` and the
  USB-serial drivers `cp210x`, `ch341` and `cdc-acm`, held by
  `tests/hardware/test_modules.py`.
- A firmware update keeps a service's settings but drops a package added
  with `apk`. On 2026-11-13 a flash kept `https-dns-proxy`'s and
  `adblock`'s settings and removed both packages: `dnsmasq` still
  forwarded only to the proxy's port, the router had no DNS, and `apk`
  could not fetch the packages back until the forwarding was undone by
  hand. The image therefore carries both, switched off until configured
  (`test_dns_services_ship_switched_off`).
- `https-dns-proxy`'s forced DNS can come up rejecting queries instead of
  redirecting them. The proxy decides once, as it starts, from whether
  anything listens on port 53. With `adblock`'s lists loaded, `dnsmasq`
  took about 7 s to listen again after a restart. On 2026-11-13 the proxy
  restarted inside that gap, and a device asking 1.1.1.1 directly got no
  answer at all. A `redirect` in `/etc/config/firewall` (`src_dport 53`,
  `target DNAT`, `family any`) and a `rule` rejecting port 853, with the
  proxy's `force_dns` off, intercept the same queries with nothing decided
  at start.
- `adblock`'s list reload is what limits memory on this model: on top of a
  large feed set, one more large feed left 41 MB available at the reload's
  low point, and a medium one about 120 MB.
- The router has no clock battery, so its clock is wrong until it is set
  after boot. A WireGuard peer ignores a handshake older than the last one it
  accepted, so a tunnel comes up only after that.
- Rescue mode answers at 192.168.1.1 on a LAN port only, directly, through a
  switch, or over Wi-Fi bridged to it. It serves no web page.
  `asus-rescue probe` found it this way on the unit.

## Measured on the unit

Each figure names how it was taken, on 2026-11-12 and 13, with both
radios capped at 9 dBm per chain.

- Wi-Fi link to a client, from `iw dev <ap> station dump`: 975 to
  1083 Mbit/s on 5 GHz at 80 MHz with -44 to -49 dBm of signal, and 520 to
  650 Mbit/s at -67 to -69 dBm through an outside wall; 192 Mbit/s on
  2.4 GHz at 20 MHz close by, carrying about 100 Mbit/s of TCP. Close to
  the router the internet line, not the Wi-Fi, set the speed.
- Automatic channel selection works: with `channel` set to `auto` and
  `channels` to `1 6 11`, hostapd's ACS reads each channel's busy time
  and its own background noise from the firmware, as
  `iw dev <ap> survey dump` shows them. Four full Wi-Fi restarts on
  2026-11-13 all picked channel 6; between them the survey put channels
  1 and 11 at 56 to 81 % busy and the channel in use at 100 %. The
  channels outside `channels` kept their first reading across the four
  restarts. A channel's noise moves by up to 20 dB between scans and
  hostapd weighs it exponentially, so a low reading can still win the
  choice for a busy channel. The survey has no record for channels 12
  and 13, which ACS then skips. Firmware 10.10.131.81 answers
  `chanim_stats` with version 3 and the same 36-byte record per channel;
  patch 882 reads it, and ACS there picked channels 6 and 11 on
  2026-11-13.
- Station statistics on firmware 10.10.131.81: its `sta_info` is version
  8, 352 bytes, and the firmware leaves out signal, rates and counters
  when the host's buffer is smaller. With patch 888 a client on 5 GHz
  showed -48 dBm over four chains and 866.6 Mbit/s both ways in
  `iw dev <ap> station dump` on 2026-11-13.
- Upload lag behind an upstream modem: two parallel `curl` uploads from the
  router saturating the line raised the ping to 1.1.1.1 from about 15 ms
  to 5 s on average and 14 s at worst. Cake from `sqm-scripts` on `wan`,
  shaping the upload at about 90 % of the measured line rate with
  `linklayer ethernet` and `overhead 34`, held it at 15 to 16 ms, 28 ms at
  worst, for about 12 % less upload throughput. A saturating download
  raised the ping by about 13 ms unshaped, so the download is left
  unshaped. Routed through the router's NAT from a client on its 5 GHz,
  a saturating upload kept the ping at 16.7 ms on average against 16.9 ms
  idle, so the shaping holds for forwarded traffic too. `qosify` in place
  of `sqm-scripts`, at the same rate with `overhead_type manual`,
  `overhead 34`, `noatm` and `diffserv4`, held a wired client at 14.8 to
  16.1 ms on average under a saturating upload across three runs on
  2026-11-13, against 15.0 ms for `sqm-scripts` the same hour, while
  sorting traffic into four priority tins.
- Wi-Fi to the router itself, from a client on 5 GHz at -45 dBm with an
  866 Mbit/s link, `iperf3 -P 4` against `iperf3 -s` on the router: 644
  Mbit/s from the client and 544 Mbit/s to it, with both cores about 60 %
  busy. Moving the 5 GHz radio's interrupt to core 1
  (`/proc/irq/23/smp_affinity` 2) dropped the upload to 477 Mbit/s with
  core 1 at 96 %. Both were measured on the radios' legacy INTx line;
  they now take MSI vectors, which the PCIe controller's MSI domain
  gives no affinity.
- Routing load: 164 to 200 Mbit/s of download through NAT from that
  client kept the router about 30 % busy, and software flow offload
  (`flow_offloading` 1) changed neither the rate nor the load, so it
  stays off. No wired client has measured routing above the internet
  line yet.
- Routing and DNS through the router from a Wi-Fi 7 client on 5 GHz at
  -46 dBm with a 780 Mbit/s link, its Wi-Fi power save off (2026-11-13):
  a 100 MB download through NAT ran at the internet line's full rate, as
  on a cable that bypasses the router, and a ping to 1.1.1.1 averaged
  16.7 ms against 15.6 ms on that cable. With the client's power save
  on, the same ping averaged 44 ms. `iperf3 -P 4` against the router
  reached 409 Mbit/s from the client and 581 Mbit/s to it.
- WireGuard on the two cores, with both ends of the tunnel on the router
  (2026-11-13): two `wireguard` interfaces made in the main namespace,
  so their UDP sockets stay there on loopback, were moved into two
  network namespaces, and `iperf3` ran between those for 15 s. One TCP
  stream carried 589 Mbit/s and two carried 559 Mbit/s, with both cores
  near 100 %. Each packet is encrypted and decrypted on the same router
  here, so a tunnel with one end on it has more headroom. Cake on the
  sending side cut two streams to 367 Mbit/s when set to 2 Gbit/s, and
  held them at 193 Mbit/s when set to 200 Mbit/s.

## The ways back in

Three of the four ways back in the README are held by tests in
`tests/hardware/test_recovery.py`:
`test_unconfirmed_change_rolls_back_by_itself`,
`test_failsafe_boots_without_the_settings` and
`test_factory_reset_clears_settings_and_backup_restores_them`. The fourth,
rescue mode, has no test of its own; OpenWrt was first put on the unit
through it. Going back to the ASUS firmware through rescue mode has not been
tried.

`test_sysupgrade_keeps_settings` flashes the image named in `ROUTER_IMAGE`
with `sysupgrade` and checks that a setting written before it is still there
after the reboot.
