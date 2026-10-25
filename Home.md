# ⚡ OpenQRIS Gateway Documentation

Welcome to the technical documentation wiki for **OpenQRIS Gateway**.

**OpenQRIS Gateway** is a production-grade, self-hosted payment gateway engine built on Node.js. It converts merchant **Static QRIS** (GoPay Merchant, DANA Bisnis, ShopeePay Merchant, OrderKuota, Qiospay, or bank acquirers) into fully programmatic **Dynamic QRIS** conforming to **EMVCo MPM TLV + CRC-16/CCITT-FALSE** standards. The system features collision-resistant unique nominal allocation (`+1` to `+499`), native Server-Sent Events (SSE) for zero-latency checkout updates, and hardened `HMAC-SHA256` webhook delivery.

---

## 📚 Technical Documentation Index

1. **[[Home]]** — Architectural Overview & Gateway Comparison
2. **[[EMVCo-QRIS-Protocol-Deep-Dive]]** — EMVCo TLV Anatomy, Tag 54 Injection & CRC-16 Polynomial Engine
3. **[[API-Reference-and-Webhook-Integration]]** — REST Endpoints, JSON Schemas & Verification Snippets (Node.js, PHP/Laravel, Python)
4. **[[Android-Notification-Forwarder-Setup]]** — MacroDroid & Notification Forwarder Integration Runbook
5. **[[Security-and-Production-Deployment]]** — Hardening Checklist, PM2 Process Management & Cloudflare Tunneling

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Customer Checks Out on Personal Store"] -->|"1. POST /api/v1/invoices"| B["OpenQRIS Gateway Server"]
    B -->|"2. Allocate Unique Code (+1 to +499)"| C["EMVCo Engine: 010211 -> 010212 + Inject Tag 54 + Recalculate CRC16"]
    C -->|"3. Return Dynamic QR PNG & Checkout URL"| D["Customer Scans QRIS via Banking / E-Wallet"]
    D -->|"4. Funds Received (Amount Locked)"| E["Merchant Android Device (GoPay Merchant / DANA Bisnis)"]
    E -->|"5. Push Notification Captured by Forwarder"| F["POST /api/v1/mutation/gopay-notification"]
    F -->|"6. Reconcile Unique Code & Mark PAID"| G["SSE Push Notification to Customer Browser"]
    F -->|"7. Dispatch Signed Webhook (HMAC-SHA256)"| H["Merchant Backend Validates Signature & Activates Order"]
```

---

## ⚖️ Feature & Architecture Comparison

| Capability | Aggregator Gateway (Midtrans, Xendit, etc.) | Traditional Static QRIS | **OpenQRIS Gateway (Self-Hosted)** |
| :--- | :--- | :--- | :--- |
| **Additional Gateway Fees** | 0.7% MDR + Fixed Settlement Surcharge | Free | **0% Additional Gateway Surcharge** |
| **Payer Amount Entry** | Programmatically Locked (Dynamic) | Manual Entry (Prone to Human Error) | **Programmatically Locked (`Tag 54`)** |
| **Reconciliation Mechanism** | Commercial Bank Push Callback | Manual Screenshot Verification | **Automated (< 2s) via Push Notification Forwarder** |
| **Registration Barriers** | Formal Corporate Legal Entity (PT/CV) often required | Standard Micro-Merchant (UMKM) | **Standard Micro-Merchant QRIS Account** |
| **Data Privacy & Custody** | Stored on 3rd-Party Infrastructure | Manual Management | **100% Self-Hosted & Retained in Your Infrastructure** |

---

<details>
<summary><b>🇮🇩 Ringkasan Bahasa Indonesia (Opsional)</b></summary>

### Gambaran Umum
OpenQRIS Gateway adalah solusi *Payment Gateway* mandiri berbasis open-source untuk mengubah QRIS Statis menjadi QRIS Dinamis berstandar EMVCo secara otomatis. Dilengkapi sistem pencocokan kode unik (`+1` s/d `+499`), notifikasi lunas instan ke browser pembeli via Server-Sent Events (SSE), dan pengiriman callback webhook berstandar keamanan HMAC-SHA256 ke backend website Anda.

</details>
