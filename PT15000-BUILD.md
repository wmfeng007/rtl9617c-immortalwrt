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
- Complete LuCI web management from the pinned ImmortalWrt `luci` feed
  (`6839c87b4da0e8274ab6c0948e688c26447c1547`): `luci-theme-bootstrap`,
  `uhttpd-mod-ubus`, `luci-mod-admin-full`, `luci-mod-network`,
  `luci-mod-status`, `luci-mod-system` and `luci-i18n-base-zh-cn`
- KidNet scripts and the existing geosite database under `files/`
- First-boot uci-defaults enabling meow, KidNet and the ZRAM swap service
- First-boot uci-defaults (`90-pt15000-uhttpd`) that removes the stale
  `uhttpd.main.lua_prefix` Lua SGI handler and sets
  `uhttpd.main.ubus_prefix='/ubus'`, while leaving the packaged `home /www`
  and `cgi_prefix /cgi-bin` defaults and all other uhttpd options untouched

## Web management fix

The earlier image selected only `luci-base` and `uhttpd`, so a fresh flash
had `/cgi-bin/luci` failing (missing Bootstrap theme templates and admin
modules), `/ubus` returning 404 (no `uhttpd-mod-ubus`) and a stale
`lua_prefix` pointing at the removed Lua SGI dispatcher. The config now
selects the full set of direct web packages above from the pinned luci
feed; their runtime dependencies (`luci-lib-uqr`, `rpcd-mod-iwinfo`, etc.)
are pulled automatically by the package dependency resolver.

The workflow's Configure step fails unless every directly selected package
symbol, including all new LuCI/uhttpd packages and the existing proxy,
WireGuard, KidNet and ZRAM/BBR packages, survives `make defconfig` as `=y`.
After building, the `Static acceptance of web management stack` step checks
the final `.config`, the build rootfs package database and installed files
(ucode dispatcher, Bootstrap templates/assets, `uhttpd-mod-ubus`, admin
module menus, zh-cn translation, `S50uhttpd` boot link) and that both
overlay uci-defaults scripts are executable, syntax-valid and identical to
the checked-in files. Its report is uploaded as `web-stack-acceptance.txt`
alongside the firmware and `selected-config.txt`.

This is static build acceptance only. It does not flash a device or claim
hardware verification; in particular, HTTP behaviour after first boot must
still be verified on the target unit.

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
