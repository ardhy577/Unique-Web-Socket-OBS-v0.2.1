# Unique Web Socket OBS

Panel lokal untuk menyiapkan grafis siaran di OBS Studio. Periksa grafis di **Preview**, lalu kirim ke Browser Source melalui **Tayangkan Lapisan**.

## Unduh v0.2.1

Unduh **Unique-Web-Socket-OBS-v0.2.1-Public.zip** dari bagian **Releases** di GitHub. Ekstrak paket utama, lalu ekstrak ZIP yang sesuai dengan komputer Anda.

| Platform | ZIP di dalam paket | Buka setelah diekstrak |
|---|---|---|
| Windows x64 | `Unique-Web-Socket-OBS-v0.2.1-Windows-x64.zip` | `Unique-Web-Socket-OBS.exe` |
| macOS Apple Silicon atau Intel | `Unique-Web-Socket-OBS-v0.2.1-macOS.zip` | `Unique Web Socket OBS.app` |

Kedua paket menyertakan Python. Jalankan aplikasi di komputer yang sama dengan OBS Studio. Di Windows, simpan EXE bersama folder `app` dan `runtime`. Di Mac, biarkan Terminal yang dibuka aplikasi berjalan selama overlay digunakan. Paket macOS belum dinotariskan Apple. Peluncuran paket di Windows dan macOS belum diverifikasi langsung pada sistem operasi tersebut.

## Pasang overlay di OBS

1. Jika server versi lama masih berjalan, hentikan terlebih dahulu. Buka aplikasi. Panel operator berada di <http://127.0.0.1:8765/>.
2. Di scene OBS, tambahkan sumber **Browser** atau **Peramban**. Masukkan URL di bawah dengan **lebar 1920** dan **tinggi 1080**.
3. Letakkan Browser Source di atas kamera atau video pada daftar sumber. Pastikan sumber terlihat di scene aktif.
4. Di panel, pilih lapisan, centang **Tampil di Preview**, lalu klik **Tayangkan Lapisan** saat tampilannya sudah sesuai.

```text
http://127.0.0.1:8765/obs-program?v=0.2.1
```

Gunakan URL overlay di OBS saja. Aplikasi menerima satu panel operator dan satu Browser Source pada saat yang sama. Untuk mempertahankan grafis saat berganti scene, gunakan kembali Browser Source yang sama dan biarkan opsi penonaktifan saat sumber tersembunyi serta refresh saat scene aktif dalam keadaan mati.

## Gunakan saat siaran

| Lapisan | Isi dan kontrol |
|---|---|
| **Lower Third Acara** | Judul, foto, dan keterangan acara. |
| **Lower Third Pelengkap** | Nama pembicara, keterangan opsional, dan logo acara. |
| **Logo Studio** | Gambar, ukuran, posisi, dan opasitas. |
| **Label LIVE** | Teks dan gaya label dengan visibilitas manual. |
| **Running Text** | Satu pesan per baris, dengan pengaturan kecepatan dan gaya. Saat ticker sedang berjalan, pembaruan menunggu akhir putaran. Pilih **Ganti Sekarang** untuk menerapkannya segera. |

Pada lower third, judul atau nama dan keterangan punya font, ukuran, serta warna masing-masing. Untuk gambar, pilih rasio asli, persegi, sudut membulat, atau bulat. Gunakan **Sembunyikan dari Program** untuk menghapus satu lapisan dari tayangan.

Draf tersimpan di profil browser yang sama pada alamat panel yang sama. Saat pindah komputer, siapkan ulang draf dan gambar. Jika Browser Source dimuat ulang, grafis mulai transparan. Gunakan **Muat Program Terakhir ke Preview** bila tersedia, lalu tayangkan lapisan kembali.

## Jika overlay kosong

- Periksa aplikasi masih berjalan dan panel menunjukkan **Browser Source terhubung**.
- Pastikan URL panel dibuka di browser dan URL overlay dipasang di OBS. Tutup tab tambahan yang memakai URL overlay.
- Periksa visibilitas dan urutan sumber di OBS. Setelah tersambung, klik **Tayangkan Lapisan** untuk grafis yang dicentang di Preview.
- Jika port 8765 sudah dipakai, hentikan proses versi lama sebelum membuka aplikasi lagi.

## Verifikasi unduhan

`SHA256SUMS.txt` berisi checksum kedua ZIP platform. Di Windows, gunakan `Get-FileHash -Algorithm SHA256 <nama-zip>`. Di macOS, gunakan `shasum -a 256 <nama-zip>`. Bandingkan hasilnya dengan baris yang sesuai.

Dikembangkan untuk kebutuhan grafis siaran Unique Capture Studio. Lisensi Python dan websockets disertakan dalam paket distribusi masing-masing.
