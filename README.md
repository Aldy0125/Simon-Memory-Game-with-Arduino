# Simon Memory Game with Arduino

Simon Memory Game with Arduino adalah proyek permainan memori berbasis Arduino Uno. Pada game ini, pemain harus mengingat dan menekan urutan tombol sesuai dengan LED yang menyala. Setiap LED memiliki bunyi berbeda dari buzzer, dan skor permainan ditampilkan menggunakan 7-segment display.

Proyek ini dibuat menggunakan Wokwi Simulator sebagai media simulasi rangkaian dan pemrograman Arduino.

## Project Description

This project is an Arduino-based Simon Memory Game using LEDs, push buttons, buzzer, 7-segment display, and 74HC595 shift registers. The game tests the player's memory by generating a random sequence of lights and sounds that must be repeated correctly.

## Components Used

Komponen yang digunakan pada proyek ini:

- Arduino Uno
- 4 LED
- 4 Push Button
- Buzzer / Speaker
- 2 Digit 7-Segment Display
- 2 IC 74HC595 Shift Register
- Jumper Wires
- Wokwi Simulator

## How It Works

Cara kerja proyek ini cukup sederhana:

1. Arduino membuat urutan LED secara acak.
2. LED akan menyala satu per satu dan buzzer akan mengeluarkan nada yang berbeda.
3. Pemain harus menekan tombol sesuai dengan urutan LED yang menyala.
4. Jika urutan tombol benar, skor akan bertambah.
5. Setelah pemain berhasil menyelesaikan satu level, Arduino akan menambahkan urutan LED baru.
6. Jika pemain salah menekan tombol, permainan akan berakhir.
7. Saat game over, buzzer akan mengeluarkan suara khusus dan skor akan di-reset.

## Main Features

- Random LED sequence generation
- Button input detection
- Buzzer sound feedback
- Score display using 7-segment display
- 74HC595 shift register for display control
- Game over sound effect
- Level-up sound effect
- Wokwi simulation support

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| LED 1 | D9 |
| LED 2 | D10 |
| LED 3 | D11 |
| LED 4 | D12 |
| Button 1 | D2 |
| Button 2 | D3 |
| Button 3 | D4 |
| Button 4 | D5 |
| Buzzer | D8 |
| 74HC595 Data Pin | A0 |
| 74HC595 Latch Pin | A1 |
| 74HC595 Clock Pin | A2 |

## File Structure

```text
Simon-Memory-Game-with-Arduino/
├── sketch.ino
├── pitches.h
├── diagram.json
└── README.md