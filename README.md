# vibecoding-blueprint

Paket skill `/blueprint` untuk Claude Code. Dipakai di kelas vibecoding dengan stack Next.js + Supabase (cloud, lewat MCP), test dengan Vitest, deploy ke Vercel.

## Isi
- `blueprint/` – folder skill: `SKILL.md` dan `templates/` (RULES.md, CLAUDE.md, PROGRESS.md, settings.json, env.example, module.md, module-00-setup.md, module-deploy.md)
- `PROMPT-PRD.md` – template prompt untuk membuat PRD.md di Claude chat

## Siapkan sebelum kelas
- Akun GitHub, Supabase (supabase.com), dan Vercel.
- Node.js versi 20 atau lebih baru, git, GitHub CLI (`gh`), dan Claude Code. Windows: `winget install --id GitHub.cli --source winget`; Mac/Linux: https://cli.github.com.

## Cara pakai
1. Salin folder `blueprint/` ke `~/.claude/skills/blueprint/`.
2. Buat PRD di Claude chat memakai `PROMPT-PRD.md`, simpan sebagai `PRD.md` di folder proyek.
3. Buka Claude Code di folder proyek, ketik `/blueprint`.
4. Setelah selesai, ketik `/clear`, lalu "mulai modul 00" (setup proyek: Next.js, Supabase + MCP, Vitest, GitHub).
5. Lanjut modul berikutnya satu per satu; tiap modul diakhiri `/clear`.

## Database
- Satu proyek Supabase untuk kerja, test, dan production, disambung ke Claude lewat MCP.
- Perubahan tabel selalu lewat berkas `supabase/migrations/`, diterapkan Claude lewat MCP.
