## Laporan Praktikum Robotika

Tiga project simulasi robot **E-puck** menggunakan **Webots R2025a** dan bahasa **C**.

## Identitas

| | |
|---|---|
| Nama | DAHANA SETYA SADEWA |
| NIM | 24080960054 |
| Kelas | TIF 5D |
| Mata Kuliah | Robotika |
| Dosen | Solichudin, M.T. |
| Kampus | UIN Walisongo Semarang |

## Daftar Project

| No | Project | Metode | Folder | Laporan |
|---|---|---|---|---|
| 1 | Obstacle Avoidance | State machine, 3 sensor jarak, GPS | [Buka](Project-1_Obstacle_Avoidance/) | [PDF](Project-1_Obstacle_Avoidance/Laporan_Project1.pdf) |
| 2 | Line Follower Non PID | Logika if/else, 3 sensor garis | [Buka](Project-2_Line_Follower_Non_PID/) | [PDF](Project-2_Line_Follower_Non_PID/Laporan_Project2.pdf) |
| 3 | Line Follower PID | Kendali PID, 8 sensor garis | [Buka](Project-3_Line_Follower_PID/) | [PDF](Project-3_Line_Follower_PID/Laporan_Project3.pdf) |

## Isi Setiap Folder

| File / Folder | Keterangan |
|---|---|
| `README.md` | Laporan: flowchart, analisis, dan kode program |
| `Laporan_ProjectN.pdf` | Laporan dalam bentuk PDF |
| `flowchart.png` | Diagram alir algoritma |
| `controllers/` | Kode program dan Makefile |
| `worlds/` | World Webots |
| `hasil/` | Grafik hasil pengujian |

## Cara Menjalankan

1. Pasang Webots R2025a.
2. Unduh repository ini (**Code > Download ZIP**), lalu ekstrak.
3. Buka file `.wbt` di folder `worlds` pada project yang dipilih.
4. Buka file `.c` controller, lalu klik **Build**.
5. Jalankan simulasi.

## Ringkasan Hasil Pengujian

| Project | Hasil |
|---|---|
| 1 | Mencapai area tujuan dalam 26,1 detik tanpa tabrakan |
| 2 | Tidak kehilangan garis selama 120 detik, simpangan maksimum 4,5 mm |
| 3 | P, PD, dan PID mencapai FINISH dalam sekitar 76 detik |

Catatan keterbatasan tiap program dijelaskan pada bagian analisis di masing-masing laporan.
