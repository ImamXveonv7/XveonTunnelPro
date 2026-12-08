# Privacy Policy for XVEON Tunnel Pro

Effective Date: December 8, 2026  
Application Name: XVEON Tunnel Pro  
Package ID: com.xveon.tunnelpro

This Privacy Policy explains how XVEON Tunnel Pro ("the App", "we", "our", or "us") handles information when you use the Android application. We are committed to protecting your privacy and building a transparent, lightweight, localfirst network tunneling tool.


## 1. Summary

 No Accounts Required: You do not need to create an account, log in, or provide your name, email address, phone number, or personal details to use the App.
 No Analytics, Ads, or Tracking SDKs: XVEON Tunnel Pro does not include advertising networks, thirdparty analytics, crashreporting telemetry, or behavioral tracking SDKs.
 No DeveloperOperated VPN Servers: The App is a client utility. You supply your own server configurations, SSH/OpenVPN/Xray/SlowDNS credentials, and DNS resolvers. Your network traffic is routed directly between your device and the endpoints you configure.
 LocalFirst Storage: Profiles, credentials, and preferences are stored strictly on your device, with Android cloud autobackup explicitly disabled (allowBackup="false").



## 2. Information Processed on Your Device

### 2.1 VPN and Network Traffic (VpnService)
When you start a connection, XVEON Tunnel Pro uses the Android VpnService API (or optional userselected ProxyOnly / Root TPROXY modes) to intercept and forward network traffic through your configured tunnel protocols (SSH, SlowDNS / DNSTT, UDP Custom, OpenVPN, Xray, or HTTP/SOCKS proxy).
 We do not inspect, log, collect, or transmit your browsing history, DNS queries, or payload contents to any developer server.
 Network data flows solely between your device and the remote server(s), proxy endpoints, or DNS resolvers (including DNSoverHTTPS / DNSoverTLS endpoints) that you choose.

### 2.2 Tunnel Profiles, Credentials, and Preferences
Configuration data you enter or import—such as server hostnames, ports, usernames, passwords, SSH private keys/passphrases, OpenVPN configs, Xray URIs, subscription URLs, and app preferences—is stored privately on your device inside the App's internal storage.
 Sensitive credentials (such as passwords, private key passphrases, and creatorlocked configuration values) are encrypted at rest using AES256GCM backed by the Android Keystore (on Android 6.0 and above).
 Android's automatic cloud/ADB backup feature is disabled (android:allowBackup="false"), preventing your private configurations from being synced automatically to Google Drive or external backups.

### 2.3 Diagnostic Connection Logs
While running, the App displays connection status and diagnostic logs in an ondevice terminal view to help troubleshoot handshakes and network resets.
 Logs reside in temporary memory on your device and are never uploaded automatically.
 Builtin privacy masking ("Hide Config in Log" and creator locks) redacts hostnames, IP addresses, ports, usernames, host key fingerprints, and payloads when enabled.
 Logs can be cleared manually at any time or automatically trimmed via Log Auto Clear.

### 2.4 Installed Applications List (PerApp Proxy / App Filter)
If you use the PerApp VPN Filter feature, the App queries the list of launchercapable applications installed on your device solely to let you select which apps bypass or use the VPN tunnel.
 This list is processed strictly ondevice in real time and is never stored externally or transmitted off your device.

### 2.5 Camera Access (QR Code Scanner)
If you choose to import a configuration via QR code, the App requests the optional CAMERA permission.
 Camera frames are decoded entirely ondevice in memory to read configuration QR codes.
 No photos, videos, or facial/biometric data are saved, recorded, or transmitted.

### 2.6 File Import, Export, Backups, and Custom Sounds
When you explicitly choose to import or export configuration files (.xveon, .xvn), full backups (.xveonbak), or custom connection sound files, the App accesses only the specific files or URIs you select through Android's system file picker or share intents.
 Full backups (.xveonbak) support optional userpasswordprotected AES256GCM + PBKDF2HMACSHA256 encryption.
 The App does not request broad external storage permissions to scan your device files.



## 3. External Network Connections

Apart from the VPN/tunnel servers and DNS endpoints you configure and connect to, the App initiates external HTTP/HTTPS requests only in the following userdriven or minimal maintenance scenarios:

1. Xray Subscription Updates: When you add or refresh a subscription URL, the App sends a direct request to that URL to fetch your node list.
2. InApp Update Check: To inform you when a newer version is released, the App performs a lightweight readonly GET request (at most once per day or when manually triggered via Check for Updates) to download a small public version manifest (<= 32 KB). This check sends standard HTTP headers only and does not transmit personal identifiers, device IDs, or profile data.



## 4. Permissions and System Integrations

XVEON Tunnel Pro requests only the permissions needed for its core functionality:

| Permission / Capability | Purpose |
| : | : |
| VPN Service (BIND_VPN_SERVICE) | Establishes the local encrypted TUN interface to route traffic through your selected tunnel. |
| Internet & Network State | Connects to your configured servers, monitors connectivity changes, and supports Ping/Handshake tests and update checks. |
| Foreground Service & Notifications | Keeps active VPN tunnels running reliably in the background and displays connection status, duration, and live speed notifications. |
| Wake Lock & Battery Optimization Exemption (Optional) | Prevents the OS from terminating or throttling active tunnel sessions when the screen is off. |
| Camera (Optional) | Scans QR codes to import tunnel profiles locally. |
| Shizuku / Root / Digital Assistant Role (Optional) | Used strictly ondevice when explicitly enabled by you for Command Reconnect (Airplane Mode or Mobile Data toggle), IP Hunter, Kernel TPROXY, or ShareNet hotspot tethering. |



## 5. Data Sharing and Third Parties

 We do not sell, rent, trade, or share your data with any third parties.
 Thirdparty servers you connect to (such as your SSH/VPS provider, Xray node operator, OpenVPN server, DNS provider, or subscription host) operate independently and are governed by their own privacy policies and terms.



## 6. Data Retention and Your Control

Because all data is stored locally on your device, you remain in full control at all times:
 Reset or Delete Profiles: You can edit, reset, or delete individual profiles at any time.
 Reset All Settings: Clears all app preferences back to defaults while preserving or removing profiles as chosen.
 Complete Removal: Clearing app data in Android System Settings or uninstalling XVEON Tunnel Pro permanently erases all stored profiles, keys, and preferences from your device.



## 7. Children's Privacy

XVEON Tunnel Pro is a generalpurpose network utility and is not directed to children under the age of 13 (or the applicable age of digital consent in your jurisdiction). We do not knowingly collect personal information from children.



## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect app updates or legal requirements. Any changes will be posted on this page with an updated "Effective Date."



## 9. Contact Us

If you have any questions or concerns regarding this Privacy Policy or how XVEON Tunnel Pro operates, please contact the developer at:

 Developer / Publisher: Imam Nur Alim
 Email: exfrxnime@gmail.com