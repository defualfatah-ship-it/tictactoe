# Kumpulan Game

Game sederhana berbasis HTML, tanpa instalasi dan tanpa build. Setiap game adalah satu file `index.html`.

| Game | Folder |
|---|---|
| Tic-Tac-Toe (3x3, 6x6, 10x10, lawan komputer 3 tingkat) | `tic-tac-toe/` |
| Tembak Meteor | `tembak-meteor/` |
| Tembak Robot | `tembak-robot/` |
| Sniper Jarak Jauh | `sniper-jarak-jauh/` |
| Kuis Islami | `kuis-islami/` |
| Tangkap Jawaban | `tangkap-jawaban/` |

## Cara menjalankan lokal

Buka `index.html` di browser, lalu pilih game.

## Cara publish dengan GitHub Pages

1. Buat repository baru di GitHub, lalu unggah semua isi folder ini (`index.html` harus ada di root).
2. Buka **Settings** > **Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu beberapa menit. Alamatnya: `https://NAMA-USER.github.io/NAMA-REPO/`

Catatan: skor tertinggi disimpan di `localStorage` browser masing-masing pemain.
