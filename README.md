# XVEON Tunnel Pro (v15.1)

**XVEON Tunnel Pro** (`com.xveon.tunnelpro`, version `15.1` / `versionCode 15`, Android 5.0+ / `minSdk 21`) is a lightweight, local-first multi-protocol network tunneling client for Android. Built with pure Kotlin and standard Android Views (no Jetpack Compose, no ads, no analytics, no Firebase, and no Google Play Services), it runs a two-process architecture (`MainActivity` UI process + isolated `:vpn` service process) for stability, low memory footprint, and direct control over your connections.

> **Client Utility Notice:** XVEON Tunnel Pro does not provide built-in VPN/VPS servers. Except for the serverless **Anti-DPI Direct** run mode (which connects directly to destination hosts using packet desync), you must supply your own server configurations, credentials, or subscription URLs.

---

## 1. Connection Modes (6 Protocols)

### SSH
- **Modes & Injection:** Direct SSH, Custom Payload injector (HTTP/WebSocket with payload split, delay, `[rotate=...]` & placeholders), HTTP/SOCKS Custom Proxy (including **Reverse Proxy Mode**), and **SNI / TLS** (`Auto`, `TLSv1.2`, `TLSv1.3`).
- **SSH OneRing:** Multi-bug/CDN rotation helper (`[rotate=...]`) for host/SNI cycling.
- **SSH Advanced (`SshAdvancedDialog`):**
  - **Tunnel Engine & Injection Order:** Standard, Payload/Proxy → TLS, and Anti-DPI Split Dual; **SSH Enhanced Mode** toggle.
  - **Cipher Mode:** `Auto Fast AES`, `Ultra Light`, and `Legacy Dropbear`.
  - **Protocol Tuning:** Payload split delay, Force IPv4, Auto Replace HTTP Response (`200 OK` / WebSocket upgrade), Auto Trust HostKey toggle, zlib Data Compression, Keep-Alive interval (seconds), Custom Buffer Size, and SHA-256 SSH HostKey verification prompt on untrusted keys.
  - **Authentication:** Username/Password and Private Key (+ optional passphrase).
  - **UDP Forwarding:** Built-in **XVEON TUN Forwarder (Auto UDP)** or external **BadVPN UDPGW** (`127.0.0.1:7300` or custom port).

### SlowDNS (DNSTT)
- **Transports:** `Auto All-Net`, `UDP`, `TCP`, DNS-over-TLS (`DoT`), and DNS-over-HTTPS (`DoH`).
- **Engines:** `Auto`, `DNSTT Classic (8B)`, `VayDNS / SlowDNS v2 (2B)`, and `DNSTT Compact Anti-DPI`.
- **Speed Modes & QTypes:** `Eco`, `Balanced`, `Turbo` speed profiles and 37 DNS query type options (32 unique DNS QTYPE codes + 4 strict aliases + `Automatic`: `TXT`, `NULL`, `ST`, `FT`, `RX`, `VX`, `HTTPS`, `SVCB`, `URI`, `CAA`, `CNAME`, `DNAME`, `NS`, `PTR`, `MX`, `SRV`, `SPF`, `HINFO`, `SOA`, `RP`, `AFSDB`, `RT`, `KX`, `MINFO`, `NAPTR`, `CERT`, `TLSA`, `SMIMEA`, `OPENPGP`, `SSHFP`, `DS`, `DNSKEY`, `PRIV` `65399`, `A`, `AAAA`, `ANY`, `Automatic`).
- **Advanced Tuning:** Custom DNS resolver/DoH URL, Nameserver (`NS`), Public Key, Custom MTU (`512–1450`), Adaptive Poll, KCP window/interval/`ackNoDelay`/UDP receive buffer tuning, and SlowDNS Data Compression.

### UDP Custom
- Low-overhead direct UDP tunneling with customizable port ranges (default `1-65535`), credentials, and obfuscation payload settings.

### OpenVPN (`OVPN`)
- Import `.ovpn` files or paste raw configurations.
- Supports TCP and UDP transports, TLS/cipher options, Payload/Proxy/SNI injection, and optional **SlowDNS encapsulation** for OpenVPN traffic.

### Xray
- **Supported Protocols:** `VLESS`, `VMess`, `Trojan`, `Shadowsocks`, and `SOCKS5` (including `tg://socks` and `t.me/socks` links).
- **Supported Transports:** `TCP`, `WebSocket (WS)`, `HTTPUpgrade`, `HTTP/2 (H2)`, `XHTTP (SplitHTTP)`, and `gRPC`.
- **Note on Unsupported Xray Features:** `VLESS REALITY` (`security=reality`) and `XTLS-Vision` flows are **not** supported by the built-in pure-Kotlin Xray engine and are automatically skipped during import.
- **Xray OneRing & TLS:** `Auto`, `CF Split`, `Fronting`, `Wildcard`, and `WS Plain` with AutoPort & multi-bug support, TLS Fragment, `AllowInsecure` toggle, Payload/Proxy (with Reverse Proxy Mode), and Xray Keep-Alive.
- **Xray Mux (`XrayMuxDialog`):** Policy modes (`Follow Profile`, `Always On`, or `Force Disable`—which locks individual profile Mux toggles when disabled), concurrency limit, XUDP direct UDP, carrier pool size, lifetime rotation, passive idle timeout, and anti-loop circuit breaker.
- **Subscription Manager (`XraySubscriptionManager`):** Add/edit multiple subscription URLs with Fetch Mode (`Auto`, `Direct`, or `Active Tunnel Proxy`), `ETag`/`304` & SHA-256 unchanged manifest skipping, Auto-Update schedule (`1h`, `6h`, `12h`, `24h`), Wi-Fi-only guard, Include/Exclude keyword filters, Max Nodes limit, provider traffic/expiry quota display, and 4-worker concurrent TCP latency ping.
- **Profile Management:** Live search bar, Tagging & filter chips (`All`, `Manual`, `Unlinked Sub`, custom tags), Jump-to-Selected / Jump-to-Top floating buttons, Batch Ping / Sort / Export, and **Remove Exact Duplicates**.

### XrayDNS (`XRAY_SLOWDNS`)
- Runs Xray protocols (`VLESS`, `VMess`, `Trojan`, `Shadowsocks`, `SOCKS5`) encapsulated over the SlowDNS (DNSTT) transport with full Xray and SlowDNS controls.

---

## 2. Run Modes (4 Modes)

Switchable in **Settings → Run Mode (`RunModeDialog`)**:
1. **VPN Mode:** Full-device Android `VpnService` TUN interface.
2. **Proxy Only Mode:** No TUN and no Android VPN permission required. Runs a local single-port HTTP/HTTPS `CONNECT` + SOCKS5 proxy (`127.0.0.1` or `0.0.0.0` for LAN access) with optional Basic / SOCKS5 RFC 1929 authentication and one-tap URL copy.
3. **TPROXY (Root):** Kernel-level transparent `iptables` proxy (`tproxyPort`, DNS redirect, LAN share toggle, optional QUIC UDP:443 block, optional IPv6 block). Requires Root (`su`).
4. **Anti-DPI Direct Mode:** Serverless ByeDPI-style packet desync that works without any remote VPN/VPS server. Supports **VPN TUN** or **Local Proxy** transport, TLS strategies (`TLS Record + TCP SNI Split`, `TLS Record Split at SNI`, `TCP Segment Split at SNI`, `TCP Fixed Chunks`), configurable chunk size (`1–64B`), split delay (`0–50ms`), HTTP desync + mixed-case `Host:`, and optional QUIC UDP:443 blocking.

---

## 3. Multi-Profile Pooling, Multi-Hop & Sharing

- **Load Balance (`LoadBalanceDialog`):** Pool multiple profiles (same-mode or cross-mode, e.g., SSH + Xray) with selectable balancing strategies and a live node pool status monitor.
- **Multi-Hop / Double VPN (`MultiHopDialog`):** Chain **2-Hop** (`Entry → Exit`) or **3-Hop** (`Entry → Relay → Exit`) tunnels with anti-loop validation, Load Balance conflict protection, and a live chain monitor.
- **ShareNet (`ShareNetManager`):** Share your active tunnel over Wi-Fi or Hotspot via **Non-Root Local Proxy** (HTTP/SOCKS5) or **Root `iptables` / `ip rule` tethering**.

---

## 4. Routing, Sniffing, TLS & DNS Control

- **Routing Settings (`RoutingSettingsDialog`):** Master toggle, Default Policy (`Proxy All` / `Direct All`), Quick Presets (`Bypass LAN`, `Bypass .id`, `Block QUIC`, `Ads-Lite`), custom `DIRECT` / `PROXY` / `BLOCK` rules (domain suffix/full/keyword, IP/CIDR, port ranges), and a built-in **Rule Tester**.
- **Sniff Override (`SniffOverrideDialog`):** Extracts TLS SNI, HTTP `Host`, QUIC Initial SNI, and FakeDNS domain for Destination Override or Route-Only classification, web-port vs all-port scoping, excluded domains, and a built-in **Sniffer Tester**.
- **TLS / ALPN & SNI Presets (`TlsProfileHelper`):** Global TLS Version (`Auto`, `TLSv1.2`, `TLSv1.3`), **Cipher Order** presets *(implemented via Conscrypt cipher suite reordering, not full uTLS/JA3 spoofing)*, ALPN presets (`Auto`, `http/1.1`, `h2`, `h2,http/1.1`, `None`), TLS ClientHello Fragment presets (`Auto`, `Small`, `Medium`, `Aggressive`), and built-in/custom global SNI overrides.
- **Mutually Exclusive DNS Modes:**
  - **Custom DNS:** Primary & secondary DNS servers.
  - **FakeDNS Advanced:** Synthetic IP pool (`198.18.0.0/15` CIDR presets), pool capacity (`128–8192`), TTL (`1–300s`), Fast TCP RST on expired FakeIP miss, skip local/ARPA queries, and custom bypass domains.
  - **Auto Default DNS:** Automatic tunnel/system DNS resolution.
- **Traffic Scoping:** **Bypass Local LAN**, **Custom MTU**, and **Per-App Proxy Filter** (Include or Exclude installed apps).

---

## 5. Diagnostics, Automation & Recovery Tools

- **Payload Generator:** Built-in all-in-one HTTP & WebSocket payload builder.
- **Ping / Handshake Test & Auto Ping:** One-tap HTTP 204 probe (`gstatic.com/generate_204`) and protocol handshake check; optional periodic **Auto Ping** (HTTP `HEAD 204` or custom Destination Ping host) plus a silent traffic-driven watchdog when Auto Ping is disabled.
- **Timeout Settings (12 Timers):** Configure Auto Ping interval, watchdog screen-off interval, probe timeout, watchdog retry, ping-timeout reconnect count, auto-reconnect delay, and per-protocol timeouts (SSH, SlowDNS, UDP Custom, OpenVPN, Xray, channel open).
- **Auto Reconnect & Command Reconnect:** Built-in tunnel reconnect or **Command Reconnect** toggling Airplane Mode or Mobile Data via **Digital Assistant** (`VoiceInteractionService`, zero-root), **Shizuku**, or **Root (`su`)**.
- **IP Hunter (`IpHunterDialog`):** Event-driven cellular IPv4 matcher (target prefixes/CIDRs such as `100.64.;10.`) supporting Manual hunt or Auto hunt (Assistant / Shizuku / Root) with optional Auto-Connect upon match.
- **Auto IP Rotator (`IpRotatorDialog`):** Scheduled Airplane Mode IP rotation with anti-loop safeguards.

---

## 6. Battery, Memory, Interface & Config Management

- **Power-Saving Mode:** Disables notification, duration display, data usage tracking, CPU wakelock, Auto Ping, and live speed updates in one toggle.
- **CPU Wakelock Advanced:** Configure wakelock scope (Screen-off only, Always while VPN active, or Active traffic & reconnect), lease timeout (`0` = Unlimited until screen-on/disconnect/restart or `1–120` minutes), watchdog auto-renewal, reconnect lock, low-battery auto-pause threshold (`5–50%`), and Battery Optimization exemption check.
- **RAM Saver & Maintenance:** Optional background UI process release while `:vpn` stays active, **Clear Cache**, and **Shutdown** (force stops service and task).
- **Monitoring & Alerts:**
  - **Data Usage Tracker (`DataUsageDialog`):** Session / Today / All-Time RX & TX stats broken down by Mobile Data, Wi-Fi, and Other.
  - **Live Speedometer:** Download/upload speed in the persistent notification (auto-pauses when screen is off).
  - **Connection Sound:** Built-in synthesized connect/disconnect chimes or custom imported audio files (up to 5 MB).
- **Customizable UI & Logs:**
  - Classic, Card, and Grid profile layouts per connection mode, **Night** & **Light** themes, Animations toggle, Expanded vs Compact bottom control bar, and **Quick Settings Tile** (`XveonTileService`).
  - Live `Network: <Type> | Local IP` header bar, Log Enable / Auto-Clear (`200` lines) / Copy / Clear, plus **Hide Settings** eye mask and **Hide Config in Log** privacy redaction.
  - Profile Rename, Reorder, Tags, Manager, Reset Profile, and **Reset All Settings**.
- **Import, Export, QR & Encrypted Backups:**
  - Offline ISO/IEC 18004 **QR Code** generator & camera scanner.
  - `.xveon` and `.xvn` configuration files (`VIEW` / `SEND` intents and Downloads export) and URI schemes (`xveontunnel://`, `xveon://`, `xvn://`, `vmess://`, `vless://`, `trojan://`, `ss://`, `socks://`, `tg://socks`), with optional **creator locks** (hidden fields, expiry date, creator note, PBKDF2 + AES-256-GCM + GZIP).
  - **Full Backup & Restore (`.xveonbak`):** Back up and restore all profiles, subscriptions, SSH host keys, and settings using optional password-protected AES-256-GCM + PBKDF2-HMAC-SHA256 + GZIP encryption or plain JSON.
- **Update Check, Integrity & Support:**
  - Optional daily or manual **Check for Updates** fetching a small public GitHub raw JSON manifest (`<= 32 KB`) and opening your browser for APK downloads.
  - Lightweight launch-only anti-tamper signature/hook verification (`AppRuntimeGuard`).
  - Local **Device & Version Info** viewer, About/Creator credits, and optional external **Donate / Support** links (`Ko-fi` / `QRIS`).
