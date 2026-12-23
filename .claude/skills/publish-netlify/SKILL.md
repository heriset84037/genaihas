---
name: publish-netlify
description: Panduan menyimpan perubahan dan mempublikasikan microsite ini ke internet lewat GitHub dan Netlify. Gunakan saat diminta publish, upload, deploy, update situs, commit, push, atau cek kenapa situs belum berubah.
---

# Publish microsite ke internet (GitHub + Netlify)

Jelaskan setiap langkah dalam Bahasa Indonesia sederhana. Jalankan perintah
satu per satu dan tunjukkan hasilnya. Minta persetujuan pengguna sebelum
`git push` pertama kali.

## Sebelum publish, cek dulu
1. `index.html` ada di root folder dan bisa dibuka dengan Live Server tanpa error.
2. Tidak ada rahasia di file mana pun: cari kata `key`, `token`, `password`,
   `secret`, `sk-`. Jika ketemu, berhenti dan beri tahu pengguna.
3. Tidak ada data pribadi atau data pelanggan asli.

## Pertama kali (repository belum ada)
1. Cek `git --version`. Jika belum terpasang, minta pengguna memasang Git dari
   https://git-scm.com lalu membuka ulang VS Code.
2. Jalankan `git init`, `git add .`, `git commit -m "Microsite materi Hari 1"`.
3. Pengguna membuat repository kosong di github.com (tanpa README), lalu
   memberikan URL-nya. Jalankan:
   `git branch -M main`, `git remote add origin <URL>`, `git push -u origin main`.
   Login GitHub dilakukan sendiri oleh pengguna di jendela browser yang muncul.
4. Arahkan pengguna ke app.netlify.com → Add new site → Import an existing
   project → GitHub → pilih repository → Publish directory: `.` (titik),
   Build command: kosong → Deploy.

## Update berikutnya
1. `git status` untuk melihat file yang berubah, jelaskan isinya.
2. `git add .` lalu `git commit -m "<pesan singkat dari pengguna>"`.
3. `git push`. Netlify memperbarui situs otomatis dalam 1–2 menit.

## Jika situs belum berubah
- Cek `git log -1` dan `git status`: apakah commit sudah di-push.
- Minta pengguna membuka Netlify → Deploys dan membaca status deploy terakhir.
- Minta pengguna memuat ulang halaman dengan Ctrl+Shift+R.

Jangan pernah menyimpan token GitHub atau Netlify di file atau menampilkannya.
