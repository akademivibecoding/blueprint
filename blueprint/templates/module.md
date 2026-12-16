# Modul NN – Nama modul

## Tujuan
(1–2 kalimat bahasa awam: setelah modul ini selesai, siapa bisa melakukan apa)

## Alur pengguna
(atau "Alur sistem" bila prosesnya berjalan tanpa pengguna, misalnya webhook)
1. ...
(termasuk apa yang terjadi bila gagal atau kosong)

## Data yang disentuh
- Tabel ...: kolom ... (dibaca / ditulis / disalin)

## Aturan akses
Diambil dari PRD bagian 5 (RLS per data dan per aksi) dan aturan akses modul di PRD. Kolom peran memakai nama peran dari PRD, atau satu kolom "Pengunjung" bila tanpa login.

| Data | Aksi | Peran 1 | Peran 2 |
|------|------|---------|---------|
| ...  | lihat | Ya | Hanya miliknya |
| ...  | tambah | Ya | – |
| ...  | ubah | Ya | – |
| ...  | hapus | Ya | – |

## Validasi (dicek di server)
(aturan isian dari PRD; hapus bagian ini bila modul tidak punya input)

## Catatan khusus
(misalnya hemat kuota API, cara menguji webhook di lokal, aturan bucket; hapus bagian ini bila tidak ada)

## Kriteria selesai
- [ ] (bisa dicek dengan mengklik aplikasinya)

## Edge case wajib diuji
- E1: (kasus) — cara uji: (langkah dari tabel edge case PRD bagian 5 atau dari kriteria modul)

## Catatan dari PRD
(kutipan atau rujukan bagian PRD yang relevan)
