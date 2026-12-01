# UAS Data Wrangling – DBD Jawa Timur 2022–2024

## Struktur folder

```
docs/                     Template proposal
notebooks/
  Tahap1-5_DBD_Jatim.ipynb        Notebook tunggal (L0–L9), sumber utama
  Bab2_Pembersihan_Profiling_DBD_Jatim_fixed.ipynb   Versi lama, disimpan sebagai riwayat
data/
  raw/                    Sumber asli, jangan diedit
    bab2_input/           9 file yang dibaca notebook (harus datar, jangan tambah file lain)
    bps_penduduk/         3 file Population BPS 2022–2024 (sumber file processed/02)
    bps_penyakit/         3 file kasus penyakit/DBD BPS 2022–2024 (sumber file processed/03)
  interim/                I1–I5 (clean data, cuaca bulanan, log keputusan, parameter skala)
  processed/              T01–T17 + manifest.json
reports/                  Profil sumber, audit, hash raw, gambar, VIF, sensitivitas, ringkasan model
```

## Menjalankan

Buka `notebooks/Tahap1-5_DBD_Jatim.ipynb` dengan folder kerja kernel di `notebooks/`, lalu
Kernel > Restart & Run All. Path default relatif (`../data/raw`, `../data/interim`, `../data/processed`,
`../reports`) dan bisa ditimpa lewat variabel lingkungan `RAW_DIR`, `INTERIM_DIR`, `PROCESSED_DIR`,
`REPORTS_DIR`. Tidak ada blok identitas di notebook: nama, NIM, kelas, dan kelompok hanya ditulis di
laporan PDF dan slide (kontrak §7 L0).

Setelah notebook selesai, jalankan dari akar project:

```
python scripts/validasi_dan_paket.py            # gerbang G1–G11 + re-run nyata + manifest
python scripts/validasi_dan_paket.py --cepat    # tanpa re-run (hanya gerbang)
```

Re-run nyata menjalankan notebook dari `data/raw/` ke folder sementara lalu membandingkan T07 dengan
hasil di `data/processed/`. Satu pengecualian: `04_indeks_iklim_enso_iod_bulanan.csv` disalin sebagai
masukan karena berkas mentah NOAA (R7) tidak tersedia.

## Isi notebook tunggal

| Bagian | Tahap | Keluaran |
|---|---|---|
| 0 | L0 konfigurasi | satu sel parameter (`SEED = 42`, `TAHUN`, path) |
| 1 | L0–L2 ingestion & profiling | `reports/hash_raw.csv`, `profil_sumber.csv`, `audit_mentah.csv` |
| 2 | L3–L6 cleansing, integrasi, outlier, skala | T01–T09, I1–I5 |
| 3 | L7 fitur, korelasi, seleksi | T10, T11, heatmap, VIF, uji sensitivitas |
| 4 | L8 klasifikasi & clustering | T12–T14, `N4_prediksi_oof.csv` |
| 5 | L9 konsolidasi | T15, T16, T17, T09 final |

Notebook `.ipynb` dibangun dari `scripts/build_notebooks.py`, sehingga isinya bisa ditinjau sebagai teks
biasa dan dibangun ulang dengan `python scripts/build_notebooks.py tunggal`.

## Gerbang yang belum lulus

`G9` (identitas di laporan/slide) dan `G11` (rekomendasi berbukti) berstatus `TIDAK_TERUKUR` selama
laporan PDF dan slide belum ada; `G10` (arsip) menunggu keduanya karena nama arsip memakai nomor
kelompok dan NIM. Semua angka yang dibutuhkan laporan sudah tersedia di T16 dan T17.

## Catatan

- Nama wilayah di file BPS dibiarkan apa adanya, termasuk salah ketik "Kota Madinah"; koreksi nama
  dilakukan di kode dan dicatat di T08.
- `reports/eksplorasi/` tidak dihasilkan notebook mana pun di sini; jika terhapus tidak bisa dibuat ulang.
- Fitur redundan (cukup satu per pasangan di tabel model): persen_kelola ~ persen_penanganan (rho 0,955);
  hujan_total ~ bulan_hujan_lebat ~ hujan_okt_des (rho 0,88); rh_mean ~ hari_hujan (0,85).
- `persen_tpa_open_dumping` bernilai 0 di seluruh wilayah pada 2022, sehingga z-score dalam-tahunnya
  tidak terdefinisi dan diisi 0 di T15 (jumlahnya dicetak di notebook).
