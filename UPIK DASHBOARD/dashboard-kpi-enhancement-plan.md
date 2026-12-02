# Dashboard KPI — Enhancement Plan (Mudah)

## Overview

Tambahbaik fail `UPIK DASHBOARD/dashboard-kpi.html` dengan tiga ciri mudah tanpa mengubah struktur sedia ada:

1. **Animasi progress bar** — bar bergerak masuk dari kiri apabila halaman dimuatkan
2. **Tarikh auto** — header papar tarikh hari ini secara automatik
3. **Skor KPI keseluruhan** — paparan skor purata pencapaian semua 6 KPI utama di header

Semua perubahan adalah **CSS + JavaScript sahaja** dalam fail HTML yang sama. Tiada fail baru diperlukan, tiada pergantungan luar.

---

## Sub-Task 1 — Animasi Progress Bar

**Status:** `[x] done`

### Intent
Semua `.prog-fill` pada masa ini statik — terus muncul dengan lebar penuh. Tambah CSS animation supaya bar "slide in" dari kiri (lebar 0% → lebar sebenar) apabila halaman dimuatkan.

### Expected Outcomes
- Setiap progress bar di semua tab (Ringkasan, Inovasi, Geran, Pensyarah) bergerak masuk dengan lancar dalam masa ~1 saat apabila halaman dibuka.
- Animasi hanya berlaku sekali (on load), tidak berulang.

### Todo List
1. Tambah CSS keyframe `@keyframes grow` yang animate `width` dari `0%` ke `100%` (transform scaleX).
2. Tambah class `prog-fill` dengan property `animation: grow 1s ease-out forwards` dan `transform-origin: left`.
3. Gunakan `animation-delay` berbeza untuk setiap bar supaya tidak serentak (0.1s, 0.2s, dll) — boleh gunakan CSS nth-child atau JavaScript untuk set delay.

### Relevant Context
- CSS `.prog-fill` berada di baris **48–49** dalam `<style>`
- Semua `.prog-fill` menggunakan `style="width:XX%;background:..."` inline
- Terdapat `.prog-fill` di Tab 1 (6 cards), Tab 3 (6 cards), Tab 4 (1 card), Tab 5 (6 cards)

---

## Sub-Task 2 — Tarikh Auto di Header

**Status:** `[x] done`

### Intent
Header kini menunjukkan teks statik `Dikemaskini: Disember 2026` dalam `.hdr-sub` dan `Tahun 2026` dalam `.badge`. Tambah JavaScript untuk replace teks ini dengan tarikh sebenar semasa halaman dimuatkan.

### Expected Outcomes
- `.hdr-sub` papar: `Kolej Komuniti · Dikemaskini: [Bulan] [Tahun]` — dalam Bahasa Malaysia (contoh: `Dikemaskini: Disember 2026`)
- `.badge` papar: `Tahun [Tahun semasa]`
- Jika dibuka pada tahun lain, ia akan auto update tanpa edit HTML

### Todo List
1. Tambah `id="hdr-sub-date"` pada elemen `.hdr-sub` dan `id="hdr-year-badge"` pada `.badge`.
2. Dalam `<script>`, tambah fungsi yang bina tarikh dalam BM menggunakan array nama bulan Melayu.
3. Update `innerHTML` kedua-dua elemen menggunakan `Date()` semasa `DOMContentLoaded`.

### Relevant Context
- `.hdr-sub` berada di baris **111**: `<div class="hdr-sub">Kolej Komuniti · Dikemaskini: Disember 2026</div>`
- `.badge` berada di baris **115**: `<span class="badge">Tahun 2026</span>`
- `<script>` sedia ada bermula di baris **1148** — tambah kod dalam blok yang sama

---

## Sub-Task 3 — Skor KPI Keseluruhan

**Status:** `[x] done`

### Intent
Tiada ringkasan tunggal prestasi unit pada masa ini. Tambah skor purata 6 KPI utama (capped pada 100% setiap satu) dalam header sebagai badge baru, dengan warna dinamik berdasarkan skor.

### Expected Outcomes
- Badge baru muncul di header sebelah kanan: contoh `📊 Skor: 93%`
- Warna badge:
  - ≥ 90%: hijau
  - 75–89%: amber
  - < 75%: merah
- Skor dikira daripada 6 KPI Ringkasan: Artikel(94%), Geran(100%), Paten(68%), Pensyarah(72%), Projek(100%), Konf.(103% → cap 100%)

### Calculation
Purata: (94 + 100 + 68 + 72 + 100 + 100) / 6 = **89%**

### Todo List
1. Tambah `id="kpi-score-badge"` pada elemen baru `<span>` di `.hdr-right` (sebelum `.badge` sedia ada).
2. Tambah CSS untuk badge skor dengan warna dinamik (3 class: `.score-green`, `.score-amber`, `.score-red`).
3. Dalam `<script>`, hitung purata 6 nilai KPI (hardcode nilai atau baca dari data-attribute pada setiap KPI card), papar dalam badge, dan set class warna berdasarkan skor.

### Relevant Context
- `.hdr-right` berada di baris **114–117**
- 6 KPI values: 94, 100, 68, 72, 100, 103 (cap semua pada 100)
- CSS `.badge` sedia ada boleh dijadikan asas untuk badge baru
- `<script>` sedia ada di baris **1148**
