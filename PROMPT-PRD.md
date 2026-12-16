# Template prompt untuk membuat PRD.md

Salin semua teks di dalam kotak, isi bagian [ ... ] di "Tentang aplikasi" sampai "Referensi tampilan", lalu tempel ke Claude chat.
Hasilnya simpan sebagai PRD.md di folder proyek, lalu jalankan /blueprint di Claude Code.
Bagian yang tidak kamu tahu boleh dikosongkan; Claude akan menanyakannya.

```
Buatkan PRD.md untuk web app saya. PRD ini akan dibaca skill /blueprint di Claude Code, jadi ikuti template di bagian "Template PRD.md" persis.

## Tentang aplikasi
- Nama aplikasi: [isi]
- Jenis aplikasi: [contoh: toko online kecil, aplikasi pencatatan, sistem booking]
- Masalah yang mau diselesaikan: [1–2 kalimat]
- Dipakai oleh: [contoh: saya sebagai pemilik toko, 3 karyawan, dan pelanggan umum]

## Stack (jangan diubah)
Next.js (App Router), Supabase (database, login, storage), deploy ke Vercel.

## Layanan pihak ketiga
[Tidak ada / sebutkan: nama layanan, dipakai untuk apa, mode/paket. Contoh: Midtrans (Sandbox saat pengembangan, Production saat deploy) untuk pembayaran]

## Peran dan fitur
[Kalau aplikasi tidak butuh login, tulis "Tanpa login" lalu daftar fiturnya saja.]

[Nama peran 1, contoh: Pemilik] (cara mendapat peran: [contoh: ditetapkan sekali saat setup]):
- [fitur]
- [fitur]

[Nama peran 2, contoh: Karyawan] (cara mendapat peran: [contoh: ditetapkan oleh Pemilik]):
- [fitur]
- [fitur]

## Data yang dicatat
[Bahasa awam saja. Contoh: produk (nama, harga, stok), order (tanggal, produk, jumlah, siapa yang input)]

## Alur status
[Tidak ada / sebutkan. Contoh: order: baru → dibayar → dikirim → selesai, atau dibatalkan]

## Aturan isian dan angka
[Contoh: harga lebih dari 0, nama produk wajib diisi, total order dihitung sistem dari harga di database]

## File atau foto
[Tidak ada / sebutkan. Contoh: foto produk, maksimal 2 MB, hanya JPG/PNG]

## Yang TIDAK boleh terjadi
- [contoh: karyawan mengubah harga]
- [contoh: karyawan melihat omzet]

## Data yang boleh dilihat publik (tanpa login)
[Tidak ada / sebutkan]

## Di luar lingkup
[Fitur yang sengaja tidak dibuat sekarang, atau "belum tahu"]

## Referensi tampilan
[link, "ada di folder design/", atau arahan singkat: utamakan HP/desktop, warna utama, dll.]

---

Aturan saat menulis PRD:
1. Sebelum menulis, tanyakan hal yang belum jelas, maksimal 5 pertanyaan. Tiap pertanyaan punya pilihan, yang disarankan di urutan pertama dengan label "(Rekomendasi)" dan alasan singkat. Jangan menebak.
2. Ikuti "Template PRD.md" persis: urutan dan judul bagian tidak diubah.
3. Semua teks [ ... ] di template diganti isi atau dihapus. Catatan seperti "hapus bila tidak ada" dijalankan, lalu catatannya ikut dihapus. Tidak boleh ada [ ... ] yang tersisa di hasil.
4. Pecah fitur jadi modul berurutan (00, 01, 02, ...). Modul 00 selalu "Setup proyek". Modul login dan peran hanya ada bila aplikasi butuh login, dan ditaruh sebelum modul yang memakainya (biasanya 01). Modul terakhir selalu deploy. Salin blok "Modul [NN] – [Nama fitur]" untuk setiap modul fitur. Tiap modul cukup kecil untuk dikerjakan dalam satu sesi.
5. Setiap poin "Yang TIDAK boleh terjadi" masuk ke tabel edge case di bagian 5 (lengkap dengan cara mengujinya) dan ke kriteria selesai modul yang relevan.
6. Bahasa Indonesia yang jelas untuk orang awam. Tanpa kode.
7. Keluarkan hasil akhir sebagai satu berkas PRD.md.

Template PRD.md:

# PRD – [Nama aplikasi]

## 1. Ringkasan

[Nama aplikasi] adalah [jenis aplikasi] untuk [siapa]. [2–3 kalimat alur utama dari sudut pandang pengguna, dari awal sampai tujuan tercapai.]

**Masalah yang diselesaikan:** [kondisi sekarang yang merepotkan, lalu apa yang dibuat otomatis atau rapi oleh aplikasi ini.]

**Dipakai oleh:** [contoh: satu pemilik, beberapa karyawan, dan pelanggan umum.]

**Stack (tidak diubah):** Next.js (App Router), Supabase (database, login, storage), deploy ke Vercel.

**Layanan pihak ketiga:** [hapus bagian ini bila tidak ada]
- **[Nama layanan] ([mode/paket]):** [dipakai untuk apa]. [Batasan penting: kuota, ada/tidaknya sandbox, biaya.]
- **[Nama layanan] ([mode/paket]):** [dipakai untuk apa]. [Batasan penting.]

[Catatan akun: contoh "Setiap peserta kelas memakai akun miliknya sendiri."]

## 2. Pengguna dan peran

[Bila aplikasi tanpa login, tulis "Tanpa login. Semua pengunjung punya akses yang sama." lalu lewati tabel.]

| Peran | Siapa | Cara mendapat peran |
|---|---|---|
| **[Pengunjung]** | [Siapa saja tanpa login] | – |
| **[Peran 1]** | [siapa] | [contoh: otomatis saat mendaftar] |
| **[Peran 2]** | [siapa] | [contoh: hanya Peran 3 yang bisa menetapkan] |
| **[Peran 3]** | [siapa] | [contoh: ditetapkan sekali saat setup, tidak bisa didapat lewat aplikasi] |

**Yang bisa dilakukan tiap peran:**

- **[Pengunjung]:** [aksi].
- **[Peran 1]:** [aksi].
- **[Peran 2]:** [aksi]. [Peran 2] **tidak** bisa [batasan penting].
- **[Peran 3]:** semua yang bisa dilakukan [Peran 2], ditambah [aksi].

## 3. Data

Bahasa awam. "Disalin" berarti nilainya dicatat ulang saat [transaksi] dibuat, supaya data lama tidak ikut berubah ketika data aslinya diubah.

- **[Data 1]:** [kolom], [kolom], [kolom].
- **[Data 2]** ([catatan khusus, contoh: hanya satu baris]): [kolom], [kolom].
- **[Data 3]:** [kolom], [kolom (disalin)], [kolom].
- **[Data dengan file/foto]:** [kolom]. File disimpan di bucket Supabase Storage bernama `[nama-bucket]`, dan di data hanya dicatat lokasi file-nya. [hapus bila tidak ada file]
- **[Catatan/log]:** [apa yang dicatat dan untuk apa]. [hapus bila tidak perlu]

**Status [nama data utama]:** [hapus bila tidak ada alur status]
1. **[Status 1]:** [artinya].
2. **[Status 2]:** [artinya].
3. **[Status 3]:** [artinya].
4. **[Status gagal/batal]:** [artinya].

[Aturan perpindahan status, contoh: "Status hanya boleh bergerak maju, tidak boleh mundur."]

## 4. Modul

### Modul 00 – Setup proyek
Isi mengikuti skill /blueprint.

---

### Modul 01 – Login dan peran

[Hapus modul ini bila aplikasi tanpa login, lalu Modul 01 langsung fitur pertama.]

**Tujuan:** pengguna bisa mendaftar dan masuk, dan setiap orang hanya bisa membuka halaman yang sesuai perannya.

**Alur pengguna:**
1. [Cara mendaftar dan peran awal yang didapat.]
2. [Cara masuk dan keluar.]
3. [Cara peran tertinggi ditetapkan.]
4. [Cara peran lain diberikan atau dicabut.]
5. [Area/halaman yang dibatasi per peran.]

**Data yang disentuh:** [data].

**Aturan akses:**
- [Peran]: [boleh apa, **tidak** boleh apa].
- [Peran]: [boleh apa, **tidak** boleh apa].

**Kriteria selesai:**
- [ ] [Hal yang bisa dicek dengan mengklik aplikasinya.]
- [ ] [Peran yang tidak berhak membuka halaman terbatas ditolak.]
- [ ] [Pengguna yang mencoba menaikkan perannya sendiri lewat DevTools gagal.]

---

### Modul [NN] – [Nama fitur]

[Salin blok ini untuk setiap modul fitur. Satu modul cukup kecil untuk satu sesi kerja.]

**Tujuan:** [satu kalimat: siapa bisa melakukan apa.]

**Alur pengguna:** [atau "Alur sistem" bila prosesnya berjalan tanpa pengguna, contoh webhook]
1. [Langkah.]
2. [Langkah.]
3. [Langkah, termasuk apa yang terjadi bila gagal atau kosong.]

**Data yang disentuh:** [data] ([dibaca / ditulis / disalin]).

**Aturan akses:**
- [Peran]: [boleh apa].
- [Peran]: **tidak** bisa [apa].

**Validasi (dicek di server):** [aturan isian, contoh: harga lebih dari 0, nama wajib diisi.] [hapus bila tidak ada input]

**Catatan [khusus]:** [contoh: hemat kuota API, cara menguji webhook di lokal, aturan bucket.] [hapus bila tidak perlu]

**Kriteria selesai:**
- [ ] [Alur utama berhasil dan hasilnya terlihat.]
- [ ] [Input tidak valid ditolak dengan pesan yang jelas.]
- [ ] [Peran yang tidak berhak ditolak, termasuk lewat DevTools.]
- [ ] [Saat layanan luar gagal, muncul pesan ramah, bukan halaman error.]

---

### Modul [NN] – Deploy

**Tujuan:** aplikasi berjalan di Vercel dan [alur utama] berfungsi di internet.

**Langkah:**
1. Hubungkan proyek ke Vercel dan isi semua kunci di pengaturan Environment Variables Vercel:
   - alamat dan kunci Supabase
   - [kunci layanan pihak ketiga]

   Hanya [kunci publik yang boleh] yang boleh terbaca di browser.
2. [Ganti kunci layanan pihak ketiga dari Sandbox ke Production, hanya di Vercel. Kunci di komputer sendiri tetap Sandbox.] [hapus bila tidak ada layanan dengan mode Sandbox]
3. [Ubah alamat callback/webhook layanan luar ke alamat produksi.] [hapus bila tidak ada]
4. Atur alamat situs produksi di pengaturan login Supabase.
5. Lakukan uji ujung ke ujung di alamat produksi.
6. [Lakukan satu transaksi asli bernominal kecil di alamat produksi.] [hapus bila tidak ada pembayaran/transaksi]

**Kriteria selesai:**
- [ ] Alamat Vercel bisa dibuka, dan [halaman publik] tampil tanpa login.
- [ ] Alur lengkap berjalan di alamat produksi: [langkah 1, langkah 2, ..., hasil akhir].
- [ ] Mencari [nama kunci rahasia] di kode sumber halaman (View Source dan DevTools) tidak menemukan apa-apa.
- [ ] Semua edge case di bagian 5 sudah diuji di alamat produksi dan lolos.
- [ ] [Satu transaksi asli bernominal kecil sampai status akhir, dan statusnya berubah lewat notifikasi resmi layanan.] [hapus bila tidak ada pembayaran/transaksi]

## 5. Keamanan dan edge case wajib

### Aturan keamanan umum

1. **RLS aktif di semua tabel**, dengan policy terpisah untuk setiap aksi (lihat, tambah, ubah, hapus) dan setiap peran:
   - **[Data 1]:**
     - lihat: [siapa]
     - tambah/ubah: [siapa]
     - hapus: [siapa / tidak ada]
   - **[Data 2]:**
     - lihat: [siapa]
     - ubah: [siapa]
   - **[Data milik pribadi]:** semua aksi hanya untuk pemiliknya.
2. **Hak akses dan validasi input dicek di server.** Menyembunyikan tombol di tampilan bukan pengaman. Setiap aksi ([aksi penting]) memeriksa ulang siapa penggunanya, apa perannya, dan apakah datanya valid.
3. **[Angka penting] selalu dihitung di server.** [Contoh: harga diambil dari database.] Angka apa pun yang dikirim dari browser diabaikan. [hapus bila tidak ada perhitungan uang/angka]
4. **Kunci rahasia tidak pernah ada di sisi browser.** [Daftar kunci rahasia] hanya dipakai di server dan disimpan di environment variables. Yang boleh terbaca di browser hanya [daftar kunci publik].
5. **[Aturan khusus layanan luar].** [Contoh: status lunas hanya dari notifikasi resmi yang tanda tangannya sah.] [hapus bila tidak ada]
6. **[Aturan file/bucket].** [Siapa boleh baca, siapa boleh unggah/hapus, batas jenis dan ukuran file.] [hapus bila tidak ada file]

### Edge case wajib diuji

Setiap poin "Yang TIDAK boleh terjadi" dijadikan uji coba. Semuanya harus lolos sebelum Modul [NN – Deploy] dinyatakan selesai.

| # | Yang TIDAK boleh terjadi | Cara menguji |
|---|---|---|
| 1 | [Hal yang tidak boleh terjadi] | [Langkah menguji]. Hasilnya harus ditolak. |
| 2 | [Pengguna melihat data milik orang lain] | [Login sebagai pengguna B, buka data pengguna A.] Hasilnya "tidak ditemukan". |
| 3 | [Pengguna menaikkan perannya sendiri] | [Ubah kolom peran lewat DevTools.] Hasilnya harus ditolak. |
| 4 | [Kunci rahasia bocor ke browser] | [Cari di DevTools (Sources, Network) dan View Source.] Hasilnya tidak ditemukan. |
| 5 | [Aplikasi error kosong saat layanan luar mati] | [Isi kunci yang salah di environment.] Aplikasi menampilkan pesan ramah. |

## 6. Di luar lingkup

Fitur berikut sengaja tidak dibuat sekarang:

- **[Fitur]** [alasan singkat bila perlu].
- **[Fitur]**. [Pengganti sementara, contoh: "Untuk sekarang cukup ..."]
- [Fitur].

## 7. Referensi tampilan

[Bila sudah ada desain: "Ada di folder `design/`" atau tautan.]

[Bila belum ada desain:] Belum ada desain khusus. Arahan umumnya:

- **[Prioritas layar, contoh: utamakan tampilan HP]**, karena [alasan].
- **[Gaya umum]:** [warna latar, warna utama, ukuran foto, format angka/mata uang].
- **[Aturan visual khusus, contoh: label status berwarna]:**
  - [warna]: [status]
  - [warna]: [status]
- [Tampilan area admin/khusus, contoh: dasbor sederhana dengan menu samping.]

Bila nanti ada desain, simpan di folder `design/` dan perbarui bagian ini.
```

---

## Contoh isian (aplikasi contoh kelas: KaosKita)

Bagian "Tentang aplikasi" sampai "Referensi tampilan" yang sudah diisi. Aturan dan Template PRD.md di bawahnya tetap disalin dari kotak di atas.

```
Buatkan PRD.md untuk web app saya. PRD ini akan dibaca skill /blueprint di Claude Code, jadi ikuti template di bagian "Template PRD.md" persis.

## Tentang aplikasi
- Nama aplikasi: KaosKita
- Jenis aplikasi: toko online untuk satu penjual kaos/merchandise
- Masalah yang mau diselesaikan: pesanan masih lewat chat, jadi ongkir dihitung manual, bukti transfer dicek satu per satu, dan pesanan dicatat di buku.
- Dipakai oleh: saya sebagai pemilik toko, beberapa staf yang memproses pesanan, dan pembeli umum.

## Stack (jangan diubah)
Next.js (App Router), Supabase (database, login, storage), deploy ke Vercel.

## Layanan pihak ketiga
- Midtrans (Sandbox saat pengembangan, Production saat deploy): pembayaran lewat popup Snap (VA bank, QRIS, e-wallet, kartu).
- RajaOngkir oleh Komerce (paket Starter, gratis): cari alamat tujuan dan cek ongkir. Kuota 100 cek per hari, tidak ada sandbox.
Setiap peserta kelas memakai akun Midtrans (Sandbox dan Production) dan RajaOngkir miliknya sendiri.

## Peran dan fitur
Pengunjung (tanpa login):
- Lihat katalog dan detail produk

Pembeli (cara mendapat peran: otomatis saat mendaftar):
- Kelola keranjang dan alamat pengiriman
- Checkout dengan ongkir otomatis, bayar lewat Midtrans
- Lihat riwayat, status, dan resi pesanan miliknya sendiri

Staf (cara mendapat peran: hanya Pemilik yang bisa menjadikan akun sebagai Staf):
- Lihat semua pesanan, ubah status (diproses, dikirim, selesai), isi nomor resi

Pemilik (cara mendapat peran: ditetapkan sekali saat setup, tidak bisa didapat lewat aplikasi):
- Semua yang bisa dilakukan Staf
- Kelola produk (harga, stok, foto) dan pengaturan toko (alamat asal, daftar kurir)
- Lihat ringkasan omzet
- Jadikan akun sebagai Staf atau cabut status Staf-nya

## Data yang dicatat
Profil pengguna (nama, nomor HP, peran), pengaturan toko (alamat asal, kurir), produk (nama, deskripsi, harga, berat, stok, foto, aktif/nonaktif), alamat pembeli, isi keranjang, pesanan (alamat dan harga disalin saat pesanan dibuat, kurir, ongkir, total, status, resi, batas waktu bayar), item pesanan, catatan notifikasi dari Midtrans.

## Alur status
Pesanan: menunggu pembayaran → dibayar → diproses → dikirim → selesai. Bisa juga kedaluwarsa/dibatalkan, atau perlu refund (sudah lunas tapi stok habis, ditangani manual oleh Pemilik). Status hanya boleh maju.

## Aturan isian dan angka
Harga lebih dari 0, berat minimal 1 gram, stok tidak minus, jumlah di keranjang tidak melebihi stok. Harga, ongkir, dan total dihitung di server; angka dari browser diabaikan. Status Dibayar hanya dari notifikasi resmi Midtrans.

## File atau foto
Satu foto per produk, dikompres di browser (WebP, di bawah 300 KB) sebelum diunggah, maksimal 500 KB di bucket. Hanya Pemilik yang boleh mengunggah dan menghapus.

## Yang TIDAK boleh terjadi
- Pembeli mengubah harga, ongkir, atau total pesanan
- Pesanan menjadi Dibayar tanpa pembayaran sungguhan
- Stok berkurang dua kali untuk satu pesanan, atau menjadi minus
- Pembeli melihat pesanan, alamat, atau keranjang orang lain
- Pembeli memberi dirinya peran Staf atau Pemilik
- Staf mengubah produk, melihat omzet, atau mengelola staf lain
- Status pesanan mundur, atau pesanan yang belum dibayar diproses
- Kunci rahasia Midtrans atau RajaOngkir bocor ke browser
- Aplikasi error kosong saat RajaOngkir habis kuota

## Data yang boleh dilihat publik (tanpa login)
Katalog dan detail produk yang aktif, termasuk fotonya.

## Di luar lingkup
Banyak penjual (marketplace), varian ukuran/warna, banyak foto per produk, lacak resi otomatis, refund otomatis, checkout tanpa login, voucher/diskon, notifikasi email/WA, ulasan.

## Referensi tampilan
Belum ada desain. Utamakan tampilan HP, gaya bersih, harga format Rupiah (Rp89.000), label status berwarna. Area toko boleh dasbor sederhana dengan menu samping.

---

(Aturan saat menulis PRD dan Template PRD.md sama seperti kotak di atas.)
```
