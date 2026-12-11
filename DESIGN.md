# DESIGN.md — Teras Matcha

## 1. Visual Direction & Aesthetic
- **Theme**: Japanese Tea House Minimalism (Wabi-Sabi Paper & Ink)
- **Mood**: Tenang, presisi, kurasi teh Uji otentik tanpa dekorasi berlebihan.
- **Typography**:
  - Display: `Shippori Mincho` (serif Jepang yang tenang dan berjarak)
  - Body: `Inter`

## 2. Color Tokens
- `--bg`: `#F9F8F4` (Rice Paper)
- `--surface`: `#FFFFFF`
- `--matcha-tint`: `#EEF1E8`
- `--ink`: `#1C1E1A` (Sumi Ink)
- `--muted`: `#5F6358`
- `--accent`: `#4A6B3E` (Uji Matcha)
- `--hairline`: `#DCD9CE`

## 3. Layout Architecture (Distinct from Siblings)
- **Navbar**: Ultra-clean hairline-bottom header (`height: 66px`), tombol kotak tipis (`border-radius: 2px`).
- **Hero**: **Hairline-Framed Minimalist Hero** — bingkai `1px solid #DCD9CE`, kiri ruang kosong lega + headline Mincho + CTA; kanan foto persegi dengan caption tipis di bawahnya (tanpa overlay mengambang).
- **Grade & Seduh**: **Hairline 4-Column Index Grid** dengan garis pemisah `1px` internal, tanpa bayangan kartu.
- **Katalog**: **3-Column Square Gallery Cards** berbingkai garis tipis `1px`.
- **Tea Bar Inquiry**: Layout 2 kolom kertas & tinta dengan panel form berwarna matcha lembut `#EEF1E8`.
