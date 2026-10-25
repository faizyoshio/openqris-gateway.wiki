# 🔌 Referensi API & Integrasi Webhook ke Website Pribadi
*(API Reference & Personal Website Webhook Integration)*

Halaman ini mendokumentasikan seluruh endpoint REST API yang disediakan oleh **OpenQRIS Gateway** beserta contoh kode integrasi lengkap untuk berbagai bahasa pemrograman (**Node.js/Express**, **Next.js App Router**, **PHP/Laravel**, dan **Python/FastAPI**).

---

## 1. Daftar Endpoint API

| Method | Endpoint | Autentikasi | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/invoices` | Header `X-API-Key` | Membuat tagihan baru & mengonversi QRIS Statis menjadi QRIS Dinamis (+ kode unik). |
| `GET` | `/api/v1/invoices/detail?id=INV-XXX` | Publik | Mengambil status dan gambar QRIS dari suatu invoice untuk halaman checkout. |
| `POST` | `/api/v1/mutation/gopay-notification` | Header `X-Mutation-Token` | Menerima laporan push notifikasi dana masuk dari HP Android (GoPay Merchant / Dana Bisnis). |
| `GET` | `/api/events` | Publik (SSE) | Aliran *Server-Sent Events* untuk memperbarui layar checkout secara *real-time* saat pembayaran lunas. |
| `GET` | `/api/gateway/info` | Publik | Mengambil informasi profil merchant dan daftar TLV (tanpa mengekspos kunci rahasia). |

---

## 2. Detail Endpoint: Membuat Tagihan (`POST /api/v1/invoices`)

### Request Headers
```http
Content-Type: application/json
X-API-Key: <GATEWAY_API_KEY dari file .env Anda>
```

### Request Body
```json
{
  "external_order_id": "ORD-2026-8891",
  "customer_name": "Andi Wijaya",
  "item_name": "Paket Berlangganan Cloud 1 Tahun",
  "amount": 150000,
  "useUniqueCode": true,
  "webhook_url": "https://website-anda.com/api/webhook/qris"
}
```

### Response (`201 Created`)
```json
{
  "success": true,
  "invoice": {
    "id": "INV-MVNVFURH",
    "externalOrderId": "ORD-2026-8891",
    "customerName": "Andi Wijaya",
    "itemName": "Paket Berlangganan Cloud 1 Tahun",
    "baseAmount": 150000,
    "uniqueCode": 1,
    "totalAmount": 150001,
    "status": "PENDING",
    "checkoutUrl": "http://localhost:3456/checkout.html?id=INV-MVNVFURH",
    "dynamicPayload": "00020101021226610014COM.GO-JEK.WWW...54061500015802ID...6304ABCD",
    "crc16": "ABCD",
    "qrImageDataUrl": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
    "createdAt": "2026-10-25T13:30:00.000Z",
    "expiresAt": "2026-10-25T13:45:00.000Z",
    "paidAt": null
  }
}
```

---

## 3. Skema Payload Webhook (`payment.succeeded`)

Begitu pembayaran pelanggan cocok dengan nominal unik tagihan yang sedang `PENDING`, **OpenQRIS Gateway** otomatis menembak `webhook_url` website pribadi Anda menggunakan metode `POST`:

### Webhook Headers yang Dikirim Gateway
```http
Content-Type: application/json
X-QRIS-Event: payment.succeeded
X-QRIS-Signature: 8f4e2a9c1b7d... (64-char hex HMAC-SHA256 signature)
```

### Webhook JSON Body
```json
{
  "event": "payment.succeeded",
  "invoice_id": "INV-MVNVFURH",
  "external_order_id": "ORD-2026-8891",
  "customer_name": "Andi Wijaya",
  "item_name": "Paket Berlangganan Cloud 1 Tahun",
  "base_amount": 150000,
  "unique_code": 1,
  "total_paid": 150001,
  "nmid": "ID1020000000000",
  "paid_at": "2026-10-25T13:32:10.000Z"
}
```

---

## 4. Contoh Kode Penerima Webhook di Website Pribadi

### A. Node.js / Express
```javascript
import express from "express";
import crypto from "node:crypto";

const app = express();

app.post("/api/webhook/qris", express.raw({ type: "application/json" }), (req, res) => {
  const signature = req.headers["x-qris-signature"] || "";
  const expected = crypto
    .createHmac("sha256", process.env.MERCHANT_WEBHOOK_SECRET)
    .update(req.body)
    .digest("hex");

  const sigBuf = Buffer.from(signature);
  const expBuf = Buffer.from(expected);
  if (sigBuf.length !== expBuf.length || !crypto.timingSafeEqual(sigBuf, expBuf)) {
    return res.status(401).json({ error: "Invalid HMAC-SHA256 signature" });
  }

  const event = JSON.parse(req.body.toString("utf-8"));
  if (event.event === "payment.succeeded") {
    console.log(`Order ${event.external_order_id} LUNAS sebesar Rp ${event.total_paid}`);
    // Update status order di database Anda menjadi PAID
  }

  res.status(200).json({ verified: true });
});
```

### B. PHP / Laravel (Controller / Webhook Route)
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class QrisWebhookController extends Controller
{
    public function handle(Request $request)
    {
        $rawPayload = $request->getContent();
        $signature = $request->header('X-QRIS-Signature', '');
        $secret = env('MERCHANT_WEBHOOK_SECRET');

        $expectedSignature = hash_hmac('sha256', $rawPayload, $secret);

        if (!hash_equals($expectedSignature, $signature)) {
            return response()->json(['error' => 'Invalid signature'], 401);
        }

        $data = json_decode($rawPayload, true);
        if (($data['event'] ?? '') === 'payment.succeeded') {
            // Update pesanan di database Laravel Anda:
            // Order::where('order_id', $data['external_order_id'])->update(['status' => 'paid']);
        }

        return response()->json(['verified' => true]);
    }
}
```

### C. Python / FastAPI
```python
import hmac
import hashlib
import os
from fastapi import FastAPI, Request, HTTPException

app = FastAPI()
WEBHOOK_SECRET = os.environ.get("MERCHANT_WEBHOOK_SECRET", "")

@app.post("/api/webhook/qris")
async def qris_webhook(request: Request):
    raw_body = await request.body()
    signature = request.headers.get("x-qris-signature", "")
    expected = hmac.new(
        WEBHOOK_SECRET.encode("utf-8"),
        raw_body,
        hashlib.sha256
    ).hexdigest()

    if not hmac.compare_digest(signature, expected):
        raise HTTPException(status_code=401, detail="Invalid signature")

    payload = await request.json()
    if payload.get("event") == "payment.succeeded":
        print(f"Order {payload['external_order_id']} PAID: Rp {payload['total_paid']}")

    return {"verified": True}
```
