# Pantau Sinyal

Dashboard sinyal teknikal (tren, EMA 50/200, momentum, RSI) dengan harga langsung dari API publik Binance (BTC, ETH, SOL, EUR/USDT).

## Menjalankan
- Lokal: `python3 -m http.server 8000` lalu buka http://localhost:8000
- Online: unggah semua file ke GitHub Pages, Netlify, atau Cloudflare Pages. Akan berjalan sebagai PWA lewat HTTPS.

## Catatan
- Tidak ada data PocketOption atau forex langsung. Sumber harga hanya Binance spot.
- Hasil di tab Profil dinilai tanpa spread dan payout, jadi lebih bagus dari kenyataan.
- Bukan saran keuangan. Pergerakan harga detik-an hampir acak.
