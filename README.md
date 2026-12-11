# UAS Keamanan dan Integritas Data, Kelompok 3

Sistem sederhana untuk mengirim dokumen secara aman: AES-GCM (kerahasiaan dan integritas),
SHA-256 (sidik jari), Ed25519 (tanda tangan), dan OpenPGP/Kleopatra (laporan ke dosen).

## Cara menjalankan
1. `pip install -r requirements.txt` (Python 3.10+)
2. Isi `PASSWORD_KUNCI` di notebook dengan password sendiri
3. Jalankan `UAS_KID_Notebook_ID.ipynb` dari atas ke bawah

## Isi repositori
- `UAS_KID_Notebook_ID.ipynb`: kode dan hasil 5 skenario serangan
- `uas_kid/`: file uji (data fiktif), tanda tangan `.sig`, hash `.sha256`
- `uas_kid/kunci_publik_Kelompok_3.pem`: kunci publik Ed25519 kelompok

Kunci privat dan password tidak diunggah.