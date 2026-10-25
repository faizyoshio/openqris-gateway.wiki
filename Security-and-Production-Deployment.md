# 🛡️ Panduan Keamanan & Deployment ke Server Produksi
*(Security Hardening & Production Deployment Guide)*

Halaman ini menjelaskan cara men-*deploy* **OpenQRIS Gateway** agar dapat diakses secara aman dari internet oleh website pribadi Anda dan HP Android Anda.

---

## 1. Checklist Keamanan Wajib (*Security Checklist*)

1. **Jangan Pernah Meng-commit File `.env` ke Git**
   - Pastikan `.env` selalu berada di dalam `.gitignore`.
   - Gunakan string acak minimal 64 karakter untuk `MERCHANT_WEBHOOK_SECRET`, `GATEWAY_API_KEY`, dan `MUTATION_WEBHOOK_TOKEN`.
   - Anda dapat men-generate kunci acak yang kuat menggunakan perintah terminal berikut:
     ```bash
     node -e "console.log('whsec_' + require('crypto').randomBytes(32).toString('hex'))"
     ```
2. **Wajib Menggunakan HTTPS (TLS) di Lingkungan Produksi**
   - Karena HP Android Anda mengirimkan `X-Mutation-Token` melalui jaringan internet ke server gateway, pastikan server gateway Anda menggunakan HTTPS (misalnya melalui **Cloudflare Tunnel**, **Nginx + Let's Encrypt**, atau **Caddy**).
3. **Selalu Verifikasi Header `X-QRIS-Signature` di Website Pribadi**
   - Jangan pernah melunasi pesanan di website pribadi Anda hanya berdasarkan isi body JSON tanpa memverifikasi kecocokan tanda tangan `HMAC-SHA256` menggunakan `crypto.timingSafeEqual` / `hash_equals`.

---

## 2. Menjalankan Server di Latar Belakang dengan PM2

Agar server **OpenQRIS Gateway** tetap menyala 24/7 dan otomatis hidup kembali (*auto-restart*) jika VPS mengalami *reboot*:

```bash
# 1. Install PM2 secara global
npm install -g pm2

# 2. Jalankan OpenQRIS Gateway menggunakan PM2
pm2 start src/server.mjs --name "openqris-gateway"

# 3. Simpan konfigurasi proses & aktifkan auto-start saat boot
pm2 save
pm2 startup
```

---

## 3. Mengekspos Server Lokal ke Internet dengan Cloudflare Tunnel (Tanpa Sewa VPS)

Jika Anda ingin menjalankan **OpenQRIS Gateway** langsung dari komputer/homelab/mini-PC lokal tanpa perlu menyewa VPS berbayar atau memiliki IP Publik statis, gunakan **Cloudflare Tunnel (`cloudflared`)**:

```bash
# Jalankan tunnel ke port 3456
cloudflared tunnel --url http://localhost:3456
```

Cloudflare akan memberikan URL HTTPS publik (atau Anda dapat menghubungkannya ke subdomain pribadi Anda seperti `https://pay.domainanda.com`). Masukkan URL tersebut ke pengaturan aplikasi MacroDroid di HP Android Anda!
