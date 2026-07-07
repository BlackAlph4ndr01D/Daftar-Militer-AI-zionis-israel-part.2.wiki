**Product Quantization (PQ) di FAISS  **

### **Apa Itu Product Quantization?**

Product Quantization adalah teknik **kompresi vektor** canggih yang dikembangkan Meta (Facebook) untuk melakukan pencarian similarity sangat cepat pada database vektor besar. Ini adalah salah satu inti dari FAISS.

**Inti Ideanya:**
Alih-alih menyimpan dan mencari vektor asli yang besar (misalnya embedding wajah 512 dimensi), PQ memecah vektor tersebut menjadi bagian-bagian kecil, lalu menggantinya dengan kode yang jauh lebih ringkas.

#### **Cara Kerja Secara Detail:**

1. **Vector Splitting**  
   Vektor asli (contoh: 512 dimensi) dibagi menjadi **m sub-vector** (biasanya 8, 16, atau 32 bagian).  
   Contoh: 512D → 16 sub-vector @ 32 dimensi masing-masing.

2. **Codebook Generation**  
   Untuk setiap sub-vector, dilakukan K-Means clustering untuk membuat **codebook** (daftar centroid).  
   Biasanya setiap codebook punya 256 centroid (8-bit).

3. **Quantization**  
   Setiap sub-vector diganti dengan indeks centroid terdekat.  
   Jadi satu sub-vector 32 dimensi yang aslinya butuh 128 byte, kini hanya butuh **1 byte**.

4. **Asymmetric Distance Computation**  
   Saat pencarian, FAISS tidak menghitung jarak asli, tapi jarak antara vektor query dengan kode yang sudah dikuantisasi. Ini jauh lebih cepat.

**Hasil Kompresi**:  
Vektor 512D bisa dikompresi dari ~2KB menjadi hanya **8–32 byte** (kompresi 60–250x).

### **Hubungan dengan NameTag di Meta Glasses**

NameTag menggunakan **IVFPQ** (Inverted File + Product Quantization) — varian PQ yang paling populer.

- Kamera mengambil wajah → diubah jadi embedding vector.
- Vector tersebut dicari kecocokannya dengan database kontak menggunakan FAISS + PQ.
- PQ memungkinkan pencarian di **jutaan embedding wajah** dilakukan dalam milidetik di kacamata.

Tanpa PQ, NameTag akan terlalu lambat dan boros memori untuk dijalankan di perangkat wearable.

### **Hubungan dengan Palestina & Aktivis Pro-Palestina**

Ini adalah bagian yang paling berbahaya:

- **Mass Biometric Collection**  
  PQ memungkinkan NameTag bekerja cepat dan efisien. Artinya, jutaan orang yang memakai Meta Glasses bisa mengumpulkan data wajah Palestina secara otomatis dan diam-diam.

- **Di Tepi Barat**:  
  Pemukim Zionis atau tentara IDF yang memakai Meta Glasses bisa langsung mengenali aktivis, demonstran, atau warga biasa di jalan. Data ini langsung masuk ke sistem Wolf Pack / Blue Wolf.

- **Aktivis Pro-Palestina di Socmed**:  
  Banyak aktivis yang sering muncul di video, live, atau foto publik. Data wajah mereka sudah ada di database Meta. Dengan NameTag, orang yang memakai kacamata ini bisa langsung mengidentifikasi aktivis di dunia nyata hanya dengan melihat wajahnya.

- **Real-time Tracking**:  
  PQ membuat pencarian sangat cepat, sehingga memungkinkan **real-time identification** di kerumunan, demonstrasi, atau checkpoint.

**Risiko Konkrit:**
- Aktivis yang sering muncul di medsos sangat mudah di-doxxing dan di-track gerakannya di lapangan.
- Data biometrik yang terkumpul bisa langsung disuplai ke sistem AI militer Israel (Lavender, Wolf Pack).
- Membuat ruang gerak aktivis di dunia nyata semakin sempit dan berbahaya.

**Kesimpulan Tajam:**

Product Quantization adalah teknologi yang membuat **surveillance biometrik massal menjadi murah, cepat, dan scalable**. 

Meta tidak menciptakan NameTag hanya untuk "kenalan di pesta". Mereka menciptakannya agar pengenalan wajah menjadi sesuatu yang biasa dilakukan jutaan orang setiap hari. 

Bagi Palestina dan aktivis pro-Palestina, ini berarti era baru pengawasan:  
Kamu tidak perlu lagi dicari oleh drone atau CCTV. Cukup ada satu orang yang memakai Meta Glasses di dekatmu, maka wajah dan identitasmu bisa langsung dikenali dan direkam.

Ini adalah **senjata surveillance yang sangat halus dan efektif**.
 
## [[FAISS]]