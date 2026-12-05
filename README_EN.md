# 🛡️ luci-app-ipsec-hwdsl2

**A visual IPsec VPN manager for OpenWrt / ImmortalWrt**

**English | [简体中文](./README.md)**

> 🛡️ A router-side control plane for the hwdsl2 IPsec VPN container: automatic container lifecycle, auto-generated keys, full certificate and user management in the LuCI web UI, and binary-safe client profile downloads.

---

## 📖 Overview

This plugin moves [hwdsl2/ipsec-vpn-server](https://github.com/hwdsl2/docker-ipsec-vpn-server) — by Lin Song ([@hwdsl2](https://github.com/hwdsl2)) — into LuCI as a pure router-side control plane:

- no SSH into the router to type `docker run`
- no hand-copying PSKs, passwords or `ipsec.secrets`
- client profiles (`.mobileconfig` / `.sswan` / `.p12`) download with one click

It **does not replace or modify** the upstream image. It only drives the `docker` CLI for container lifecycle and account files.

---

## ✨ Features

- **🔌 Smart container lifecycle** — When enabled and no container with the configured name exists, a new one is created from the built-in template and started with `--restart=always`. When disabled, the container is `docker stop`ped to free UDP 500/4500 but kept around, so re-enabling is an instant `docker start`.
- **🔑 Automatic key generation** — If the PSK or admin password is left blank on first deploy, the backend generates a strong random value from `/dev/urandom` and writes it back to UCI. Enabling the service therefore never yields a container with empty credentials.
- **📂 IKEv2 certificate management** — Drives `ikev2.sh` inside the container: create, revoke and delete client certificates from the browser.
- **💾 Binary-safe profile download** — Profiles are streamed out of the container as Base64, so LuCI's text channel never corrupts them:
  - `.mobileconfig` — native iOS / macOS profile
  - `.sswan` — Android strongSwan profile
  - `.p12` — Windows / Linux certificate bundle
- **👥 Dual-write user management** — L2TP/IPsec PSK and Cisco IPsec XAuth users are managed in one place and written to both `chap-secrets` (L2TP) and `passwd` (XAuth), so an account never works on one protocol and fails on the other.
- **🎨 Status overview** — Cards for container state, image, port mapping, active SA count from `ipsec whack --trafficstatus` and the daemon log stream, with one-click start / stop / restart.
- **📦 Config import / export** — Export the UCI config to a file and import it on another router instead of retyping every field.

---

## 🖥️ Interface

The menu lives under `Services → IPsec VPN (hwdsl2)` with four pages:

| Page | Purpose |
|---|---|
| Overview | Container state cards, image and ports, active SAs, daemon status output |
| IKEv2 clients | Certificate list, create / revoke / delete, download `.mobileconfig` `.sswan` `.p12` |
| L2TP / XAuth users | Add, edit and remove users; download the matching client profile |
| Settings | Master switch, container name / image / volume, PSK and credentials, DNS, public address, import / export |

On narrow screens (opening the router UI from a phone) the views collapse to a single column; cards and tables do not overflow horizontally.

---

## ✅ Prerequisites

| Item | Requirement |
|---|---|
| System | OpenWrt 23.05+ / ImmortalWrt 23.05+ (needs `ucode` and `luci-base`) |
| Docker | `docker` + `dockerd` installed and running (declared in `LUCI_DEPENDS`) |
| Kernel | IPsec kernel modules are required — see the note below |
| Ports | UDP 500 and 4500 free on the host |
| Network | Publicly reachable (or at least reachable by clients); forward UDP 500/4500 behind NAT |

> ⚠️ **Kernel modules**: stock OpenWrt does not ship IPsec kernel modules. If `ipsec whack --status` reports missing modules, install kmod packages matching your kernel version, or build them with the scripts in [immortalwrt-ipsec-kmods](https://github.com/lzylipu/immortalwrt-ipsec-kmods).

---

## 🚀 Installation

### Option 1 — Build into the firmware with ImageBuilder (recommended)

Add this repository to `feeds.conf.custom`, then list `luci-app-ipsec-hwdsl2` in the ImageBuilder package set:

```text
src-git ipsec_hwdsl2 https://github.com/lzylipu/luci-app-ipsec-hwdsl2.git
```

```bash
./scripts/feeds update -a && ./scripts/feeds install -a
make image PROFILE=<your device> PACKAGES="luci-app-ipsec-hwdsl2"
```

See [ImmortalWrt-ImageBuilder](https://github.com/lzylipu/ImmortalWrt-ImageBuilder) for a working setup.

### Option 2 — Build the ipk manually

Drop the repo into an OpenWrt source tree under `package/` (the relative `../../luci.mk` include must resolve):

```bash
cd openwrt
git clone https://github.com/lzylipu/luci-app-ipsec-hwdsl2.git package/luci-app-ipsec-hwdsl2
make package/luci-app-ipsec-hwdsl2/compile V=s
```

The package lands in `bin/packages/*/base/luci-app-ipsec-hwdsl2_*.ipk`; upload and `opkg install` it.

### Option 3 — Copy files onto a running system (debugging)

```bash
scp -r root/* root@<router>:/          # uci-defaults / menu.d / acl.d / ucode
scp -r htdocs/* root@<router>:/www/    # LuCI views
ssh root@<router> 'chmod +x /etc/uci-defaults/80-ipsec-hwdsl2; /etc/uci-defaults/80-ipsec-hwdsl2; /etc/init.d/rpcd restart'
```

---

## ⚙️ Configuration

Config file: `/etc/config/ipsec-hwdsl2`, a single `global` section seeded on first boot by `root/etc/uci-defaults/80-ipsec-hwdsl2`.

| Option | Default | Meaning |
|---|---|---|
| `enabled` | `0` | Master switch. `1` = ensure the container runs (create it if absent); `0` = stop but keep it |
| `container_name` | `ipsec-vpn-server` | Container name — the target of every `docker` call in the backend |
| `image` | `hwdsl2/ipsec-vpn-server:latest` | Image to run; pin a tag or point at a private registry if you like |
| `volume` | `ikev2-vpn-data:/etc/ipsec.d` | Volume mounted into the container; certificates and keys live here and survive container deletion |
| `auto_setup` | `1` | Retained flag marking whether the container is created from the template |
| `vpn_ipsec_psk` | empty | L2TP/IPsec pre-shared key; generated and written back when empty |
| `vpn_user` | empty | Default VPN username; falls back to `vpnuser` |
| `vpn_password` | empty | Default VPN password; generated and written back when empty |
| `dns_srv1` | `1.1.1.1` | Primary DNS pushed to clients |
| `dns_srv2` | `1.0.0.1` | Secondary DNS pushed to clients |
| `public_ip` | empty | Public address / hostname; only passed as `VPN_DNS_NAME` when set, otherwise the image auto-detects |

The resulting container command (assembled by `run_container_start()`):

```text
docker run --name <container_name> --privileged --restart=always \
  -v /lib/modules:/lib/modules:ro \
  -p 500:500/udp -p 4500:4500/udp \
  -v <volume> \
  -e VPN_IPSEC_PSK=... -e VPN_USER=... -e VPN_PASSWORD=... \
  -e VPN_DNS_SRV1=... -e VPN_DNS_SRV2=... [-e VPN_DNS_NAME=...] \
  -d <image>
```

Editing over the CLI is equivalent to editing in the UI:

```bash
uci set ipsec-hwdsl2.@global[0].enabled='1'
uci commit ipsec-hwdsl2
/etc/init.d/rpcd restart
```

---

## 📋 Typical workflow

1. Install Docker and confirm `docker ps` works.
2. Open `Services → IPsec VPN (hwdsl2) → Settings`, adjust image / DNS / public address if needed. **PSK and password can stay blank.**
3. Flip the master switch: the backend notices the container is missing, creates it from the template and starts it, then writes the generated secrets back to the settings page.
4. Check **Overview**: container `Up`, port mapping correct, `ipsec whack --trafficstatus` producing output.
5. Open **IKEv2 clients**, create a device and download `.mobileconfig` (Apple) or `.sswan` (Android).
6. For legacy accounts, add users under **L2TP / XAuth users** and download their profiles from the same page.

---

## 📁 Project structure

```text
luci-app-ipsec-hwdsl2/
├── Makefile                              # luci.mk packaging entry, declares dependencies
├── htdocs/luci-static/resources/view/ipsec-hwdsl2/
│   ├── overview.js                       # Overview: status cards, SAs, daemon output
│   ├── clients.js                        # IKEv2 certs: create / revoke / delete, downloads
│   ├── users.js                          # L2TP / XAuth user management
│   └── settings.js                       # Settings: UCI form, import / export, container ops
├── po/zh_Hans/ipsec-hwdsl2.po            # Chinese translation
├── root/
│   ├── etc/uci-defaults/80-ipsec-hwdsl2  # Seeds the default config on first boot
│   └── usr/share/
│       ├── luci/menu.d/                  # Menu definition
│       ├── rpcd/acl.d/                   # ubus permissions
│       └── rpcd/ucode/ipsec_hwdsl2.uc    # Backend: container lifecycle, certs, users, config
└── docs/api-spec.md                      # ubus method signatures and return shapes
```

Every ubus method exposed as `luci.ipsec-hwdsl2.*` is documented in [docs/api-spec.md](./docs/api-spec.md).

---

## 🔧 Troubleshooting

| Symptom | Where to look |
|---|---|
| Plugin missing from the menu | `depends.fs` requires an executable `/usr/bin/docker`; install Docker first, then `/etc/init.d/rpcd restart` |
| Switch on but the container won't start | Read the daemon output on **Overview**; usually the image failed to pull (network) or UDP 500/4500 is already taken |
| Clients connect then drop | Verify IPsec kernel modules; `dmesg` normally shows `xfrm`-related errors |
| `ipsec whack --status` reports missing modules | Install kmods matching your kernel, or build them with [immortalwrt-ipsec-kmods](https://github.com/lzylipu/immortalwrt-ipsec-kmods) |
| Downloaded `.mobileconfig` won't open | Make sure it came from the download button, not copied text — profiles must be streamed as binary |
| Settings changes have no effect | Click **Apply**; container-related options only take effect after a container restart |
| Certificates vanish after migrating routers | The `ikev2-vpn-data` volume did not move with you; export the UCI config from the settings page and back up that volume separately |

---

## 🤝 Contributing

1. Fork the repo and branch off `main`.
2. Backend changes must be mirrored in [docs/api-spec.md](./docs/api-spec.md).
3. Check `ucode` syntax before committing: `ucode -c root/usr/share/rpcd/ucode/ipsec_hwdsl2.uc`.
4. Mention the firmware version and device you tested on in the PR.

---

## 📄 License

[MIT](./LICENSE) License

The upstream image and scripts belong to Lin Song ([@hwdsl2](https://github.com/hwdsl2)) and follow their own licenses.
