# Deploy Apparelsae Next.js ke Shared Hosting

App ini membutuhkan runtime Node.js karena ada API route untuk checkout, Midtrans webhook, dan AI Studio. Jangan upload langsung isi folder ini ke `public_html` sebagai static site, karena fitur pembayaran dan AI tidak akan jalan.

## Cara deploy di cPanel dengan Setup Node.js App

1. Upload dan ekstrak `apparelsae-shared-hosting-standalone.zip` ke folder app, contoh:
   `~/apparelsae`
2. Di cPanel buka **Setup Node.js App**.
3. Buat app baru:
   - Node.js version: 18 atau 20
   - Application mode: Production
   - Application root: folder hasil ekstrak, misalnya `apparelsae`
   - Application startup file: `server.js`
   - Application URL: pilih domain/subdomain website
4. Di bagian **Environment Variables**, isi:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `MIDTRANS_SERVER_KEY`
   - `NEXT_PUBLIC_MIDTRANS_CLIENT_KEY`
   - `MIDTRANS_IS_PRODUCTION`
   - `NEXT_PUBLIC_MIDTRANS_IS_PRODUCTION`
   - `OPENAI_API_KEY`
   - `NEXT_PUBLIC_WA_NUMBER`
   - `NEXT_PUBLIC_SITE_URL`, contoh `https://domainmu.com`
5. Klik **Restart** app.
6. Set Midtrans Payment Notification URL ke:
   `https://domainmu.com/api/midtrans/webhook`

## Catatan penting

- File `.env.local` dan `openai-key.txt` tidak dimasukkan ke ZIP deploy.
- Kalau shared hosting kamu tidak punya fitur Node.js App, app ini tidak bisa berjalan penuh di hosting tersebut. Pilihan paling mudah adalah deploy ke Vercel lalu arahkan domain dari hosting ke Vercel.
- Kalau hosting meminta command startup, gunakan:
  `node server.js`

