# Stok Kitchen — Scooter Coffee (Paket Siap Upload GitHub)

## Isi Paket ZIP
1. `index.html` — Aplikasi web utama (**Stock Opname Kitchen** & **List Order Supplier**) dengan fitur kontrol kunci tanggal dari server untuk semua user.
2. `manifest.json`, `icon.svg`, `sw.js` — Pendukung PWA agar bisa di-install ke layar utama HP Android/iOS.
3. `supabase_setup.sql` — Skrip SQL untuk membuat seluruh tabel, kebijakan keamanan (RLS), Realtime, dan fungsi kunci tanggal di project Supabase baru.
4. `supabase/functions/kitchen-stock-admin/index.ts` — Kode Edge Function untuk verifikasi password admin dan membuka/mengunci tanggal mana pun di server.

---

## Langkah Setup dari Nol

### 1. Setup Database di Supabase Baru
1. Buat project baru di **Supabase**, lalu buka menu **SQL Editor**.
2. Salin seluruh isi file `supabase_setup.sql` dan klik **Run**.

### 2. Deploy Edge Function Admin di Supabase
1. Buka menu **Edge Functions** di dashboard Supabase, lalu buat function baru bernama **`kitchen-stock-admin`**.
2. Tempelkan kode dari file `supabase/functions/kitchen-stock-admin/index.ts` dan klik **Deploy**.
3. Masuk ke menu **Edge Functions → Secrets** (atau **Project Settings → Edge Functions**), tambahkan secret baru:
   - Name: `ADMIN_PASSWORD`
   - Value: *(isi dengan password admin pilihan Anda)*

### 3. Hubungkan URL & Key ke `index.html`
1. Di dashboard Supabase, buka **Project Settings → API**.
2. Salin **Project URL** dan **Publishable / anon key**.
3. Buka `index.html` (sekitar baris 366), lalu ganti:
   ```js
   const SUPABASE_URL = "https://GANTI-PROJECT-ID-ANDA.supabase.co";
   const SUPABASE_KEY = "GANTI-DENGAN-PUBLISHABLE-KEY-BARU-ANDA";
   ```

### 4. Upload ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload file `index.html`, `manifest.json`, `icon.svg`, dan `sw.js` ke root repository tersebut.
3. Aktifkan **Settings → Pages → Branch: `main` / `/ (root)`**.

---

## Cara Kerja Kontrol Kunci Tanggal oleh Admin
- **Tanggal hari ini:** Terbuka otomatis bagi user biasa hingga user menekan tombol **🔒 Kunci Selesai Input** atau berganti hari.
- **Tanggal lampau:** Terkunci otomatis di server bagi user biasa.
- **Membuka tanggal mana pun:** Admin masuk ke **🔐 Menu Admin**, pilih tanggal target pada bagian **🔓 Kontrol Kunci Tanggal (Semua User)**, lalu klik **🔓 Buka Kunci User**. Status langsung tersinkron secara *real-time* ke semua HP staf tanpa perlu *refresh* halaman.
