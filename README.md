# Skill Afiliasi Shopee — Reel Jualan

Skill Muse untuk membuat Reel promosi produk Shopee Affiliate: foto produk
dianimasikan menjadi video loop 10 detik dengan model virtual dan latar
studio yang konsisten, lengkap dengan caption dan komentar link afiliasi
siap pasang.

Dibuat bersama tuan murad dan Muse (9 Des 2026) setelah menganalisa pola
akun afiliasi outfit yang sedang tren. Ini skill ketiga buatan bersama
setelah [Auto Clipper](https://github.com/tutorialunfaed3/Auto-clipper-skill)
dan [Three.js](https://github.com/tutorialunfaed3/Three-js-skill).

## Cara pakai

1. Pasang skill ini di Muse kamu (salin folder ini ke custom skills, atau
   minta Muse memasangnya dari tautan repositori ini).
2. Kirim link produk Shopee atau foto produk ke Muse, misalnya: "buatkan
   reel jualan untuk produk ini".
3. Muse mengikuti panduan di `SKILL.md`: membaca listing produk, menyiapkan
   foto model virtual memakai produk itu, menganimasikannya jadi loop
   10 detik, memeriksa frame hasil, lalu mengirim video + caption + teks
   komentar link afiliasi.

## Isi paket

- `SKILL.md` — panduan kerja utama skill.
- `references/prompt-dan-caption.md` — prompt foto model, prompt animasi
  Gemini, daftar cek frame, dan templat caption/komentar siap pakai.

## Kebutuhan

- Akun Shopee Affiliate Program (daftar gratis di aplikasi Shopee; komisi
  berasal dari Shopee, bukan dari monetisasi Facebook).
- Rute video utama memakai Gemini (image-to-video) lewat browser; bila
  kuota habis, skill menyediakan cadangan animatic dari foto.

## Catatan aman

- Pakai model virtual + latar buatan sendiri, bukan foto seller mentah,
  agar konten cukup orisinal.
- Link afiliasi hanya milikmu sendiri — periksa parameter pada link yang
  kamu terima, link dari kreator lain memberi komisi ke kreator itu.
- Tandai konten AI bila aplikasi menawarkan label AI saat posting.
- Komisi tidak dijamin; bergantung pada pembelian lewat link/stikermu.

## Lisensi

MIT — bebas dipakai, diubah, dan dibagikan. Lihat `LICENSE`.

skill github by: abdmurad
