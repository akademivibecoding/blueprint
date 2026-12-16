# Modul 00 – Setup proyek

## Tujuan
Menyiapkan "rumah" aplikasi sebelum fitur dibuat: aplikasi Next.js kosong yang bisa dibuka di browser, tersambung ke database Supabase, siap dites, dan tersimpan di GitHub.

## Yang disiapkan pengguna sebelum mulai
- Akun GitHub, akun Supabase (supabase.com), akun Vercel.
- Node.js versi 20 atau lebih baru, git, dan GitHub CLI (`gh`). Windows: `winget install --id GitHub.cli --source winget`, lalu buka jendela terminal baru. Mac/Linux: ikuti https://cli.github.com.

## Alur kerja
Claude menjalankan langkah teknis dan menjelaskan tiap langkah dengan bahasa sehari-hari. Langkah yang harus dilakukan pengguna sendiri ditandai **(pengguna)**.

1. Cek versi Node (`node -v`, minimal 20), git (`git --version`), dan GitHub CLI (`gh --version`). Kalau belum ada, beri tahu cara memasangnya, lalu berhenti sampai terpasang.
2. Buat aplikasi Next.js (TypeScript, App Router) di folder ini memakai `create-next-app`. Baca dokumentasi resmi Next.js dulu untuk opsi yang dipakai; berkas yang sudah ada (PRD.md, RULES.md, dll.) tidak boleh hilang.
3. Pasang library dasar, setelah menjelaskan fungsinya ke pengguna dan mendapat izin:
   - `@supabase/supabase-js` dan `@supabase/ssr` (menyambungkan aplikasi ke Supabase)
   - `vitest` (menjalankan test)
   Ikuti panduan resmi Supabase untuk Next.js dan panduan resmi Vitest; sebut sumbernya. Tambahkan skrip `"test"` di `package.json`.
4. **(pengguna)** Buat proyek Supabase baru (satu saja) di supabase.com. Proyek ini dipakai untuk kerja, test, dan nanti production.
5. `.env.example` sudah berisi nama variabel Supabase dari /blueprint. Bila panduan resmi Supabase untuk Next.js versi terpasang memakai nama lain, sesuaikan dan sebut sumbernya. **(pengguna)** Salin jadi `.env.local` dan isi nilainya dari dashboard Supabase (Project URL dan publishable key). Claude tidak membaca isi `.env.local`.
6. Sambungkan Supabase MCP ke proyek ini saja (ganti `<project-ref>` dengan Project ref dari Project Settings):
   ```
   claude mcp add --scope project --transport http supabase "https://mcp.supabase.com/mcp?project_ref=<project-ref>"
   ```
   **(pengguna)** Jalankan `/mcp`, pilih `supabase`, pilih Authenticate, login lewat browser.
7. Buat satu test contoh yang lolos, lalu jalankan `npm test` dan `npm run build`.
8. **(pengguna)** Jalankan `gh auth login` di terminal dan login lewat browser, lalu `gh auth setup-git` supaya git memakai login itu saat push.
9. Setelah pengguna bilang oke: cek `git status` (tidak ada `.env.local`), commit, lalu buat repo GitHub private sekaligus push pertama dengan `gh repo create <nama-app> --private --source=. --push`.

## Data yang disentuh
Belum ada tabel. Tabel pertama dibuat di modul berikutnya lewat berkas migration.

## Kriteria selesai
- [ ] `npm run dev` jalan dan halaman awal terbuka di browser.
- [ ] `npm test` jalan dengan 1 test lolos.
- [ ] `npm run build` lolos.
- [ ] Supabase MCP tersambung ke proyek Supabase aplikasi ini (Claude bisa menampilkan daftar tabel, walau masih kosong).
- [ ] Repo GitHub berisi commit pertama, dan `.env.local` tidak ikut ter-push.

## Edge case wajib diuji
- E1: `.env.local` tidak ikut ter-commit (cek `git status` dan isi repo di GitHub).
- E2: MCP tersambung ke proyek aplikasi ini, bukan proyek Supabase lain milik pengguna (cek nama proyek yang dilaporkan MCP).
