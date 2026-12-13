# UAS Keamanan dan Integritas Data, Kelompok 3

Sistem sederhana untuk mengirim dokumen secara aman memakai kriptografi, lalu menguji sistemnya sendiri dengan lima skenario serangan.

**Anggota kelompok:**

1. Zaqia Ajeng Pramesthi (25031554122)
2. Najwa Azzahra (25031554169)
3. Syifa Nur Siami (25031554210)

## Algoritma yang dipakai

| Primitif            | Jenis kunci            | Properti yang dijaga        | Peran dalam sistem                          |
| ------------------- | ---------------------- | --------------------------- | ------------------------------------------- |
| AES-GCM             | Simetris               | Kerahasiaan dan integritas  | Mengenkripsi isi dokumen                    |
| SHA-256             | Tanpa kunci            | Integritas                  | Sidik jari dokumen untuk mengecek perubahan |
| Ed25519             | Asimetris              | Autentikasi dan nirsangkal  | Tanda tangan kelompok pada dokumen          |
| OpenPGP (Kleopatra) | Asimetris dan simetris | Kerahasiaan dan autentikasi | Mengirim laporan akhir ke email dosen       |

## Cara menjalankan

1. Pasang Python 3.10 atau lebih baru, lalu jalankan `pip install -r requirements.txt`.
2. Buka `UAS_KID_Notebook_ID.ipynb`.
3. Ganti nilai `PASSWORD_KUNCI` dengan password sendiri. Jangan unggah password asli ke GitHub.
4. Jalankan notebook dari sel paling atas sampai bawah.

**Peringatan:** setiap kali notebook dijalankan dari awal, pasangan kunci Ed25519 dibuat ulang. Akibatnya semua file `.sig` dan `kunci_publik_Kelompok_3.pem` di repositori ini tidak lagi berpasangan dengan kunci yang baru. Untuk sekadar membaca hasil, cukup buka notebook tanpa menjalankannya, karena outputnya sudah tersimpan.

## Isi repositori

- `UAS_KID_Notebook_ID.ipynb`: kode, hasil lima skenario serangan, dan ketiga challenge.
- `uas_kid/`: file uji (data fiktif), tanda tangan `.sig`, hash `.sha256`, dan paket dokumen `.paket`.
- `uas_kid/kunci_publik_Kelompok_3.pem`: kunci publik Ed25519 kelompok (dipakai verifikator di notebook).
- `uas_kid/kunci_openpgp_Kelompok_3.asc`: kunci publik OpenPGP kelompok (dipakai untuk memverifikasi tanda tangan pada laporan dan pesan di Kleopatra).
- `uas_kid/versi_laporan/`: bukti Challenge 1 (3 versi laporan, rantai blok, dan tanda tangan ujung rantai).
- `pertukaran_pesan/`: bukti Challenge 2 (file `.gpg` dua arah dan kunci publik Kelompok 9).
- `requirements.txt`: daftar pustaka Python.
- `.gitattributes`: mencegah Git mengubah isi file (misalnya akhir baris), karena perubahan satu byte saja membuat tanda tangan tidak valid.

## Kunci publik kelompok

| Kunci         | File                                     | Kegunaan                                     |
| ------------- | ---------------------------------------- | -------------------------------------------- |
| Ed25519 (PEM) | `uas_kid/kunci_publik_Kelompok_3.pem`  | Verifikasi tanda tangan di notebook          |
| OpenPGP       | `uas_kid/kunci_openpgp_Kelompok_3.asc` | Verifikasi tanda tangan laporan di Kleopatra |

Fingerprint kunci OpenPGP Kelompok 3:

```
6B86 29E8 22E6 90F5 07E8 FEE2 E005 0715 B344 1C54
```

Cocokkan fingerprint ini lewat jalur lain (bukan hanya dari file yang sama) sebelum mempercayai kunci. Kunci privat tidak pernah diunggah.

## Cara memverifikasi tanpa menjalankan notebook

Verifikasi hanya memakai kunci publik. Dari folder utama repositori:

```python
from pathlib import Path
from cryptography.hazmat.primitives import serialization
from cryptography.exceptions import InvalidSignature

F = Path("uas_kid")
pub = serialization.load_pem_public_key((F / "kunci_publik_Kelompok_3.pem").read_bytes())

for nama in ["surat.txt", "nilai.csv", "transkip_nilai_sementara.pdf"]:
    try:
        pub.verify((F / f"{nama}.sig").read_bytes(), (F / nama).read_bytes())
        print(nama, "VALID")
    except InvalidSignature:
        print(nama, "TIDAK VALID")
```

Hasil yang benar: ketiga file `VALID`.

## Hasil lima skenario serangan

| No | Serangan                                    | Hasil                                                              |
| -- | ------------------------------------------- | ------------------------------------------------------------------ |
| 1  | Membaca file terenkripsi tanpa kunci        | Isi tidak terbaca, hanya byte acak                                 |
| 2  | Mengubah satu byte file terenkripsi         | Dekripsi gagal (`InvalidTag`), perubahan terdeteksi              |
| 3  | Mengubah dokumen bertanda tangan            | Verifikasi tanda tangan gagal                                      |
| 4  | Mengirim dokumen atas nama kelompok lain    | Verifikasi dengan kunci publik kelompok asli gagal                 |
| 5  | Mengubah dokumen lalu menghitung ulang hash | Cek hash saja lolos (tertipu), verifikasi tanda tangan tetap gagal |

## Challenge

- **Challenge 1 (blockchain versi dokumen):** tiga versi dokumen dicatat dalam rantai blok. Perubahan versi lama terdeteksi, dan tanda tangan atas hash blok terakhir menutup kasus penulisan ulang seluruh rantai. Kode ada di notebook, hasilnya di `uas_kid/versi_laporan/`.
- **Challenge 2 (tukar pesan rahasia):** dikerjakan lewat Kleopatra bersama Kelompok 9, dua arah (dienkripsi untuk penerima dan ditandatangani pengirim). Fingerprint kunci pasangan dicocokkan lewat jalur terpisah sebelum dipakai. File `.gpg` ada di `pertukaran_pesan/`, dan screenshot hasil dekripsi serta verifikasi ada di laporan.
- **Challenge 3 (siap kuantum):** perbandingan Ed25519 dan ML-DSA-65 (ukuran kunci, ukuran tanda tangan, waktu keygen, sign, dan verify) memakai `dilithium-py`. Ada di notebook.

## Catatan keamanan

- Kunci privat (`kunci_privat.pem`) dan password tidak diunggah. Keduanya dikecualikan lewat `.gitignore`, begitu pula file terenkripsi `*.enc`.
- Seluruh data uji bersifat fiktif.
- Laporan akhir tidak disimpan di repositori ini. Laporan dikirim ke email dosen lewat Kleopatra, dienkripsi dengan kunci publik dosen dan ditandatangani dengan kunci privat OpenPGP kelompok.
- `dilithium-py` adalah implementasi Python murni untuk belajar, sehingga waktunya jauh lebih lambat daripada implementasi produksi. Bandingkan terutama ukurannya.
