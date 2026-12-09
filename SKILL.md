---
name: shopee_affiliate_reels
description: Buat Reel afiliasi Shopee gaya kreator outfit — animasikan foto produk jadi video loop 10 detik (model pose/goyang), tambah caption judul produk + pancingan komentar "Mau", siapkan komentar link afiliasi, dan posting borongan terjadwal. Dipakai saat pengguna mengirim link/foto produk Shopee atau meminta Reel jualan/afiliasi.
---

# Skill Afiliasi Shopee (Reel Jualan)

Skill buatan bersama tuan murad dan Muse (9 Des 2026), meniru pola akun
afiliasi outfit yang dianalisa hari itu: satu model virtual + satu latar studio
tetap, foto produk dianimasikan jadi loop 10 detik, musik tren, stiker/link
afiliasi Shopee, caption judul produk + pancingan komentar "Mau", posting
borongan.

## Kapan dipakai
- Pengguna mengirim link produk Shopee atau foto produk dan meminta dibuatkan Reel jualan.
- Pengguna menyebut "skill afiliasi", "reel jualan", atau meminta konten promosi produk Shopee.

## Input yang dibutuhkan
1. Produk: link Shopee ATAU foto produk (foto model memakai produk lebih baik).
2. Link afiliasi Shopee milik pengguna untuk produk itu (dari Shopee Affiliate
   Program; Muse tidak membuatkan akun afiliasi — bila pengguna belum punya,
   pandu pendaftaran di aplikasi Shopee, satu langkah sekali).
3. Kategori target (default: outfit wanita kekinian, mengikuti pola contoh).

## Alur kerja
1. **Pilih produk tren.** Dari link/foto pengguna, atau Muse usulkan produk
   outfit wanita yang sedang tren (harga terjangkau, rating bagus, komisi ada).
   Catat judul produk persis dari listing Shopee — judul itu jadi caption.
   Utamakan produk dari Shopee Mall / Star+ / Star Seller agar memenuhi
   syarat promosi afiliasi.
2. **Siapkan foto model.** Pakai foto produk yang dikirim. Bila foto hanya
   produk polos tanpa model, buat gambar model virtual memakai produk itu
   (media image tool) dengan latar studio tetap: dinding gelap, dekor geometris,
   cahaya hangat dari kanan — latar yang sama untuk semua produk agar akun
   terlihat satu brand. Satu wajah/gaya rambut model virtual yang konsisten.
   Foto referensi produk dipakai sebagai acuan pakaian, bukan identitas wajah.
3. **Animasikan jadi video loop 10 detik.** Rute utama: browser Gemini di akun
   pengguna (image-to-video). Prompt dasar (sesuaikan produk):
   "Animate this photo into a seamless 10-second vertical 9:16 loop video.
   The woman in the photo is a fictional AI-generated fashion model, not a
   real person and not a public figure. She stands full-body in a photo
   studio with a dark charcoal geometric wall, warm light from the right,
   and a wooden floor, wearing [produk]. She gently sways side to side in
   place, smiles warmly at the camera, and briefly touches her hair once.
   Slow, smooth, seamless loop motion with realistic fabric movement. Static
   camera, medium full shot, full body visible. Keep her face, outfit, and
   the background exactly consistent with the photo. No text, no logos, no
   watermarks, no face or hand deformation."
   Alternatif bila kuota Gemini habis: buat animatic/loop dari foto dengan
   zoom-pan halus (ffmpeg) sebagai cadangan sementara.
4. **Cek frame hasil.** Ekstrak frame detik 1/5/9: 9:16, wajah/tangan tidak
   cacat, baju tidak berubah bentuk, latar tidak melengkung parah, loop
   kembali mendekati pose awal. Gagal → generate ulang sekali dengan prompt
   diperketat; masih gagal → ganti foto sumber.
   - Penolakan Gemini "can't depict some public figures" pada foto model
     virtual: itu positif palsu — buat ulang foto model dengan wajah yang
     jelas berbeda (bentuk wajah, gaya rambut, sudut tiga perempat) tetapi
     produk & latar tetap sama, lalu kirim ulang sekali dengan prompt yang
     menyebut modelnya fiktif hasil AI, bukan orang nyata/tokoh publik.
     Ditolak lagi → ganti pendekatan (mis. foto model tanpa wajah menghadap
     kamera) dan laporkan ke pengguna; jangan kirim berulang-ulang.
5. **Musik.** Pakai musik tren dari pustaka Facebook/Instagram saat posting
   (hindari musik berhak cipta di berkas video). Video dikirim tanpa musik
   bakar; pengguna memilih audio tren di editor Instagram.
6. **Caption + pancingan komentar.** Dua pola bergantian:
   - Judul produk persis dari Shopee.
   - Pancingan: "Komen 'Mau' kalau kamu mau link produknya✨ #racunshopee
     #outfitwanita #OOTD #fashion #shopeehaul".
7. **Komentar link afiliasi.** Siapkan teks komentar berisi link afiliasi
   pengguna untuk produk itu; komentar dipasang setelah Reel tayang dengan
   persetujuan pengguna, lalu pengguna menyematkannya di aplikasi. Bila akun
   punya stiker produk Shopee "Memenuhi syarat komisi", pakai stiker itu
   saat posting. Jangan pernah memakai link afiliasi orang lain (periksa
   parameter pada link yang dibagikan — link dari kreator lain memberi
   komisi ke kreator itu).
8. **Posting borongan.** Pengguna posting manual dari Instagram, 2–4 Reel
   produk per hari di jam ramai audiens (mis. 08:00–10:00, 12:00–15:00,
   20:00–22:00 waktu audiens), ditemani postingan foto produk yang sama.
   Muse memantau timeline dan membantu komentar lanjutan dengan persetujuan
   pengguna.

## Aturan aman
- Komisi berasal dari Shopee Affiliate, bukan monetisasi Facebook. Jangan
  menjanjikan penghasilan; komisi bergantung pembelian lewat link/stiker.
- Konten harus cukup orisinal: model virtual + latar buatan sendiri lebih
  aman daripada memakai foto seller mentah apa adanya (risiko konten tidak
  orisinal di Meta). Jangan memakai wajah orang asli tanpa izin.
- Tandai konten AI bila aplikasi menawarkan label AI saat posting.
- Jangan memakai musik berhak cipta di berkas video; pakai pustaka resmi.
- Link afiliasi hanya milik pengguna sendiri; jangan memakai link orang lain.
- Data identitas untuk pendaftaran afiliasi (NIK, rekening, dsb.) hanya
  diisi di aplikasi/form resmi Shopee, tidak pernah di chat.

## Output tiap produk
- Video MP4 9:16 ±10 detik (tercek frame) + link download.
- Caption siap salin (judul produk atau pancingan "Mau").
- Teks komentar link afiliasi siap pasang.
- Catatan musik tren yang disarankan.

## Kredit
skill github by: abdmurad
