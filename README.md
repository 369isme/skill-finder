# Skill Finder

Skill untuk menemukan dan memasang skill agen lain.

Nama ini dipilih sebagai versi dari `find-skills` (vercel-labs/skills) — fungsinya sama: saat user bertanya "gimana caranya X" atau "ada skill buat X nggak", skill ini membantu mencari skill yang cocok, memverifikasi kualitasnya, lalu menawarkan untuk memasangnya.

## Cara kerja

1. Pahami kebutuhan user — bidang dan tugas spesifiknya
2. Cek leaderboard dulu di https://skills.sh/
3. Cari dengan `npx skills find [query]`
4. Verifikasi kualitas — jumlah install (utamakan 1K+), reputasi sumber, bintang GitHub, dan isi SKILL.md-nya
5. Tampilkan pilihan ke user dengan nama, kegunaan, jumlah install, perintah install, dan link
6. Pasang hanya setelah user setuju: `npx skills add <owner/repo@skill> -g -y`

## Perintah Skills CLI

- `npx skills find [query] [--owner <owner>]` — cari skill
- `npx skills add <package>` — pasang skill
- `npx skills update` — update semua skill

Jelajahi skill di: https://skills.sh/

## Sumber

Lihat `CREDITS.md`. Versi ini ditulis bersih dalam Bahasa Indonesia berdasarkan `find-skills` dari vercel-labs/skills, bukan salinan mentah.

## Lisensi

MIT — lihat `LICENSE`.
