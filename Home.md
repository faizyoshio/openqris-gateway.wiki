# ⚡ OpenQRIS Gateway — Official Wiki

Selamat datang di pusat dokumentasi teknis **OpenQRIS Gateway** (*Welcome to the official technical wiki of OpenQRIS Gateway*).

**OpenQRIS Gateway** adalah mesin *Payment Gateway* QRIS mandiri (*self-hosted*) berbasis Node.js yang mengubah **QRIS Statis** (GoPay Merchant, Dana Bisnis, ShopeePay Merchant, OrderKuota, Qiospay, atau Bank) menjadi **QRIS Dinamis** sesuai spesifikasi **EMVCo TLV + CRC-16/CCITT-FALSE**, lengkap dengan pencocokan nominal unik otomatis (`+1` s/d `+499`), pembaruan status *real-time* via *Server-Sent Events (SSE)*, dan pengiriman *Webhook* berstandar keamanan `HMAC-SHA256`.

---

## 📚 Daftar Isi Dokumentasi / Documentation Index

1. **[[Home]]** — Ringkasan Eksekutif & Arsitektur Sistem (*Overview & System Architecture*)
2. **[[EMVCo-QRIS-Protocol-Deep-Dive]]** — Bedah Struktur TLV EMVCo, Penyuntikan Tag 54 & Algoritma Polinomial CRC-16/CCITT-FALSE
3. **[[API-Reference-and-Webhook-Integration]]** — Referensi Endpoint REST API, Skema JSON & Contoh Kode Integrasi (Node.js, PHP/Laravel, Python, Next.js)
4. **[[Android-Notification-Forwarder-Setup]]** — Panduan Langkah demi Langkah Mengonfigurasi HP Android (GoPay Merchant / Dana Bisnis) via Notification Forwarder & MacroDroid
5. **[[Security-and-Production-Deployment]]** — Praktik Terbaik Keamanan, Reverse Proxy (Cloudflare Tunnel / Nginx), PM2 & Hardening Produksi

---

## 🏗️ Arsitektur Alur Pembayaran (End-to-End Payment Flow)

```mermaid
flowchart TD
    A["Pelanggan Checkout di Website Pribadi"] -->|"1. POST /api/v1/invoices"| B["OpenQRIS Gateway Server"]
    B -->|"2. Alokasi Kode Unik (+1 s/d +499)"| C["Engine EMVCo: Ubah 010211 -> 010212 + Tag 54 + Hitung Ulang CRC16"]
    C -->|"3. Return QRIS PNG & Checkout URL"| D["Pelanggan Scan QRIS via M-Banking / E-Wallet"]
    D -->|"4. Dana Masuk (Nominal Terkunci)"| E["Aplikasi Merchant di HP Android (GoPay Merchant / Dana Bisnis)"]
    E -->|"5. Push Notification Ditangkap Forwarder"| F["POST /api/v1/mutation/gopay-notification"]
    F -->|"6. Cocokkan Nominal Unik & Tandai PAID"| G["Broadcast SSE Real-Time ke Browser Pelanggan"]
    F -->|"7. Kirim HTTP POST Webhook (HMAC-SHA256)"| H["Website Pribadi Memverifikasi Signature & Mengaktifkan Pesanan"]
```

---

## 🌟 Mengapa Menggunakan OpenQRIS Gateway? (Why OpenQRIS?)

| Fitur / Aspek | Payment Gateway Korporat (Aggregator) | QRIS Statis Manual | **OpenQRIS Gateway (Self-Hosted)** |
| :--- | :--- | :--- | :--- |
| **Biaya Tambahan Gateway** | 0,7% + Biaya Penarikan (*Settlement Fee*) | Gratis | **Gratis (0% Biaya Gateway Tambahan)** |
| **Input Nominal oleh Pembeli** | Otomatis Terkunci (Dinamis) | Harus Ketik Manual (Rawan Salah Nominal) | **Otomatis Terkunci (Dinamis - Tag 54)** |
| **Verifikasi Pembayaran** | Otomatis via Webhook | Cek Screenshot Manual via WhatsApp | **Otomatis < 2 Detik via Webhook + SSE** |
| **Syarat Pendaftaran** | Sering memerlukan dokumen PT/CV atau review panjang | Cukup akun QRIS UMKM (GoPay/Dana/Bank) | **Cukup akun QRIS UMKM yang sudah Anda miliki** |
| **Kendali Data & Privasi** | Di server pihak ketiga | Manual | **100% di Server Anda Sendiri** |
