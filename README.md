# DESCRIPTION
XVEON Tunnel Pro is a lightweight, local-first multi-protocol network tunnel client for Android. Built for stability, low memory footprint, and granular traffic control, it connects directly to your own servers without accounts, ads, or analytics tracking.

## SUPPORTED TUNNEL PROTOCOLS
• Xray & Xray + SlowDNS: VLESS, VMess, Trojan, Shadowsocks, and SOCKS over TCP, WebSocket, gRPC, HTTP/2, HTTPUpgrade, and XHTTP, with Xray subscription management.
• SSH Tunnel: Payload injector, HTTP/SOCKS custom proxy, TLS/SNI support, OneRing multi-rotation, and cipher/split tuning.
• SlowDNS (DNSTT): Tunnel traffic over UDP, DNS-over-HTTPS (DoH), DNS-over-TLS (DoT), or Auto transport with configurable QType, MTU, and KCP window options.
• OpenVPN: Import standard .ovpn profiles with optional SlowDNS encapsulation.
• UDP Custom: Low-overhead UDP tunneling with custom port-range support.

## FLEXIBLE RUN MODES & ROUTING
• VPN, Proxy-Only, and Root TPROXY: Run a full-device encrypted VPN tunnel, a local HTTP CONNECT / SOCKS5 proxy server, or Root kernel TPROXY.
• Load Balance: Combine multiple profiles or modes into a single balanced pool.
• ShareNet: Share your active tunnel over Wi-Fi or hotspot using local proxy or root iptables forwarding.
• DNS & Traffic Control: Choose Custom DNS, FakeDNS (198.18.0.0/15), or Auto Default DNS, alongside Per-App VPN filtering, Local LAN bypass, custom routing rules, and TLS/ALPN/SNI presets.

## DIAGNOSTICS & RECOVERY TOOLS
• Ping / Handshake Test: Verify server latency and protocol handshakes before connecting.
• Smart Reconnect & IP Hunter: Built-in Auto Reconnect plus optional Command Reconnect (Airplane Mode or Mobile Data reset via Digital Assistant, Shizuku, or Root) and IP Hunter.
• Battery & Resource Modes: Optional Wakeup Booster, RAM Saver, and Power Saving controls.

## CONFIG MANAGEMENT & PRIVACY BY DESIGN
• Easy Import & Sharing: Scan or generate QR codes, paste URI links, or import and export .xveon and .xvn configuration files with optional creator locks.
• Encrypted Full Backups: Back up and restore all profiles, subscriptions, and settings using .xveonbak files with optional password-protected AES-256-GCM encryption.
• Built-In Privacy Protection: Sensitive credentials are encrypted at rest with the Android Keystore, cloud auto-backup is disabled, and log privacy masking automatically redacts hosts, IPs, ports, and credentials when enabled.
• Customizable Interface: Switch between Classic Layout and Card Layout per mode, with Night and Light themes, Quick Settings tile support, and live notification speed display.

## NOTE
 XVEON Tunnel Pro is a client utility and does not provide built-in VPN servers. You must supply your own server configurations and credentials.