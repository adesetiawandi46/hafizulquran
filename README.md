# Hafizul Quran

## GitHub dan Vercel
1. Buat repository baru di github.com, lalu "uploading an existing file" dan unggah semua isi folder ini.
2. Di vercel.com pilih Add New > Project, impor repository tersebut.
3. Framework Preset: Other. Tanpa build command. Klik Deploy.

## Supabase (opsional)
1. Buat project, jalankan `schema.sql` di SQL Editor.
2. Aktifkan Authentication > Sign In / Providers > Anonymous sign-ins.
3. Isi `config.js` dengan Project URL dan anon key, lalu unggah ulang ke GitHub.

Tanpa Supabase, tanda hafal tersimpan di browser. Login anonim terikat ke browser itu, jadi belum sinkron antarperangkat.

## Catatan
- Teks: api.alquran.cloud (edisi quran-uthmani). Audio: everyayah.com. Keduanya butuh internet.
- Mikrofon butuh HTTPS (otomatis di Vercel) atau localhost. Pakai Chrome atau Edge. Suara diproses oleh layanan pengenalan suara browser.
