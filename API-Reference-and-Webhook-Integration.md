# 🔌 API Reference & Webhook Integration

This document outlines the RESTful API endpoints exposed by **OpenQRIS Gateway**, payload contracts, and verification examples across multiple backend environments (**Node.js/Express**, **PHP/Laravel**, and **Python/FastAPI**).

---

## 1. Endpoint Summary

| Method | Endpoint | Authentication | Function |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/invoices` | Header `X-API-Key` | Generates a dynamic QRIS invoice with unique nominal allocation. |
| `GET` | `/api/v1/invoices/detail?id=INV-XXX` | Public | Retrieves invoice status and base64 QR image for client checkout rendering. |
| `POST` | `/api/v1/mutation/gopay-notification` | Header `X-Mutation-Token` | Receives incoming payment push notifications from Android forwarders. |
| `GET` | `/api/events` | Public (SSE) | Server-Sent Events stream for instant client-side checkout transition to PAID. |
| `GET` | `/api/gateway/info` | Public | Returns sanitized gateway metadata and EMVCo TLV breakdown. |

---

## 2. Endpoint: Create Invoice (`POST /api/v1/invoices`)

### Request Headers
```http
Content-Type: application/json
X-API-Key: <GATEWAY_API_KEY>
```

### Request Body
```json
{
  "external_order_id": "ORD-2026-8891",
  "customer_name": "John Doe",
  "item_name": "Annual Pro Cloud Subscription",
  "amount": 150000,
  "useUniqueCode": true,
  "webhook_url": "https://your-domain.com/api/webhook/qris"
}
```

### Response (`201 Created`)
```json
{
  "success": true,
  "invoice": {
    "id": "INV-MVNVFURH",
    "externalOrderId": "ORD-2026-8891",
    "customerName": "John Doe",
    "itemName": "Annual Pro Cloud Subscription",
    "baseAmount": 150000,
    "uniqueCode": 101,
    "totalAmount": 150101,
    "status": "PENDING",
    "checkoutUrl": "http://localhost:3456/checkout.html?id=INV-MVNVFURH",
    "dynamicPayload": "000201010212...54061501015802ID...6304E73C",
    "crc16": "E73C",
    "qrImageDataUrl": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
    "createdAt": "2026-10-25T13:30:00.000Z",
    "expiresAt": "2026-10-25T13:45:00.000Z",
    "paidAt": null
  }
}
```

---

## 3. Webhook Contract (`payment.succeeded`)

When an incoming payment notification matches an outstanding `PENDING` invoice nominal, OpenQRIS Gateway dispatches a signed HTTP POST request to the configured `webhook_url`.

### Headers Dispatched by Gateway
```http
Content-Type: application/json
X-QRIS-Event: payment.succeeded
X-QRIS-Signature: 8f4e2a9c1b7d... (64-character lowercase hex HMAC-SHA256 signature)
```

### Webhook JSON Body
```json
{
  "event": "payment.succeeded",
  "invoice_id": "INV-MVNVFURH",
  "external_order_id": "ORD-2026-8891",
  "customer_name": "John Doe",
  "item_name": "Annual Pro Cloud Subscription",
  "base_amount": 150000,
  "unique_code": 101,
  "total_paid": 150101,
  "nmid": "ID1020000000000",
  "paid_at": "2026-10-25T13:32:10.000Z"
}
```

---

## 4. Backend Webhook Verification Snippets

### A. Node.js (Express)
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
    console.log(`Order ${event.external_order_id} PAID: Rp ${event.total_paid}`);
    // Fulfill order in your database
  }

  res.status(200).json({ verified: true });
});
```

### B. PHP / Laravel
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
            // Update order status in database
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

---

<details>
<summary><b>🇮🇩 Ringkasan Bahasa Indonesia (Opsional)</b></summary>

### Integrasi Singkat
Backend website Anda dapat membuat tagihan baru melalui `POST /api/v1/invoices` dengan header `X-API-Key`. Ketika pembayaran sukses, OpenQRIS Gateway akan mengirimkan HTTP POST ke `webhook_url` Anda dengan header `X-QRIS-Signature`. Pastikan untuk selalu memverifikasi tanda tangan HMAC-SHA256 tersebut menggunakan perbandingan waktu konstan (*timing-safe comparison*).

</details>
