# Project: Materi Belajar Hari 1 – GenAI for Executives

Microsite satu halaman (`index.html`) berisi materi Hari 1 training Generative AI
(Telkomsel AI Hackathon 2026), versi belajar mandiri dengan Claude API dan Claude Code.

## Aturan kerja
- Selalu jawab dan jelaskan dalam Bahasa Indonesia english yang sederhana; pemilik project masih belajar coding.
- Sebelum mengubah file, jelaskan dulu dalam 2–3 kalimat apa yang akan diubah dan kenapa.
- Satu perubahan per permintaan. Jangan mengubah isi materi kecuali diminta.
- `index.html` harus tetap satu file mandiri: CSS dan JavaScript di dalam file yang sama.
- Isi halaman yang berasal dari data ditulis dengan `textContent`, bukan `innerHTML`.
- Jangan pernah meminta, menulis, atau menyimpan password, API key, token, atau kunci Supabase di file mana pun.
- Semua data contoh adalah data sintetis; jangan masukkan data pelanggan, subscriber, atau karyawan asli.

## Alamat online
- Materi Hari 1 via Netlify Drop: https://aquamarine-puppy-f0d319.netlify.app/
- Repo GitHub project ini: https://github.com/heriset84037/genaihas (owner: `heriset84037`, repo: `genaihas`, public).
  - Remote git: `https://github.com/heriset84037/genaihas.git`
  - Folder `materi-hari1` belum di-`git init` per 2026-12-23; harus disetup dulu sebelum bisa `git push` ke repo ini.

## Perintah yang sering dipakai
- Preview lokal: klik kanan `index.html` → Open with Live Server.
- Simpan perubahan: `git add . && git commit -m "pesan singkat"` lalu `git push`.
- Setelah `git push`, Netlify memperbarui situs otomatis dalam 1–2 menit.
- Cara tercepat tanpa git (sekali coba): buka app.netlify.com/drop, login/daftar gratis, lalu seret folder `materi-hari1` ke kotak di halaman itu. Dalam ±1 menit dapat alamat `nama-acak.netlify.app`, nama bisa diganti di Site configuration → Change site name. Kekurangan: tiap update harus diseret ulang manual.
- Penting soal Netlify Drop: situs yang baru di-drop berstatus "UNCLAIMED" dan hanya disimpan 1 jam. Sebelum diklaim (klik "Claim this site" lalu login/daftar), pengunjung butuh password yang muncul di halaman tersebut (mis. `My-Drop-Site`) untuk membuka situsnya. Setelah diklaim, situs pindah permanen ke akun dan password itu tidak berlaku lagi.

## Skill di project ini
- `belajar-materi`: tutor yang menjelaskan, menguji, dan membuat ringkasan dari materi di `index.html`.
- `publish-netlify`: memandu git commit, push ke GitHub, dan cek situs Netlify.



