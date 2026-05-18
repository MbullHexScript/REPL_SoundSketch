# REPL Sound - Strudel Live Coding

Koleksi kode live coding untuk **Strudel REPL** yang menghasilkan soundscape musik elektronik yang dinamis dan immersive.

## 📋 Daftar File

### `sketch-001.js`
Sebuah komposisi multi-layer yang menggabungkan drum, bass, chord, melody, dan atmospheric elements.

**Komponen:**
- **DRUM** - TR-909 beat pattern dengan kick, snare, dan hi-hat
- **BASS** - Sawtooth synth dengan filter LP dan distortion
- **CHORDS** - Triangle wave dengan reverb untuk harmoni
- **MAIN MELODY** - Sine wave melodi dengan room effect
- **TENSION PAD** - Supersaw synth yang slow untuk background texture
- **ATMOSPHERE** - Noise ambient yang subtle

## 🎵 Cara Menggunakan

1. Buka [Strudel REPL](https://strudel.cycles/)
2. Copy-paste kode dari file `.js` ke dalam editor
3. Tekan **Ctrl + Enter** untuk menjalankan
4. Sesuaikan parameter (`gain`, `lpf`, `room`, dll) untuk customisasi

## 🎛️ Parameter Umum

| Parameter | Fungsi |
|-----------|--------|
| `gain()` | Mengatur volume |
| `lpf()` | Low-pass filter |
| `room()` | Reverb effect |
| `distort()` | Distortion effect |
| `slow()` | Memperlambat pattern |
| `bank()` | Memilih sound bank |

## 📝 Catatan

- Semua kode menggunakan **CPS (Cycle Per Second)** yang diatur di 0.6
- Gunakan fitur live-coding untuk eksperimen dan improvisasi real-time

---
**Created:** May 19, 2026
