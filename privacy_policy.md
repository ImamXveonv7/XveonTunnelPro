# Privacy Policy for XVEON Tunnel Pro

Effective Date: December 16, 2026  
Application Name: XVEON Tunnel Pro  
Package ID: `com.xveon.tunnelpro` (v15.1 / versionCode 15)  

This Privacy Policy explains clearly and transparently what data **XVEON Tunnel Pro** ("the App", "we", "our", or "us") processes on your device, how that data is stored or encrypted, and every situation in which the App initiates an external network connection.

---

## 1. Core Privacy Commitments

- **No Accounts or Personal Registration:** The App requires no sign-up, login, email address, phone number, or personal profile.
- **No Ads, Analytics, or Telemetry SDKs:** XVEON Tunnel Pro contains **zero** advertising networks, crash reporters, behavioral trackers, Firebase SDKs, or Google Play Services dependencies (`dependenciesInfo` is also excluded from APK builds).
- **No Developer-Operated VPN Servers:** XVEON Tunnel Pro is strictly a client utility. You supply your own SSH, SlowDNS, UDP Custom, OpenVPN, Xray, proxy, or DNS server details (or use serverless **Anti-DPI Direct** mode directly against destination hosts).
- **No Automatic Cloud Backup:** `android:allowBackup="false"` is set in `AndroidManifest.xml` so Android and Google Drive do not automatically back up or sync your profiles, keys, or settings.

---

## 2. Information Processed & Stored on Your Device

### 2.1 Network Traffic (`VpnService`, Proxy-Only, Root TPROXY, Anti-DPI Direct & ShareNet)
When you connect:
- **VPN Mode (`VpnService`):** Captures device or per-app traffic on a local Android TUN interface and forwards it to your configured tunnel endpoints.
- **Proxy-Only Mode:** Listens locally (`127.0.0.1` or `0.0.0.0` if LAN sharing is selected) as a local HTTP `CONNECT` / SOCKS5 proxy without creating a TUN interface.
- **TPROXY (Root):** Executes local root (`su`) `iptables` rules only when explicitly chosen by you to redirect traffic to the local transparent proxy port.
- **Anti-DPI Direct Mode:** Connects directly from your device to destination hosts without a remote VPN server, splitting TLS ClientHello or HTTP headers locally to bypass deep packet inspection.
- **ShareNet:** Exposes a local HTTP/SOCKS5 proxy or root `iptables` NAT forwarder on your hotspot/LAN interface only while enabled by you.

We do **not** intercept, collect, log, or send your browsing history, DNS queries, or traffic payloads to any developer server. If **FakeDNS**, **Routing Rules**, or **Sniff Override** (TLS SNI, HTTP `Host`, QUIC Initial SNI) are enabled, all packet inspection and synthetic IP (`198.18.0.0/15`) resolution happen exclusively in temporary RAM on your device.

### 2.2 Tunnel Profiles, Credentials & Honest Encryption Details
Profiles, Xray/SlowDNS/SSH/OVPN/UDP settings, subscription URLs, and preferences are stored privately in the App's internal storage (`SharedPreferences` / `MultiProcessPrefs`).
- **Sensitive Fields Protected at Rest:** Passwords, SSH private keys/passphrases, Proxy-Only auth passwords, and creator-locked profile fields are encrypted before saving.
- **Android 6.0+ (API 23+):** Uses envelope encryption—a random 256-bit AES Data Encryption Key (DEK) protected with **Android KeyStore (`AES/GCM/NoPadding`)**.
- **Android 5.0–5.1 (API 21–22) & Hardware KeyStore Fallback (Transparent Disclosure):** Because Android KeyStore AES-GCM key wrapping requires API 23+, on Android 5.x—or if an OEM device KeyStore provider fails—the App falls back to a locally derived SHA-256 AES-GCM key (or Base64-prefixed encoding if cipher initialization fails on the device).
- **Trusted SSH Host Keys (`trustedHostKeyFingerprint`):** When you approve an SSH server's SHA-256 fingerprint, it is saved locally to detect host key changes on future connections.

### 2.3 Local Data Files (`filesDir`)
Depending on the features you enable, the App may create the following private internal files on your device:
- **Data Usage Statistics (`xveon_data_usage_v1.json` & `.lock`):** When **Data Usage** is enabled, cumulative RX/TX byte counts and durations for **Session**, **Today**, and **All-Time** (broken down by Mobile Data, Wi-Fi, and Other) are stored locally. Resetting stats or disabling/clearing app data removes these totals.
- **Custom Connection Sounds (`xveon_snd_on.bin` & `xveon_snd_off.bin`):** When you pick custom audio files for connect/disconnect alerts, copies (up to 5 MB each) are saved internally so playback continues reliably without retaining broad media permissions.

### 2.4 Diagnostic Connection Logs
Diagnostic logs (`VpnLogger`) exist **only in device RAM** (trimmed automatically to 200 lines when Log Auto Clear is enabled) and are discarded when the service/app closes. Logs are never written to disk automatically or uploaded.
- Enabling **Hide Config in Log** (or importing a creator-locked config) redacts hostnames, IPs, ports, usernames, host key fingerprints, and payloads from the on-screen log. Logs leave memory only if you manually tap **Copy**.

### 2.5 Installed Applications List (Per-App Filter & Shizuku Detection)
If you open **Per-app proxy**, the App queries launcher-capable installed packages (`ACTION_MAIN` / `CATEGORY_LAUNCHER`) strictly in memory to render your Include/Exclude selection list. It also queries `moe.shizuku.privileged.api` and `VOICE_CONTROL_AIRPLANE_MODE` intent support locally to show availability status for Command Reconnect / IP Hunter. No app list is ever saved externally or transmitted.

### 2.6 Camera Access (`CAMERA`, Optional)
Requested only when you tap the QR Scanner button. Camera preview frames are decoded into configuration URIs entirely in memory on-device; no photos, videos, or biometric data are recorded, stored, or sent off-device.

### 2.7 File Import, Export, Share Intents & `.xveonbak` Backups
When importing or exporting `.xveon` / `.xvn` profiles, `.ovpn` files, `.xveonbak` full backups, or custom audio files, the App accesses only the specific files you select via Android's document picker, `MediaStore` Downloads, or `VIEW`/`SEND` share intents—never broad storage scanning.
- **`.xveonbak` Full Backups (`FullBackupManager`):** When exporting with encryption enabled and a custom password, backups are compressed with GZIP and encrypted using **PBKDF2-HMAC-SHA256 + AES-256-GCM**. If you enable encryption but leave the password blank, the App uses a built-in default obfuscation key; if you disable encryption, the backup is saved as plain JSON.
- **`.xveon` / `.xvn` Configs (`XvnConfigManager`):** Creator-locked fields are encrypted/encoded inside the exported file or URI (`xveontunnel://`, `xveon://`, `xvn://`) with optional expiry timestamps and creator notes.

### 2.8 Battery, Network State, Local Device Info & Launch Integrity Check
- **Battery & Network Monitors:** Reads local `PowerManager`, `BatteryManager`, and `ConnectivityManager` state in memory for CPU Wakelock scheduling (including low-battery pause), Live Speed screen-off pause, RAM Saver, the `Network: <Type> | Local IP` header, and IP Hunter cellular IPv4 matching.
- **Device & Version Info Dialog:** Displays local Android version, device model, ABI, and `Build.FINGERPRINT` inside a local dialog for diagnostics or manual copy—never transmitted.
- **App Integrity Check (`AppRuntimeGuard`):** Runs once at app launch (~5–10ms, zero background polling) inspecting the local package name, APK signing certificate, and `/proc/self/maps` for dynamic hooking frameworks (e.g., Frida/Xposed/LSPosed) solely to prevent tampered builds from running. No integrity verdict or device fingerprint is sent over the network.

---

## 3. External Network Connections (Complete List)

Besides connecting to the VPN/SSH/Xray/SlowDNS/UDP/OVPN servers and DNS/DoH/DoT resolvers you configure, XVEON Tunnel Pro initiates external HTTP/HTTPS requests **only** in the following scenarios:

1. **Ping / Handshake Test, Auto Ping & Tunnel Watchdog (`gstatic.com` / Destination Ping):**
   - When you manually run **Ping / Handshake Test**, enable **Auto Ping**, or when the **silent traffic-driven watchdog** detects a stalled tunnel, the App performs a lightweight HTTP `HEAD`/`GET` probe (default `http://gstatic.com/generate_204`, with fallback to `http://connectivitycheck.gstatic.com/generate_204`, or the custom **Destination Ping** host/URL you configure, e.g., `www.google.com/generate_204`).
   - Only standard probe headers (`User-Agent: XVEON-Ping`) are sent; no personal data or device identifiers are included.
2. **Xray Subscription Updates:**
   - When you add, manually refresh, or enable scheduled Auto-Update (`1h`, `6h`, `12h`, or `24h`) for an Xray subscription URL, the App sends an HTTP/HTTPS request (either Direct or through your active tunnel, per your setting) to that subscription server, including `If-None-Match` / `ETag` headers to avoid unnecessary re-downloads.
3. **In-App Update Manifest Check (GitHub Raw):**
   - At most **once per calendar day** when launched in the foreground (or whenever you manually tap **Check for Updates**), the App makes a read-only HTTPS `GET` request to fetch a small public version manifest (`<= 32 KB`) hosted on GitHub Raw to compare `versionCode`/`versionName` and display release notes.
   - No device IDs, profiles, logs, or personal data are transmitted. If an update is available and you tap **Update**, your external system browser opens the APK download URL.
4. **User-Tapped External Links (Support / Donate / Creator Credits):**
   - Tapping optional **Donate / Support** buttons (`Ko-fi`, `QRIS`) or About/contact links opens external URLs or email/messaging apps via Android intents. The optional daily support reminder dialog is rendered purely from local app resources without making any network request.

---

## 4. Permissions & System Integrations

| Permission / Component | Purpose |
| :--- | :--- |
| `BIND_VPN_SERVICE` | Creates the local Android TUN interface for VPN Mode and TUN-backed Anti-DPI Direct Mode. |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Connects to your configured servers/subscriptions, runs Ping/Watchdog probes, detects network type/local IP, and checks update manifests. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SYSTEM_EXEMPTED`, `FOREGROUND_SERVICE_SPECIAL_USE`, `POST_NOTIFICATIONS` | Keeps active tunnels running reliably in the background and shows connection status, duration, and live speed notifications. |
| `WAKE_LOCK`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` (Optional) | Implements your **CPU Wakelock** rules and allows requesting OS battery exemption so background tunnels are not killed while screen-off. |
| `CAMERA` (Optional) | Scans configuration QR codes locally on-device. |
| `BIND_QUICK_SETTINGS_TILE` (`XveonTileService`, Optional) | Lets you toggle your active tunnel profile directly from Android Quick Settings. |
| `<queries>` (Launcher Apps, `moe.shizuku.privileged.api`, `VOICE_CONTROL_AIRPLANE_MODE`) | Powers the Per-App VPN Filter and detects Shizuku / Voice Airplane Mode availability locally. |
| `BIND_VOICE_INTERACTION` (`XveonAssistantService` / `XveonAssistantSessionService`, Optional) | Enables zero-root Airplane Mode toggling via Android's Digital Assistant role for Command Reconnect, IP Hunter, and Auto IP Rotator—only when explicitly configured by you. |
| Shizuku (`rikka.shizuku`) / Root (`su`) (Optional) | Executes on-device shell commands solely when explicitly selected by you for Command Reconnect, IP Hunter, Auto IP Rotator, Kernel TPROXY, or Root ShareNet tethering. |

---

## 5. Third-Party Services & Data Sharing

- We do **not** sell, rent, trade, or disclose your data to third parties.
- Any remote VPN/SSH/Xray/OpenVPN/SlowDNS/proxy server, DNS/DoH/DoT provider, or Xray subscription host you connect to—as well as external links you open (such as GitHub, Ko-fi, QRIS, or `gstatic.com` during connectivity probes)—is operated independently under its own privacy practices.

---

## 6. Your Control & Data Retention

- **Edit or Delete Profiles:** Rename, edit, reset, deduplicate, or delete profiles and subscriptions at any time inside the App.
- **Reset All Settings:** Use **Settings → Reset All Settings** to restore preferences to defaults without deleting your profiles.
- **Complete Erasure:** Clearing App Data in Android System Settings or uninstalling XVEON Tunnel Pro permanently deletes all stored profiles, keys, data usage JSON totals, custom audio copies, and preferences.

---

## 7. Children's Privacy

XVEON Tunnel Pro is a general-purpose network utility not directed at children under 13 (or the applicable age of digital consent in your jurisdiction), and does not knowingly collect personal information from children.

---

## 8. Changes to This Policy

We may update this Privacy Policy to reflect new features or technical changes. Updates will be published on this page with a revised Effective Date.

---

## 9. Contact

If you have questions about this Privacy Policy or how XVEON Tunnel Pro handles data:

- **Developer / Publisher:** Imam Nur Alim
- **Email:** exfrxnime@gmail.com
