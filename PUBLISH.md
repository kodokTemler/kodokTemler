# Publish ke GitHub Profile

1. Buat repository **publik** baru di GitHub dengan nama persis: `kodokTemler` (harus sama dengan username).
2. Push isi folder ini ke repo tersebut (branch `main`).

Contoh perintah (jalankan di folder ini):

```powershell
git init
git add .
git commit -m "feat: add profile README"
git branch -M main
git remote add origin https://github.com/kodokTemler/kodokTemler.git
git push -u origin main
```

3. Buka tab **Actions** di repo `kodokTemler/kodokTemler`, lalu jalankan workflow **Generate Snake** (tombol *Run workflow*) sekali agar animasi snake muncul.
4. Edit `README.md` bagian **Sosial Media**: ganti `#` dan `emailkamu@example.com` dengan link/akun kamu.
5. (Opsional, di web GitHub) atur Bio, foto profil, dan pin 6 repo unggulan.

Catatan:
- `github-readme-stats.vercel.app` kadang rate-limit; kalau kartu stats tidak muncul, tunggu sebentar atau deploy instance sendiri/GitHub Action.
- `streak-stats.demolab.com` dan `readme-typing-svg.demolab.com` dipakai karena endpoint-nya stabil.
