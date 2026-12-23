**Ponsel warga Palestina → UFED (Cellebrite) → Metadata → AI Targeting** adalah rantai yang didokumentasikan dalam laporan open-source, meski tidak selalu sebagai pipeline otomatis tunggal.

### 1. Ekstraksi fisik dengan UFED
Cellebrite (perusahaan Israel) memproduksi **Universal Forensic Extraction Device (UFED)** — alat forensik yang memerlukan akses fisik ke ponsel. Alat ini dapat:
- Membuka kunci perangkat (bahkan yang terenkripsi).
- Mengekstrak konten lengkap: daftar kontak, pesan (termasuk yang dihapus), riwayat lokasi, foto/video, data aplikasi (WhatsApp, Telegram, dll.), log panggilan, riwayat web, password tersimpan, dan metadata perangkat.

Laporan (AFSC Investigate mengutip *Haaretz*, Al Jazeera, dan profil investigasi lainnya) menyatakan bahwa pasukan Israel menggunakan alat Cellebrite untuk memanen data dari **ribuan ponsel** warga Palestina yang ditahan dari Gaza (Oktober 2023 ke depan). Banyak di antara mereka kemudian diakui sebagai sipil, bukan anggota kelompok bersenjata. Data yang diambil mencakup jaringan sosial pribadi, foto keluarga, dan komunikasi terakhir.

 [Cellebrite](https://github.com/BlackAlph4ndr01D/Daftar-Militer-AI-zionis-israel-part.2/wiki/Cellebrite-(UFED)) memiliki hubungan kuat dengan ekosistem keamanan Israel, termasuk rekrutmen dari Unit 8200.

### 2. Metadata yang dihasilkan
Hasil ekstraksi menghasilkan metadata bernilai tinggi:
- Graf sosial (siapa terhubung dengan siapa).
- Pola komunikasi dan frekuensi kontak.
- Riwayat lokasi dan pergerakan.
- Perubahan nomor/perangkat.
- Keanggotaan grup chat.

Data ini digabungkan dengan sumber lain (SIGINT massal Unit 8200, data cloud, pengawasan visual) ke dalam basis data intelijen yang lebih besar.

### 3. Masuk ke sistem AI targeting
Sistem AI seperti **Lavender** (dilaporkan +972 Magazine / Local Call / Guardian) menggunakan fitur-fitur tepat seperti ini untuk memberi skor individu:
- Keberadaan dalam grup WhatsApp bersama anggota yang sudah dikenal.
- Perubahan ponsel/alamat yang sering.
- Pola asosiasi sosial.

Metadata dari ekstraksi UFED memperkaya “training set” dan database real-time yang dipakai model untuk menandai orang sebagai target potensial. Sistem lain (Gospel/Habsora untuk bangunan, serta tools audio/facial recognition) juga memanfaatkan data perangkat yang disita.

### Catatan penting
- UFED adalah alat forensik fisik, bukan spyware jarak jauh seperti Pegasus.
- Tidak ada dokumen publik yang menunjukkan feed otomatis langsung “UFED → Lavender” tanpa intervensi manusia, tetapi data ekstraksi jelas menjadi bagian dari ekosistem data yang mendukung AI targeting.
- Cellebrite secara resmi menyatakan produknya hanya untuk investigasi legal dengan akses fisik, dan menolak mengomentari pelanggan spesifik.

Rantai ini menghubungkan forensik perangkat yang disita dengan skor AI yang mempercepat penargetan, sejalan dengan pola yang sudah dilaporkan pada sistem Unit 8200 dan operasi di Gaza/Tepi Barat.

## [[Paragon]]