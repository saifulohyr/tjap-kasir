# Tjap Kasir — Point of Sale Kedai Kopi

Sistem kasir berbasis web untuk kedai kopi: pemesanan dine-in dan takeaway, pembayaran tunai dan QRIS, cetak struk ke printer thermal Bluetooth, serta dashboard analitik penjualan.

## Fitur

- Pemesanan dine-in dan takeaway dengan penanda status pada struk
- Pembayaran tunai dan QRIS statis
- Cetak struk ESC/POS langsung ke printer thermal Bluetooth lewat Web Bluetooth API
- Draft pesanan untuk pelanggan yang belum membayar
- Dashboard analitik: pendapatan harian, item terlaris, rincian metode pembayaran
- Akses dashboard dilindungi PIN kasir

## Tech Stack

- Next.js (App Router) dan React
- Tailwind CSS, Lucide Icons, Framer Motion
- Zustand untuk state management
- Supabase (PostgreSQL) dan Neon serverless
- Web Bluetooth API untuk komunikasi printer

## Menjalankan Lokal

```bash
npm install
```

Buat `.env.local` berisi kredensial Supabase:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Lalu jalankan server pengembangan:

```bash
npm run dev
```

## Catatan Printer

Cetak Bluetooth membutuhkan browser yang mendukung Web Bluetooth API, misalnya Chrome atau Edge. Hubungkan printer dari layar konfirmasi pembayaran, lalu cetak struk tanpa dialog browser.
