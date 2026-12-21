# ZWRT Cloud Build for ZTE ZXSLC SR7420 (问天 BE7200 MAX)

Automated, reproducible GitHub Actions build repository for **ZTE ZXSLC SR7420** (`zte_zxslc-sr7420`) on [`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) (ImmortalWrt 25.12 + Linux 7.3 + `apk` + ZFP V4.0 NPU hardware offload), pinned by default to commit `7899e8cbb4fc273f7bb545333df3556a2c2a543f` (override `zwrt_ref` to `next` when tracking upstream).

## Repository Layout

```text
.
├── .github/workflows/build-zwrt.yml              # Pinned CI build, patch pipeline, SHA256 blob check & Release
├── configs/sr7420.config                         # Target profile, CONFIG_KERNEL_DEVMEM=y & verified packages
├── patches/packages/
│   ├── 001-zte-fwslot-sr7420-stock-slot-a-fallback.patch
│   ├── 002-nftables-cache-filter-single-set-elem.patch
│   └── 003-sqm-npu-dsa-conduit-and-nftset-fix.patch
├── files/
│   ├── etc/hotplug.d/iface/99-sr7420-eee-off     # Keep 802.3az EEE disabled after link replug
│   ├── etc/hotplug.d/iface/99-sr7420-wan-shaper  # Re-apply persisted WAN EGBW shaper on wan ifup
│   ├── etc/init.d/sr7420-eee-off                 # Boot service: disable EEE on lan1-lan3 & wan
│   ├── etc/init.d/sr7420-wan-shaper              # Boot service: re-apply persisted WAN EGBW shaper
│   ├── etc/sqm-npu/custom_oaf.cfg                # Curated Q0-Q7 OAF rules (DNS/VoIP/Games/AI/Bulk/BT)
│   ├── etc/sysctl.d/99-sr7420-lowlatency.conf    # tcp_slow_start_after_idle=0, tcp_fastopen=3
│   ├── etc/uci-defaults/99-sr7420-custom-lan     # First-boot LAN IP 192.168.5.1/24 (IPv6-safe)
│   ├── etc/uci-defaults/99-sr7420-ai-tuning      # Idempotent zero-secret defaults (upgrade-safe)
│   └── usr/sbin/sr7420-wan-shaper                # Dynamic RTL8372N Port 7 hardware WAN upload shaper CLI
└── README.md
```

## Key Features & Customizations

- **Warm-Reboot `pll init` Permanent Fix**: `CONFIG_KERNEL_DEVMEM=y` enables `/dev/mem` so upstream `/etc/init.d/sr7420-rstctrl` succeeds in writing `0x10e10208 = 0x131` and clearing `bootfail=0` on every boot.
- **Stock Slot A `0x44e0000` Fallback Recognition (`001-zte-fwslot-...`)**: Recognizes stock `V1.0.0.3B6.8000` headers at `slot+0x44e0000` as a strictly read-only recovery fallback so Slot B `sysupgrade` / T1 boot-guard works smoothly while refusing any write to Slot A.
- **Zero-Spin `dnsmasq --nftset` & DSA SQM Fix (`002-nftables-...`, `003-sqm-npu-...`)**: Filters single `add/delete element` libnftables cache refreshes to the target table/set (preventing full dumps of `prism.cn_v4`), drops redundant `interval` flags on DNS sets, and auto-resolves SR7420 DSA `wan` to `lan-cpu0` for NPU QoS ioctls.
- **Dynamic Hardware WAN Upload Shaper (`sr7420-wan-shaper`)**: Uses upstream RTL8372N DSA `TC_SETUP_QDISC_TBF` hardware EGBW offload (`tc-tiny` + `kmod-sched-core`, 16 kbps step, 0% CPU, compatible with `fw4` NPU `flowtable` hardware offload, zero impact on LAN1–LAN3 / SFP+). Defaults to `0` (unlimited) and persists across reboots:
  ```sh
  sr7420-wan-shaper 21500   # Cap upload at 21.5 Mbps (for ~23M temporary uplink)
  sr7420-wan-shaper 95000   # Cap upload at 95 Mbps (for 100M China Mobile fiber)
  sr7420-wan-shaper 0       # Disable hardware upload cap (unlimited)
  sr7420-wan-shaper status  # Inspect persisted rate and active qdisc
  ```
- **Conflict-Free Default LAN (`192.168.5.1/24`) & Upgrade-Safe Defaults**: Sets `192.168.5.1/24`, 1.3 GHz `performance` CPUFreq, BBR + HW flow offloading + FullCone NAT, `sqm-npu` on `lan-cpu0`, `dnsmasq` WAN port-53 exclusion, AdGuard Home 150 MiB memory limit, HTTPS LuCI (`luci-ssl-openssl`), and clean EEE-off without ever overwriting existing user passwords, Wi-Fi SSIDs/keys, or proxy profiles on `sysupgrade`.
- **Reproducible Builds & Monotonic OTA (`fwupdate`)**: Default `zwrt_ref` is pinned to `7899e8cbb4fc273f7bb545333df3556a2c2a543f`. CI stamps `r<N>+<GITHUB_RUN_NUMBER>-<hash>` into `zwrt/version` and release asset names so `luci-app-fwupdate` recognizes same-SHA local rebuilds as strictly newer updates.
- **External Packing Blobs Verified Strictly**: `build-zwrt.yml` downloads `sr7420-uboot.bin` (patched8) and `sr7420-header.bin` (512 B) from [`doaster-fei/ZWRT-sr7420`](https://github.com/doaster-fei/ZWRT-sr7420/tree/sr7420-v4-dist/package/firmware/zte/flies) outside `zwrt/`, verifies both SHA256 checksums, and asserts exact output size (`71,172,628` bytes).

## How to Build

1. Push to GitHub:
   ```sh
   git push -u origin main
   ```
2. Open **Actions → Build ZWRT Firmware (SR7420) → Run workflow** (keep default pinned `zwrt_ref`, or enter `next` to test latest upstream).
3. Download the firmware `.bin`, `sha256sums`, and `.manifest` from **Releases** (or upgrade directly via LuCI **System → Firmware Update**).

## Flashing & Upgrade Notes (SR7420 Safety Redlines)

> **Important**: Never erase or manually write `bootloader`, `tags`, `wifi`, `usercfg`, `defcfg`, `rootfs`, or **Slot A (`firmware-slot1`)**. Slot A keeps stock firmware as your A/B recovery fallback; ZWRT runs exclusively in **Slot B (`firmware-slot2`)**, with persistent overlay on `Plugin/.owrt`.

### 1. Upgrading Inside ZWRT (Slot B in-place)

- **OTA (Recommended)**: LuCI **System → Firmware Update** (`luci-app-fwupdate`).
- **Manual LuCI**: **System → Backup / Flash Firmware** (keep settings checked).
- **CLI**: `sysupgrade /tmp/fw.img` (omit `-n` to preserve `Plugin/.owrt` overlay config).
- **Trial Boot Window**: `sysupgrade` marks Slot B as a T1 trial boot (~53–60 seconds). **Do not power cycle or reset** until boot confirmation completes, or the router will automatically fall back to stock Slot A.

### 2. First Install from Stock Firmware (Slot A → Slot B)

Stock Web UI rejects custom images. Use stock telnet CLI:
```sh
wget http://<host-ip>/fw.bin -O /var/tmp/fw.img
ls -l /var/tmp/fw.img   # must be 71172628 bytes
/bin/fw_flashing -f /var/tmp/fw.img
reboot
```
Wait ~1 minute, open **`http://192.168.5.1`** (or `https://192.168.5.1`), set a `root` password, and configure Wi-Fi encryption on `ZWRT-2G` / `ZWRT-5G`.

### 3. Recommended Post-Flash Checklist (Runtime Only — Never Commit Secrets)

- **Prism ZTE Core (`mihomo-zte`)**: In LuCI → **Services → Prism**, trigger core update from `v62p7w24s9-pixel/mihomo-zte` into `/etc/prism/core/mihomo` so Prism uses the ZTE NPU-TUN-optimized core instead of fallback `/usr/bin/mihomo`.
- **WAN Hardware Shaper**: Run `sr7420-wan-shaper 21500` (23M uplink) or `sr7420-wan-shaper 95000` (100M fiber) via SSH.
- **Security Hardening**: Set a login password in AdGuard Home Web UI, configure a `secret` for Mihomo External Controller (`:9090`), and disable `ttyd` auto-start (`/etc/init.d/ttyd disable && /etc/init.d/ttyd stop`) if web terminal is not needed.
