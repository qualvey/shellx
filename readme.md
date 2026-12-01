# ShellX - 一键部署脚本

轻量代理一键安装工具包，自动识别 `OpenRC / systemd`、`x86_64 / aarch64 / armv7l`，`sudo` 自适应。

- 统一入口（推荐，自动分发）：`xray.sh` → `alpine/xray.sh`（OpenRC）/ `linux/xray.sh`（systemd）
- `Xray`：`VLESS + REALITY(vision)` + `Shadowsocks 2022 (2022-blake3-aes-128-gcm)`，二选一或共存
- `sing-box`（仅 Alpine）：`Shadowsocks` + `NextTrace`

---

## 1. 安装 Xray（推荐）

```shell
sh <(curl -fsSL https://raw.githubusercontent.com/qualvey/shellx/master/xray.sh)
```

分发逻辑：有 `rc-service` 走 `alpine`，有 `systemctl` 走 `linux`。需 `curl/wget`，缺 `curl` 自动装（`apk/apt/dnf/yum/pacman/zypper`）。

### systemd（Ubuntu/Debian/Rocky/Alma/CentOS/Fedora）

直接跑也行：

```shell
bash <(curl -fsSL https://raw.githubusercontent.com/qualvey/shellx/master/linux/xray.sh)
```

- 二进制：`/usr/local/bin/xray`（官方 `install-release.sh` 装的，带 `xray.service`）
- 配置：`/usr/local/etc/xray/config.json`，链接：`/usr/local/etc/xray/config.json.vless_link.txt`
- 日志：`/var/log/xray/xray.log`
- 服务：`systemctl status|restart|start xray.service`，改配置后自动 `daemon-reload + restart`

### OpenRC（Alpine）

```shell
sh <(curl -Ls https://raw.githubusercontent.com/qualvey/shellx/master/alpine/xray.sh)
```

- 二进制：`/usr/local/bin/xray`（直解 `Xray-linux-64/arm64-v8a/arm32-v7a.zip`，只解 `xray` 省空间）
- 配置：`/etc/xray/config.json`，链接：`/etc/xray/vless_link.txt`
- 服务：`rc-service xray status|start|stop|restart`，`rc-update add xray default`

---

## 2. 安装 sing-box（仅 Alpine）

```shell
sh <(curl -Ls https://raw.githubusercontent.com/qualvey/shellx/master/alpine/sing-box.sh)
```

- 二进制：`/usr/bin/sing-box`，配置：`/etc/sing-box/config.json`
- 服务：`rc-service sing-box status|start|stop|restart`
- 附带 `NextTrace` 路由追踪

---

## 3. 常用场景

交互式运行时按提示填，非交互（管道/CI，无 tty）走默认值：`VLESS 443 + www.apple.com`，`SS` 禁用。

### A. 只要 VLESS+REALITY（翻墙 / 对抗 DPI）

1. 跑统一入口
2. `PORT` 回车（默认 `443`），`UUID` 回车（随机），`TARGET` 填 `www.apple.com`，`REALITYDomain` 填 `www.apple.com`，`Private Key` 回车
3. `SS 端口` 留空回车
4. 复制输出的 `vless://...?security=reality&...#VLESS-REALITY` 到客户端

重装后看链接：

```shell
# systemd
sudo cat /usr/local/etc/xray/config.json.vless_link.txt
sudo cat /usr/local/etc/xray/config.json
# openrc
sudo cat /etc/xray/vless_link.txt
```

### B. 只要 Shadowsocks 2022（不出 GFW / 内网 / 低延迟业务）

最佳实践：`2022-blake3-aes-128-gcm + PSK(base64)`，不用旧 `chacha20/aes-256-gcm` 明文密码。

1. `PORT` 输入 `n` 禁用 VLESS
2. `SS 端口` 如 `8388`，`密码` 留空自动 `openssl rand -base64 16`（24 字符，`==` 结尾正常）
3. 自带 `PSK` 则粘贴（须 `base64`，`22-64` 字符，如 `openssl rand -base64 16` 生成的）

客户端：`method=2022-blake3-aes-128-gcm`，`password=PSK`，`tcp+udp` 全开。

### C. 双协议共存（一个对国外、一个对内）

`PORT=443` 正常配 VLESS，`SS 端口=8388` 再配一个，生成 `config.json` 里两个 `inbounds`，`outbounds` 均为 `freedom`。

### D. 非交互 / 批量开机器

```shell
curl -fsSL https://raw.githubusercontent.com/qualvey/shellx/master/xray.sh | sh
# 之后手动改 /usr/local/etc/xray/config.json 再 restart
```

### E. 改配置 / 升级 / 迁移

再跑一遍脚本即可：

- 已安装会问 `是否重新安装/升级？[y/N]`、`是否重新配置？[y/N]`
- 重配前自动备份：`config.json.backup`（systemd）/ 直接覆盖前确认（OpenRC）
- 升级 Xray：选 `y` 重装；只改端口/密码：选重配

### F. 排错

```shell
# 配置校验
xray run -test -config /usr/local/etc/xray/config.json
# 或 alpine
xray run -test -config /etc/xray/config.json

# 日志/服务
journalctl -u xray.service -f
systemctl restart xray.service
rc-service xray restart; tail -f /var/log/xray/xray.log

# 端口/防火墙别忘放行：443/tcp + SS端口/tcp+udp
ss -tlnp | grep -E '443|8388'
```

---

## 注意

- `SS2022` 的 `password` 是 `PSK`，不是随便设的密码，长度不对 Xray 拒绝启动，留空自动生成最稳。
- `VLESS REALITY` 的 `TARGET/SNI` 用大厂域名（如 `www.apple.com`），`TARGET` 可带端口（默认补 `:443`），`shortIds=22`、`flow=xtls-rprx-vision`、`fp=chrome` 已写死。
- 开 `443` 需 root / `CAP_NET_BIND_SERVICE`，脚本用 `sudo` 跑即可。
