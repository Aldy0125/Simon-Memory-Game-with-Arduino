# Permainan ingatan Simon dengan Arduino

Pemain mengulang urutan cahaya dan suara menggunakan empat tombol. Setiap LED memiliki nada berbeda sehingga pemain bisa mengingat urutan lewat warna maupun bunyi.

## Rangkaian

Simulasi Wokwi ini menggunakan Arduino Uno, empat LED, empat tombol, buzzer atau pengeras suara, penampil tujuh segmen dua digit, dua IC register geser 74HC595, dan kabel penghubung. Kedua IC mengendalikan tampilan skor.

## Cara bermain

1. Arduino membuat urutan acak, lalu menyalakan LED satu per satu disertai nada.
2. Tekan tombol sesuai urutan tadi.
3. Jika urutannya benar, skor bertambah, nada kenaikan tingkat terdengar, dan Arduino menambahkan satu langkah baru.
4. Jika salah, permainan berakhir dengan nada khusus dan skor kembali ke awal.

## Konfigurasi pin

| Komponen | Pin Arduino |
|---|---|
| LED 1 | D9 |
| LED 2 | D10 |
| LED 3 | D11 |
| LED 4 | D12 |
| Tombol 1 | D2 |
| Tombol 2 | D3 |
| Tombol 3 | D4 |
| Tombol 4 | D5 |
| Buzzer | D8 |
| Masukan data 74HC595 | A0 |
| Pengunci data 74HC595 (latch) | A1 |
| Pulsa penggeser 74HC595 (clock) | A2 |

Pin data membawa nilai bit. Pulsa penggeser memindahkan bit ke dalam register. Setelah data siap, pulsa pengunci memperbarui keluaran yang mengendalikan tampilan skor.

![Rangkaian permainan ingatan](sirkuit.png)

## Struktur berkas

```text
Simon-Memory-Game-with-Arduino/
├── sketch.ino
├── pitches.h
├── diagram.json
└── README.md
```
