# Edgetunnel

> **VLESS Configuration to Universal Subscription Converter**

A lightweight, security-focused tool that transforms VLESS configurations into compatible subscription formats for cross-platform clients.

## 🛡️ Security Features

- **TLS 1.3 Support** — Modern encrypted transport layer
- **Zero-Logging Architecture** — No telemetry or data collection
- **Secure Config Transformation** — Validates and sanitizes all input parameters
- **Cloudflare Edge Compatible** — Optimized for edge worker deployment

## 🚀 Features

- Converts VLESS configurations to Clash / Sing-box / Surge compatible formats
- Real-time configuration transformation
- Supports multiple protocol outputs from single VLESS input
- Minimal resource footprint (Cloudflare Workers compatible)

## 📦 Usage

```bash
# Generate subscription URL
# Paste your VLESS configuration and convert via the web interface

# Direct API usage
curl -X POST https://your-worker.workers.dev/convert \
  -H "Content-Type: application/json" \
  -d '{"vless": "vless://..."}'
```

## 🛠️ Setup

1. Fork this repository
2. Deploy to Cloudflare Workers
3. Configure your VLESS inbound settings
4. Generate subscription links for your clients

## 🔒 Security Model

| Layer | Implementation |
|---|---|
| Transport | TLS 1.3 with ECH |
| Authentication | UUID + Flow architecture |
| Obfuscation | WebSocket + TLS tunnel |
| Privacy | No logs, no analytics |

## ⚙️ Tech Stack

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

---

*Maintained by [@axkami](https://github.com/axkami) | Security-hardened fork*
