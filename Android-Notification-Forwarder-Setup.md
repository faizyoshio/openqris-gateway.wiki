# 📱 Android Notification Forwarder Setup Guide

To achieve instant payment settlement (< 2 seconds) without direct banking API agreements, **OpenQRIS Gateway** uses an Android notification listener. Whenever your merchant app (**GoPay Merchant / GoBiz**, **DANA Bisnis**, **OrderKuota**, or **Livin' Merchant**) receives payment, an Android automation utility forwards the notification payload directly to your gateway.

---

## 1. Reconciliation Architecture

1. The customer scans your dynamic QRIS and confirms payment (e.g., **Rp 50.101**).
2. The acquirer's mobile app receives a push notification on your dedicated Android device:
   > *"Pembayaran sebesar Rp 50.101 telah diterima melalui QRIS"*
3. **MacroDroid** (or *Notification Forwarder*) captures the incoming system notification and issues an authenticated `HTTP POST` request to your gateway.
4. OpenQRIS Gateway extracts the integer digits (`50101`), reconciles the matching `PENDING` invoice, marks it as `PAID`, broadcasts an SSE trigger to the customer's browser, and dispatches a signed webhook to your store.

---

## 2. Acquirer Android Package Names

Reference list of common Indonesian merchant application package identifiers:

| Merchant Application | Android Package Name | Expected Notification Format Example |
| :--- | :--- | :--- |
| **GoPay Merchant (GoBiz)** | `com.gojek.resto` / `com.gojek.partner` | `"Pembayaran sebesar Rp 15.001 telah diterima melalui QRIS"` |
| **DANA Bisnis** | `id.dana` | `"Kamu berhasil menerima Rp15.001 dari..."` |
| **OrderKuota** | `com.orderkuota.app` | `"Mutasi QRIS masuk sebesar Rp 15.001"` |
| **Livin' Merchant (Mandiri)** | `id.bmri.livinmerchant` | `"Pembayaran QRIS sebesar Rp 15.001 berhasil diterima"` |
| **ShopeePay Merchant** | `com.beeasy.shopee.merchant` | `"Pembayaran QRIS Rp15.001 diterima"` |

---

## 3. Configuration with MacroDroid (Recommended & Free)

1. Install **MacroDroid** from Google Play Store on the device running your merchant app.
2. Open MacroDroid and tap **Add Macro**.
3. **Trigger Configuration:**
   - Tap **Triggers (+)** $\rightarrow$ **Device Events** $\rightarrow$ **Notification** $\rightarrow$ **Notification Received**.
   - Select **Select Application(s)** $\rightarrow$ Check **GoPay Merchant** (or your chosen merchant app).
   - In *Text Content*, select **Contains** and input `Rp` (ensures non-payment alerts are filtered out).
4. **Action Configuration:**
   - Tap **Actions (+)** $\rightarrow$ **Web Interactions** $\rightarrow$ **HTTP Request**.
   - **Request Method**: `POST`
   - **URL**: `https://your-gateway-domain.com/api/v1/mutation/gopay-notification` *(or your local tunnel/LAN IP during testing)*.
   - **Content Type**: `application/json`
   - **Header Parameters**:
     - Key: `X-Mutation-Token`
     - Value: `<Your MUTATION_WEBHOOK_TOKEN from .env>`
   - **Request Body (Text)**:
     ```json
     {
       "notification_text": "{not_title} {not_body}"
     }
     ```
5. Name the macro **"OpenQRIS Forwarder"** and save it.
6. **Critical OS Setting (Battery Optimization):**
   - Disable **Battery Optimization** for both **MacroDroid** and your **Merchant App** in Android Settings to ensure continuous background execution while the screen is off.

---

<details>
<summary><b>🇮🇩 Ringkasan Bahasa Indonesia (Opsional)</b></summary>

### Panduan Singkat
Aplikasi MacroDroid di HP Android membaca notifikasi masuk dari GoPay Merchant atau DANA Bisnis, lalu mengirimkan isi teks notifikasi tersebut ke endpoint `POST /api/v1/mutation/gopay-notification` dengan menyertakan header `X-Mutation-Token`. Gateway akan otomatis mengekstrak nominal dan mengubah status tagihan menjadi LUNAS.

</details>
