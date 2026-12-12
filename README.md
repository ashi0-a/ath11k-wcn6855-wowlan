# ath11k WCN6855 WoWLAN action-frame filter

Experimental Linux driver patch to prevent periodic Radio Measurement action frames from waking a WCN6855 station while retaining magic-packet wakeup.

## Scope

- Configure `WMI_WOW_SET_ACTION_WAKE_UP_CMDID` for active STA interfaces on WCN6855 HW2.0/HW2.1 before WoWLAN suspend.
- Use an eight-word category bitmap and a 256-word per-category action array. Radio Measurement (category 5) is excluded as a whole, not only Link Measurement Request.
- Reset the policy during WoW cleanup. SET/RESET send failures are warnings, not suspend vetoes; failed SET means the unwanted wakeups may remain.
- Decode firmware wake reason 38 as `WOW_REASON_ACTION_FRAME_RECV`.
- Avoid reaping an uninitialized CE source ring or one without a tail pointer, releasing both locks on the error path.

The CE guard addresses an observed NULL dereference during module removal. It does **not** establish why the ring was uninitialized, prove all teardown races are fixed, or make hot reload safe. This is not an upstream-supported fix.

## Tested configuration and evidence

- QCNFA765 / WCN6855 HW2.1, x86_64, `s2idle`.
- CachyOS `7.3.6-3-cachyos`, Clang 23.1.5.
- Firmware `WLAN.HSP.1.1-03125-QCAHSPSWPL_V1_V2_SILICONZ_LITE-3.6510.41`.
- Source base: CachyOS Linux commit `bb1d7cb7a1b786ee7fc504d82964183847e07dca` (`cachyos-7.3.6-1`).
- Both modules compiled against the installed kernel headers; patch dry-run passed.
- A temporary userspace harness exercised the actual changed functions with hardware calls replaced, under ASan/UBSan: SET/RESET payloads, allocation/send failures, interface/hardware selection, and all initialized/tail-pointer combinations with lock release.
- Two hardware suspend/resume cycles on 2026-12-13: approximately 99 and 80 seconds from systemd sleep-entry to return. OpenWrt usteer polling was enabled at 30 seconds. Five additional directed Link Measurement Requests returned success during the sleep windows (three, then two).
- Both wakeups reported `WOW_REASON_RECV_MAGIC_PATTERN` (10), after delayed router magic packets. Internet access worked after both resumes. No filter send failures were observed.

These are short functional tests, not an overnight reliability test or over-the-air packet capture. Hot unload was deliberately **not** retested. HW2.0 and other firmware versions are untested. An existing NVMe resume error also appeared; this patch does not fix NVMe.

## Build

Use the exact source/configuration and headers appropriate to your kernel. Matching vermagic alone is not proof of ABI compatibility. The commands below describe the tested source base; do not blindly reuse it on a different kernel.

Apply from the matching Linux source root:

```sh
patch -p1 < /path/to/ath11k-wcn6855-action-wake.patch
```

Build only the ath11k module directory against the installed headers:

```sh
make -C /lib/modules/$(uname -r)/build \
  M="$PWD/drivers/net/wireless/ath/ath11k" \
  LLVM=1 CONFIG_ATH11K_AHB= CONFIG_MODULE_SIG_ALL= -j8 modules
```

Keep `drivers/net/wireless/ath/spectral_common.h` available if using a partial source checkout. These modules are unsigned; systems enforcing module signatures need their normal signing procedure.

## Install and rollback

Keep a known-good alternate kernel in the boot menu first. Save work. **Do not use rmmod/modprobe -r or hot insmod reloads.** A previous hot-removal attempt panicked in CE cleanup.

From the patched ath11k source directory:

```sh
k=$(uname -r)
sudo install -d /usr/lib/modules/"$k"/updates/ath11k-action-wake
sudo install -m 644 ath11k.ko ath11k_pci.ko \
  /usr/lib/modules/"$k"/updates/ath11k-action-wake/
sudo depmod -a "$k"
modinfo -F filename ath11k
modinfo -F filename ath11k_pci
```

Both paths must select the new pair. If your initramfs contains ath11k, rebuild it using your distribution's boot tooling and preserve a recovery image. On the tested machine it contained neither ath11k module, so no initramfs change was needed.

Reboot into the matching kernel. Compare `/sys/module/ath11k/srcversion` with `modinfo -F srcversion ath11k` and check the kernel journal before testing suspend.

To roll back, remove only this experiment's overrides and reboot. Set `k` to the **experimental kernel version**, even when running a fallback kernel:

```sh
k=7.3.6-3-cachyos
sudo rm -f /usr/lib/modules/"$k"/updates/ath11k-action-wake/ath11k.ko \
  /usr/lib/modules/"$k"/updates/ath11k-action-wake/ath11k_pci.ko
sudo depmod -a "$k"
modinfo -k "$k" -F filename ath11k
modinfo -k "$k" -F filename ath11k_pci
# Rebuild the experimental kernel's initramfs too if you updated it on install.
sudo systemctl reboot
```

If boot fails, boot the known-good kernel and perform that rollback. Reboot alone does not remove persistent overrides. Kernel upgrades require reassessment/rebuilding; there is no DKMS integration.

## WoWLAN and router polling

NetworkManager's `default` setting did not retain magic-packet wakeup on the tested system. Explicitly configure the intended Wi-Fi profile:

```sh
sudo nmcli connection modify '<profile>' 802-11-wireless.wake-on-wlan magic
sudo iw phy '<phy>' wowlan enable magic-packet
iw phy '<phy>' wowlan show
```

For OpenWrt usteer, the tested restored polling interval was `30000` milliseconds, applied at runtime through `ubus call usteer set_config` and persisted as `link_measurement_interval` in the usteer UCI section. Do not enable it permanently until your own sleep test passes. Arrange an independent delayed magic packet and a backup wake method before suspending the machine hosting your session.

## References

- [ath10k action-frame wakeup filter proposal, v3](https://lists.infradead.org/pipermail/ath10k/2026-December/017639.html): mechanism that motivated the ath11k adaptation.
- [Qualcomm PMO action-filter definitions](https://librephone.org/modules-xref/html/da/d90/wlan__pmo__wow__public__struct_8h.html).
- [CachyOS source base](https://github.com/CachyOS/linux/tree/bb1d7cb7a1b786ee7fc504d82964183847e07dca/drivers/net/wireless/ath/ath11k).

The patch modifies files carrying `BSD-3-Clause-Clear` SPDX headers; preserve upstream notices. No third-party authorship or upstream acceptance is claimed.
