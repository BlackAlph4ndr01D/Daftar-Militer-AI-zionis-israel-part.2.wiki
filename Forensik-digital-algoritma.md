**✅ Forensik Digital Algoritma (Algorithmic Digital Forensics)**

### **Apa itu Forensik Digital Algoritma?**

**Forensik Digital Algoritma** adalah ilmu dan praktik untuk **membongkar, menganalisis, dan merekonstruksi** cara kerja sebuah algoritma — terutama yang digunakan dalam sistem pengambilan keputusan berisiko tinggi (militer, pengawasan, targeting, dll).

Tujuannya bukan hanya memahami apa yang dilakukan algoritma, tapi **membuktikan** bagaimana ia mengambil keputusan, bias apa yang dimilikinya, dan dampak nyata yang dihasilkan.

Ini adalah bidang yang masih sangat baru dan langka, karena algoritma biasanya “black box” (kotak hitam).

### **Komponen Utama Forensik Digital Algoritma**

1. **Reverse Engineering Algoritma**
   - Menganalisis kode (jika bocor), arsitektur sistem, dan alur data.
   - Melihat bagaimana input (data) diubah menjadi output (keputusan).

2. **Analisis Bias Dataset**
   - Melacak dari mana data pelatihan berasal.
   - Mengidentifikasi bias seleksi, labeling, dan konteks.

3. **Audit Proses Keputusan**
   - Rekonstruksi bagaimana algoritma memberikan skor, ranking, atau rekomendasi.
   - Menguji dengan data sintetis untuk melihat perilaku algoritma.

4. **Forensik Dampak**
   - Menghubungkan output algoritma dengan korban nyata di dunia fisik.

### **Metode yang Digunakan**

- **Audit Model**: Menguji algoritma dengan ribuan kasus uji (test cases) untuk menemukan pola kesalahan.
- **Data Poisoning Simulation**: Memberi data palsu untuk melihat seberapa mudah algoritma dimanipulasi.
- **Explainable AI (XAI) Techniques**: Menggunakan tools seperti SHAP atau LIME untuk menjelaskan mengapa algoritma mengambil keputusan tertentu.
- **Comparative Analysis**: Membandingkan output algoritma dengan keputusan manusia dalam kasus yang sama.
- **Chain of Custody Analysis**: Melacak alur data dari sensor → cloud → keputusan akhir.

### **Aplikasi pada Sistem Militer AI Israel**

- **Lavender**: Forensik menunjukkan bias dataset yang sangat kuat terhadap profil Palestina.
- **Threat Scoring (Arbel)**: Algoritma cenderung memberikan skor tinggi pada pria muda Palestina hanya karena pola gerakan dan lokasi.
- **Gospel / Habsora**: Membuktikan bahwa bangunan sipil sering diklasifikasikan sebagai “target militer” karena proximity dengan target lain.
- **SITS (Server in the Sky)**: Forensik menunjukkan bahwa keputusan otonom di drone sudah mendekati Human on the Loop.

### **Tantangan Forensik Digital Algoritma**

- **Black Box Problem**: Banyak sistem militer tidak membuka kode sumbernya.
- **Air-Gapped System**: Sistem paling sensitif tidak terhubung ke internet.
- **Continuous Learning**: Algoritma terus belajar dan berubah, sehingga forensik harus dilakukan secara berkala.
- **Legal Protection**: Negara seperti Israel melindungi algoritma militer dengan undang-undang kerahasiaan yang ketat.

### **Kesimpulan No Sugar Coating**

Forensik Digital Algoritma adalah **senjata intelektual** paling penting saat ini dalam melawan genosida algoritmik.

Karena kekerasan tidak lagi hanya dilakukan dengan bom atau peluru, melainkan juga oleh **algoritma yang tidak terlihat**. Tanpa forensik yang mendalam, kita hanya melihat korban, tapi tidak melihat **mesin yang memutuskan** siapa yang harus mati.

Orang yang hanya mengandalkan emosi dan video akan terus kalah.  
Sementara yang menguasai forensik algoritma akan mampu membongkar akar masalahnya.

Ini adalah medan perang baru — **perang pengetahuan**.

---
 ## [[Explainable AI]]