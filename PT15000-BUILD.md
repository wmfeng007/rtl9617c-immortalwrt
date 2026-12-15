# PT15000-H01 updated image

This branch adds a GitHub Actions build for the Youhua PT15000-H01.

## Target

- ImmortalWrt source revision: `4f6bda7`
- Target: `rtl9617c/generic`
- Profile: `youhua_pt1500_h01_2p5g`
- Kernel: 6.18.64
- Architecture: `aarch64_cortex-a53`

## Added features

- `kmod-zram` + `zram-swap`
- `kmod-tcp-bbr`
- `kmod-sched-core` (includes HTB), `kmod-sched`, `kmod-sched-cake`
- `tc-tiny`
- `kmod-wireguard`, `wireguard-tools`, `kmod-tun`, `luci-proto-wireguard`
- `meow` 0.31.3 + `luci-app-meow` from the pinned
  `zow2023/luci-app-meow` feed
- KidNet scripts and the existing geosite database under `files/`
- First-boot uci-defaults enabling meow, KidNet and the ZRAM swap service

No node credentials, onboarding passwords, node subscriptions, private keys,
or other secrets are intentionally included in this repository or in the
build overlay. The image contains package defaults only.

## After flashing

Restore the PT15000 configuration backup and the private runtime files
(meow node configuration, KidNet web password, device inventory, etc.) from
the current working unit. The baseline image includes the software and
kernel modules, but not this installation's private data.

The current WANG-wifi/AP topology and XDR/AP migration are not part of this
image build.
