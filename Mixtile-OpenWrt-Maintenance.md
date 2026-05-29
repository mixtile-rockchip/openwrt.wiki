# Mixtile OpenWrt Maintenance

## Repository structure

```
openwrt-24.10 分支 (2 commits on top of upstream tag):
  ┌── e1961de7  ci: add mixtile-release workflow              ← Commit 2: Workflow
  ├── 3511a691  rockchip: add Mixtile Edge2 and Blade3 support ← Commit 1: 设备支持 + Config
  └── <upstream v24.10.x tag>

gh-pages 分支:
  releases/{VERSION}/targets/rockchip/armv8/
    ├── *.img.gz              ← 固件
    ├── sha256sums            ← 校验文件
    └── packages/             ← kmod 包 (~1093)

GitHub Release (Draft):
  4 个固件 .img.gz (GitHub 自带 SHA256 校验)
```

## Branch model

- `main`: Mixtile development branch tracking OpenWrt `main`
- `openwrt-24.10`: Mixtile maintenance branch for OpenWrt `24.10.x`
- `openwrt-25.12`: Mixtile maintenance branch for OpenWrt `25.12.x`
- `gh-pages`: firmware and kmod packages download site

New Mixtile changes land in `main` first. Backport to `openwrt-25.12` and
`openwrt-24.10` only after the same change is proven to be compatible.

## Release tags

Tags follow the upstream version directly, without a Mixtile revision suffix:

- `mixtile-v24.10.x`
- `mixtile-v25.12.x`

Examples:

- `mixtile-v24.10.6`
- `mixtile-v25.12.4`

`24.10` remains supported only while upstream OpenWrt supports the series.
Freeze the branch after upstream declares `24.10` EOL.

## Version update procedure

When upstream releases a new version (e.g. v24.10.7):

### 1. Prepare source

```bash
cd /home/mixtile/work
git clone --bare https://git.openwrt.org/openwrt/openwrt.git /tmp/upstream-bare.git
git clone --branch v24.10.7 --single-branch /tmp/upstream-bare.git mixtile-v24.10.7-work
cd mixtile-v24.10.7-work
```

### 2. Cherry-pick Mixtile commits

```bash
git remote add mixtile https://github.com/mixtile-rockchip/openwrt.git
git fetch mixtile openwrt-24.10

# Commit 1: Device support (16 files, rarely conflicts)
git cherry-pick 3511a691 --no-commit

# Commit 2: Workflow (2 files, may need updates for new upstream changes)
git cherry-pick e1961de7 --no-commit

# Resolve conflicts if any, then:
git add -A
git commit -m "rockchip: add Mixtile Edge2 and Blade3 support" \
  --author="evtest-hash <84323112+evtest-hash@users.noreply.github.com>"
```

### 3. SSH-first validation

```bash
./scripts/feeds update -a && ./scripts/feeds install -a
cp configs/mixtile-edge2-24.10.config .config && make defconfig
make -j12 BUILD_LOG=1

# Verify output
ls bin/targets/rockchip/armv8/*mixtile*
```

### 4. Push and tag

```bash
git remote set-url origin https://github.com/mixtile-rockchip/openwrt.git
git checkout -b openwrt-24.10
git push --force origin openwrt-24.10

git tag mixtile-v24.10.7 HEAD
git push origin mixtile-v24.10.7
```

### 5. CI/CD produces

Tag push automatically triggers:
1. Build firmware for Edge2 and Blade3
2. Publish to gh-pages: `releases/24.10.7/targets/rockchip/armv8/`
3. Create Draft GitHub Release (4 firmware images)

### 6. Verify and publish

```bash
# Check draft release
gh release view mixtile-v24.10.7 --repo mixtile-rockchip/openwrt

# Publish after verification
gh release edit mixtile-v24.10.7 --repo mixtile-rockchip/openwrt --draft=false
```

### Potential conflict points

| File | Risk | Reason |
|---|---|---|
| `package/boot/uboot-rockchip/Makefile` | Medium | Upstream may update U-Boot version |
| `target/linux/rockchip/image/armv8.mk` | Medium | Upstream may add new devices |
| `02_network` | Low | Upstream may change network config logic |
| U-Boot/Kernel patches | Low | Same series (24.10.x) keeps same kernel version |
| Workflow | None | Decoupled from upstream code |

## Release configs

This repository keeps one Mixtile release config per board and stable series:

- `configs/mixtile-edge2-24.10.config`
- `configs/mixtile-blade3-24.10.config`
- `configs/mixtile-edge2-25.12.config`
- `configs/mixtile-blade3-25.12.config`

Each config builds only `rockchip/armv8` and enables exactly one profile:

- `mixtile_edge2`
- `mixtile_blade3`

## kmod packages

Firmware images have the kmod feed URL pre-configured in `/etc/opkg/customfeeds.conf`:

```
src/gz mixtile_kmod https://mixtile-rockchip.github.io/openwrt/releases/{VERSION}/targets/rockchip/armv8/packages
```

Users can install kernel modules directly:

```
opkg update
opkg install kmod-xxx
```

## Build machine

```
SSH:    ssh -p 2222 mixtile@172.22.3.24
Work:   /home/mixtile/work/
Cores:  12
RAM:    16 GB
Disk:   ~300 GB available
```
