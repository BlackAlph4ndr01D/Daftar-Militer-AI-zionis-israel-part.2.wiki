 
### 1. Apa isi makalah sebenarnya?
Makalah berjudul *“Simulating Ultrasound Brain Sensing Through the Human Skull: An Open-Source Framework for Wearable BCI Design”* (arXiv:2612.37103, Desember 2026) ditulis oleh **Adam Cohen Hillel** (independent researcher).

Isinya adalah **kerangka simulasi open-source** bernama **twsim**. Tujuannya:
- Mensimulasikan apakah headset ultrasound yang ditempel di pelipis bisa mendeteksi perubahan aliran darah otak (functional ultrasound / fUS) sebagai proksi aktivitas otak, melalui tengkorak manusia.
- Menguji desain probe, filter sinyal, dan pengaruh gerakan kepala terhadap false alarm.
- Hasil utamanya justru menunjukkan **banyak keterbatasan**: gerakan kepala kecil saja (0,30 → 0,45 mm/s) sudah menghasilkan false alarm tinggi (38–48%), dan tidak ada receiver yang mencapai target deteksi 80% dalam 5 detik di bawah kondisi motion yang stabil. Sensitivitas absolut pada manusia masih “unvalidated”.

Ini **bukan** teknologi yang sudah jadi dan digunakan untuk “membaca pikiran”. Ini alat simulasi untuk peneliti agar bisa menguji desain headset sebelum membuat prototipe fisik.

Kode open-source-nya ada di GitHub: `adamcohenhillel/ultrasound-brain-sensing-simulator`.

### 2. Siapa Adam Cohen Hillel?
Dari situs pribadinya dan profil publik:
- Pendiri [[Gruchka Games]] (perusahaan game mobile Israel yang cukup besar di pasar lokal).
- Menjalani wajib militer IDF dan bertugas di **salah satu unit cyber keamanan elit** sebagai system & security engineer (dia sendiri tidak menyebutkan nama unit secara spesifik, tapi latar belakang cyber elite IDF biasanya mengarah ke Unit 8200 atau unit sejenis).
- Setelah dinas, pindah ke London, jadi founding member Cado Security (kemudian diakuisisi Darktrace), lalu aktif di proyek open-source AI/hardware (Omi, Adeus, Suna, dll.).

Jadi klaim “mantan tentara Angkatan Pertahanan Israel” **benar secara faktual**. Namun dia merilis karya ini sebagai peneliti independen, open-source, dan publik — bukan sebagai pengungkapan rahasia militer.

### 3. Apakah ini “teknologi Israel untuk membaca pikiran kita”?
**Tidak.**

- Functional ultrasound (fUS) adalah bidang riset internasional yang sudah ada bertahun-tahun (kelompok Mickael Tanter di Perancis, Caltech, dll.). Beberapa penelitian bahkan sudah menunjukkan decoding niat gerakan pada monyet dan (dengan cranial window) pada manusia.
- Teknologi yang dibahas di sini masih sangat jauh dari “membaca pikiran” (thoughts, speech content, dll.). Yang diukur adalah perubahan aliran darah otak (hemodinamik), yang merupakan sinyal tidak langsung dan kasar dibandingkan EEG/fMRI, apalagi implant seperti Neuralink.
- Makalah ini justru menekankan kesulitan teknis (motion artifact, false alarm tinggi, variasi anatomi tengkorak). Penulis sendiri menulis bahwa sensitivitas absolut pada manusia belum tervalidasi.
- Tidak ada bukti publik bahwa IDF atau lembaga Israel manapun sudah mengerahkan sistem ultrasound wearable untuk surveillance “membaca pikiran” warga sipil.

Klaim “mengungkap teknologi yang digunakan Israel untuk membaca pikiran kita” adalah **overclaim / framing konspiratif** yang umum muncul ketika ada peneliti Israel dengan latar belakang militer merilis sesuatu yang berhubungan dengan BCI atau neuroimaging.

### 4. Konteks yang lebih luas
Penelitian BCI non-invasif (ultrasound, fNIRS, EEG advanced, dll.) memang sedang berkembang pesat di banyak negara, termasuk Israel, AS, Tiongkok, dan Eropa. Latar belakang Unit 8200/cyber IDF memang menghasilkan banyak talenta di bidang AI, signal processing, dan cybersecurity yang kemudian masuk industri swasta atau riset. Namun jarak antara “simulasi open-source tentang deteksi aliran darah otak” dengan “sistem operasional membaca pikiran” sangat jauh.

**Kesimpulan singkat:**
Makalah ini nyata, open-source, dan ditulis oleh mantan personel cyber IDF. Isinya adalah alat simulasi untuk desain BCI ultrasound wearable, yang justru menunjukkan tantangan teknis besar. Klaim bahwa ini adalah pengungkapan teknologi Israel yang sudah dipakai untuk “membaca pikiran kita” tidak didukung oleh isi makalah maupun bukti publik yang ada.

# **Batasan Teknologi Brain-Computer Interface (BCI) Saat Ini**

Teknologi BCI masih jauh dari kemampuan “membaca pikiran” secara bebas seperti yang sering digambarkan di media atau teori konspirasi. Berikut batasan utama berdasarkan kondisi teknologi per akhir 2026:

### 1. Resolusi Spasial dan Kedalaman Sinyal (Trade-off Invasif vs Non-Invasif)

| Jenis BCI              | Resolusi Spasial          | Kedalaman          | Risiko                  | Keterbatasan Utama |
|------------------------|---------------------------|--------------------|-------------------------|--------------------|
| **Invasif** (implant, Neuralink, Utah Array) | Sangat tinggi (sel tunggal) | Langsung di korteks | Bedah, infeksi, jaringan parut | Elektroda menurun kualitasnya dari waktu ke waktu |
| **Semi-invasif** (ECoG) | Tinggi                     | Permukaan otak     | Bedah                   | Masih invasif |
| **Non-invasif** (EEG, fNIRS, ultrasound, MEG) | Rendah–sedang              | Terbatas           | Sangat rendah           | Sinyal sangat lemah & terdistorsi oleh tengkorak |

Tengkorak manusia meredam sinyal listrik dan ultrasound secara signifikan. Inilah alasan utama mengapa BCI non-invasif masih kesulitan mendapatkan sinyal yang stabil dan bermakna.

### 2. Bandwidth Informasi yang Sangat Terbatas
- BCI terbaik saat ini hanya mampu mentransfer informasi dalam orde **beberapa bit per detik** (sering hanya 1–5 bit/detik pada kondisi terbaik).
- Bandingkan dengan komunikasi normal manusia (bicara) yang mencapai ratusan bit per detik.
- Saat ini BCI terutama digunakan untuk:
  - Kontrol kursor sederhana
  - Pilihan biner (ya/tidak)
  - Kontrol prostesis dasar
  - Spelling lambat (huruf demi huruf)

Membaca isi pikiran kompleks (kalimat, gambar mental, emosi detail) masih jauh di luar kemampuan saat ini.

### 3. Masalah Gerakan dan Artefak (Sangat Relevan dengan Makalah Ultrasound)
Makalah Adam Cohen Hillel (twsim) menunjukkan dengan jelas masalah ini:
- Gerakan kepala sekecil 0,15 mm/s saja sudah bisa menghasilkan **false alarm tinggi** (38–48%).
- Perubahan aliran darah otak yang ingin dideteksi sangat lemah dibanding noise akibat gerakan.
- Bahkan dengan kalibrasi dan spatial filtering, tidak ada receiver yang mencapai target deteksi 80% dalam waktu 5 detik di bawah kondisi motion yang stabil.

Masalah serupa juga terjadi pada EEG dan fNIRS: kedipan mata, ketegangan otot, gerakan rahang, dan bahkan detak jantung bisa mengacaukan sinyal.

### 4. Keterlambatan (Latency) dan Jenis Sinyal
- **Sinyal listrik** (EEG, ECoG, implant): relatif cepat (milidetik), tapi noisy.
- **Sinyal hemodinamik** (fUS, fNIRS, fMRI): mengukur perubahan aliran darah → ada **keterlambatan 2–6 detik** setelah aktivitas saraf terjadi. Tidak cocok untuk kontrol real-time yang sangat cepat.

### 5. Variabilitas Individu dan Kebutuhan Kalibrasi
- Setiap otak berbeda (anatomi, ketebalan tengkorak, pola aktivitas).
- Model yang dilatih pada satu orang biasanya buruk performanya pada orang lain.
- Banyak sistem masih membutuhkan sesi kalibrasi panjang dan harus dikalibrasi ulang secara berkala.

### 6. Daya Tahan dan Biokompatibilitas (Khusus Implant)
- Elektroda invasif sering mengalami penurunan kualitas sinyal dalam hitungan bulan hingga beberapa tahun karena jaringan parut (gliosis) dan reaksi tubuh.
- Masalah jangka panjang soal keamanan, daya baterai, dan infeksi masih menjadi tantangan besar.

### 7. Batasan Etika, Privasi, dan Keamanan
- Risiko pembacaan data otak tanpa persetujuan.
- Kerentanan terhadap serangan siber (brainjacking).
- Belum ada regulasi internasional yang matang mengenai kepemilikan data otak.

### Ringkasan Status Saat Ini (2026)

| Kemampuan                          | Status                          |
|------------------------------------|---------------------------------|
| Kontrol kursor / prostesis sederhana | Sudah cukup matang (klinis)    |
| Komunikasi dasar bagi pasien lumpuh | Sudah digunakan                 |
| Membaca isi pikiran kompleks       | Belum memungkinkan              |
| BCI non-invasif yang andal & portabel | Masih riset, banyak keterbatasan |
| “Membaca pikiran” dari jarak jauh  | Tidak ada bukti ilmiah          |

**Kesimpulan:**  
Teknologi BCI saat ini paling berguna untuk membantu pasien dengan kelumpuhan berat. Untuk masyarakat umum, terutama versi non-invasif (termasuk ultrasound yang dibahas di makalah tersebut), masih terbentur masalah sinyal lemah, noise gerakan, bandwidth rendah, dan keterbatasan fisika tengkorak manusia. Klaim bahwa sudah ada teknologi yang mampu “membaca pikiran” secara andal dan tersembunyi masih termasuk berlebihan dan tidak didukung bukti ilmiah yang ada.

# **Mekanisme Kalibrasi BCI (Brain-Computer Interface)**

Kalibrasi adalah proses menyesuaikan sistem BCI agar bisa mengenali pola sinyal otak milik **satu individu** secara akurat. Tanpa kalibrasi, performa BCI biasanya sangat buruk karena setiap otak berbeda.

### Mengapa Kalibrasi Diperlukan?

Sinyal otak bersifat sangat individual dan tidak stasioner (berubah dari waktu ke waktu). Perbedaan yang memengaruhi sinyal antara lain:

- Ketebalan dan bentuk tengkorak
- Posisi elektroda / probe
- Strategi mental yang digunakan pengguna
- Kondisi fisiologis (kelelahan, konsentrasi, emosi, kafein, dll.)
- Noise dan artefak

Karena itu, model yang dilatih pada orang A hampir selalu buruk jika langsung dipakai pada orang B.

### Langkah-langkah Umum Kalibrasi BCI

Berikut alur kalibrasi yang paling umum digunakan (terutama pada BCI berbasis EEG dan sejenisnya):

1. **Persiapan**
   - Pemasangan sensor (elektroda EEG, array ultrasound, implant, dll.)
   - Pemeriksaan kualitas sinyal (impedance check pada EEG, coupling check pada ultrasound)

2. **Perekaman Data Latihan (Training Data)**
   - Pengguna diminta melakukan tugas mental atau motorik tertentu secara berulang, misalnya:
     - Membayangkan menggerakkan tangan kiri / kanan
     - Membayangkan kaki atau lidah
     - Memfokuskan perhatian pada huruf yang berkedip (P300 speller)
     - Melakukan gerakan nyata (untuk motor imagery)
   - Setiap tugas diberi label (misalnya: “kelas kiri”, “kelas kanan”, “idle”)
   - Biasanya berlangsung 10–30 menit, tergantung sistem

3. **Pra-pemrosesan Sinyal**
   - Filtering (menghilangkan noise frekuensi tinggi/rendah)
   - Penghilangan artefak (kedipan mata, gerakan otot, dll.)
   - Segmentasi data berdasarkan waktu tugas

4. **Ekstraksi Fitur (Feature Extraction)**
   - Mengambil ciri khas dari sinyal, contohnya:
     - Power spektral di pita frekuensi tertentu (mu dan beta rhythm)
     - Common Spatial Patterns (CSP)
     - Fitur waktu-frekuensi
     - Pada ultrasound: perubahan daya echo darah di region tertentu

5. **Pelatihan Model (Classifier Training)**
   - Algoritma pembelajaran mesin dilatih membedakan kelas-kelas tersebut
   - Algoritma umum: LDA, SVM, Random Forest, Convolutional Neural Network, Riemannian Geometry, dll.
   - Kadang juga mengoptimalkan spatial filter sekaligus

6. **Validasi dan Penyesuaian**
   - Menguji model pada data yang belum pernah dilihat
   - Jika akurasi rendah, sesi kalibrasi diulang atau parameter disesuaikan
   - Beberapa sistem modern memakai **adaptive learning** (model terus diperbarui saat digunakan)

7. **Penggunaan Operasional (Online)**
   - Setelah kalibrasi, sistem mulai menerjemahkan sinyal otak secara real-time menjadi perintah

### Jenis-jenis Kalibrasi

| Jenis Kalibrasi              | Penjelasan                                                                 | Kelebihan                     | Kekurangan                      |
|-----------------------------|-----------------------------------------------------------------------------|-------------------------------|---------------------------------|
| **Supervised (klasik)**     | Pengguna melakukan tugas berlabel                                           | Akurasi tinggi                | Memakan waktu & melelahkan     |
| **Unsupervised / Zero-training** | Sistem mencoba menyesuaikan tanpa label yang jelas                     | Lebih nyaman pengguna         | Akurasi biasanya lebih rendah  |
| **Transfer Learning**       | Memakai model dari orang lain lalu menyesuaikan sedikit                     | Kalibrasi lebih cepat         | Masih butuh data individu      |
| **Adaptive / Online**       | Model terus belajar sambil digunakan                                        | Mengatasi perubahan sinyal    | Risiko drift jika salah update |
| **Few-shot / Minimal**      | Hanya butuh sedikit contoh (beberapa detik–menit)                           | Sangat praktis                | Masih dalam pengembangan       |

### Contoh Kalibrasi pada Modalitas Berbeda

- **EEG Motor Imagery**: Biasanya 20–40 trial per kelas (kiri/kanan). Sering memakai CSP + LDA.
- **P300 Speller**: Pengguna fokus pada huruf yang diinginkan sambil huruf berkedip. Sistem belajar pola gelombang P300 individu.
- **Implant (Neuralink dll.)**: Kalibrasi lebih singkat karena sinyal jauh lebih bersih, tapi tetap dibutuhkan untuk memetakan neuron ke gerakan/intent.
- **Ultrasound (seperti di makalah twsim)**: Disebutkan “one second of echo calibration”. Ini adalah kalibrasi baseline singkat untuk menyesuaikan karakteristik gema terhadap anatomi dan posisi probe saat itu, agar perubahan aliran darah bisa dibedakan dari noise gerakan.

### Tantangan Utama dalam Kalibrasi

- **Waktu**: Sesi kalibrasi yang panjang membuat pengguna lelah dan menurunkan kualitas data.
- **Non-stationarity**: Sinyal otak berubah dalam hitungan menit hingga jam, sehingga model cepat usang.
- **User training vs System training**: Kadang pengguna juga harus belajar “cara berpikir” yang menghasilkan sinyal jelas (co-adaptation).
- **Generalization**: Sulit membuat sistem yang langsung bekerja pada orang baru tanpa kalibrasi.

### Tren Terkini (2026)

Peneliti sedang giat mengurangi beban kalibrasi melalui:
- Transfer learning antar-subjek
- Meta-learning
- Self-supervised learning
- Domain adaptation
- Kalibrasi berbasis sedikit contoh (few-shot)

Tujuannya adalah mendekati “plug-and-play” BCI, di mana sistem bisa langsung digunakan dengan kalibrasi minimal atau bahkan tanpa kalibrasi formal.

**Kesimpulan singkat**:  
Kalibrasi BCI pada dasarnya adalah proses “mengenalkan” pola otak unik seseorang kepada sistem melalui data berlabel, lalu melatih model agar bisa membedakan niat atau keadaan mental tersebut. Semakin invasif dan bersih sinyalnya, semakin mudah dan cepat kalibrasinya. Pada BCI non-invasif (termasuk ultrasound), kalibrasi tetap menjadi salah satu bottleneck terbesar.

## [[Fasilitas Mini Gaza]]