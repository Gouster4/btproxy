# Upstream BlueZ `btproxy` Static & Multi-Arch Builds

Automated GitHub Actions builds of upstream BlueZ's [`tools/btproxy`](https://git.kernel.org/pub/scm/bluetooth/bluez.git/tree/tools/btproxy.c) compiled against **musl (static)** and **glibc** across multiple CPU architectures—with zero vendored C source files in this repository.

## Why This Exists

Standard Linux distributions and OpenWrt packages (`bluez-utils`, `bluez-tools`, `bluez-daemon`) omit the standalone `btproxy` utility. Prebuilt binaries compiled against Debian/Ubuntu `glibc` fail to run on **musl**-based systems like OpenWrt (`Check the interpreter or linker?`).

This repository contains only a GitHub Actions workflow that pulls the latest upstream BlueZ source directly from `git.kernel.org`, cross-compiles `tools/btproxy`, and publishes ready-to-run binaries under **Releases**.

## Available Release Binaries

Each release includes binaries built for the following targets:

| Binary Name | Architecture | Libc | Linking | Recommended For |
| :--- | :--- | :--- | :--- | :--- |
| `btproxy-x86_64-musl-static` | `x86_64` | `musl` | Static | OpenWrt (`x86_64`), Alpine Linux, any `x86_64` Linux |
| `btproxy-aarch64-musl-static` | `aarch64` (`arm64`) | `musl` | Static | OpenWrt (`arm64`), Raspberry Pi 3/4/5 (64-bit), Alpine |
| `btproxy-armv7-musleabihf-static` | `armv7l` (`armhf`) | `musl` | Static | OpenWrt (`armv7`), 32-bit ARM routers/SBCs |
| `btproxy-mipsel-musl-static` | `mipsel` | `musl` | Static | OpenWrt (`mipsel` / MT7620 / MT7621) |
| `btproxy-x86_64-glibc` | `x86_64` | `glibc` | Dynamic | Debian, Ubuntu, Fedora, Arch (`x86_64`) |
| `btproxy-aarch64-glibc` | `aarch64` (`arm64`) | `glibc` | Dynamic | Debian, Ubuntu, Raspberry Pi OS (`arm64`) |

---

## Quick Start: OpenWrt (Server Side)

### 1. Prerequisites
Ensure your Bluetooth adapter's kernel driver and firmware are loaded and `hci0` is present, and ensure `bluetoothd` is **not** holding the controller:

```sh
ls -la /sys/class/bluetooth/hci0
/etc/init.d/bluetoothd stop 2>/dev/null || killall bluetoothd 2>/dev/null
```

### 2. Download and Run `btproxy`
Download the static musl binary matching your router's architecture (`uname -m`) from the [Releases](../../releases) page:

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
3. Click **Run workflow** (optionally specify a BlueZ git tag/branch such as `5.83` or leave as `master`).
4. Once complete, download the compiled binaries from the **Releases** tab.

---

## License

The workflow configuration in this repository is released under the MIT License. Upstream `bluez` (`tools/btproxy`) is licensed under **GPL-2.0-or-later** by the BlueZ project.
