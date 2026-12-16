---
name: blueprint
description: Menyiapkan proyek Next.js + Supabase dari PRD.md – memecah PRD jadi modul, membuat RULES.md, PROGRESS.md, CLAUDE.md, dan pengaman .env. Dipanggil sekali di awal proyek dengan /blueprint.
disable-model-invocation: true
---

# /blueprint

Skill ini dijalankan sekali per proyek, sebelum ada kode aplikasi. Tugasnya hanya menyiapkan aturan dan rencana. Jangan menulis kode aplikasi, jangan menjalankan create-next-app, dan jangan memasang library di skill ini. Semua itu dikerjakan di Modul 00.

Pengguna bukan programmer. Jelaskan dengan bahasa sehari-hari dan ringkas, dalam Bahasa Indonesia.

## Langkah 1 – Cek kondisi folder
1. Pastikan `PRD.md` ada di root folder proyek. Kalau tidak ada: berhenti, jelaskan bahwa PRD dibuat dulu di Claude chat memakai template PROMPT-PRD, lalu disimpan sebagai `PRD.md` di folder ini.
2. Kalau `RULES.md` atau `PROGRESS.md` sudah ada: jangan ditimpa. Tanyakan ke pengguna dengan pilihan:
   - Batalkan, proyek ini sudah pernah di-blueprint (Rekomendasi)
   - Buat ulang, berkas lama disimpan sebagai `.bak`
3. Kalau `CLAUDE.md` sudah ada dan belum berisi baris `@RULES.md`: jangan ditimpa. Tambahkan baris `@RULES.md` dan `@PROGRESS.md` di paling atas, lalu beri tahu pengguna.

## Langkah 2 – Baca PRD
Baca `PRD.md` sampai habis. Catat: nama aplikasi, layanan pihak ketiga, daftar peran beserta cara mendapatnya, data yang dicatat (termasuk kolom "disalin" dan file/bucket), alur status, daftar modul beserta isinya (alur, aturan akses, validasi, catatan khusus, kriteria selesai), aturan keamanan dan RLS per data di bagian 5, tabel edge case di bagian 5, bagian Di luar lingkup, dan referensi tampilan.

## Langkah 3 – Tanyakan yang kurang (maksimal 3 pertanyaan)
Tanya hanya hal yang tidak dijawab PRD. Pakai tool pertanyaan (AskUserQuestion) bila tersedia. Setiap pertanyaan punya pilihan, yang disarankan di urutan pertama dengan label "(Rekomendasi)" dan alasan satu kalimat.

Pertanyaan yang biasanya perlu:
- Butuh login atau tidak, bila PRD tidak jelas. Rekomendasi: sesuai fitur di PRD (ada data pribadi atau peran berbeda → login).
- Jumlah peran, bila PRD memakai login tapi perannya tidak jelas. Rekomendasi: 2 peran.
- Ada data yang boleh dilihat tanpa login (hanya bila memakai login)? Rekomendasi: tidak ada.
- Modul yang terlalu besar untuk satu sesi: dipecah dua? Rekomendasi: dipecah.

Jangan menanyakan stack. Stack dikunci: Next.js (App Router), Supabase cloud (supabase.com, disambung lewat MCP), Vitest untuk test, deploy ke Vercel.

## Langkah 4 – Susun daftar modul
Aturan penyusunan:
- Modul 00 selalu "Setup proyek", isinya dari `templates/module-00-setup.md` (tidak perlu dari PRD).
- Modul login dan peran hanya dibuat bila PRD memakai login, dan ditaruh sebelum modul pertama yang memakainya (biasanya 01). Aplikasi tanpa login: tidak ada modul login, dan aturan akses ditulis untuk "semua pengunjung".
- Modul terakhir selalu deploy, isinya dari `templates/module-deploy.md` ditambah hal deploy yang disebut PRD.
- Urutkan supaya tiap modul hanya bergantung pada modul sebelumnya.
- Tiap modul cukup kecil untuk dikerjakan dalam satu sesi Claude Code. Kalau satu modul menyentuh lebih dari 3 tabel atau lebih dari 4 halaman, pecah.
- Setiap baris tabel edge case di PRD bagian 5 (dan setiap poin "Yang TIDAK boleh terjadi") harus masuk sebagai edge case wajib di modul yang relevan, lengkap dengan cara mengujinya. Edge case yang berlaku untuk seluruh aplikasi (misalnya kunci rahasia bocor ke browser) masuk ke modul deploy. Tidak boleh ada yang tercecer.

Tunjukkan daftar modul (nomor, nama, isi satu kalimat) ke pengguna dan minta persetujuan sebelum menulis berkas. Kalau pengguna minta ubah, ubah dulu lalu tunjukkan lagi.

## Langkah 5 – Tulis berkas
Setelah disetujui, buat berkas berikut. Template ada di `${CLAUDE_SKILL_DIR}/templates/`.

1. `docs/modules/00-setup-proyek.md`: salin dari `templates/module-00-setup.md`.
2. `docs/modules/NN-nama-kebab.md` untuk modul 01 sampai sebelum deploy, dari `templates/module.md`. Isi semua bagian dari PRD: tujuan, alur, data, aturan akses (gabungan aturan akses modul dan RLS per data di bagian 5), validasi, catatan khusus, kriteria selesai, dan edge case. Tabel aturan akses memakai nama peran dari PRD, atau satu kolom "Pengunjung" bila tanpa login. Bagian Validasi dan Catatan khusus dihapus bila PRD tidak mengisinya. Jangan menyalin teks `[ ... ]` dari PRD.
3. Berkas modul deploy (`docs/modules/NN-deploy.md`): salin dari `templates/module-deploy.md`, ganti `NN` dengan nomornya. Langkah deploy dari PRD yang belum ada (misalnya mengubah alamat callback/webhook layanan luar) disisipkan ke "Alur kerja" sebelum langkah buka URL production. Kriteria selesai dari PRD digabung ke "Kriteria selesai" tanpa dobel. Bagian "Catatan dari PRD" hanya untuk sisanya. Langkah pindah ke Production (langkah 6) dipertahankan bila PRD memakai layanan pihak ketiga yang punya mode Sandbox, dengan `<nama layanan>` diganti nama layanannya; transaksi asli (langkah 8) hanya bila ada pembayaran atau transaksi. Yang tidak berlaku dihapus beserta kriteria selesai dan edge case-nya (E3 ikut langkah 6, E4 ikut langkah 8), lalu nomor langkah dan edge case dirapikan.
4. `RULES.md`: salin dari `templates/RULES.md` apa adanya.
5. `PROGRESS.md`: dari `templates/PROGRESS.md`. Isi tabel modul dengan semua modul (mulai 00) berstatus "belum". Bagian "Lanjut dari sini": modul berikutnya 00.
6. `CLAUDE.md`: salin dari `templates/CLAUDE.md` (kecuali sudah ada, lihat Langkah 1).
7. `.claude/settings.json`: salin dari `templates/settings.json`. Kalau sudah ada, gabungkan isi `permissions.deny` tanpa menghapus aturan lama.
8. `.gitignore`: pastikan ada baris `.env*` dan `!.env.example`. Tambahkan bila belum ada; jangan hapus baris lain.
9. `.env.example`: salin dari `templates/env.example`, lalu tambahkan nama variabel untuk tiap layanan pihak ketiga di PRD, tanpa nilai. Kunci yang boleh terbaca di browser diberi awalan `NEXT_PUBLIC_`; kunci rahasia tidak boleh. Nama variabel mengikuti dokumentasi resmi layanan itu; kalau belum pasti, tulis nama sementara dengan komentar `# cek nama di dokumentasi <layanan> saat modulnya dikerjakan`. Layanan yang punya mode Sandbox dan Production: tambahkan juga variabel penentu mode bila dokumentasinya punya, dengan komentar `# .env.local selalu Sandbox; kunci Production hanya diisi di Vercel (environment Production)`.
10. Folder `docs/reports/` dan `supabase/migrations/` (masing-masing dengan berkas `.gitkeep`), dan folder `design/` bila belum ada.

Jangan membaca atau membuat `.env` maupun `.env.local`.

## Langkah 6 – Git
- Bila folder belum repo git: jalankan `git init`.
- Commit pertama hanya atas izin pengguna. Tanyakan dengan pilihan: commit sekarang dengan pesan `chore: add project blueprint` (Rekomendasi) / jangan commit dulu.
- Jangan push di skill ini. Repo GitHub dibuat di Modul 00.

## Langkah 7 – Penutup
Sampaikan ke pengguna, singkat:
1. Berkas yang dibuat.
2. Daftar modul.
3. Yang perlu disiapkan sebelum Modul 00: akun GitHub, akun Supabase, akun Vercel, Node.js versi 20 atau lebih baru, git, dan GitHub CLI (`gh`).
4. Langkah berikutnya: ketik `/clear`, lalu "mulai modul 00". Mulai dari situ, setiap modul mengikuti alur di RULES.md: plan, persetujuan, kerjakan, cek, laporan, cek tampilan, push.

## Cek sebelum selesai
- [ ] Semua baris tabel edge case PRD bagian 5 dan semua poin "Yang TIDAK boleh terjadi" muncul sebagai edge case (dengan cara uji) di salah satu berkas modul.
- [ ] Tiap layanan pihak ketiga di PRD punya nama variabel di `.env.example`, dan kunci rahasia tidak berawalan `NEXT_PUBLIC_`.
- [ ] Modul deploy berisi langkah pindah ke Production bila PRD memakai layanan dengan mode Sandbox, dan tidak berisi langkah itu bila tidak. Tidak ada `<nama layanan>` yang tersisa.
- [ ] Tidak ada teks `[ ... ]` yang tersalin ke berkas modul.
- [ ] Modul 00 setup, modul login ada hanya bila PRD memakai login (sebelum modul yang memakainya), modul terakhir deploy.
- [ ] `.env*` dan `!.env.example` ada di `.gitignore`; `.env.example` tanpa nilai.
- [ ] Folder `supabase/migrations/` ada.
- [ ] `CLAUDE.md` berisi `@RULES.md` dan `@PROGRESS.md`.
- [ ] Tidak ada kode aplikasi yang ditulis.
