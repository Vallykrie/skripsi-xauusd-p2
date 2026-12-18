# Penilaian Kemajuan 2 (P2) — Skripsi XAUUSD

**Judul:** Analisis Kontribusi Fitur Teknikal dan Makroekonomi terhadap Kinerja Klasifikasi Arah XAUUSD Menggunakan Regresi Logistik Multinomial dan XGBoost

Repositori ini disusun khusus untuk **Penilaian Kemajuan 2 (P2)** agar dosen pembimbing dapat meninjau draf lengkap naskah skripsi **Bab 1–7**, kode penelitian beserta hasil evaluasi penuh, dan perhitungan manual secara langsung dalam satu tempat.

## Status Capaian P2 (Progres Naskah & Pengujian)

- **Naskah skripsi lengkap Bab 1–7 (86 halaman, format resmi FILKOM UB):** mencakup Pendahuluan, Landasan Kepustakaan, Metodologi, Perancangan (beserta diagram alir dan perhitungan manual), Implementasi (kode sumber 7 modul), Hasil dan Pembahasan (seluruh 3 skenario pengujian), serta Penutup (Kesimpulan dan Saran).
- **Pembaruan utama sejak P1 → P2:**
  1. Penyusunan lengkap **Bab 5 (Implementasi)**, **Bab 6 (Hasil dan Pembahasan)**, dan **Bab 7 (Penutup)**.
  2. Penyelarasan Rumusan Masalah 1 menggunakan istilah *evaluasi* sesuai arahan bimbingan.
  3. Restrukturisasi Bab 6 agar memetakan langsung ke **RM 1 (Subbab 6.1)**, **RM 2 (Subbab 6.2)**, serta **Sintesis dan Pembahasan (Subbab 6.3)** yang memuat tabel perbandingan langsung keunggulan dan kelemahan Regresi Logistik Multinomial vs XGBoost (Tabel 6.13) beserta tabel *hyperparameter* terpilih sebagai bukti penyesuaian kapasitas model (Tabel 6.14).
  4. Penulisan eksplisit ambang $0{,}5\sigma_{t,24}$, $0{,}25\sigma_{t,24}$, dan $1{,}0\sigma_{t,24}$ pada seluruh teks, tabel, dan gambar, beserta penjelasan pembanding kelas mayoritas dan kolom `HOLD (%)`.
  5. Penyempurnaan alur dan keterbacaan Bab 5–6 sesuai catatan bimbingan pembimbing kedua (penghapusan istilah *stempel waktu*, jembatan Tabel 6.2–6.4, penempatan dan penjelasan Gambar 6.1, tujuan *confusion matrix* dan kesimetrisan Tabel 6.5–6.6, pemindahan tabel *hyperparameter* terpilih ke Subbab 6.3.1 sehingga Subbab 6.1 fokus penuh pada RM 1, kaitan pengujian sensitivitas ke RM 2, definisi eksplisit kolom selisih dan `Periode naik` pada Tabel 6.7–6.12, penyederhanaan bahasa Bab 6.3.1, serta penghapusan subbab perbandingan penelitian terdahulu di Bab 6).

## Struktur Repositori

| Folder | Isi Utama | Tautan |
|---|---|---|
| `01_Naskah_Skripsi/` | Draf lengkap naskah skripsi **Bab 1–7** format resmi FILKOM UB (86 halaman, terbaru 18 Desember 2026) | [`Skripsi_Bab1-7_draf_2026-12-18.pdf`](01_Naskah_Skripsi/Skripsi_Bab1-7_draf_2026-12-18.pdf) |
| `02_Koding/` | Tujuh notebook penelitian (`01`–`07`), konfigurasi protokol, data input, dan 5 tabel CSV hasil penelitian | [`02_Koding/README.md`](02_Koding/README.md) · [`02_Koding/hasil/README.md`](02_Koding/hasil/README.md) |
| `03_Perhitungan_Manual/` | Workbook Excel berumus aktif (8 tab), panduan langkah demi langkah, dan data sintetis | [`Panduan_Perhitungan_Manual.md`](03_Perhitungan_Manual/Panduan_Perhitungan_Manual.md) · [`Perhitungan_Manual_Skripsi.xlsx`](03_Perhitungan_Manual/Perhitungan_Manual_Skripsi.xlsx) |

## Ringkasan Hasil Evaluasi (Rerata 7 Periode Uji)

Evaluasi dilakukan secara kronologis (*nested expanding-window walk-forward*) pada 7 periode uji (`2023-H1` s.d. `2026 Jan–Jul`, total 19.893 bar uji) dari 36.649 sampel bersama XAUUSD H1 *server* MetaQuotes-Demo.

### 1. Ambang $0{,}5\sigma_{t,24}$ (Menjawab RM 1 & RM 2)

| Model | K1 (Harga) | K2 (+ Teknikal) | K3 (+ Makro) | $\Delta$ K2−K1 (Periode naik) | $\Delta$ K3−K2 (Periode naik) |
|---|---:|---:|---:|---:|---:|
| Regresi Logistik Multinomial | 0,392154 | 0,392243 | 0,391609 | +0,000089 (4/7) | −0,000634 (3/7) |
| XGBoost | 0,393499 | 0,392416 | 0,392895 | −0,001083 (4/7) | +0,000479 (3/7) |
| Pembanding kelas mayoritas (selalu HOLD) | 0,216652 | — | — | — | — |

### 2. Temuan Kunci Sensitivitas Ambang ($0{,}25\sigma_{t,24}$ dan $1{,}0\sigma_{t,24}$)

| Ambang | Model | Selisih | Rerata $\Delta$ *Macro-F1* | Periode naik |
|---|---|---|---:|---:|
| $0{,}25\sigma_{t,24}$ (sempit) | Regresi Logistik Multinomial | K2 − K1 (teknikal) | **+0,003965** | **7/7** |
| $0{,}25\sigma_{t,24}$ (sempit) | XGBoost | K2 − K1 (teknikal) | −0,004523 | 1/7 |
| $1{,}0\sigma_{t,24}$ (lebar / lonjakan tajam) | XGBoost | K3 − K2 (makro) | **+0,009021** | **7/7** |
| $1{,}0\sigma_{t,24}$ (lebar / lonjakan tajam) | Regresi Logistik Multinomial | K3 − K2 (makro) | −0,002286 | 2/7 |

Pada ambang $0{,}5\sigma_{t,24}$, kedua model melampaui acuan kelas terbanyak (HOLD), tetapi penambahan fitur teknikal maupun makroekonomi hanya menggeser *macro-F1* di bawah 0,002 dan tidak konsisten antarperiode (termasuk saat *hyperparameter* dikunci ke K1). Pengaruh konsisten pada seluruh 7 periode uji baru muncul pada pengujian sensitivitas ambang: fitur teknikal membantu Regresi Logistik pada ambang sempit $0{,}25\sigma_{t,24}$, sedangkan fitur makroekonomi memberi kenaikan tertinggi pada XGBoost saat menyaring lonjakan tajam $1{,}0\sigma_{t,24}$. Rincian lengkap tersedia pada [`02_Koding/hasil/README.md`](02_Koding/hasil/README.md).

## Cara Menjalankan Ulang Notebook

Seluruh keluaran sel pada [`02_Koding/notebooks/`](02_Koding/notebooks/01_audit_harga_dan_gap.ipynb) telah tersimpan sehingga kode, tabel, dan angka hasil dapat dibaca langsung di GitHub tanpa perlu dijalankan ulang. Untuk menjalankan ulang secara lokal:

```bash
cd 02_Koding
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Jalankan notebook secara berurutan dari `01_audit_harga_dan_gap.ipynb` hingga `07_evaluasi_hasil.ipynb` (Notebook `06` memerlukan sekitar 16–20 menit untuk seluruh periode dan ambang; di macOS, `xgboost` memerlukan `libomp`).

## Catatan Data

Folder `02_Koding/data/` memuat data harga XAUUSD H1 dan kalender ekonomi yang diekspor secara baca-saja dari MetaTrader 5 (*server* MetaQuotes-Demo) untuk keterulangan lokal dalam rangka bimbingan dan Penilaian Kemajuan 2 (P2).
