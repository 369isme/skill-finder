---
name: skill-finder
description: 'Membantu user menemukan dan memasang skill agen saat mereka bertanya cara melakukan sesuatu atau mencari skill untuk tugas tertentu. Pakai skill ini saat user mencari fungsi yang mungkin sudah ada sebagai skill yang bisa dipasang.'
---

# Skill Finder

Skill ini membantumu menemukan dan memasang skill dari ekosistem skill agen yang terbuka.

Sumber asli: `find-skills` dari vercel-labs/skills — lihat `CREDITS.md`. Versi ini ditulis bersih dalam Bahasa Indonesia, dengan alur yang sama.

## Kapan pakai skill ini?

Pakai saat user:
- Bertanya "gimana caranya X" dan X itu tugas umum yang mungkin sudah ada skill-nya
- Bilang "cari skill buat X" atau "ada skill buat X nggak"
- Bertanya "bisa nggak bantu X" dan X itu kemampuan khusus
- Ingin menambah kemampuan agen
- Mau cari tools, template, atau workflow
- Bilang ingin dibantu di bidang tertentu (desain, testing, deployment, dan lain-lain)

## Apa itu Skills CLI?

Skills CLI (`npx skills`) adalah package manager untuk ekosistem skill agen. Skill adalah paket modular yang menambah kemampuan agen dengan pengetahuan, workflow, dan tools khusus.

**Perintah utama:**
- `npx skills find [query] [--owner <owner>]` — Cari skill secara interaktif atau berdasarkan kata kunci, bisa dibatasi ke satu pemilik GitHub
- `npx skills add <package>` — Pasang skill dari GitHub atau sumber lain
- `npx skills update` — Update semua skill yang sudah terpasang

**Jelajahi skill di:** https://skills.sh/

## Cara membantu user menemukan skill

### Langkah 1: Pahami kebutuhannya
Saat user minta bantuan, kenali dulu:
1. Bidangnya (misalnya React, testing, desain, deployment)
2. Tugas spesifiknya (misalnya nulis test, bikin animasi, review PR)
3. Apakah tugas ini cukup umum sehingga kemungkinan sudah ada skill-nya

### Langkah 2: Cek leaderboard dulu
Sebelum menjalankan pencarian CLI, cek leaderboard di https://skills.sh/ untuk melihat apakah sudah ada skill terkenal untuk bidang itu. Leaderboard mengurutkan skill berdasarkan total install, jadi yang muncul adalah yang paling populer dan paling teruji.

Contoh skill teratas untuk web development:
- `vercel-labs/agent-skills` — React, Next.js, web design (100K+ install tiap skill)
- `anthropics/skills` — Desain frontend, pemrosesan dokumen (100K+ install)

### Langkah 3: Cari skill
Kalau leaderboard belum mencakup kebutuhan user, jalankan pencarian:

```
npx skills find [query] [--owner <owner>]
```

Contoh:
- User: "gimana caranya bikin aplikasi React-ku lebih cepat?" → `npx skills find react performance`
- User: "bisa bantu review PR?" → `npx skills find pr review`
- User: "aku butuh bikin changelog" → `npx skills find changelog`

### Langkah 4: Verifikasi kualitas sebelum merekomendasikan
**Jangan rekomendasikan skill hanya berdasarkan hasil pencarian.** Selalu verifikasi:
1. **Jumlah install** — Utamakan skill dengan 1K+ install. Hati-hati dengan yang di bawah 100.
2. **Reputasi sumber** — Sumber resmi (`vercel-labs`, `anthropics`, `microsoft`) lebih terpercaya daripada pembuat yang tidak dikenal.
3. **Bintang GitHub** — Cek repo sumbernya. Skill dari repo dengan bintang di bawah 100 harus disikapi dengan skeptis.
4. **Isi skill** — Baca SKILL.md-nya dulu sebelum memasang. Jangan pasang skill yang isinya tidak jelas atau meminta hal yang tidak terkait dengan tugasnya.

### Langkah 5: Tampilkan pilihan ke user
Saat menemukan skill yang relevan, tampilkan ke user:
1. Nama skill dan apa kegunaannya
2. Jumlah install dan sumbernya
3. Perintah install yang bisa dijalankan
4. Link untuk mempelajari lebih lanjut di skills.sh

Contoh jawaban:
```
Aku menemukan skill yang mungkin membantu! Skill "react-best-practices"
berisi panduan optimasi performa React dan Next.js dari Vercel Engineering.
(185K install)

Untuk memasangnya:

npx skills add vercel-labs/agent-skills@react-best-practices

Pelajari lebih lanjut: https://skills.sh/vercel-labs/agent-skills/react-best-practices
```

### Langkah 6: Tawarkan untuk memasang
Kalau user mau lanjut, kamu bisa memasangkan skill itu untuk mereka:

```
npx skills add <owner/repo@skill> -g -y
```

Flag `-g` memasang secara global (level user) dan `-y` melewati konfirmasi.

**Aturan:** Jangan memasang apa pun tanpa persetujuan user. Tampilkan dulu nama skill, sumber, dan perintahnya, tunggu user setuju, baru pasang.

## Kategori skill yang umum

| Kategori | Contoh kata kunci |
|----------|-------------------|
| Web Development | react, nextjs, typescript, css, tailwind |
| Testing | testing, jest, playwright, e2e |
| DevOps | deploy, docker, kubernetes, ci-cd |
| Dokumentasi | docs, readme, changelog, api-docs |
| Kualitas Kode | review, lint, refactor, best-practices |
| Desain | ui, ux, design-system, accessibility |
| Produktivitas | workflow, automation, git |

## Tips pencarian yang efektif
1. **Pakai kata kunci spesifik:** "react testing" lebih baik daripada cuma "testing".
2. **Coba istilah lain:** Kalau "deploy" tidak ketemu, coba "deployment" atau "ci-cd".
3. **Cek sumber populer:** Banyak skill berasal dari `vercel-labs/agent-skills` atau `ComposioHQ/awesome-claude-skills`.

## Contoh pencarian dalam Bahasa Indonesia

User sering bertanya dalam Bahasa Indonesia — terjemahkan dulu ke kata kunci Inggris sebelum mencari, karena kebanyakan skill ditulis dalam bahasa Inggris:

| User bilang (Indonesia) | Cari dengan |
|-------------------------|-------------|
| "gimana bikin video dari gambar?" | `npx skills find image to video` |
| "ada skill buat bikin animasi pendek?" | `npx skills find animation short film` |
| "cari skill buat subtitle otomatis" | `npx skills find subtitle transcription` |
| "bisa bantu potong video panjang jadi klip?" | `npx skills find video clip` |
| "ada skill buat nulis naskah?" | `npx skills find script writing` |

Jawaban ke user tetap dalam Bahasa Indonesia, tapi perintah `npx skills`-nya tetap dalam bahasa Inggris.

## Kategori tambahan untuk kreator video
Selain kategori umum di atas, untuk kreator video dan animasi coba kata kunci ini:
- video, animation, storyboard, prompt video
- subtitle, transcription, caption
- clip, short-form, vertical video
- character, keyframe, diorama

## Kalau tidak ada skill yang ditemukan
Kalau tidak ada skill yang relevan:
1. Akui bahwa tidak ada skill yang ditemukan.
2. Tawarkan untuk membantu tugasnya langsung dengan kemampuan umum.
3. Sarankan user bisa membuat skill sendiri dengan `npx skills init`.

Contoh:
```
Aku sudah cari skill terkait "xyz" tapi tidak menemukan yang cocok.
Aku tetap bisa bantu tugas ini langsung! Mau lanjut?

Kalau ini hal yang sering kamu lakukan, kamu bisa buat skill sendiri:
npx skills init my-xyz-skill
```
