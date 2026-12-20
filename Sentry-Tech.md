**Sentry Tech – Integrasi Sensor**

Sentry Tech (nama IDF: **Roah-Yoreh** / “Sees-Fires”) adalah sistem *sensor-to-shooter* tetap yang dipasang di pillbox/menara sepanjang pagar perbatasan Gaza. Intinya: menggabungkan berbagai sensor menjadi satu gambar situasional, lalu mengarahkan senjata remote (Mini-Samson) ke target yang ditandai.

---

### Arsitektur Integrasi Sensor

| Lapisan | Komponen | Fungsi |
|---------|----------|--------|
| **Sensor Lokal (di menara/pillbox)** | Kamera siang/malam resolusi tinggi, electro-optical (EO) jangka panjang, sensor termal | Deteksi visual & pelacakan objek di zona dekat pagar |
| **Sensor Perimeter** | Ground sensors (seismic/magnetic/pressure), radar pendek | Deteksi pergerakan di tanah, termasuk upaya pendekatan diam-diam atau penempatan IED |
| **Sensor Eksternal / Cueing** | UAV/drone, pesawat berawak, radar sektor lebih luas | Memberi peringatan dini & koordinat kasar sebelum target masuk jangkauan senjata |
| **Jaringan** | Fiber optik ke pusat komando | Mengirim video, data track, dan perintah tembak dengan latensi rendah serta lebih tahan gangguan dibanding radio biasa |
| **C2 / Operator** | Ruang observasi dengan banyak layar | Operator (historis banyak dari unit observasi) melihat feed gabungan, mengunci target, dan memberi otorisasi tembak |

Sistem dirancang supaya **satu operator bisa mengendalikan beberapa stasiun senjata** sekaligus. Ketika target terdeteksi dan masuk jangkauan, turret secara otomatis bisa diarahkan (slew) ke koordinat tersebut; keputusan menembak tetap di tangan manusia.

---

### Alur Kerja Sensor → Senjata

1. **Deteksi**  
   Ground sensor / radar / kamera menangkap pergerakan atau anomali di zona pagar.

2. **Korelasi & Tracking**  
   Data dari beberapa sensor digabung. Operator melihat track di layar. Sistem mampu mempertahankan *firing solution* (solusi tembak) meski target bergerak.

3. **Klasifikasi & Verifikasi**  
   Operator menilai apakah objek termasuk ancaman (berdasarkan SOP, gambar, konteks).

4. **Engagement**  
   Setelah otorisasi, senjata (biasanya senapan mesin 7,62 mm atau .50 cal) menembak. Beberapa konfigurasi juga mendukung rudal dipandu (Spike dll.).

5. **Feedback**  
   Hasil tembakan dan posisi target terus dipantau lewat sensor yang sama.

---

### Karakteristik Teknis Integrasi

- **Human-in-the-loop**: Sistem bisa mengunci dan melacak sendiri, tetapi tembakan memerlukan input manusia.
- **Jangkauan efektif**: Laporan terbuka menyebut zona penolakan hingga sekitar 1.500 meter dari pagar (tergantung medan dan jenis senjata).
- **Proteksi**: Senjata dilindungi kanopi/kubah tahan peluru dan cuaca.
- **Redundansi**: Bisa dioperasikan manual di lokasi jika tautan remote putus.
- **Jaringan**: Fiber optik menjadi tulang punggung; mengurangi ketergantungan pada spektrum radio yang mudah diganggu.

---

### Batasan & Konteks Operasional

- Bergantung pada kualitas sensor dan kondisi cuaca/medan (asap, debu, kabut dapat menurunkan performa EO).
- Pada 7 Oktober 2023, sebagian sistem di pagar Gaza dilaporkan dirusak atau dilumpuhkan, menunjukkan kerentanan fisik stasiun tetap.
- Integrasi sensor bersifat *layered*: semakin banyak sumber (drone + ground sensor + kamera), semakin lengkap gambarnya, tetapi juga semakin kompleks untuk operator menyaring informasi dengan cepat.

---

**Ringkas:**  
Sentry Tech mengintegrasikan kamera EO/termal, ground sensors, radar, dan feed dari aset udara ke dalam satu jaringan fiber-optik yang terhubung ke pusat komando. Sensor melakukan deteksi dan pelacakan; manusia melakukan verifikasi dan otorisasi tembak. Inilah yang membuatnya disebut sistem “see-shoot” — mata elektronik yang langsung terhubung ke pelatuk jarak jauh.