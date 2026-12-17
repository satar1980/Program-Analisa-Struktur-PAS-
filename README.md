# PAS: Program Analisa Struktur

Aplikasi desktop ringan untuk **pemodelan dan analisis struktur rangka 3D**
(portal, balok, kuda-kuda, rangka batang/jembatan) dengan **metode kekakuan
(matrix stiffness)**. Ditulis dalam C dengan antarmuka GTK3 dan gambar Cairo.

Antarmukanya mengikuti alur kerja program analisis struktur yang umum: gambar
geometri, definisikan, tugaskan (assign), jalankan, lalu baca hasil.

## Fitur

### Pemodelan
- Gambar joint dan frame langsung di kanvas (tampilan XY, XZ, YZ, dan 3D orbit).
- Snap ke grid, pilih dengan klik atau kotak (box select), geser joint dengan drag.
- Tumpuan (bebas, sendi, rol, jepit, dsb.) dan **release** ujung frame.
- Generator geometri: **kuda-kuda atap** dan **jembatan rangka**; penomoran
  ulang joint dan geser joint terpilih.

### Section dan material (per member)
- Setiap member punya section sendiri, dan setiap section merujuk satu material
  (member → section → material).
- Tipe penampang: **persegi, balok T, profil I/WF, kanal C, box, pipa**.
- Katalog profil baja siap pakai (IWF, UNP).
- Properti (A, Iy, Iz, J) dihitung otomatis dari dimensi.
- Material bebas diisi: f'c, fy, E, ν, G, berat jenis. E dan G dapat dibiarkan
  otomatis (E = 15100·√f'c bila f'c > 0; G = E / 2(1+ν)).

### Pembebanan (sistem link penuh)
- **Load Definitions** (beban frame: titik, trapesium, merata) dan **Joint
  Definitions** (gaya dan momen joint) dibuat sekali, lalu di-*assign* ke
  banyak elemen atau joint.
- Nilai hanya tersimpan di satu tempat: mengubah definisi langsung mengubah
  semua beban yang memakainya.
- Load case dan kombinasi beban dengan faktor, serta berat sendiri otomatis
  dari section dan material tiap member.

### Hasil
- Diagram **momen**, **geser**, **normal/aksial**, dan **deformasi**.
- Tabel reaksi tumpuan, perpindahan joint, dan gaya ujung elemen, lengkap
  dengan pemeriksaan kesetimbangan (ΣR + Σbeban).
- Peringatan bila struktur hampir tidak stabil.
- Ekspor laporan **PDF**.

### Satuan
- Satuan tampilan dan input dapat dipilih: gaya **kg / N / kN / tf** dan panjang
  **mm / cm / m**. Perhitungan internal tetap kg–cm.
- Konversi sudah berlaku di tabel Material, Joint, dan grafik. Tabel lain
  sedang dimigrasikan (lihat Status).

### Berkas model
- Format teks `FEM3D` yang mudah dibaca dan dibandingkan (diff).
- Penulisan angka tidak bergantung pada locale (selalu titik desimal).
- Berkas versi lama tetap dapat dibuka; section dan material default dibuat
  otomatis.

## Install Dependensi

Dependensi: GCC, GTK+ 3 (dengan Cairo), dan pkg-config.

```bash
# Debian/Ubuntu
sudo apt install build-essential libgtk-3-dev pkg-config


```

Berkas sumber:

| Berkas | Isi |
|---|---|
| `main.c` | Antarmuka, tabel, gambar, berkas I/O (Part 1 dan Part 2) |
| `pas.h` | Deklarasi bersama |
| `fem3d_analizer_lib.c` | Pustaka solver/analisis (di-`#include` dari `main.c`) |
| `fem3d_lib.c` | Pustaka bantu pemodelan (di-`#include` dari `main.c`) |

## Pintasan keyboard

| Tombol | Fungsi |
|---|---|
| `Q` `N` `E` `T` `X` | Select, Joint, Frame, Restraint, Delete |
| `F` | Fit ke layar |
| `V` / `3` | Ganti bidang / tampilan 3D |
| `L` | Tampilkan atau sembunyikan beban |
| `M` `A` `D` | Mode momen, aksial, tampil/sembunyi diagram |
| `+` / `-` | Skala diagram |
| `C` | Ganti kombinasi aktif |
| `R` | Release frame |
| `F2` `F3` `F4` `F6` `F7` `F8` | Tabel, Define, Assign, Cases, Joint Load, Hasil |
| `F5` | **Run** analisis |
| `Ctrl+N/O/S/A` | Baru, Buka, Simpan, Pilih semua |

## Alur kerja singkat

1. Gambar joint dan frame, lalu pasang tumpuan.
2. Atur material (tab *Material Defs*) dan section (tab *Section Defs*), lalu
   tugaskan section ke member.
3. Buat definisi beban (*Define → Load Definitions*, tab *Joint Defs*), lalu
   *Assign* ke elemen atau joint.
4. Atur *Cases/Combos* dan pilih kombinasi aktif.
5. Tekan **F5**, lalu lihat diagram dan tabel hasil. Ekspor ke PDF bila perlu.

## Status dan rencana

- [x] Analisis frame 3D, beban full-link, section dan material per member
- [x] Diagram gaya dalam, tabel hasil, ekspor PDF
- [x] Pemilihan satuan (inti, tabel Material, grafik)
- [ ] Satuan pada tabel hasil, Load Defs, Frame Loads, dan teks PDF
- [ ] Penyimpanan pilihan satuan di berkas model
- [ ] Desain tulangan beton (memakai f'c/fy dari material section)

> **Catatan:** hasil analisis harus diverifikasi oleh insinyur yang
> berkompeten. Program ini belum divalidasi untuk keperluan perancangan
> struktur yang sesungguhnya. Bandingkan dengan perhitungan manual atau
> perangkat lunak lain sebelum dipakai untuk pekerjaan nyata.

## Lisensi

Tentukan lisensi (mis. MIT / GPL-3.0) dan tambahkan berkas `LICENSE`.
