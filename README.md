# Queue Visualization (Simulasi Antrian)

## Deskripsi
Program ini merupakan simulasi antrian (queue) menggunakan Python. Program menampilkan proses antrian secara visual di terminal dengan bantuan warna, sehingga lebih mudah dipahami.

Konsep yang digunakan adalah FIFO (First In First Out), yaitu orang yang masuk lebih dulu akan dilayani lebih dulu.

---

## Studi Kasus
Kasus yang digunakan adalah antrian di kasir. Setiap orang yang datang akan masuk ke dalam antrian, kemudian dilayani satu per satu sesuai urutan kedatangan.

---

## Cara Kerja Program
1. Orang masuk ke antrian menggunakan `append()` (enqueue)
2. Orang paling depan akan dilayani terlebih dahulu
3. Setelah selesai, orang tersebut keluar dari antrian menggunakan `popleft()` (dequeue)
4. Proses ini terus berulang sampai antrian kosong

---

## Visualisasi
Program menampilkan antrian dalam bentuk warna:
- Hijau = orang yang sedang dilayani
- Biru = orang yang menunggu dalam antrian
- Putih = tempat kosong

Animasi ditampilkan di terminal dengan pergerakan sederhana setiap beberapa detik.

---

## Penjelasan Kode

### 1. Import Library
```python
import time
import os
from collections import deque
