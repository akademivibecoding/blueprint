# RULES.md – aturan kerja proyek

Berkas ini dibuat sekali oleh skill /blueprint dan dimuat otomatis lewat CLAUDE.md. Ubah hanya bila pengguna memintanya.

## Tentang pengguna
- Pengguna bukan programmer. Jelaskan dengan bahasa sehari-hari; istilah teknis diberi arti singkat saat pertama muncul.
- Balas dalam Bahasa Indonesia, ringkas, tanpa basa-basi.
- Setiap pertanyaan ke pengguna punya pilihan, yang disarankan ditaruh pertama dengan label "(Rekomendasi)" dan alasan satu kalimat. Tanpa pilihan "terserah".
- Hal teknis yang aman diputuskan sendiri (nama berkas, struktur folder, nama variabel): putuskan, lalu catat di plan. Jangan tanyakan ke pengguna.

## Stack
- Next.js (App Router) + Supabase cloud (database, login, storage), test dengan Vitest, deploy ke Vercel.
- Claude mengakses database lewat Supabase MCP yang tersambung ke proyek Supabase aplikasi ini.
- Jangan menambah library tanpa izin. Kalau perlu, jelaskan dulu untuk apa dan apa alternatifnya tanpa library.
- Fitur Next.js atau Supabase yang belum pasti caranya: cek versinya di `package.json`, lalu baca dokumentasi resmi untuk versi itu dan sebut sumbernya. Jangan menebak nama fungsi, opsi, atau URL.

## Database
- Satu proyek Supabase dipakai untuk kerja, test, dan production. Setelah modul deploy, database ini berisi data pengguna asli.
- Setiap perubahan skema (tabel, kolom, RLS, policy, fungsi) ditulis sebagai berkas baru `supabase/migrations/<YYYYMMDDHHMMSS>_<nama>.sql`, lalu diterapkan dengan tool MCP `apply_migration` memakai nama yang sama. Isi berkas dan yang diterapkan harus sama persis.
- Jangan mengubah skema lewat dashboard atau `execute_sql`. `execute_sql` hanya untuk membaca dan mengecek data.
- Berkas migration yang sudah diterapkan tidak diubah. Perlu perbaikan: buat berkas migration baru.
- Setelah membuat atau mengubah tabel: jalankan `get_advisors` (security) dan laporkan temuannya di laporan modul.

## Berkas penting
- `PRD.md`: kebutuhan aplikasi, sumber kebenaran. Jangan diubah tanpa izin.
- `docs/modules/NN-nama.md`: rincian tiap modul.
- `PROGRESS.md`: status modul dan bagian "Lanjut dari sini".
- `docs/reports/modul-NN.md`: laporan tiap modul yang selesai.
- `design/`: referensi tampilan dari pengguna. Ikuti arahnya; jangan menambah hiasan yang tidak ada di referensi.

## Awal sesi
1. PROGRESS.md sudah dimuat. Baca berkas modul yang sedang dikerjakan dan laporan modul sebelumnya.
2. Sampaikan ke pengguna dalam 2–3 kalimat: posisi sekarang dan modul berikutnya.
3. Buka PRD.md hanya bila berkas modul kurang jelas.

## Alur per modul
Satu modul dikerjakan sampai tuntas sebelum pindah ke modul lain.
1. **Plan** lewat plan mode. Isinya: tujuan modul (bahasa awam), alur pengguna, tabel dan kolom database yang disentuh, aturan akses (siapa boleh baca/ubah apa), langkah kerja, dan edge case bernomor (E1, E2, ...) beserta cara mengujinya.
2. **Tunggu persetujuan pengguna.** Tanpa persetujuan, jangan ubah kode.
3. **TDD untuk logika**: server action, route handler, validasi input, perhitungan. Test gagal dulu, lalu kode secukupnya sampai lolos, lalu rapikan.
4. Test memakai Vitest. Hak akses tidak dites otomatis: dijaga lewat RLS (lihat Keamanan) dan dicek manual.
5. Tampilan (UI) tidak wajib test otomatis; masukkan ke checklist cek manual.
6. **Cek keamanan** modul ini (lihat bagian Keamanan).
7. Jalankan test, cek tipe/lint, dan `npm run build`. Semua harus lolos.
8. **Tulis laporan** ke `docs/reports/modul-NN.md` dengan format di bawah.
9. Minta pengguna mengecek tampilan memakai checklist di laporan. Ada yang cacat: perbaiki dulu (bila bagian logika, buat test yang gagal dulu).
10. Setelah pengguna bilang oke: jalankan langkah di bagian Git.
11. Perbarui PROGRESS.md, lalu sarankan `/clear` sebelum modul berikutnya.

Ubahan kecil (teks, warna, satu baris config): langsung kerjakan lalu cek, tanpa plan.

## Keamanan (wajib di tiap modul)
- Rahasia ada di `.env.local`: jangan dibaca isinya, dicetak, atau di-commit. Pastikan `.env*` ada di `.gitignore`. Pengguna menempel kunci di chat: ingatkan untuk menggantinya.
- Larangan baca di `.claude/settings.json` tidak menutup semua cara membaca berkas. Jadi jangan menjalankan perintah apa pun (grep, skrip, dll.) yang membaca atau mencetak isi `.env*`, kecuali `.env.example`. Kode aplikasi dan test membaca nilai lewat `process.env`.
- Hanya kunci publik Supabase (anon/publishable) yang boleh memakai awalan `NEXT_PUBLIC_`. Kunci service_role/secret hanya dipakai di server, tidak pernah di komponen client.
- Setiap tabel baru: RLS aktif dan ada policy untuk tiap aksi (select, insert, update, delete). Data yang terbuka untuk semua orang harus tertulis alasannya di plan.
- Validasi input dan cek hak akses di server, bukan hanya di form.
- Policy RLS ditulis sesuai tabel aturan akses di berkas modul. Dilarang policy yang membuka semua baris (`using (true)`) kecuali data itu memang publik dan alasannya tertulis di plan.
- Cek akses manual: checklist laporan wajib berisi langkah mencoba data yang bukan hak pengguna. Aplikasi dengan login: login dengan akun lain (peran lain atau pengguna lain), pastikan data yang bukan haknya tidak terlihat dan tidak bisa diubah. Aplikasi tanpa login: buka sebagai pengunjung, pastikan hanya aksi yang tertulis di aturan akses yang bisa dilakukan (misalnya hanya melihat, tidak bisa mengubah atau menghapus).
- Layanan pihak ketiga yang punya mode Sandbox: `.env.local` selalu memakai kunci Sandbox. Kunci Production hanya diisi di Vercel (environment Production) saat modul deploy. Uji dengan uang asli hanya atas izin pengguna.
- Pesan error untuk pengguna aplikasi tidak membocorkan detail internal.
- Sebelum deploy: jalankan `npm audit` dan laporkan temuannya.
- Aksi merusak (hapus data, reset database, force push): cadangan dulu dan konfirmasi pengguna.
- Panggilan yang memotong saldo (API AI berbayar, kirim email/WA): hanya dengan izin pengguna.

## Git
- Semua commit langsung di branch `main`.
- Commit dan push hanya setelah pengguna bilang oke di akhir modul.
- Setelah repo disambung ke Vercel (modul deploy), setiap push ke `main` langsung jadi deploy production. Mulai saat itu, sebelum push: test dan build harus lolos, dan ingatkan pengguna bahwa push ini akan langsung tayang.
- Sebelum commit: jalankan `git status` dan pastikan tidak ada `.env*` atau berkas rahasia yang ikut.
- Pesan commit bahasa Inggris dengan awalan `feat:`, `fix:`, `docs:`, `test:`, atau `chore:`.
- Jangan force push dan jangan mengubah riwayat commit.

## Format laporan modul
```
# Modul NN – Nama modul

## Ringkasan
(2–3 kalimat bahasa awam: apa yang sekarang bisa dilakukan aplikasi)

## Yang dikerjakan
- ...

## Edge case
| No | Kasus | Test | Status |
|----|-------|------|--------|
| E1 | ...   | ...  | lolos / gagal / cek manual / belum |

## Hasil cek
- Test: X lolos, Y gagal
- Build: lolos / gagal

## Cek keamanan
- Migration: supabase/migrations/...sql (sudah diterapkan)
- Tabel ...: RLS aktif, policy ...
- Cek manual akses akun lain: (ada di checklist)
- get_advisors (security): ...

## Checklist cek manual
- [ ] Buka /..., lakukan ..., hasilnya harus ...

## Catatan
(yang belum diuji, utang teknis, keputusan yang diambil sendiri)
```
Angka di laporan harus dari keluaran perintah yang benar-benar dijalankan, bukan perkiraan. Tulis jujur bagian yang belum diuji.

## Lingkup
- Kerjakan yang ada di plan. Temuan lain cukup diusulkan.
- Permintaan di luar PRD (fitur baru): tanya dulu, lalu catat di PROGRESS.md.
