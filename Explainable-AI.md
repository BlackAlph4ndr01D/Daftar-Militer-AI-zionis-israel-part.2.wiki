**✅ Penjelasan Detail: Teknik Explainable AI (XAI)**

### **Apa itu Explainable AI?**

**Explainable AI (XAI)** adalah kumpulan metode dan teknik untuk membuat **keputusan AI dapat dipahami, dijelaskan, dan dipertanggungjawabkan** oleh manusia.

Tujuannya adalah mengubah AI dari “black box” (kotak hitam) menjadi sistem yang transparan, sehingga kita bisa menjawab:
- Mengapa AI mengambil keputusan ini?
- Faktor apa yang paling berpengaruh?
- Apakah keputusan ini adil atau bias?

Ini sangat penting di sistem berisiko tinggi seperti **militer, pengawasan, dan targeting**.

### **Teknik Explainable AI Utama**

Berikut teknik yang paling relevan dan sering digunakan:

| Teknik                        | Tingkat Kesulitan | Cara Kerja Singkat | Kelebihan | Kekurangan | Kegunaan di Militer AI |
|-------------------------------|-------------------|--------------------|-----------|------------|------------------------|
| **LIME**                      | Rendah-Sedang     | Membuat model sederhana lokal di sekitar satu prediksi | Mudah dipahami, cepat | Hanya penjelasan lokal | Menganalisis satu target di Lavender |
| **SHAP** (Shapley Values)     | Sedang-Tinggi     | Menghitung kontribusi setiap fitur menggunakan teori permainan | Sangat akurat & konsisten | Komputasi berat | Mengukur pengaruh lokasi HP, pola komunikasi |
| **Feature Importance**        | Rendah            | Menunjukkan fitur mana yang paling berpengaruh | Sangat cepat | Tidak jelas interaksi antar fitur | Analisis cepat bias dataset |
| **Counterfactual Explanations** | Sedang          | “Apa yang harus berubah agar keputusan berbeda?” | Sangat intuitif | Kadang tidak realistis | “Apa yang harus dilakukan target agar tidak dibom?” |
| **Attention Visualization**   | Tinggi            | Menunjukkan bagian mana yang “diperhatikan” AI (pada gambar/teks) | Bagus untuk visual | Sulit untuk model sangat kompleks | Analisis drone SITS |
| **Partial Dependence Plot**   | Sedang            | Menunjukkan hubungan antara satu fitur dengan output | Mudah divisualisasikan | Hanya satu-dua variabel | Melihat pengaruh usia/lokasi terhadap skor ancaman |

### **Penerapan pada Sistem Militer AI Israel**

- **Lavender & Threat Scoring**: SHAP paling sering digunakan untuk melihat faktor apa yang paling menentukan skor ancaman (misalnya: lokasi HP di area “hotspot”, pola komunikasi malam hari, usia pria muda).
- **Gospel (Habsora)**: Attention map digunakan untuk menjelaskan mengapa sebuah bangunan diklasifikasikan sebagai target militer.
- **Arbel AI Rifle**: Counterfactual explanations bisa menjawab “apa yang harus dilakukan target agar tidak ditembak otomatis”.
- **SITS (Server in the Sky)**: Kombinasi LIME + Attention untuk menjelaskan keputusan drone di udara.

### **Manfaat Forensik Digital**

- Membuktikan **bias sistemik** (contoh: etnis Palestina lebih berpengaruh daripada keberadaan senjata).
- Menunjukkan apakah keputusan **sistematis** atau acak.
- Memberikan bukti hukum untuk kasus kejahatan perang di ICC.
- Membantu aktivis memahami “bagaimana” mesin membunuh, bukan hanya “berapa” korban.

### **Tantangan Besar**

- Militer Israel (dan negara lain) jarang membuka model mereka.
- Ada trade-off: semakin explainable, biasanya semakin rendah akurasinya.
- Banyak sistem militer sengaja dibuat “semi-transparent” untuk menghindari pengawasan hukum.

###  Kesimpulan 

Explainable AI adalah **senjata intelektual** paling penting melawan genosida algoritmik.

Tanpa XAI, kita hanya bisa bilang “banyak sipil mati”.  
Dengan XAI, kita bisa membuktikan **bagaimana algoritma memutuskan** siapa yang harus mati, faktor apa yang paling memengaruhi, dan seberapa besar biasnya.

Ini adalah medan perang baru: **perang untuk membongkar kotak hitam** yang sedang membunuh orang Palestina secara sistematis.

---
 ## [[Kerangka hukum internasional?]] >>  [[SHAP ‐ Audit AI]] 
 