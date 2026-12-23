Welcome to the GoatXr wiki!
🐐 GOATXR MELISSA

Your Network. Your Rules.

Welcome to the official GOATXR project documentation.

GOATXR Melissa is an Android networking project focused on VPN connectivity, proxy management, network diagnostics, privacy tools and application-level traffic routing.

Our goal is to create a flexible, transparent and user-friendly networking platform.

---

🚀 Project Overview

Project: GOATXR Melissa
Platform: Android
Repository: https://github.com/calvinclaria-app/GoatXr
License: See the repository LICENSE file.

Core Modules

- VPN Connectivity
- Proxy Management
- WireGuard Integration
- OpenVPN Integration
- SOCKS4 / SOCKS5 Support
- UDP Traffic Handling
- GOAT IP Intelligence
- Automatic Server Recovery
- Web Proxy Browser
- Application-Based VPN Routing
- Network Diagnostics
- Minecraft LAN Connectivity

Feature availability depends on the installed build, supported protocol engines and server infrastructure.

---

🌐 GOAT IP Intelligence

GOATXR includes a public IP verification concept using multiple providers.

Primary provider:

https://checkip.amazonaws.com/

Additional providers:

- https://api.ipify.org/
- https://www.cloudflare.com/cdn-cgi/trace

The system aims to distinguish the original public IP from the verified VPN exit IP.

IP information should be processed with privacy in mind and must not be unnecessarily stored.

---

⚡ Automatic Connection Recovery

GOATXR aims to provide automatic connection recovery.

When a connection attempt fails:

1. Diagnose the connection error.
2. Check the selected proxy or VPN engine.
3. Try another compatible server.
4. Verify the new connection.
5. Stop after a configurable retry limit.

A successful connection must be verified through actual network traffic.

---

🛡️ Privacy & Security

Security priorities:

- Secure credential storage.
- TLS certificate validation.
- VPN traffic isolation.
- DNS leak diagnostics.
- IPv4 and IPv6 verification.
- Secure proxy authentication.
- Minimal diagnostic logging.
- No unnecessary collection of personal data.

GOATXR does not promise absolute anonymity or protection against every network threat.

---

📱 Application-Based Routing

The project aims to support Android application-based VPN routing.

Users may select which applications should use the VPN tunnel.

Routing must use Android's official VPN APIs and respect application permissions.

---

🎮 Minecraft Connectivity

The Minecraft networking module aims to support:

- LAN discovery.
- TCP and UDP traffic handling.
- Connection diagnostics.
- Latency measurements.
- Packet-loss monitoring.
- Optional relay-based connectivity.

Public connectivity may require a compatible relay or server-side port forwarding.

---

🔧 Development Philosophy

GOATXR follows these principles:

- Real functionality over visual simulations.
- Open and understandable architecture.
- Privacy-conscious defaults.
- Reliable network connections.
- Modular protocol integrations.
- Transparent error reporting.
- Battery-conscious background operation.

---

📦 Releases

Official source code:

https://github.com/calvinclaria-app/GoatXr

Release downloads:

https://github.com/calvinclaria-app/GoatXr/releases

Only verified builds should be presented as stable releases.

---

🤝 Contributing & Security

Contributions, bug reports and technical feedback are welcome.

For security vulnerabilities, please use private GitHub Security Advisories:

https://github.com/calvinclaria-app/GoatXr/security/advisories/new

Please do not publish exploitable vulnerability details in public issues.

---

🐐 GOATXR MELISSA

Your Network. Your Rules.

Built with curiosity, technology and a little bit of Goat energy. 🍷