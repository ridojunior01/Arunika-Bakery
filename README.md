# OroCha

## Database dan admin (Vercel + Neon)

Project ini menggunakan **Neon PostgreSQL** untuk seluruh penyimpanan data.

### Environment Variables di Vercel
Tambahkan pada Project → Settings → Environment Variables:

- `DATABASE_URL`: connection string PostgreSQL dari Neon (gunakan pooled connection string, SSL aktif).
- `ADMIN_TOKEN`: token admin rahasia yang bebas kamu tentukan. Gunakan nilai yang sama saat login di `/admin`.

Pilih **Production** (tambahkan Preview bila menguji preview deployment), simpan, lalu lakukan **Redeploy**.

Jangan gunakan prefix `VITE_` untuk kedua variabel tersebut. Jangan commit atau membagikan nilainya.

### Database schema
Endpoint API akan membuat tabel yang dibutuhkan secara otomatis dari `neon/schema.sql` ketika pertama kali dipanggil. Tabel: `orders`, `promos`, `sold_out_products`, dan `newsletter`. Kode promo awal `JATUHCINTA` dibuat otomatis.

### Development lokal
Secara default, `npm run dev` memakai penyimpanan lokal browser. Untuk menguji API Neon secara lokal, jalankan backend serverless melalui Vercel CLI dan set `DATABASE_URL` serta `ADMIN_TOKEN` pada environment shell; jangan menaruh rahasia pada variabel `VITE_`.
