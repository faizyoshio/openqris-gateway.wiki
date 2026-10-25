# 🔬 EMVCo QRIS Protocol Deep-Dive & CRC-16 Engine

This document provides a technical breakdown of how **OpenQRIS Gateway** converts static merchant QR codes into dynamic, nominal-locked QR payloads accepted by all Indonesian mobile banking applications and e-wallets (BCA Mobile, Livin' by Mandiri, BRImo, BNI Mobile, GoPay, OVO, DANA, ShopeePay).

---

## 1. EMVCo TLV (Tag-Length-Value) Anatomy

The **QRIS (Quick Response Code Indonesian Standard)** framework defined by Bank Indonesia and ASPI adheres to the **EMVCo Merchant-Presented Mode (MPM)** specification.

Payload entries are structured strictly into sequential Tag-Length-Value tuples:
1. **Tag (`2 numeric digits`)**: Identifies the data element (e.g., `54` = Transaction Amount, `59` = Merchant Name).
2. **Length (`2 decimal digits`)**: Byte/character count of the value field (`01` through `99`).
3. **Value (`length-defined data`)**: The raw payload content, which may contain sub-TLV structures.

### TLV Parsing Example
```text
59 16 CONTOH TOKO DEMO
│  │  └── Value  : "CONTOH TOKO DEMO" (16 characters)
│  └───── Length : 16
└──────── Tag    : 59 (Merchant Name)
```

---

## 2. Indonesian QRIS TLV Field Layout

| Tag | Field Name (EMVCo) | Requirement | Technical Description |
| :--- | :--- | :--- | :--- |
| **`00`** | Payload Format Indicator | Mandatory | Constant `01` (`000201`), defining EMVCo Version 1.0. |
| **`01`** | Point of Initiation Method | Mandatory | `11` = **Static QRIS** (Reusable, customer inputs amount manually).<br/>`12` = **Dynamic QRIS** (Locked for a single transaction). |
| **`26`–`45`** | Merchant Account Information | Mandatory | Nested Sub-TLVs belonging to the acquirer (e.g., `00` = Domain `COM.GO-JEK.WWW`, `01` = MPAN 18-digit number, `02` = Merchant ID, `03` = Merchant Criteria `UMI`/`UKE`/`UME`/`UBE`). |
| **`51`** | Domestic Central Repository | Mandatory | Nested Sub-TLVs for national routing (`00` = `ID.CO.QRIS.WWW`, `02` = National Merchant ID / **NMID** 15 chars). |
| **`52`** | Merchant Category Code (MCC) | Mandatory | 4-digit ISO 18245 commercial category code. |
| **`53`** | Transaction Currency | Mandatory | Numeric ISO 4217 code. For Indonesian Rupiah (IDR), fixed at `360` (`5303360`). |
| **`54`** | **Transaction Amount** | Conditional | **Injected during dynamic conversion.** Formatted as integer currency value without decimals (e.g., Rp 50.123 $\rightarrow$ `540550123`). |
| **`55`** | Tip / Convenience Indicator | Optional | Service fee indicators (`01` = Customer input, `02` = Flat fee in Tag `56`, `03` = Percentage fee in Tag `57`). |
| **`58`** | Country Code | Mandatory | ISO 3166-1 alpha-2 country code (`5802ID`). |
| **`59`** | Merchant Name | Mandatory | Legal/trading name displayed in banking apps during scanning. |
| **`60`** | Merchant City | Mandatory | Registered city jurisdiction of the merchant. |
| **`61`** | Postal Code | Optional | 5-digit merchant location postal code. |
| **`62`** | Additional Data Field | Optional | Nested Sub-TLVs including `07` (Terminal ID / Cashier tag, e.g., `A01`). |
| **`63`** | **Checksum (CRC)** | Mandatory | Trailing integrity checksum (`6304` + 4 uppercase hexadecimal digits calculated via `CRC-16/CCITT-FALSE`). |

---

## 3. Transformation Mechanics (Static to Dynamic)

When `generateDynamicQris(staticQris, amount)` executes in `src/qrisEngine.mjs`, the transformation pipeline performs 5 deterministic steps:

1. **Strip Existing Checksum**: Removes the trailing 4 hexadecimal digits following `6304`.
2. **Switch Initiation Method**: Replaces prefix `000201010211` with `000201010212`.
3. **Partition on Anchor `5802ID`**: Splits the string before the mandatory country code tag `5802ID`.
4. **Synthesize Tag 54**:
   - Converts the rounded amount to string (`amountStr = "50101"`).
   - Generates 2-digit zero-padded length (`amountLen = "05"`).
   - Injects `540550101` immediately prior to `5802ID`.
5. **CRC-16/CCITT-FALSE Recomputation**: Recalculates the polynomial hash from byte index 0 up to and including the characters `6304`.

---

## 4. CRC-16/CCITT-FALSE Mathematical Specification

If a single character is modified without updating the 4 trailing characters after `6304`, the banking client rejects the QR code with an *"Invalid QR Code"* error.

The EMVCo specification mandates **CRC-16/CCITT-FALSE**:
- **Width**: 16 bits
- **Polynomial**: $x^{16} + x^{12} + x^5 + 1$ (`0x1021`)
- **Initial Value**: `0xFFFF`
- **Reflect Input / Output**: `false` / `false`
- **Final XOR Value**: `0x0000`

### Reference Implementation (JavaScript)
```javascript
export function calculateCRC16(str) {
  let crc = 0xffff;
  for (let i = 0; i < str.length; i++) {
    crc ^= str.charCodeAt(i) << 8;
    for (let j = 0; j < 8; j++) {
      if ((crc & 0x8000) !== 0) {
        crc = ((crc << 1) ^ 0x1021) & 0xffff;
      } else {
        crc = (crc << 1) & 0xffff;
      }
    }
  }
  return crc.toString(16).toUpperCase().padStart(4, "0");
}
```

---

<details>
<summary><b>🇮🇩 Ringkasan Bahasa Indonesia (Opsional)</b></summary>

### Catatan Teknis
QRIS disusun berdasarkan standar EMVCo TLV (*Tag-Length-Value*). Proses pembuatan QRIS Dinamis dilakukan dengan mengubah Tag `01` dari `11` (Statis) menjadi `12` (Dinamis), menyisipkan Tag `54` (Nominal Transaksi), dan menghitung ulang nilai checksum Tag `63` menggunakan algoritma polinomial CRC-16/CCITT-FALSE (`0x1021`) bernilai awal `0xFFFF`.

</details>
