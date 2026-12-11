# Gizmo Assembly Line Simulation (JaamSim)

Simulasi lini perakitan gizmo berbasis kejadian diskret menggunakan [JaamSim](https://jaamsim.com/). Model ini dipakai untuk mengukur throughput lini produksi enam stasiun yang punya kerusakan acak, jam istirahat, dan satu operator yang dipakai bersama oleh dua mesin. Dari model dasar, dijalankan 128 skenario kombinasi kapasitas buffer, jumlah operator, dan aturan pemilihan operator untuk melihat konfigurasi mana yang paling menguntungkan.

## Gambaran Model

Gizmo masuk lewat generator, melewati enam stasiun secara berurutan, lalu keluar di sink `Finished`. Setiap stasiun punya rak (buffer) di depannya.

| Stasiun | Jenis | Waktu proses | Rata-rata antar kerusakan (TTF) | Lama perbaikan (TTR) |
|---|---|---|---|---|
| Station1 | Manual | 38 sampai 42 s, ditambah waktu tetap dan tambahan berkala | 36 menit | 3 sampai 5 menit |
| Station2 | Manual | 36 sampai 40 s | 4,5 menit | 0,4 sampai 0,6 menit |
| Station3 | Manual | 36 sampai 40 s | 27 menit | 2 sampai 4 menit |
| Machine4 | Mesin (load 10 s, proses 35 s, unload 5 s) | tetap | 6,3 menit | 0,5 sampai 1,5 menit |
| Machine5 | Mesin | tetap | 12,6 menit | 1 sampai 3 menit |
| Station6 | Manual | 38 sampai 42 s | tanpa kerusakan | tanpa kerusakan |

Hal lain yang dimodelkan:

- Waktu antar kerusakan berdistribusi eksponensial, lama perbaikan berdistribusi uniform.
- Istirahat makan 30 menit di tengah shift (jam ke-4 sampai 4,5) lewat `LunchSchedule` dan `WorkTime`.
- `Operator45` melayani Machine4 dan Machine5 (load dan unload), dengan `OperatorRule` sebagai aturan pemilihan mesin yang dilayani lebih dulu.
- Ukuran buffer tiap rak dibatasi lewat `ExpressionThreshold` (`Space2` sampai `Space6`).
- Ada grafik isi rak dan pemakaian operator, serta teks statistik tiap stasiun di layar simulasi.

## Pengaturan Simulasi

- Warm-up 2 jam, lalu 120 jam simulasi (5 hari, 15 shift).
- Output utama: throughput per shift (`[Finished].NumberAdded/15`), ditambah persentase waktu Working, Breakdown, Blocked, Idle, dan Stopped untuk tiap stasiun.
- Model dasar memakai 10 replikasi. Eksperimen lanjutan memakai 30 replikasi dengan interval kepercayaan 95%.

## Skenario Eksperimen

Satu `ScenarioNumber` (1 sampai 128) memetakan tujuh parameter lewat objek `Params`:

| Parameter | Pilihan |
|---|---|
| Kapasitas buffer rak 2, 3, 4 | 2 atau 3 |
| Kapasitas buffer rak 5 | 1 atau 2 |
| Kapasitas buffer rak 6 | 2 atau 3 |
| Jumlah operator Machine4 dan Machine5 (`Ops45`) | 1 atau 2 |
| Aturan operator (`Rule`) | 1 atau 2 |

Skenario 1 adalah baseline (buffer 2, 2, 2, 1, 2 dengan satu operator dan aturan 1). Hasil lengkap 128 skenario ada di `experiments/Hasil_JaamSim_128_skenario.csv`, termasuk selisih throughput terhadap baseline beserta interval kepercayaannya.

### Ringkasan Hasil

| Skenario | Konfigurasi | Throughput rata-rata per shift |
|---|---|---|
| 1 (baseline) | 1 operator, buffer 2, 2, 2, 1, 2 | 376,38 |
| 63, 64, 127, 128 | 2 operator, buffer 3, 3, 3, 2, 2 atau 3 | 399,89 |

Menambah operator untuk Machine4 dan Machine5 plus memperbesar buffer memberi kenaikan sekitar 23,5 gizmo per shift dibanding baseline. Pada baseline, menambah buffer saja hanya menaikkan throughput sekitar 0,5 gizmo per shift.

### Eksperimen Tambahan (`experiments/`)

| File | Tujuan |
|---|---|
| `B_rep30_*.cfg` | Replikasi ulang 30 kali untuk skenario terpilih (1, 59, 89, 93) dan konfigurasi buffer 3, 4, 5, 1, 2 |
| `C_welch.cfg` | Run 48 jam tanpa warm-up untuk menentukan lama warm-up (metode Welch) |
| `D_lunch3.cfg` | Istirahat makan dimajukan ke jam ke-3 |
| `D_ttf_unscaled.cfg` | TTF Machine4 dan Machine5 diubah menjadi 9 dan 18 menit |
| `E_st2mttf_s1.cfg` | Sensitivitas TTF Station2 |
| `E_st45mttr_s1.cfg` | Sensitivitas lama perbaikan Machine4 dan Machine5 |
| `G_buf34512.cfg` | Konfigurasi buffer 3, 4, 5, 1, 2 |
| `H_warm8.cfg` | Warm-up 8 jam |

## Struktur Repositori

```
.
├── model/
│   ├── Gizmo_AssemblyLine.cfg     # model dasar (skenario 1, 10 replikasi)
│   └── Gizmo_Experiment.cfg       # model yang sama dengan 128 skenario
├── experiments/
│   ├── *.cfg                      # konfigurasi eksperimen tambahan
│   └── Hasil_JaamSim_128_skenario.csv
└── screenshots/                   # tangkapan layar tahap pembuatan dan hasil di JaamSim
```

## Cara Menjalankan

1. Pasang [JaamSim](https://jaamsim.com/) (butuh Java).
2. Buka JaamSim, pilih `File > Open`, lalu pilih `model/Gizmo_AssemblyLine.cfg`.
3. Tekan tombol run. Hasil per replikasi dan interval kepercayaan muncul di log output.
4. Untuk menjalankan seluruh skenario, buka `model/Gizmo_Experiment.cfg` (`EndingScenarioNumber` sudah 128).
5. Untuk eksperimen tambahan, buka file di `experiments/` dengan cara yang sama.

Atau lewat command line:

```
java -jar JaamSim.jar model/Gizmo_Experiment.cfg -b
```

## Tangkapan Layar

Folder `screenshots/` berisi proses pembangunan model (awalan `E`) dan hasil serta eksperimen akhir (awalan `F`), misalnya `E22_grafik.png` untuk grafik isi rak dan `F11_run10_selesai.png` untuk hasil run 10 replikasi.

## Teknologi

- JaamSim (simulasi kejadian diskret)
- Konfigurasi `.cfg` dan hasil `.csv`
