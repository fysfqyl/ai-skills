---
name: openwrt-mu5250-flash
description: >-
  针对 GitHub 仓库 Jack-bin183/openwrt-Mu5250，在中兴 U60 Pro（MU5250）上完成
  OpenWrt 25.12.6 的 GitHub Actions 云端编译、SSH 直连预检、离线安全传包与刷入、
  重启验收（含 Windows IPv4 假失联处理）及两阶段彻底无损卸载。当用户要求编译、刷写、
  升级或卸载 openwrt-Mu5250 固件到 U60 Pro 设备时使用。
---

# 中兴 U60 Pro（MU5250）刷写 `openwrt-Mu5250`（OpenWrt 25.12.6）指南

面向仓库 `https://github.com/Jack-bin183/openwrt-Mu5250` 的端到端编译、无损刷入、验收与卸载流程。

## 1. 架构与前提核对

- **无损单用户态接管**：不刷写 `boot` / `modem` / `rootfs` 等只读分区，安装于 `/data/openwrt-custom`，通过 `/etc/rc.common` 钩子接管用户态，支持 90 秒看门狗自动回退（首次 `once` 试运行通过后自动转 `persistent`）及双系统切换。
- **仅提供源码**：该仓库不发布 Releases 预编译包，必须先在 Linux 环境（或 GitHub Actions）编译出 `dist/` 产物：
  - `u60pro-openwrt-25.12.6-universal.tar.gz`
  - `u60pro-openwrt-25.12.6-universal.tar.gz.sha256`
  - `u60-install.sh`
- **设备前提**：国行 `MU5250`、`Linux 5.15-perf` (`aarch64`) 同代原厂底包（如 B27 / B28 / B31），具备 root SSH / WebSSH 权限，`/data` 可用空间 `>= 280 MB`。

## 2. 获取安装包：GitHub Actions 云端编译（Windows 无 WSL/Docker 首选）

若用户本机为 Windows 且未安装 WSL2 / Docker（公开 Fork 免费，约 45–90 分钟）：

1. **优先检查是否已配置 GitHub MCP**（如 `github` MCP 的 `get_me`、`fork_repository`、`create_or_update_file` 等工具）：
   - 若已配置且用户同意，先调用 `get_me` 验证登录状态（或引导完成 GitHub 授权连接），再协助 Fork `Jack-bin183/openwrt-Mu5250` 并直接提交 `.github/workflows/build.yml` 以开启 GitHub Actions 云端编译。
   - 若未配置 GitHub MCP 或权限受限，再回退为引导用户在 GitHub 网页端手动 Fork 仓库并新增 `.github/workflows/build.yml` 触发编译。
2. **关键避坑项**：
   - `ubuntu-24.04` 默认磁盘空间不足，编译前必须先清理 `/usr/share/dotnet`、`/opt/ghc`、`/usr/local/lib/android`、`/usr/local/share/boost`、`/opt/hostedtoolcache/CodeQL`、`/usr/local/.ghcup` 及 Docker 镜像缓存。
   - Ubuntu 24.04 使用 `libncurses-dev` 替代 `libncurses5-dev`，并补齐 `zstd`、`time`。

```yaml
name: Build U60 Pro OpenWrt 25.12.6

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-24.04
    timeout-minutes: 300
    steps:
      - name: Free disk space
        run: |
          sudo rm -rf /usr/share/dotnet /opt/ghc /usr/local/lib/android \
            /usr/local/share/boost /opt/hostedtoolcache/CodeQL /usr/local/.ghcup
          sudo docker image prune --all --force || true
          sudo apt-get clean
          df -h
      - uses: actions/checkout@v4
      - name: Install build dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y build-essential clang flex bison g++ gawk \
            gcc-multilib g++-multilib gettext git libncurses-dev libssl-dev \
            python3 python3-setuptools python3-pyelftools rsync swig unzip \
            zlib1g-dev file wget curl xz-utils pkg-config zstd time
      - name: Build bundle
        run: |
          chmod +x scripts/build-from-source.sh native-screen/build.sh
          ./scripts/build-from-source.sh
          ls -lh dist/
      - name: Upload dist artifacts
        uses: actions/upload-artifact@v4
        with:
          name: u60pro-openwrt-25.12.6-dist
          path: dist/*
          retention-days: 14
```

## 3. 设备直连与预检

- **优先直连**：若电脑已接入 U60 Pro 局域网（`192.168.0.1`），先探测端口（常见 SSH 端口 `22` / `2222`），主动询问用户 root 密码或索要 SSH 凭据/私钥直接连上去检查，不要先要求用户手工在 WebSSH 贴输出。
- **只读预检项**：
  - `id`（`uid=0`）、`uname -a`（`5.15*` + `aarch64`）
  - `uci -q get zwrt_common_info.common_config.model_name`（`MU5250`）与底包版本
  - `df -h /data`（可用 `>= 280 MB`）
  - 原厂锚点与依赖：`/etc/rc.common`、`/etc/rc.d/S98postboot.init`、`/lib/ld-musl-aarch64.so.1`、`/usr/lib/libqmi_cci.so.1`、`/usr/sbin/hostapd`、`wlan.ko`、`rmnet_core.ko`、语音 HAL 组件（`agm_server`、`csd_server`、`diag-router`、`servicemanager`、`libdiag.so.1`）
- **刷入前向用户确认两项参数**：
  1. 新系统 LuCI / SSH（22 端口）初始密码（不设默认为 `admin`）
  2. 是否开启 5G VoNR / VoLTE 基带语音 NV 解锁（默认开启；跳过加 `--no-voice`）

## 4. 离线传包、安装与安全重启

1. **本地校验**：解压产物 zip，核对 `.tar.gz` 的 SHA256 与 `.sha256` 文件一致，且 `u60-install.sh` 为纯 LF 换行。
2. **SSH 二进制直传（推荐，免开 HTTP 服务与 Windows 防火墙）**：
   - 在 Windows PowerShell 中切勿使用 PowerShell 管道传二进制文件；使用 Python `subprocess.run(['ssh', ..., 'cat > /data/<file>'], stdin=open(local_path, 'rb'))` 推送 `u60-install.sh` 与 `u60pro-openwrt-25.12.6-universal.tar.gz`。
   - 传完在设备端执行 `chmod 0755 /data/u60-install.sh && sha256sum /data/u60pro-openwrt-25.12.6-universal.tar.gz` 复核一致性。
3. **离线执行安装（加 `--no-reboot` 以便完整核对日志）**：
   ```sh
   sh /data/u60-install.sh \
     --file /data/u60pro-openwrt-25.12.6-universal.tar.gz \
     --password <用户指定密码> \
     --no-reboot -y
   ```
   确认退出码为 `0`、`[1/6]`–`[6/6]` 全部通过、`/etc/rc.common.stock` 已生成且 `/data/openwrt-custom/bin/u60-bootctl status` 正常。
4. **写入 SSH 公钥（可选）**：若用户使用 SSH 私钥登录，使用 `ssh-keygen -y -f <私钥>` 导出公钥（勿直接信任可能为空的 `.pub` 文件），写入 `/data/openwrt-custom/current/etc/dropbear/authorized_keys`（`chmod 0600`）。
5. **异步重启**：避免 SSH 断连卡死或返回 `255`：
   ```sh
   sync; nohup sh -c 'sleep 2; reboot' >/dev/null 2>&1 </dev/null &
   ```

## 5. 重启验收与看门狗检查

1. 等待约 50–60 秒后探测 `192.168.0.1` 的 `22` / `80` 端口。
2. **Windows WLAN 假失联排查**：重启后 Windows 可能先获得 OpenWrt IPv6（`fd60:b31:5250::...`）但未刷新 IPv4 租约导致 `192.168.0.1` 不通。此时先检查 `ipconfig`，执行 `ipconfig /renew "WLAN"`（或先通过 `fd60:b31:5250::1` 验证）。
3. 连接新系统 SSH（端口 `22`，加 `-o UserKnownHostsFile=NUL` 避免主机密钥冲突）：
   - 验证 `u60-bootctl status`：`active_userspace=openwrt-25.12.6`、`boot_mode=persistent`、`last_boot_status=HEALTHY`（首次开机前 90 秒内可能短暂显示 `once`，通过看门狗后自动转为 `persistent`）。
   - 验证 `http://192.168.0.1/`（LuCI）与 `http://192.168.0.1/u60/` 返回 `HTTP/1.1 200 OK`。
4. 确认健康后清理临时压缩包（OpenWrt 容器内宿主机目录位于 `/proc/1/root/data`）：
   ```sh
   rm -f /proc/1/root/data/u60pro-openwrt-25.12.6-universal.tar.gz
   ```
   保留 `/proc/1/root/data/u60-install.sh` 以便后续无损卸载。

## 6. 双系统切换与两阶段彻底无损卸载

- **切换系统**：小屏长按电源键双向切换；终端执行 `u60-bootctl stock && reboot` 回原厂，或开机按住 Reset 孔强制回原厂。
- **彻底卸载（必须分两阶段，因 OpenWrt 内挂载着 `/data/openwrt-custom`）**：
  1. **第一阶段（OpenWrt 内，端口 `22`）**：执行 `sh /proc/1/root/data/u60-install.sh --uninstall --no-reboot` 还原基带语音 NV、`WCNSS_qcom_cfg.ini` 与 `/etc/rc.common`，用 `cmp -s /proc/1/root/etc/rc.common /proc/1/root/etc/rc.common.stock` 核对一致且 `boot_mode=stock` 后异步重启。
  2. **第二阶段（回到原厂后）**：确认原厂 SSH 恢复且 `22` 端口关闭后，执行 `sh /data/u60-install.sh --uninstall --purge --no-reboot` 删除 `/data/openwrt-custom`，复核 `cmp -s /etc/rc.common /etc/rc.common.stock` 后再清理 `/data/u60-install.sh` 与 `/etc/rc.common.stock`。
