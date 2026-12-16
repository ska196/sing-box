# sing-box

Install the latest stable sing-box on Debian, Ubuntu, or Alpine. Supports systemd, OpenRC, and background mode for containers without an init system.

| Protocol | Port |
| --- | --- |
| VLESS + REALITY + XTLS Vision | 60001/tcp |
| Hysteria2 | 60002/udp |
| TUIC v5 | 60003/udp |
| Snell v5 (v4-compatible clients) | 60004/tcp |
| Snell v6 | 60005/tcp |

REALITY, Hysteria2, and TUIC all use `www.npmjs.com` as the SNI. Hysteria2 and TUIC use a self-signed certificate, so clients skip certificate verification.

## Install

In `sbXY.sh`, X is the IP version in the client links (how clients reach the server) and Y is the IP version the server prefers for outbound traffic, including the REALITY handshake. `sb.sh` is 4 and 4.

| Script | Client links | Outbound |
| --- | --- | --- |
| `sb.sh` | IPv4 | IPv4 |
| `sb46.sh` | IPv4 | IPv6 |
| `sb64.sh` | IPv6 | IPv4 |
| `sb66.sh` | IPv6 | IPv6 |

### IPv4-only host
```
curl -fsSL https://raw.githubusercontent.com/ska196/sing-box/main/sb.sh -o sb.sh && sh sb.sh
```

### IPv4 + IPv6 or IPv6-only host (recommended)
```
curl -fsSL https://raw.githubusercontent.com/ska196/sing-box/main/sb66.sh -o sb66.sh && sh sb66.sh
```

This setup is recommended because it is less likely to be blocked.

For `sb46.sh` or `sb64.sh`, put its name in place of `sb.sh` in the first command.

## Usage

Run these with the script you installed with:

```sh
sh sb.sh --show           # Show addresses, client links, and credentials
sh sb.sh --client-config  # Write client configs (an install also does this)
sh sb.sh --uninstall      # Stop and remove the installation
```

## Client configs

Files are written to `/root/sing-box` and contain credentials, so copy them over a secure channel. Re-running the installer keeps the credentials.

| File | Use with |
| --- | --- | 
| `clash-pc.yaml` | Clash Verge Rev, Clash Party (Windows, macOS, Linux) |
| `clash-mobile.yaml` | mihomo-based apps (Android, iOS) |
| `singbox-pc.json` | sing-box 1.14+ (Windows, macOS, Linux) |
| `singbox-android.json` | sing-box 1.14+ (Android) |
| `singbox-ios.json` | sing-box 1.14+ (iOS) |
| `egern.yaml` | Egern (Apple devices) |

The sing-box and Clash configs multiplex REALITY traffic (h2mux with padding), normally over 4 TCP connections at most. Two cases don't get multiplexing:

- **Egern** has no multiplex option for VLESS, so it opens one TCP connection to the server for every proxied connection.
- **`vless://` links** have no multiplex field in the [share-link standard](https://github.com/XTLS/Xray-core/discussions/716). After importing one, turn multiplex on in the client yourself (h2mux, padding on). The server accepts connections with or without multiplex.
