# Samudra Ganas

Game tembak ikan berbahasa Indonesia untuk HP dan komputer. Tanpa proses build.

## Cara menjalankan

Buka `index.html` di browser.

## Mode

- **Sendiri**: koin dan ronde tersimpan di browser.
- **Lawan bot**: 1 sampai 3 bot, tiga tingkat kemampuan.
- **Berdua**: satu layar, dua meriam.
- **Online**: sampai 4 pemain dari HP masing-masing dengan kode 4 huruf atau tautan ajakan, tanpa akun.

## Kontrol

- Sentuh dan tahan laut untuk menembak. Peluru yang meleset hilang.
- Keyboard: panah kiri/kanan membidik, spasi menembak, panah atas/bawah mengganti level, `B` Beku, `K` Kunci, `Esc` jeda.

Koin hanya untuk bermain, tidak bisa dibeli atau diuangkan.

## Mode online

Pemain tersambung langsung lewat WebRTC. [PeerJS](https://peerjs.com) dan server publiknya mempertemukan mereka, dan pembuat ruang menghitung jalannya game, jadi ia harus tetap membuka game. Karena sambungannya langsung, pemain satu ruang bisa mengetahui alamat IP masing-masing. Di sebagian jaringan sambungan bisa gagal.

PeerJS 1.5.4 disertakan di `vendor/` dengan lisensi MIT.
