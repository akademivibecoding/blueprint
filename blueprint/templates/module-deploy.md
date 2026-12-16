# Modul NN – Deploy

## Tujuan
Aplikasi bisa dibuka siapa saja lewat internet. Database tetap proyek Supabase yang sama dengan yang dipakai sejak Modul 00.

## Alur kerja
Langkah yang harus dilakukan pengguna sendiri ditandai **(pengguna)**.

1. Pastikan semua modul sebelumnya berstatus "selesai" di PROGRESS.md, `npm test` dan `npm run build` lolos.
2. Jalankan `npm audit` dan laporkan temuannya dengan bahasa sehari-hari.
3. Cek lewat MCP: `list_migrations` berisi semua berkas di `supabase/migrations/`, lalu jalankan `get_advisors` (security) dan laporkan hasilnya.
4. **(pengguna)** Di Vercel: import repo GitHub, isi environment variables dengan nilai yang sama seperti `.env.local` (nama variabel mengikuti `.env.example`), lalu deploy.
5. **(pengguna)** Bila aplikasi memakai login: di Supabase, atur URL situs dan redirect login ke domain Vercel (Authentication → URL Configuration), sesuai panduan resmi Supabase.
6. Buka URL production, coba alur utama (termasuk login bila ada). Laporkan hasilnya.

Mulai dari modul ini, setiap push ke `main` langsung jadi deploy production, dan database berisi data pengguna asli.

## Kriteria selesai
- [ ] URL production terbuka, dan halaman publik tampil tanpa login (bila ada).
- [ ] Alur utama berjalan dari awal sampai akhir di URL production (login berhasil, bila ada).
- [ ] Semua migration tercatat di Supabase (`list_migrations`).
- [ ] Temuan `npm audit` dan `get_advisors` sudah dilaporkan.
- [ ] Mencari nama dan nilai kunci rahasia di View Source dan DevTools (Sources, Network) di URL production tidak menemukan apa-apa.
- [ ] Semua edge case di PRD bagian 5 diuji ulang di URL production dan lolos.

## Edge case wajib diuji
- E1: Kunci rahasia (service role/secret) tidak ada di variabel berawalan `NEXT_PUBLIC_` (cek daftar env di Vercel).
- E2: Bila memakai login: login dari URL production berhasil, tidak gagal karena URL redirect belum diatur (coba login dari URL production).

## Catatan dari PRD
(hal deploy yang disebut PRD, misalnya domain sendiri)
