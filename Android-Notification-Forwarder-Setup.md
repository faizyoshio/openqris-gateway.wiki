# 📱 Panduan Setup Android Notification Forwarder (GoPay Merchant / Dana Bisnis)
*(Step-by-Step Android Notification Forwarder & MacroDroid Setup Guide)*

Agar **OpenQRIS Gateway** dapat mendeteksi uang masuk secara *real-time* (< 2 detik) tanpa perlu mengecek mutasi secara manual, Anda cukup memasang aplikasi penerus notifikasi (*Notification Forwarder*) pada HP Android tempat aplikasi merchant Anda (**GoPay Merchant**, **Dana Bisnis**, **OrderKuota**, atau **Livin' Merchant**) terpasang.

---

## 1. Cara Kerja Rekonsiliasi Berbasis Notifikasi

1. Pelanggan melakukan scan QRIS Dinamis dan membayar (misalnya **Rp 50.001**).
2. Aplikasi **GoPay Merchant** di HP Android Anda memunculkan *push notification* di bilah status Android:
   > *"Pembayaran sebesar Rp 50.001 telah diterima melalui QRIS"*
3. Aplikasi **MacroDroid** atau **Notification Forwarder** membaca teks notifikasi tersebut secara instan dan mengirimkannya via `HTTP POST` ke server **OpenQRIS Gateway** Anda.
4. Server mengekstrak angka `50001`, mencocokkannya dengan tagihan `PENDING` yang bernilai `Rp 50.001`, mengubah statusnya menjadi `PAID`, dan mengirim *Webhook* ke website pribadi Anda.

---

## 2. Daftar Nama Paket (*Package Name*) Aplikasi Merchant Populer

Saat mengatur filter aplikasi di MacroDroid / Notification Forwarder, pilih salah satu aplikasi merchant yang Anda gunakan:

| Aplikasi Merchant | Android Package Name | Contoh Format Teks Notifikasi |
| :--- | :--- | :--- |
| **GoPay Merchant (GoBiz)** | `com.gojek.resto` / `com.gojek.partner` | `"Pembayaran sebesar Rp 15.001 telah diterima melalui QRIS"` |
| **DANA Bisnis** | `id.dana` | `"Kamu berhasil menerima Rp15.001 dari..."` |
| **OrderKuota** | `com.orderkuota.app` | `"Mutasi QRIS masuk sebesar Rp 15.001"` |
| **Livin' Merchant (Mandiri)** | `id.bmri.livinmerchant` | `"Pembayaran QRIS sebesar Rp 15.001 berhasil diterima"` |
| **ShopeePay Merchant** | `com.beeasy.shopee.merchant` | `"Pembayaran QRIS Rp15.001 diterima"` |

---

## 3. Tutorial Konfigurasi Menggunakan MacroDroid (Paling Stabil & Gratis)

1. Unduh aplikasi **MacroDroid** dari Google Play Store di HP Android Anda.
2. Buka MacroDroid dan klik **Add Macro (Tambah Makro)**.
3. **Bagian Triggers (Pemicu):**
   - Pilih **Device Events** $\rightarrow$ **Notification** $\rightarrow$ **Notification Received**.
   - Pilih **Select Application(s)** $\rightarrow$ Centang **GoPay Merchant** (atau aplikasi merchant Anda).
   - Pada bagian *Text Content*, pilih **Contains** dan ketik `Rp` (agar hanya notifikasi uang masuk yang diteruskan).
4. **Bagian Actions (Tindakan):**
   - Pilih **Web Interactions** $\rightarrow$ **HTTP Request**.
   - **Request Method**: `POST`
   - **URL**: `https://domain-gateway-anda.com/api/v1/mutation/gopay-notification` *(atau IP lokal komputer Anda saat testing, misal `http://192.168.1.10:3456/api/v1/mutation/gopay-notification`)*.
   - **Content Type**: `application/json`
   - **Header Params**: Tambahkan header:
     - Header Name: `X-Mutation-Token`
     - Header Value: `<Isi sesuai nilai MUTATION_WEBHOOK_TOKEN di file .env Anda>`
   - **Content Body (Text)**:
     ```json
     {
       "notification_text": "{not_title} {not_body}"
     }
     ```
5. Simpan Makro dan beri nama **"OpenQRIS GoPay Forwarder"**.
6. **Penting (Agar Tidak Tertutup Sistem Android):**
   - Matikan *Battery Optimization* (*Penghemat Baterai*) untuk aplikasi **GoPay Merchant** dan **MacroDroid** di Pengaturan HP Anda agar notifikasi selalu masuk detik itu juga walaupun layar HP sedang mati.
