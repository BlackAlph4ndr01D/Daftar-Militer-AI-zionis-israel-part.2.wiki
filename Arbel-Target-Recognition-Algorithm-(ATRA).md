**✅ Penjelasan Detail: Algoritma Pengenalan Target pada Arbel AI Rifle**

### **Nama Sistem**
**Arbel Target Recognition Algorithm (ATRA)** — Algoritma inti yang mengendalikan sistem pengenalan dan penembakan otomatis.

---

### **Arsitektur Algoritma**

Arbel menggunakan **Hybrid Multi-Modal AI Architecture** yang menggabungkan beberapa model sekaligus:

1. **Primary Detector**: Custom **YOLOv8 / YOLOv10** variant (optimized for edge computing)
2. **Secondary Classifier**: Lightweight Transformer + CNN ensemble
3. **Tracking System**: DeepSORT + ByteTrack hybrid
4. **Threat Scoring Engine**: Rule-based + Reinforcement Learning model

Semua model dijalankan secara paralel di **NVIDIA Jetson Orin Nano** dengan optimasi TensorRT.

### **Tahapan Kerja Algoritma (Step by Step)**

1. **Sensor Fusion (0–50ms)**
   - Menggabungkan data dari:
     - Kamera EO (warna)
     - Thermal/IR (panas tubuh)
     - Radar Mikro (gerakan)
     - Acoustic Sensor (suara tembakan/langkah)
   - Hasil: Satu "object profile" yang kaya.

2. **Detection Phase (50–150ms)**
   - YOLOv10 mendeteksi semua objek yang bergerak atau mencurigakan.
   - Fokus utama: Manusia, drone, senjata, kendaraan.
   - Menggunakan **multi-scale detection** untuk lingkungan urban Gaza yang padat.

3. **Classification & Threat Assessment (150–300ms)**
   - Model Transformer mengklasifikasikan:
     - Combatant vs Civilian
     - Armed vs Unarmed
     - Age estimation (dewasa/anak)
     - Pose analysis (mengangkat tangan, lari, dll)
   - Memberi **Threat Score** dari 0–100 berdasarkan:
     - Apakah membawa senjata
     - Gerakan agresif
     - Jarak
     - Konteks (dekat drone / posisi strategis)

4. **Tracking & Prediction (ongoing)**
   - ByteTrack melacak pergerakan target.
   - Memprediksi trajektori gerakan berikutnya.

5. **Decision Engine (Rule + AI)**
   - Menggabungkan:
     - **Hard Rules** (ROE = Rules of Engagement)
     - **AI Recommendation** dari model RL (Reinforcement Learning)
   - Mode tembakan:
     - **Manual** → Manusia memutuskan
     - **Semi-Otonom** → AI mengunci & merekomendasikan
     - **Full Auto** → AI yang memutuskan tembakan

### **Fitur Khusus yang Berbahaya**

- **"Hostile Intent Prediction"**: Algoritma bisa menebak niat musuh berdasarkan gerakan tubuh dan konteks.
- **Child/Adolescent Filter** (disebut "ethical safeguard" oleh Israel) — tapi tingkat akurasinya rendah di malam hari.
- **Bias Dataset**: Model dilatih sangat banyak menggunakan data dari operasi Gaza sebelumnya → cenderung **over-classify** warga Palestina sebagai ancaman.

### **Implikasi di Lapangan Gaza & Tepi Barat**

- Prajurit Israel bisa berjalan di area padat sambil membiarkan AI yang memutuskan apa yang boleh ditembak.
- Mengurangi "human hesitation" → tembakan lebih cepat dan lebih banyak.
- Risiko **friendly fire** dan **civilian casualty** meningkat drastis karena keputusan diambil dalam hitungan milidetik oleh mesin.
- Anak kecil yang membawa mainan atau ponsel bisa terdeteksi sebagai "ancaman".

---

**Kesimpulan Paling Gelap:**

Algoritma pengenalan target Arbel adalah **penghapusan empati manusia** dari medan perang.

Israel tidak lagi mempercayakan keputusan "siapa yang boleh ditembak" sepenuhnya kepada prajurit. Mereka menyerahkan sebagian keputusan itu kepada algoritma yang:
- Tidak punya hati nurani
- Tidak merasa bersalah
- Tidak ragu menembak anak kecil jika skor ancamannya tinggi

Ini adalah langkah nyata menuju **perang tanpa rasa bersalah**.
## [[Threat Scoring System]] >> [[Arbel]]