# 🛡️ Security Hardening & Production Deployment

This guide covers operational best practices for deploying **OpenQRIS Gateway** in internet-facing production environments.

---

## 1. Production Security Checklist

1. **Strict Zero-Commit Rule for `.env`**
   - Ensure `.env` is never tracked in source control.
   - Utilize high-entropy random secrets (minimum 64 hex characters) for `MERCHANT_WEBHOOK_SECRET`, `GATEWAY_API_KEY`, and `MUTATION_WEBHOOK_TOKEN`.
   - Generate strong cryptographically secure random strings via:
     ```bash
     node -e "console.log('whsec_' + require('crypto').randomBytes(32).toString('hex'))"
     ```
2. **Mandatory HTTPS (TLS Encrypted Transport)**
   - Because Android forwarders send `X-Mutation-Token` over the network, your gateway endpoint must be served behind an encrypted TLS boundary (e.g. Cloudflare Tunnel, Caddy, or Nginx with Let's Encrypt certificates).
3. **Constant-Time Signature Equality Verification**
   - Always verify the `X-QRIS-Signature` header in store callbacks using `crypto.timingSafeEqual` in Node.js or `hash_equals` in PHP to avoid timing side-channel attacks.

---

## 2. Process Management with PM2

To ensure OpenQRIS Gateway remains online 24/7 with automatic restart capabilities on unhandled exceptions or system reboots:

```bash
# 1. Install PM2 process supervisor globally
npm install -g pm2

# 2. Launch OpenQRIS Gateway
pm2 start src/server.mjs --name "openqris-gateway"

# 3. Persist process list and enable systemd boot initialization
pm2 save
pm2 startup
```

---

## 3. Zero-Cost Public Exposure with Cloudflare Tunnel

If hosting from an internal workstation, home lab, or local server without a dedicated public IPv4 address, use **Cloudflare Tunnel (`cloudflared`)** for secure ingress:

```bash
# Launch temporary or persistent tunnel to local port 3456
cloudflared tunnel --url http://localhost:3456
```

Cloudflare provides a secured public `https://*.trycloudflare.com` URL (or your custom apex domain, e.g., `https://pay.yourdomain.com`). Enter this URL in your Android forwarder application.

---

<details>
<summary><b>🇮🇩 Ringkasan Bahasa Indonesia (Opsional)</b></summary>

### Ringkasan Praktik Terbaik
Pastikan file `.env` tidak pernah di-upload ke publik, selalu gunakan HTTPS untuk endpoint produksi, kelola proses dengan PM2 agar menyala 24 jam nonstop, dan gunakan Cloudflare Tunnel jika ingin mengekspos server lokal ke internet tanpa menyewa VPS.

</details>
