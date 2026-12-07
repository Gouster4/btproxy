# Upstream BlueZ `btproxy` Static & Multi-Arch Builds

Automated GitHub Actions builds of upstream BlueZ's [`tools/btproxy`](https://git.kernel.org/pub/scm/bluetooth/bluez.git/tree/tools/btproxy.c) compiled against **musl (static/dynamic)** and **glibc** across Linux architectures and ABIs—with zero vendored C source files in this repository.

## Why This Exists

Standard Linux distributions and OpenWrt packages (`bluez-utils`, `bluez-tools`, `bluez-daemon`) omit the standalone `btproxy` utility. Prebuilt binaries compiled against Debian/Ubuntu `glibc` fail to run on **musl**-based systems like OpenWrt or Alpine Linux.

This repository contains a GitHub Actions workflow (**Build Upstream BlueZ btproxy (musl & glibc)**) that clones upstream BlueZ from `git.kernel.org` (with a fallback to the GitHub mirror), cross-compiles `tools/btproxy` via native Debian toolchains and `zig cc` / `zig c++`, and publishes built binaries under **Releases**.

## Available Release Binaries

Each release includes binaries built from the workflow's `essential` matrix (41 targets across `x86_64`, `x86`, `aarch64`, `aarch64_be`, `armv7`, `armeb`, `thumb`, `mips`, `mipsel`, `mips64`, `mips64el`, `powerpc`, `powerpc64`, `powerpc64le`, `riscv64`, `s390x`, `loongarch64`, and `hexagon`), covering both **musl** and **glibc** targets:

| Binary Name | Architecture / ABI | Libc | Linking | Recommended For |
| :--- | :--- | :--- | :--- | :--- |
| `btproxy-x86_64-musl-static` | `x86_64` | `musl` | Static | OpenWrt (`x86_64`), Alpine Linux, any `x86_64` Linux |
| `btproxy-x86_64-gnux32-glibc` | `x86_64` (`x32`) | `glibc` | Dynamic | `x86_64` Linux with `x32` ABI support |
| `btproxy-x86-musl-static` | `x86` (`i686`) | `musl` | Static | 32-bit `x86` musl systems |
| `btproxy-aarch64-musl-static` | `aarch64` (`arm64`) | `musl` | Static | OpenWrt (`arm64`), Raspberry Pi 3/4/5 (64-bit), Alpine |
| `btproxy-aarch64_be-musl-static` | `aarch64_be` | `musl` | Static | Big-endian 64-bit ARM musl systems |
| `btproxy-aarch64_be-glibc` | `aarch64_be` | `glibc` | Dynamic | Big-endian 64-bit ARM glibc systems |
| `btproxy-armv7-musleabihf-static` | `armv7` (`armhf`) | `musl` | Static | OpenWrt (`armv7`), 32-bit ARM routers/SBCs |
| `btproxy-armv7-musleabi-static` | `armv7` (`armel`) | `musl` | Static | 32-bit soft-float ARM musl systems |
| `btproxy-armv7-gnuhf-glibc` | `armv7` (`armhf`) | `glibc` | Dynamic | Debian/Ubuntu `armhf` |
| `btproxy-armv7-gnu-glibc` | `armv7` (`armel`) | `glibc` | Dynamic | Debian/Ubuntu `armel` |
| `btproxy-armeb-musleabihf-static` | `armeb` (`hf`) | `musl` | Static | Big-endian ARM hard-float musl systems |
| `btproxy-armeb-musleabi-static` | `armeb` (`eabi`) | `musl` | Static | Big-endian ARM soft-float musl systems |
| `btproxy-armeb-gnuhf-glibc` | `armeb` (`hf`) | `glibc` | Dynamic | Big-endian ARM hard-float glibc systems |
| `btproxy-armeb-gnu-glibc` | `armeb` (`eabi`) | `glibc` | Dynamic | Big-endian ARM soft-float glibc systems |
| `btproxy-thumb-musleabihf-static` | `thumb` (`hf`) | `musl` | Static | Thumb hard-float musl systems |
| `btproxy-thumb-musleabi-static` | `thumb` (`eabi`) | `musl` | Static | Thumb soft-float musl systems |
| `btproxy-mipsel-musl-static` | `mipsel` | `musl` | Static | OpenWrt (`mipsel` / MT7620 / MT7621) |
| `btproxy-mipsel-glibc` | `mipsel` | `glibc` | Dynamic | Little-endian 32-bit MIPS glibc systems |
| `btproxy-mips-musl-static` | `mips` | `musl` | Static | Big-endian 32-bit MIPS musl systems |
| `btproxy-mips-glibc` | `mips` | `glibc` | Dynamic | Big-endian 32-bit MIPS glibc systems |
| `btproxy-mips64-musl-static` | `mips64` | `musl` | Static | Big-endian 64-bit MIPS musl systems |
| `btproxy-mips64-gnuabi64-glibc` | `mips64` (`n64`) | `glibc` | Dynamic | Big-endian 64-bit MIPS (`abi64`) glibc systems |
| `btproxy-mips64-gnuabin32-glibc` | `mips64` (`n32`) | `glibc` | Dynamic | Big-endian 64-bit MIPS (`abin32`) glibc systems |
| `btproxy-mips64el-musl-static` | `mips64el` | `musl` | Static | Little-endian 64-bit MIPS musl systems |
| `btproxy-mips64el-muslabin32-static` | `mips64el` (`n32`) | `musl` | Static | Little-endian 64-bit MIPS (`abin32`) musl systems |
| `btproxy-mips64el-gnuabi64-glibc` | `mips64el` (`n64`) | `glibc` | Dynamic | Little-endian 64-bit MIPS (`abi64`) glibc systems |
| `btproxy-mips64el-gnuabin32-glibc` | `mips64el` (`n32`) | `glibc` | Dynamic | Little-endian 64-bit MIPS (`abin32`) glibc systems |
| `btproxy-powerpc-musl-static` | `powerpc` | `musl` | Static | 32-bit PowerPC musl systems |
| `btproxy-powerpc64-musl-static` | `powerpc64` | `musl` | Static | Big-endian 64-bit PowerPC musl systems |
| `btproxy-powerpc64le-musl-static` | `powerpc64le` | `musl` | Static | Little-endian 64-bit PowerPC static musl systems |
| `btproxy-powerpc64le-musl-dynamic` | `powerpc64le` | `musl` | Dynamic | Little-endian 64-bit PowerPC dynamic musl systems |
| `btproxy-powerpc64le-glibc` | `powerpc64le` | `glibc` | Dynamic | Little-endian 64-bit PowerPC glibc systems |
| `btproxy-riscv64-glibc` | `riscv64` | `glibc` | Dynamic | 64-bit RISC-V glibc systems |
| `btproxy-s390x-musl-static` | `s390x` (`arch8`) | `musl` | Static | IBM Z (`s390x`) musl systems |
| `btproxy-s390x-glibc` | `s390x` | `glibc` | Dynamic | IBM Z (`s390x`) glibc systems |
| `btproxy-loongarch64-musl-static` | `loongarch64` | `musl` | Static | LoongArch 64-bit musl systems |
| `btproxy-loongarch64-glibc` | `loongarch64` | `glibc` | Dynamic | LoongArch 64-bit glibc systems |
| `btproxy-hexagon-musl-static` | `hexagon` | `musl` | Static | Qualcomm Hexagon musl systems |
| `btproxy-x86_64-glibc` | `x86_64` | `glibc` | Dynamic | Debian, Ubuntu, Fedora, Arch (`x86_64`) |
| `btproxy-x86-glibc` | `x86` (`i686`) | `glibc` | Dynamic | 32-bit `x86` glibc systems |
| `btproxy-aarch64-glibc` | `aarch64` (`arm64`) | `glibc` | Dynamic | Debian, Ubuntu, Raspberry Pi OS (`arm64`) |

Release tags follow the format `bluez-YYYYMMDD-HHMM` with optional `-zig<version>` and `-glibc<version>` suffixes when workflow inputs are provided.

---

## Quick Start: OpenWrt (Server Side)

### 1. Prerequisites
Ensure your Bluetooth adapter's kernel driver and firmware are loaded and `hci0` is present, and ensure `bluetoothd` is **not** holding the controller:

```sh
ls -la /sys/class/bluetooth/hci0
/etc/init.d/bluetoothd stop 2>/dev/null || killall bluetoothd 2>/dev/null
```

### 2. Download and Run `btproxy`
Download the binary matching your router's architecture (`uname -m`) from the [Releases](../../releases) page:

```sh
wget -O /tmp/btproxy https://github.com/<OWNER>/<REPO>/releases/latest/download/btproxy-x86_64-musl-static
chmod +x /tmp/btproxy
```

Find your LAN/bridge IPv4 address (e.g., `br-lan`) and start `btproxy` listening on TCP port `9000` for `hci0` (`-i 0`):

```sh
ip -4 addr show br-lan
/tmp/btproxy -l <BR_LAN_IP> -p 9000 -i 0
```

---

## Quick Start: Linux Client (`hci_vhci`)

On a Linux machine or VM where you want the remote Bluetooth adapter to appear as a local `hciX` controller:

1. Load the virtual HCI kernel module:
   ```sh
   sudo modprobe hci_vhci
   ```
2. Connect `btproxy` to the OpenWrt host's IP and port:
   ```sh
   sudo ./btproxy -c <BR_LAN_IP> -p 9000
   ```
3. Verify the virtual controller is attached:
   ```sh
   ls -la /sys/class/bluetooth/
   hciconfig -a
   ```

---

## Triggering a Build Manually

1. Go to the **Actions** tab in this repository.
2. Select **Build Upstream BlueZ btproxy (musl & glibc)**.
3. Click **Run workflow** and optionally set:
   - **BlueZ git ref/branch/tag** (default: `master`, or a tag/branch such as `5.83`)
   - **Zig version** (leave empty for default/master, or specify a version)
   - **glibc version pin** (optional version pin such as `2.28` or `2.31` for `gnu` targets)
4. Builds also run on a weekly schedule (Mondays at `04:00 UTC`). Once complete, download the compiled binaries from the **Releases** tab.

---

## License

The workflow configuration in this repository is released under the MIT License. Upstream `bluez` (`tools/btproxy`) is licensed under **GPL-2.0-or-later** by the BlueZ project.
