# 🔬 Bedah Protokol EMVCo QRIS & Algoritma CRC-16/CCITT-FALSE
*(EMVCo QRIS Protocol Deep-Dive & CRC-16/CCITT-FALSE Specification)*

Halaman ini menjelaskan secara mendalam bagaimana **OpenQRIS Gateway** mengubah gambar QRIS Statis menjadi QRIS Dinamis yang sah dan diterima oleh seluruh aplikasi *mobile banking* serta *e-wallet* di Indonesia (BCA Mobile, Livin' by Mandiri, BRImo, BNI Mobile, GoPay, OVO, Dana, ShopeePay).

---

## 1. Anatomi Data EMVCo TLV (*Tag-Length-Value*)

Standar **QRIS (*Quick Response Code Indonesian Standard*)** yang ditetapkan oleh Bank Indonesia dan ASPI mengadopsi spesifikasi internasional **EMVCo Merchant-Presented QR Code**.

Setiap objek data di dalam string QRIS dikodekan dalam struktur **3 bagian berurutan (TLV)**:
1. **Tag (`2 digit angka`)**: Identifikasi jenis data (contoh: `54` = Nominal Transaksi, `59` = Nama Merchant).
2. **Length (`2 digit angka desimal`)**: Jumlah karakter pada bagian *Value* (`01` hingga `99`).
3. **Value (`panjang sesuai Length`)**: Isi data sebenarnya (bisa berupa teks, angka, atau *Sub-TLV* bersarang).

### Contoh Pembacaan TLV
```text
59 16 CONTOH TOKO DEMO
│  │  └── Value  : "CONTOH TOKO DEMO" (16 karakter)
│  └───── Length : 16
└──────── Tag    : 59 (Merchant Name)
```

---

## 2. Tabel Lengkap Struktur Tag QRIS Indonesia

| Tag | Nama Field (EMVCo) | Wajib? | Penjelasan Teknis |
| :--- | :--- | :--- | :--- |
| **`00`** | Payload Format Indicator | Wajib | Selalu bernilai `01` (`000201`), menandakan versi spesifikasi EMVCo v1. |
| **`01`** | Point of Initiation Method | Wajib | `11` = **QRIS Statis** (dipakai berulang kali, pembeli ketik nominal manual).<br/>`12` = **QRIS Dinamis** (nominal dikunci untuk satu transaksi). |
| **`26`–`45`** | Merchant Account Information | Wajib | Berisi Sub-TLV milik PJSP/Acquirer (contoh: `00` = Domain `COM.GO-JEK.WWW`, `01` = Nomor MPAN 18 digit, `02` = MID, `03` = Kriteria `UMI`/`UKE`/`UME`/`UBE`). |
| **`51`** | Domestic Central Repository | Wajib | Berisi Sub-TLV repositori nasional QRIS (`00` = `ID.CO.QRIS.WWW`, `02` = **NMID** 15 karakter, `03` = Kriteria Usaha). |
| **`52`** | Merchant Category Code (MCC) | Wajib | Kode kategori bisnis 4 digit standar ISO 18245 (contoh: `5411` = Grocery, `5812` = Restoran, `8299` = Jasa Pendidikan). |
| **`53`** | Transaction Currency | Wajib | Kode mata uang numerik ISO 4217. Untuk Rupiah (IDR) selalu bernilai `360` (`5303360`). |
| **`54`** | **Transaction Amount** | Kondisional | **Disuntikkan pada QRIS Dinamis.** Berisi nominal tagihan tanpa titik/koma desimal untuk Rupiah bulat (contoh: Rp 50.123 $\rightarrow$ `540550123`). |
| **`55`** | Tip / Convenience Indicator | Opsional | Indikator biaya tambahan/tip (`01` = Pembeli input tip, `02` = Biaya tetap dalam Tag `56`, `03` = Biaya persentase dalam Tag `57`). |
| **`58`** | Country Code | Wajib | Kode negara ISO 3166-1 alpha-2. Untuk Indonesia selalu `ID` (`5802ID`). |
| **`59`** | Merchant Name | Wajib | Nama toko/merchant yang tampil di layar HP pembeli saat melakukan scan. |
| **`60`** | Merchant City | Wajib | Kota lokasi merchant terdaftar. |
| **`61`** | Postal Code | Opsional | Kode pos 5 digit lokasi merchant. |
| **`62`** | Additional Data Field | Opsional | Berisi Sub-TLV tambahan seperti `07` (Terminal ID / Kasir, misal `A01`). |
| **`63`** | **CRC (Cyclic Redundancy Check)** | Wajib | Selalu berada paling akhir (`6304` + 4 digit Hex uppercase hasil perhitungan `CRC-16/CCITT-FALSE`). |

---

## 3. Langkah-Langkah Transformasi Statis ke Dinamis

Ketika `generateDynamicQris(staticQris, amount)` dipanggil di `src/qrisEngine.mjs`, mesin melakukan **5 tahapan deterministik**:

1. **Strip Checksum Lama**: Menghapus 4 karakter heksadesimal terakhir setelah `6304`.
2. **Switch Point of Initiation**: Mengubah `000201010211` menjadi `000201010212`.
3. **Split pada Anchor `5802ID`**: Memisahkan string tepat sebelum kode negara `5802ID`.
4. **Injeksi Tag 54**:
   - Mengubah nominal menjadi string bilangan bulat (`amountStr = "25001"`).
   - Menghitung panjang digit (`amountLen = "05"`).
   - Membentuk `Tag 54` $\rightarrow$ `540525001` dan menyisipkannya tepat sebelum `5802ID`.
5. **Kalkulasi Ulang CRC-16/CCITT-FALSE**: Menghitung checksum dari karakter pertama (`000201...`) hingga karakter `6304` (termasuk teks `6304` itu sendiri).

---

## 4. Spesifikasi Matematika CRC-16/CCITT-FALSE

Jika 1 karakter saja di dalam string QRIS berubah tanpa memperbarui 4 karakter terakhir setelah `6304`, semua aplikasi pembayaran akan langsung menolak kode QR tersebut.

Parameter resmi yang digunakan EMVCo adalah **CRC-16/CCITT-FALSE**:
- **Width**: 16 bit
- **Polynomial**: $x^{16} + x^{12} + x^5 + 1$ (`0x1021`)
- **Initial Value**: `0xFFFF`
- **Reflect Input / Output**: `false` / `false`
- **Final XOR Value**: `0x0000`

### Implementasi Referensi (JavaScript)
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
