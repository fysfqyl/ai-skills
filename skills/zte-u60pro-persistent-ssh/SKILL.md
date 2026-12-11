---
name: zte-u60pro-persistent-ssh
description: >-
  通过 USB ADB 为中兴 U60 Pro（MU5250）5G 随身路由器部署、验证及恢复持久化
  Dropbear SSH 服务。当用户要求为中兴 U60 Pro（MU5250）开启持久化 SSH、
  修复 SSH 开机自启或排查 Dropbear 问题时使用。
---

# 中兴 U60 Pro（MU5250）持久化 SSH 部署指南

通过 USB ADB 为中兴 U60 Pro（MU5250）部署独立、重启后持久生效的 `dropbear` SSH 服务，全过程不改动只读根文件系统 `/`。

## 设备架构与持久化机制

- **系统与架构**：OpenWrt 23.05.4（`sdx75/generic`）、`aarch64_cortex-a53`、musl libc（`/lib/ld-musl-aarch64.so.1`）。
- **存储分区**：
  - `/` 为**只读**（`ro`），切勿重新挂载或向 `/usr` 叠加自定义 overlay。
  - `/data`（`/dev/block/bootdevice/by-name/userdata`）可写且重启持久化，所有二进制程序、主机密钥、原始备份和 `service.sh` 统一放在 `/data/ssh/`。
  - `/etc` 由持久化 overlay `/zteoverlay/etc-upper_b` 承载，对 `/etc/rc.local`、`/etc/shadow` 和 `/etc/dropbear/authorized_keys` 的修改会在重启后保留。
- **防火墙**：`zone_lan_input` 允许局域网流量（`br-lan`，`192.168.0.1`），`dropbear` 监听 `22` 端口后即可在局域网内连接。

## 前置条件（Windows 主机）

1. 查找本地可用的 `adb.exe`（优先检查 `Get-Command adb`、`C:\platform-tools`，或已有本地工具链目录如 `D:\MuMuPlayer\nx_main\adb.exe`）。
2. 确认设备已连接且具备 root 权限的 ADB 会话：
   ```powershell
   & "<adb.exe路径>" devices
   & "<adb.exe路径>" -s <序列号> shell "id; cat /etc/openwrt_release"
   ```
3. 在 Windows PowerShell 5.1 中使用 `;` 分隔命令（并检查 `$LASTEXITCODE`），不要使用 `&&`。

## 部署步骤

### 1. 下载并校验官方 OpenWrt `dropbear` 安装包
- 安装包：`dropbear_2022.82-6_aarch64_cortex-a53.ipk`（仅依赖 `libc`）。
- 预期 SHA256：`d3641766115434b19c7e2201eb9a464f864d2b1a9875d9c1a3d0bf3cb3e238a7`。
- 下载路径（位于 `targets/mediatek/filogic/packages/`，而非 `base/`）：
  - `https://mirrors.tuna.tsinghua.edu.cn/openwrt/releases/23.05.4/targets/mediatek/filogic/packages/dropbear_2022.82-6_aarch64_cortex-a53.ipk`
  - 备用镜像：`mirrors.ustc.edu.cn/openwrt/...`、`mirrors.aliyun.com/openwrt/...` 或 `downloads.openwrt.org/...`
- 校验 `.ipk` 的 SHA256 一致后，从 `data.tar.gz`（兼容 gzip-tar 和 `ar` 格式的 `.ipk`）中提取 `./usr/sbin/dropbear`，并验证其 ELF 魔数 `\x7fELF` 与 AArch64 架构标识 `e_machine == 0xb7`。

### 2. 部署二进制文件并生成持久化主机密钥
通过 ADB 在设备端执行：
1. 创建目录并设置权限：
   ```sh
   mkdir -p /data/ssh/bin /data/ssh/keys /etc/dropbear
   chmod 700 /data/ssh/keys /etc/dropbear
   ```
2. 将 `dropbear` 推送至 `/data/ssh/bin/dropbear`，执行 `chmod 755 /data/ssh/bin/dropbear`，创建软链接（`dropbearkey`、`dbclient`、`scp`），并通过 `/data/ssh/bin/dropbear -V` 验证可执行性。
3. 幂等生成主机密钥（仅在缺失时生成）：
   ```sh
   [ -f /data/ssh/keys/dropbear_ed25519_host_key ] || /data/ssh/bin/dropbearkey -t ed25519 -f /data/ssh/keys/dropbear_ed25519_host_key
   [ -f /data/ssh/keys/dropbear_rsa_host_key ] || /data/ssh/bin/dropbearkey -t rsa -s 2048 -f /data/ssh/keys/dropbear_rsa_host_key
   chmod 600 /data/ssh/keys/dropbear_*_host_key
   touch /etc/dropbear/authorized_keys && chmod 600 /etc/dropbear/authorized_keys
   ```

### 3. 备份原始配置并设置登录凭据
1. 仅首次执行一次性备份（勿覆盖已有 `.orig.bak`）：
   ```sh
   [ -f /data/ssh/shadow.orig.bak ] || (cp -a /etc/shadow /data/ssh/shadow.orig.bak && chmod 600 /data/ssh/shadow.orig.bak)
   [ -f /data/ssh/rc.local.orig.bak ] || cp -a /etc/rc.local /data/ssh/rc.local.orig.bak
   ```
2. 优先将用户的 SSH 公钥写入 `/etc/dropbear/authorized_keys`，或通过 `passwd root` 设置用户指定/临时初始密码，并提醒用户在首次登录后及时通过 `passwd` 修改密码。

### 4. 创建 `/data/ssh/service.sh`（仅使用 Unix LF 换行）
在本地使用纯 `\n`（LF，禁止 CRLF）写入 `service.sh`（避免在 PowerShell 双引号内发生 `$()` 展开），推送到 `/data/ssh/service.sh`，设置 `chmod 755`，并使用 `sh -n /data/ssh/service.sh` 校验语法：

```sh
#!/bin/sh
SSH_DIR="/data/ssh"
BIN="$SSH_DIR/bin/dropbear"
KEY_DIR="$SSH_DIR/keys"
PID_FILE="/var/run/dropbear.pid"
PORT="22"

ensure_keys() {
    mkdir -p "$KEY_DIR" /etc/dropbear
    chmod 700 "$KEY_DIR" /etc/dropbear
    [ -f /etc/dropbear/authorized_keys ] && chmod 600 /etc/dropbear/authorized_keys
    if [ ! -f "$KEY_DIR/dropbear_ed25519_host_key" ]; then
        "$SSH_DIR/bin/dropbearkey" -t ed25519 -f "$KEY_DIR/dropbear_ed25519_host_key" >/dev/null 2>&1
    fi
    if [ ! -f "$KEY_DIR/dropbear_rsa_host_key" ]; then
        "$SSH_DIR/bin/dropbearkey" -t rsa -s 2048 -f "$KEY_DIR/dropbear_rsa_host_key" >/dev/null 2>&1
    fi
    chmod 600 "$KEY_DIR"/dropbear_*_host_key 2>/dev/null
}

is_running() {
    [ -f "$PID_FILE" ] && kill -0 "$(cat "$PID_FILE" 2>/dev/null)" 2>/dev/null
}

start() {
    if is_running; then
        echo "dropbear already running (pid=$(cat "$PID_FILE"))"
        return 0
    fi
    ensure_keys
    "$BIN" -P "$PID_FILE" -p "$PORT" \
        -r "$KEY_DIR/dropbear_ed25519_host_key" \
        -r "$KEY_DIR/dropbear_rsa_host_key"
    sleep 1
    if is_running; then
        echo "dropbear started (pid=$(cat "$PID_FILE"))"
        return 0
    else
        echo "dropbear failed to start"
        return 1
    fi
}

stop() {
    if [ -f "$PID_FILE" ]; then
        kill "$(cat "$PID_FILE" 2>/dev/null)" 2>/dev/null
        rm -f "$PID_FILE"
    fi
    pkill -f "$BIN" 2>/dev/null || true
}

status() {
    if is_running; then
        echo "running (pid=$(cat "$PID_FILE"))"
    else
        echo "stopped"
        return 1
    fi
}

case "$1" in
    start)   start ;;
    stop)    stop ;;
    restart) stop; sleep 1; start ;;
    status)  status ;;
    *) echo "Usage: $0 {start|stop|restart|status}"; exit 1 ;;
esac
```

### 5. 将开机自启挂入 `/etc/rc.local`
1. 拉取 `/etc/rc.local` 到本地检查内容。
2. 幂等插入 `sh /data/ssh/service.sh start` 到 `exit 0` 之前（若存在 `sh /data/ufi-tools/service.sh start` 则紧随其后），完整保留原有的 `[Flash Protect]`、`ufi-tools` 与 `usb_op` 语句，并确保使用 LF 换行且末尾保留换行符。
3. 推送回 `/etc/rc.local`，执行 `chmod 755 /etc/rc.local` 并用 `sh -n /etc/rc.local` 校验语法。

## 验证清单

1. 启动并查看状态：`sh /data/ssh/service.sh restart && sh /data/ssh/service.sh status`。
2. 确认设备已监听 `22` 端口（`netstat -tlnp | grep ':22'`），且从 Windows 发起 TCP 连接可收到 `SSH-2.0-dropbear` Banner。
3. 使用临时生成的 ED25519 密钥追加到 `/etc/dropbear/authorized_keys`，执行 `ssh -i <temp_key> -o BatchMode=yes root@192.168.0.1 "id; uname -a"` 验证完整登录与命令执行，随后立即恢复 `/etc/dropbear/authorized_keys` 并删除临时密钥对。
4. 确认 `/data/ssh/` 与 `/zteoverlay/etc-upper_b/{rc.local,shadow}` 均已持久化落盘。
5. **重启原则**：除非用户明确要求，否则不要主动重启路由器。若进行重启验证，注意 `/etc/rc.local` 在开机较晚阶段执行（约 60–90 秒），即使 `80`/`2333` 端口已通，也需稍作等待再判断 `22` 端口是否未起。

## 回滚方案

如需通过 ADB 还原开机自启与 `root` 密码改动：
```sh
sh /data/ssh/service.sh stop
cp -a /data/ssh/rc.local.orig.bak /etc/rc.local && chmod 755 /etc/rc.local
cp -a /data/ssh/shadow.orig.bak /etc/shadow && chmod 600 /etc/shadow
```
