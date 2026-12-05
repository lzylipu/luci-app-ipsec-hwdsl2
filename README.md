# 🛡️ luci-app-ipsec-hwdsl2

**OpenWrt / ImmortalWrt 上的 IPsec VPN 可视化管理面板**

**[English](./README_EN.md) | 简体中文**

> 🛡️ 一套运行在路由器上的 IPsec VPN 可视化控制面：容器自动拉停、密钥自动生成、证书与用户全图形化管理、客户端配置二进制无损下载。

---

## 📖 简介

本插件把 Lin Song（[@hwdsl2](https://github.com/hwdsl2)）的 [hwdsl2/ipsec-vpn-server](https://github.com/hwdsl2/docker-ipsec-vpn-server) 容器搬进 LuCI，做成一个纯粹的路由器侧控制面：

- 不需要 SSH 进路由器敲 `docker run`
- 不需要手抄 PSK、密码和 `ipsec.secrets`
- 客户端配置（`.mobileconfig` / `.sswan` / `.p12`）在网页上点一下就下载

它**不替换、不修改**上游镜像结构，只是通过 `docker` CLI 管理容器的生命周期与账号文件。

---

## ✨ 特性

- **🔌 智能容器生命周期** — 主开关开启时，若系统中不存在同名容器，会用内置模板自动 `docker run` 一个新容器（`--restart=always`）；主开关关闭时执行 `docker stop`，释放 500/4500 UDP 端口，容器本身保留，下次开启直接 `docker start`。
- **🔑 密钥自动生成** — 首次部署时若 PSK 或管理员密码留空，后端用 `/dev/urandom` 生成高强度随机值并回填 UCI，因此开启即可用，不会出现空密码容器。
- **📂 IKEv2 证书管理** — 调容器内 `ikev2.sh`，在网页上创建、吊销、删除客户端证书。
- **💾 配置二进制无损下载** — 后端在容器内做 Base64 流式传输，避免 LuCI 文本通道把二进制描述文件写坏。支持：
  - `.mobileconfig` — iOS / macOS 原生描述文件
  - `.sswan` — Android strongSwan 配置
  - `.p12` — Windows / Linux 证书包
- **👥 双写用户管理** — L2TP/IPsec PSK 与 Cisco IPsec XAuth 用户统一管理，同时双写容器内 `chap-secrets`（L2TP）与 `passwd`（XAuth），不会出现「一边能连一边不能连」。
- **🎨 状态总览** — 顶部卡片展示容器状态、镜像、端口映射、`ipsec whack --trafficstatus` 的活跃 SA 数与守护进程日志流，可一键启动 / 停止 / 重启容器。
- **📦 配置导入导出** — UCI 配置一键导出为文件、从文件导入，换机迁移不用重新填表。

---

## 🖥️ 界面

菜单挂在 `服务 → IPsec VPN (hwdsl2)` 下，分四页：

| 页面 | 作用 |
|---|---|
| 概况 | 容器状态卡片、镜像与端口、活跃 SA、守护进程状态输出 |
| IKEv2 客户端 | 证书列表、创建 / 吊销 / 删除、下载 `.mobileconfig` `.sswan` `.p12` |
| L2TP / XAuth 用户 | 用户增删改、下载对应客户端配置 |
| 设置 | 主开关、容器名 / 镜像 / 数据卷、PSK 与账号密码、DNS、公网地址、导入导出 |

视图在窄屏（手机浏览器打开路由器后台）下按单列堆叠，卡片与表格不横向溢出。

---

## ✅ 前置条件

| 项目 | 要求 |
|---|---|
| 系统 | OpenWrt 23.05+ / ImmortalWrt 23.05+（需要 `ucode` 与 `luci-base`） |
| Docker | `docker` + `dockerd` 已安装并运行（插件 `LUCI_DEPENDS` 已声明） |
| 内核 | 需要 IPsec 相关内核模块，见下方说明 |
| 端口 | 宿主机 500/udp、4500/udp 未被占用 |
| 网络 | 公网可达（或至少客户端能直连的地址），NAT 后需放行 UDP 500/4500 |

> ⚠️ **内核模块**：官版 OpenWrt 默认不带 IPsec 内核模块。若 `ipsec whack --status` 报模块缺失，请安装与本机内核版本匹配的 kmod 包，或用 [immortalwrt-ipsec-kmods](https://github.com/lzylipu/immortalwrt-ipsec-kmods) 里的脚本单独构建。

---

## 🚀 安装

### 方式一：ImageBuilder 打进固件（推荐）

在 `feeds.conf.custom` 中加入本仓库，然后在 ImageBuilder 的包列表里加 `luci-app-ipsec-hwdsl2`：

```text
src-git ipsec_hwdsl2 https://github.com/lzylipu/luci-app-ipsec-hwdsl2.git
```

```bash
./scripts/feeds update -a && ./scripts/feeds install -a
make image PROFILE=<你的设备> PACKAGES="luci-app-ipsec-hwdsl2"
```

参考实现见 [ImmortalWrt-ImageBuilder](https://github.com/lzylipu/ImmortalWrt-ImageBuilder)。

### 方式二：手动编译 ipk

把仓库放进 OpenWrt 源码树的 `package/` 下（需保持 `luci.mk` 的相对路径 `../../luci.mk` 成立）：

```bash
cd openwrt
git clone https://github.com/lzylipu/luci-app-ipsec-hwdsl2.git package/luci-app-ipsec-hwdsl2
make package/luci-app-ipsec-hwdsl2/compile V=s
```

产物在 `bin/packages/*/base/luci-app-ipsec-hwdsl2_*.ipk`，上传后用 `opkg install` 安装。

### 方式三：直接拷文件到已装好的系统（调试用）

```bash
scp -r root/* root@<router>:/          # uci-defaults / menu.d / acl.d / ucode
scp -r htdocs/* root@<router>:/www/    # LuCI 视图
ssh root@<router> 'chmod +x /etc/uci-defaults/80-ipsec-hwdsl2; /etc/uci-defaults/80-ipsec-hwdsl2; /etc/init.d/rpcd restart'
```

---

## ⚙️ 配置

配置文件：`/etc/config/ipsec-hwdsl2`，只有一个 `global` 段，由 `root/etc/uci-defaults/80-ipsec-hwdsl2` 首次开机写入默认值。

| 选项 | 默认值 | 说明 |
|---|---|---|
| `enabled` | `0` | 主开关。`1` = 确保容器运行（不存在则创建），`0` = 停止容器但保留 |
| `container_name` | `ipsec-vpn-server` | 容器名，也是后端所有 `docker` 命令的操作对象 |
| `image` | `hwdsl2/ipsec-vpn-server:latest` | 使用的镜像，可换成固定 tag 或私有仓库地址 |
| `volume` | `ikev2-vpn-data:/etc/ipsec.d` | 挂载到容器的数据卷，证书与密钥都在这里，删容器不丢 |
| `auto_setup` | `1` | 保留字段，标记是否按模板自动创建容器 |
| `vpn_ipsec_psk` | 空 | L2TP/IPsec 预共享密钥；留空则自动生成并回填 |
| `vpn_user` | 空 | 默认 VPN 用户名；留空则用 `vpnuser` |
| `vpn_password` | 空 | 默认 VPN 密码；留空则自动生成并回填 |
| `dns_srv1` | `1.1.1.1` | 推送给客户端的首选 DNS |
| `dns_srv2` | `1.0.0.1` | 推送的备用 DNS |
| `public_ip` | 空 | 公网地址 / 域名，填了才传 `VPN_DNS_NAME`；空则用镜像自动探测 |

对应的容器启动参数（由后端 `run_container_start()` 拼装）：

```text
docker run --name <container_name> --privileged --restart=always \
  -v /lib/modules:/lib/modules:ro \
  -p 500:500/udp -p 4500:4500/udp \
  -v <volume> \
  -e VPN_IPSEC_PSK=... -e VPN_USER=... -e VPN_PASSWORD=... \
  -e VPN_DNS_SRV1=... -e VPN_DNS_SRV2=... [-e VPN_DNS_NAME=...] \
  -d <image>
```

命令行改配置等价于在网页上改：

```bash
uci set ipsec-hwdsl2.@global[0].enabled='1'
uci commit ipsec-hwdsl2
/etc/init.d/rpcd restart
```

---

## 📋 使用流程

1. 装好 Docker，确认 `docker ps` 能正常输出。
2. 打开 `服务 → IPsec VPN (hwdsl2) → 设置`，按需改镜像 / DNS / 公网地址，**PSK 与密码可以直接留空**。
3. 打开主开关 → 后端检测到容器不存在，自动用模板创建并启动，生成的密钥回填到设置页。
4. 到「概况」确认容器 `Up`、端口映射正确、`ipsec whack --trafficstatus` 有输出。
5. 到「IKEv2 客户端」创建一台设备，下载 `.mobileconfig`（Apple）或 `.sswan`（Android）导入即可连接。
6. 需要传统账号时去「L2TP / XAuth 用户」加用户，同样在网页上直接下载客户端配置。

---

## 📁 项目结构

```text
luci-app-ipsec-hwdsl2/
├── Makefile                              # luci.mk 打包入口，声明依赖
├── htdocs/luci-static/resources/view/ipsec-hwdsl2/
│   ├── overview.js                       # 概况：状态卡片、SA、守护进程输出
│   ├── clients.js                        # IKEv2 证书：增删吊销、配置下载
│   ├── users.js                          # L2TP / XAuth 用户管理
│   └── settings.js                       # 设置：UCI 表单、导入导出、容器操作
├── po/zh_Hans/ipsec-hwdsl2.po            # 中文翻译
├── root/
│   ├── etc/uci-defaults/80-ipsec-hwdsl2  # 首次开机写入默认配置
│   └── usr/share/
│       ├── luci/menu.d/                  # 菜单定义
│       ├── rpcd/acl.d/                   # ubus 权限
│       └── rpcd/ucode/ipsec_hwdsl2.uc    # 后端：docker 生命周期、证书、用户、配置读写
└── docs/api-spec.md                      # ubus 方法签名与返回结构
```

后端对外暴露的 ubus 方法（`luci.ipsec-hwdsl2.*`）在 [docs/api-spec.md](./docs/api-spec.md) 中有完整签名。

---

## 🔧 故障排查

| 现象 | 排查方向 |
|---|---|
| 菜单里看不到插件 | `depends.fs` 要求 `/usr/bin/docker` 可执行；先确认 Docker 装好，再 `/etc/init.d/rpcd restart` |
| 开关打开但容器起不来 | 看「概况」的守护进程输出；常见是镜像没拉下来（网络）或 500/4500 端口被别的服务占用 |
| 客户端连上就断 | 检查内核 IPsec 模块是否齐全；`dmesg` 里通常有 `xfrm` 相关报错 |
| `ipsec whack --status` 报模块缺失 | 安装匹配内核版本的 kmod，或用 [immortalwrt-ipsec-kmods](https://github.com/lzylipu/immortalwrt-ipsec-kmods) 构建 |
| 下载的 `.mobileconfig` 打不开 | 确认走的是网页按钮而不是复制文本；配置文件必须二进制流下载 |
| 改了设置不生效 | 设置页改完要点「应用」，容器相关项需要重启容器才生效 |
| 换机后证书全丢 | 数据卷 `ikev2-vpn-data` 没跟着迁移；用设置页的导出功能迁移 UCI，并单独备份该 volume |

---

## 🤝 贡献

1. Fork 本仓库并从 `main` 开分支。
2. 后端改动请同步更新 [docs/api-spec.md](./docs/api-spec.md)。
3. 提交前确认 `ucode` 语法通过：`ucode -c root/usr/share/rpcd/ucode/ipsec_hwdsl2.uc`。
4. 提 PR 时说明测试过的固件版本与设备。

---

## 📄 许可证

[MIT](./LICENSE) License

上游镜像与脚本归 Lin Song（[@hwdsl2](https://github.com/hwdsl2)）所有，遵循其各自许可证。
