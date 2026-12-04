# Changelog

This project does NOT follow semantic versioning. The version increases as
follows:

1. Major version updates are breaking updates to the build infrastructure.
   These should be very rare.
2. Minor version updates are made for every major Buildroot release. This
   may also include Erlang/OTP and Linux kernel updates. These are made four
   times a year shortly after the Buildroot releases.
3. Patch version updates are made for Buildroot minor releases, Erlang/OTP
   releases, and Linux kernel updates. They're also made to fix bugs and add
   features to the build infrastructure.

## v0.1.19

The M.2 E-key slot, for a Wi-Fi/Bluetooth card, is off. ImpalaOS units have
no card there, so every boot logged errors from the slot's PCIe lane
("rk-pcie fe170000.pcie: PCIe Link Fail", "failed to initialize host") and
from the card's Bluetooth ("Bluetooth: hci0: … tx timeout", "BCM: failed to
write update baudrate", "BCM: Reset failed").

* `pcie2x1l0` (`fe170000`) and `uart6` are disabled in the board's device
  tree (linux/0005). The slot's 3.3 V supply stays on.
* A Wi-Fi/Bluetooth card in the slot no longer works. The onboard 2.5GbE
  (`pcie2x1l2`), the NVMe slot (`pcie3x4`) and the USB ports are not involved.
* Only the device tree changes. The kernel configuration is the same as
  v0.1.18's.

## v0.1.18

The Nerves build base's security and bug fix release, for the dnsmasq fix:
dnsmasq 2.92rel2 has CVE-2026-2291, a heap overwrite with long domain names.
On this system dnsmasq answers DNS and DHCP for every ward device. No
configuration change: every option in `nerves_defconfig` resolves as before.

* `nerves_system_br` 1.34.4 -> 1.34.5
  ([release notes](https://github.com/nerves-project/nerves_system_br/blob/v1.34.5/CHANGELOG.md)):
  Buildroot 2026.05.2 -> 2026.05.3, fwup 1.16.0 -> 1.17.0.
* Packages on this system that change with it:
  * dnsmasq 2.92rel2 -> 2.93 (CVE-2026-2291). The nftset patch
    (`patches/buildroot/0001`) still applies.
  * OpenSSL 3.6.3 -> 3.6.4
  * wireless-regdb 2026.05.30 -> 2026.09.03
* Unchanged: the toolchain (GCC 13.2), Erlang/OTP 28.5.0.6, chrony 4.8,
  nftables, and the kernel source (Radxa `linux-6.1-stan-rkr4.1`, 6.1.84).

## v0.1.17

USB-C power delivery is off again. The board takes 5 V from its power supply,
as it did up to v0.1.14. Since v0.1.15 started the USB 3 controllers, the
kernel's driver for the USB-C power controller (FUSB302, i2c4 address 0x22)
could bind, and the kernel negotiated USB PD with the supply (20 V on the
bench). Mainline Linux keeps this controller off on the ROCK 5B for a reason:
the kernel starts PD seconds after power-up, too late for some supplies, which
answer with a hard reset that cuts power to the whole board. Nobody knows yet
which supplies the field units use, so the board goes back to what the fleet
ran on.

* The FUSB302 node is disabled in the board's device tree (linux/0004).
* The USB-C port has no data role switching (OTG) and no DisplayPort alt mode.
  It stays the power input. The four USB-A ports are unchanged from v0.1.16.
* Only the device tree changes. The kernel configuration is the same as
  v0.1.16's.

## v0.1.16

Both blue USB-A ports run at USB 2.0. With USB 3 on (v0.1.15), a USB 3 device
plugged in at power-up was often never seen until it was replugged (USB
Ethernet adapter and USB 3 stick, both blue ports, 4 of 5 cold boots on the
bench), and a USB 3 device in the lower blue port looped on "Cannot enable.
Maybe the USB cable is bad?". USB 2.0 devices (the 4G modem, the UPS's RS485
adapter, keyboards) were not affected.

* Lower blue (`usbdrd3_1`, `fc400000`): `maximum-speed = "high-speed"` on the
  controller and on `usbdp_phy1` (linux/0003).
* Upper blue (`usbhost3_0`, `fcd00000`, its SuperSpeed lanes only): disabled;
  the port runs on `usb_host1` (`fc880000`) as on v0.1.13 (linux/0003).
* The USB 3 glue driver from v0.1.15 stays: the lower blue port needs it even
  at USB 2.0.

## v0.1.15

The Rock 5B's USB 3 controllers start. Their glue driver was switched off, so
the device tree's `rockchip,rk3399-dwc3` wrappers (`usbdrd3_0`, `usbdrd3_1`,
`usbhost3_0`) never got a driver, and no xHCI controller came up. On v0.1.13
the lower blue USB-A port was dead (a device there never appears), and the
upper blue port ran at USB 2.0 only. Now the upper blue port runs at USB 3
(5 Gbit/s) and the lower blue port works at USB 2.0; its USB 3 lanes
(`usbdp_phy1`) do not link yet.

* `CONFIG_USB_DWC3_OF_SIMPLE=y` (linux-6.1.defconfig). It is on by default
  (`default USB_DWC3`) and in Radxa's own `rockchip_linux_defconfig`; this
  system had it off since its first version.

## v0.1.14

chrony, so ImpalaOS can serve time to the ward devices on sites without
internet. BusyBox ntpd reports itself unsynchronised (stratum 16) until it has
reached an upstream server once, and clients reject that; chrony keeps serving
the local clock (`local stratum 10`) when it has no upstream source.

* `BR2_PACKAGE_CHRONY=y` (chrony 4.8): `chronyd` and `chronyc`.
* No init script is installed (`BR2_INIT_NONE`). ImpalaOS starts `chronyd`
  itself with its own config; the example `/etc/chrony.conf` from Buildroot
  is unused.
* BusyBox `ntpd` is removed (`busybox.fragment`). chrony replaces it, and
  `nerves_time` starts no ntpd in ImpalaOS (`config :nerves_time, :servers, []`).
  This system needs an ImpalaOS that starts `chronyd`.

## v0.1.13

exFAT, so an install or migration stick works as it comes out of the box:
sticks of 64 GB and more are formatted exFAT, and a database dump outgrows
FAT32's 4 GB file limit.

* `CONFIG_EXFAT_FS=y`, `CONFIG_EXFAT_DEFAULT_IOCHARSET="utf8"` (linux.fragment).

## v0.1.12

The LTE uplink of the Signalytic sites: a Quectel EC25-EU driven over QMI
(`wwan0` + `/dev/cdc-wdm0`), as the Armbian servers they replace do.

* `CONFIG_USB_NET_QMI_WWAN=m` (linux.fragment): the QMI data interface. The
  modem's serial ports (`option`) and the WDM control node were already there.
* No userspace: `VintageNetQMI` speaks QMI to `/dev/cdc-wdm0` itself, so
  `libqmi` is not needed.

## v0.1.11

Userspace for running ImpalaOS as the site router (rock_5b sites without a
separate router). The kernel already had VLANs, the VLAN-aware bridge and
nftables with NAT as modules; this adds the programs that use them.

* `dnsmasq` (DHCP and DNS forwarding per network), without its TFTP server.
* `nftables` (`nft`), for the firewall and NAT on the LTE uplink.
* `dnsmasq` with nftset support (`--nftset`), so the firewall can allow internet
  hosts by name: dnsmasq adds the addresses it resolves to an nftables set.
  Buildroot has no option for it, so `patches/buildroot/0001-…` adds
  `BR2_PACKAGE_DNSMASQ_NFTSET`.

## v0.1.10

A microSD always boots itself, so a broken install can be recovered from SD.

* Install and recovery media get their own MBR disk signature. `complete` (what
  `mix burn` and `fwup -t complete` write) now uses `mbr-media` with signature
  `0x52354201` and an `extlinux.conf` whose `root=PARTUUID=52354201-02` names it
  (`extlinux-media.conf`, generated from `extlinux.conf` by `post-createfs.sh`).
  Before, every disk carried `0x52354200`: with a microSD in the slot and an
  install on the NVMe, `root=PARTUUID=52354200-02` named two disks and the kernel
  mounted whichever enumerated first. That made the SD boot the NVMe's rootfs,
  and a broken NVMe install left the unit unbootable with the SD inserted too.
* A new `install` task writes an internal disk with the old signature
  `0x52354200`, which the upgrade tasks keep writing. ImpalaOS's installer uses
  it when an image lists it (`fwup -l`) and falls back to `complete` otherwise.
  Both tasks share one body, `fwup_include/fwup-full-install.conf`.
* Boot order: the Armbian U-Boot 2017.09 in the bench unit's SPI flash tries
  `mmc1 nvme0 mmc0 …`, microSD first. The image does not ship the SPI
  bootloader, so this depends on what is flashed there; the ImpalaOS installer
  logs the SPI `boot_targets` and warns if the NVMe comes first.
* Caveat: an upgrade applied to a medium writes the internal signature, so that
  medium's slot A (still naming `0x52354201`) no longer boots after a revert.
  Media carry no NervesHub identity, so they only get upgrades by hand.

## v0.1.9

Never released on its own: it ships as part of v0.1.10.

Larger A/B slots. **Changes the partition layout:
a device on v0.1.8 or older must be reflashed with the full image; it refuses
this firmware as an upgrade.** (v0.1.8 is taken by a tag that never reached
`main`.)

* Partitions
  * Boot A/B: ~49 MiB -> 128 MiB each. The kernel lives here, so a kernel that
    outgrows the slot could never be updated over the air. The uncompressed
    `Image` (~28.5 MB) filled ~59% of the old slot.
  * Rootfs A/B: 512 MiB -> 2 GiB each (~306 MB used today). Like the boot
    slots, they can only grow with a full reflash, so they are sized for years.
  * The fixed partitions now end at ~4.3 GiB, so the image needs an 8 GB or
    larger disk.
* Upgrade tasks match the whole partition layout (boot, rootfs and APP
  offsets), not just the running rootfs. Two layouts that differ only in rootfs
  size put ROOTFS_A at the same offset, and a firmware built for smaller slots
  was accepted as an upgrade, writing its ROOTFS_B into the running ROOTFS_A.
* The kernel stays an uncompressed `Image`. A gzip-compressed `Image.gz`
  (`BR2_LINUX_KERNEL_IMAGEGZ`) was tried and does not boot: the vendor U-Boot
  2017.09's extlinux path never starts it, with no HDMI output and no network.

## v0.1.7

Same system as v0.1.6; only where consumers look for it changes.

* `artifact_sites` now points at this fork's own GitHub releases. It still named
  the upstream author's organisation, so a project depending on this system
  looked for the prebuilt artifact under a repository that has no release for
  it, got a 404, and fell back to building Buildroot from source. The fix is in
  `mix.exs`, which is part of the artifact checksum, hence the new version.

## v0.1.6

Boots from the disk it was installed on, and supports small delta updates.

* Boot
  * Boots from whichever disk the image was installed on, rather than the
    hard-coded microSD. An image built before this carries
    `root=/dev/mmcblk1p2` and no MBR disk signature, so on any other disk it
    hangs in `rootwait`: powered, and silent.
  * Reads the U-Boot environment from that same disk instead of the microSD.
  * `CONFIG_IP_NF_TARGET_ECN` disabled in `linux-6.1.defconfig`.

* Delta updates
  * `nerves_system_br` 1.32.3 -> 1.34.4, bringing fwup 1.16.0 to the target
    (`0011-fwup-bump-to-v1.16.0.patch`).
  * OTP pinned to 28 (`BR2_PACKAGE_ERLANG_28=y`) rather than inheriting
    Buildroot 2026.05's default of 29, which would have been an unintended
    runtime change riding along with a build-infrastructure bump.
  * `fwup.conf` sets `block-cache-size-mb = 256`. This is about *applying* a
    delta: fwup reads the source partition through its block cache, and the
    8 MB default against a ~240 MB rootfs means segments are evicted and
    re-read. It is declared by the firmware because the device is what has to
    hold it; this unit has 16 GB of RAM.

    NervesHub also reads the key — from the *target* firmware's `meta.conf`,
    re-parsed at generation time — and passes it to xdelta3 as the source
    window (`-B`), where xdelta3 would otherwise use its own 64 MB default.
    Measured on both real release pairs with the hub's exact argument list,
    that makes almost no difference to delta size: 4,103 bytes without `-B`
    versus 3,842 with on one pair, 7,426,219 versus 7,439,987 on the other —
    marginally worse with the larger window. An earlier measurement suggested
    a ~140x reduction; that pair could not be reproduced and the claim is
    withdrawn. Delta size is not the reason to set this key.
  * `fwup.conf` declares FAT delta sources for `Image` and the board dtb, so
    they stop shipping whole in every delta package. Measured on two real
    builds from the same source firmware, the delta went from **9.6 MB** to
    **12.4 KB** against a 96.6 MB full image — almost all of that 9.6 MB was
    unchanged kernel bytes, since only `rootfs.img` had a delta source. Needs
    fwup >= 1.10.0 on the device. The source is the *currently active* boot
    partition, which is always valid: `complete` formats BOOT_A and each
    upgrade writes the other slot, so `upgrade.a` only runs while B is active
    and vice versa. Verified applying on hardware.
  * `upgrade.b`'s rootfs delta source was `ROOTFS_B` — the slot being
    overwritten — instead of `ROOTFS_A`, the running slot that holds the
    firmware the delta was generated against. Every rootfs delta applied by
    that task decoded against the wrong bytes and failed with
    `xdelta3 error: target window checksum mismatch`, so an update landing on
    slot B could only ever be applied in full. `upgrade.a` always had it
    right, which is why this survived: updates alternate slots, so roughly
    half of them worked. Predates this fork's first commit. Reproduced on
    hardware, and the fix verified by applying the same delta afterwards.
  * `require-fwup-version` deliberately left at 0.15.0. Older fwup ignores an
    unknown key in `meta.conf`, so this firmware still applies on a device
    running 1.13.2 — slowly, but without error. Raising it would refuse those
    devices instead.

* Watchdog
  * `linux/0002-Enable-the-hardware-watchdog.patch` sets `status = "okay"` on
    `watchdog@feaf0000`. `CONFIG_WATCHDOG` and `CONFIG_DW_WATCHDOG` were
    already set and the node's compatible matches, but the node is disabled in
    `rk3588s.dtsi`, so no `/dev/watchdog0` was created and `nerves_heart` ran
    without one — logging a single line at boot and leaving a wedged BEAM with
    nothing to reset it. Confirmed on hardware afterwards:
    `wdt_identity: "Synopsys DesignWare Watchdog"`.

Note on the artifact cache: it is keyed on name and version only, so source
changes without a version bump are silently absent from every image built
against this checkout. That is what hid the boot fixes above before this
release.

## v0.1.0

This is an initial release to make it easier for more people to test Nerves on
the Radxa Rock 5B. Not all the features of the board are supported yet and fully tested, 
but this release should be a good starting point.
