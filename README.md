# Demo berbagi lokasi ke Telegram

## Isi project
- `index.html`: halaman web; lokasi hanya diminta setelah pengguna menyetujui checkbox dan menekan tombol.
- `netlify/functions/send-location.mjs`: mengirim koordinat ke Telegram melalui server Netlify.
- `netlify.toml`: konfigurasi deploy.

## 1. Buat bot Telegram
1. Buka Telegram dan cari `@BotFather`.
2. Kirim `/newbot`, ikuti instruksi, lalu simpan token bot.
3. Buka chat bot yang baru dibuat dan tekan Start.
4. Untuk mendapatkan chat ID pribadi, buka:
   `https://api.telegram.org/botTOKEN_KAMU/getUpdates`
   Ganti `TOKEN_KAMU` dengan token bot. Cari nilai `message.chat.id`.
   Jangan bagikan token atau URL tersebut kepada siapa pun.

## 2. Deploy ke Netlify
1. Upload folder project ini ke repository GitHub milikmu.
2. Di Netlify pilih Add new site > Import an existing project, lalu hubungkan repository.
3. Deploy. Netlify akan memberikan URL HTTPS.

## 3. Tambahkan environment variables
Di Netlify: Site configuration > Environment variables, tambahkan:
- `TELEGRAM_BOT_TOKEN` = token dari BotFather
- `TELEGRAM_CHAT_ID` = chat ID Telegram kamu
- `SITE_URL` = URL HTTPS website, misalnya `https://nama-situs.netlify.app`

Setelah menyimpan variabel, lakukan redeploy.

## Catatan
- Jangan pernah menaruh token bot di `index.html` atau repository.
- Pengguna harus mengetahui tujuan pengiriman dan menyetujui pengiriman lokasi.
- Browser membutuhkan HTTPS untuk geolocation selain localhost.
- Endpoint publik dapat disalahgunakan/spam. Untuk penggunaan publik, tambahkan CAPTCHA/Turnstile dan pembatasan laju (rate limit).
