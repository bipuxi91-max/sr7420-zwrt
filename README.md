# ZWRT Cloud Build for ZTE ZXSLC SR7420 (问天 BE7200 MAX)

Automated GitHub Actions build repository for **ZTE ZXSLC SR7420** (`zte_zxslc-sr7420`) on [`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) (`next` branch — ImmortalWrt 25.12 + Linux 7.3 + `apk` + ZFP V4.0 NPU hardware offload).

## Repository Layout

```text
.
├── .github/workflows/build-zwrt.yml            # CI build, blob SHA256 check, ccache & Release publish
├── configs/sr7420.config                       # Target profile + verified package selection
├── files/etc/uci-defaults/99-sr7420-custom-lan # First-boot LAN IP 192.168.5.1/24 (IPv6-safe)
└── README.md
```

## Key Features & Customizations

- **Conflict-Free Default LAN (`192.168.5.1/24`)**: `files/etc/uci-defaults/99-sr7420-custom-lan` changes `network.lan.ipaddr` from `192.168.1.1/24` to `192.168.5.1/24` on first boot (preventing subnet conflict with an upstream `192.168.1.1` WAN gateway) while keeping `br-lan` (`eth4` 10G SFP+ + `lan1`–`lan3`), `wan`/`wan6`, and IPv6 (`ip6assign=60`) untouched.
- **External Packing Blobs Verified Strictly**: `build-zwrt.yml` downloads `sr7420-uboot.bin` (patched8) and `sr7420-header.bin` (512 B) from [`doaster-fei/ZWRT-sr7420`](https://github.com/doaster-fei/ZWRT-sr7420/tree/sr7420-v4-dist/package/firmware/zte/flies) outside `zwrt/`, verifies both SHA256 checksums before building, and exports `SR7420_UBOOT_BIN` and `SR7420_HEADER_BIN`.
- **Included Packages**:
  - **Proxy & Split-Tunneling**: `luci-app-prism` (ZWRT built-in Mihomo/sing-box + NPU direct-TUN bridge; downloads ZTE-patched cores on-demand to `/etc/prism/core/`) and `luci-app-nikki` + `nikki` + `mihomo-meta` (from `nikkinikki-org/OpenWrt-nikki`). Both ship disabled (`enabled='0'`); enable only one at runtime.
  - **Ad Blocking**: `luci-app-adguardhome` + `adguardhome` (ships disabled by default; no port-53 conflict with `dnsmasq-full`).
  - **Hardware Offload & QoS**: `luci-app-zte-sqm` (NPU Smart SQM v5) + target defaults (`kmod-zte-npu`, `kmod-npu-tun`, `kmod-zte-fnoffload`, `ath12k` Wi-Fi 7 + MLO, `luci-app-zte-fwslot`).
  - **OTA Updates**: `luci-app-fwupdate` (automatically pre-configured in CI to track this repository's GitHub Releases; release images include the `-r<N>-<hash>.bin` suffix expected by `fwupdate`).
  - **Utilities & VPN**: `luci-proto-wireguard`, `wireguard-tools`, `luci-app-upnp`, `luci-app-ttyd`, `kmod-nft-tproxy`, `kmod-nft-socket`, `curl`, `openssh-sftp-server`, Chinese LuCI translations (`zh-cn`), and full IPv6 defaults (`odhcp6c`, `odhcpd-ipv6only`, `luci-proto-ipv6`, `kmod-nf-nat6`).
- **ccache + `dl` Cache**: First build takes ~45–90 min; subsequent builds take ~15–25 min.

## How to Build

1. Create a new GitHub repository (public or private) and push this repo:
   ```sh
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. Open **Actions → Build ZWRT Firmware (SR7420) → Run workflow**.
3. Once complete, download the firmware image, `sha256sums`, and `.manifest` from **Releases**.

## Flashing & Upgrade Notes (SR7420 Safety Redlines)

> **Important**: Never erase or manually write `bootloader`, `tags`, `wifi`, `usercfg`, `defcfg`, `rootfs`, or **Slot A (`firmware-slot1`)**. Slot A keeps stock firmware as your A/B recovery fallback; ZWRT runs exclusively in **Slot B (`firmware-slot2`)**, with persistent overlay on `Plugin/.owrt`.

### 1. First Install from Stock Firmware (Slot A → Slot B)

Stock Web UI rejects custom images with an integrity error. Use stock telnet CLI:

1. Host the downloaded `...squashfs-sysupgrade-*.bin` over local HTTP (e.g. `http://192.168.1.100/fw.bin`).
2. `telnet` into the router as `root` and download to `/var/tmp/` (stock `/tmp` is only 20 MB; `/var` has ~87 MB):
   ```sh
   wget http://192.168.1.100/fw.bin -O /var/tmp/fw.img
   ls -l /var/tmp/fw.img   # must be 71172628 bytes
   ```
3. Flash to inactive Slot B and wait for `==========fw_flashing success==========` (if NAND read-back occasionally fails, simply re-run the same command):
   ```sh
   /bin/fw_flashing -f /var/tmp/fw.img
   reboot
   ```
4. Wait ~1 minute for first boot, then access LuCI at **`http://192.168.5.1`** (`root`, empty password — set a password in LuCI before using SSH, and set Wi-Fi encryption on `ZWRT-2G` / `ZWRT-5G`).

### 2. Upgrading Inside ZWRT (Slot B in-place)

- **OTA (Recommended)**: LuCI **System → Firmware Update** (`luci-app-fwupdate`).
- **Manual LuCI**: **System → Backup / Flash Firmware** (keep settings checked).
- **CLI**: `sysupgrade /tmp/fw.img` (omit `-n` to preserve `Plugin/.owrt` overlay config).
- **Trial Boot Window**: `sysupgrade` marks Slot B as a T1 trial boot (~53–60 seconds). **Do not power cycle or reset** until boot confirmation completes, or the router will automatically fall back to stock Slot A.
- **Recovery**: If Slot B ever fails to boot 3 consecutive cold power cycles (`bootfail=3`), the 4th cold power-on automatically boots stock Slot A so you can re-flash Slot B via `fw_flashing -f`.
