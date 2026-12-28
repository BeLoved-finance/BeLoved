# BeLoved — Personal Finance

Starter website BeLoved yang dapat di-host sebagai static site di Vercel dan menggunakan Supabase Auth + Postgres.

## Fitur awal
- Daftar akun dan login email/password melalui Supabase Auth
- Data transaksi tersimpan di Supabase, bukan hanya di browser
- Row Level Security (RLS): setiap akun hanya dapat membaca, menambah, mengubah, dan menghapus transaksinya sendiri
- Catat pemasukan/pengeluaran, kategori, tanggal, dan catatan
- Saldo total dan ringkasan bulanan

## 1. Buat project Supabase
1. Buat project baru di https://supabase.com/ (akun dan password dibuat sendiri; jangan kirim password ke ChatGPT).
2. Buka **SQL Editor**, jalankan seluruh isi `schema.sql`.
3. Buka **Project Settings → API** (atau API Keys).
4. Salin Project URL dan `anon` / publishable key. Jangan pernah gunakan `service_role` / secret key di browser.

## 2. Hubungkan website
Buka `index.html` lalu ganti:
- `ISI_SUPABASE_PROJECT_URL`
- `ISI_SUPABASE_ANON_KEY`

dengan URL project dan anon/publishable key milik project Supabase.

## 3. Uji lokal
Buka `index.html` di browser. Untuk pengujian yang lebih konsisten, jalankan server lokal sederhana (misalnya `python -m http.server 8000`) lalu buka `http://localhost:8000`.
Daftarkan akun menggunakan email milik sendiri, konfirmasi email jika diminta, lalu login dan coba simpan transaksi contoh.

## 4. Deploy ke Vercel
1. Buat akun Vercel di https://vercel.com/.
2. Buat repository GitHub dan unggah `index.html` (serta file pendukung bila ada), atau gunakan opsi deploy project dari dashboard.
3. Import repository di Vercel, framework preset **Other**, lalu Deploy.
4. Setelah deploy, buka URL yang diberikan Vercel dan uji login serta transaksi.

## Catatan keamanan penting
- Jangan membagikan password, recovery code, atau Supabase `service_role` key.
- `anon` / publishable key memang dipakai di browser; keamanan data bergantung pada RLS. Jalankan `schema.sql` sebelum dipakai.
- Gunakan password unik dan aktifkan konfirmasi email.
- Untuk revisi, simpan backup/export data terlebih dahulu. Versi awal ini belum menyediakan ekspor/restore transaksi.
- Ini starter awal, belum diaudit keamanan secara profesional dan belum mencakup fitur edit transaksi, ekspor, atau pemulihan akun khusus.
