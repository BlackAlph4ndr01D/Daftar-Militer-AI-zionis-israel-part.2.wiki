## **AI DSS (Decision Support Systems) — Lavender, Gospel/Habsora, Where’s Daddy?**

- Ini tiga sistem yang paling terdokumentasi dalam rantai targeting AI IDF di Gaza. Secara resmi diklaim sebagai **decision support** (bantuan keputusan), bukan senjata otonom. 
- Dalam praktik — menurut kesaksian perwira intelijen yang dipakai +972 Magazine / Local Call — output mesin sering diperlakukan hampir seperti keputusan final, dengan review manusia yang sangat tipis.

---

### 1. Lavender — daftar target individu

**Fungsi:**  
Sistem machine learning yang memberi skor (1–100) pada penduduk Gaza berdasarkan kemungkinan afiliasi dengan sayap militer Hamas / Jihad Islam. Di atas ambang tertentu, orang masuk daftar target.

**Skala:**  
Di minggu-minggu awal perang, sumber intelijen bilang Lavender menandai hingga **±37.000** orang Palestina sebagai tersangka militan.

**Cara kerja (dari kesaksian):**  
- Input: data pengawasan massal (komunikasi, pola perilaku, kontak, dll.).  
- Output: skor + rekomendasi target manusia.  
- Setelah sampling internal diklaim ~90% “akurat”, IDF memberi persetujuan luas untuk memakai daftarnya.  
- Error rate internal yang disebut sumber: sekitar **10%** — artinya ribuan orang bisa salah tandai.

**Human loop dalam praktik:**  
Review sering hanya ±**20 detik** — kadang sekadar memastikan target laki-laki — tanpa wajib memeriksa data mentah mengapa mesin menandai orang itu.

- IOF membantah sebagian klaim dan bilang proses tetap di bawah kontrol manusia serta tidak memakai AI untuk “mengidentifikasi teroris” secara otomatis. 
- Investigasi tetap menjadi rujukan utama publik soal cara kerja sistem ini.

---

### 2. The Gospel / Habsora — target struktur & rekomendasi serangan

**Fungsi:**  
Sistem AI yang menghasilkan rekomendasi target **bangunan/struktur** (bukan individu): dugaan fasilitas militer, terowongan, rumah yang dikaitkan dengan operatif, serta kategori “power targets” (struktur sipil yang diserang dengan logika menekan pihak lawan).

**Pengembang:** Unit 8200 (disebut dalam pelaporan).

**Peran dalam rantai:**  
- Gospel mengisi “target bank” infrastruktur. 
- Bersama Lavender, ini memungkinkan volume target jauh di atas kapasitas analisis manusia tradisional. 
- Sebelum sistem semacam ini, produksi target tahunan jauh lebih rendah; di fase awal perang Gaza, ribuan target bisa dihasilkan dalam hitungan minggu.

**Masalah IHL yang diangkat HRW & investigasi:**  
- Gospel ikut menentukan mana yang dianggap objek militer vs sipil — keputusan inti hukum perang (distinction). 
- Jika data & asumsi bias/tidak lengkap, risiko salah sasaran struktural naik.

---

### 3. Where’s Daddy? — pelacakan ke rumah keluarga

**Fungsi:**  
Sistem pelacakan (sering dikaitkan dengan data lokasi ponsel) yang memberi peringatan ketika individu yang sudah ditandai Lavender **masuk ke lokasi tertentu** — menurut sumber, sering rumah keluarga.

**Logika operasional (dari kesaksian):**  
- Lebih mudah menyerang orang di rumah daripada saat mereka bergerak/di posisi militer. 
- Sistem dirancang untuk menunggu target “pulang”, lalu serangan dilancarkan. 
- Akibatnya: keluarga (termasuk perempuan & anak) ikut berada di zona hantaman.

Sumber intelijen menyebut praktik ini disengaja sebagai opsi pertama untuk banyak target junior:  
bukan menunggu mereka di bangunan militer, melainkan di rumah.

- HRW mengonfirmasi adanya tool dengan fungsi serupa (notifikasi saat target masuk lokasi), meski detail teknis penuh tidak terbuka. 
- Mereka juga menekankan: data lokasi ponsel **bukan** proksi andal untuk memastikan seseorang ada di tempat tertentu — risiko salah sasaran tinggi.

---

### Rantai gabungan (kill chain DSS)

```
Lavender     →  siapa (individu, skor ancaman)
Gospel       →  apa/di mana (bangunan, infrastruktur)
Where’s Daddy? → kapan (saat target di rumah)
        ↓
   Serangan udara / artileri
```

Tambahan yang sering disebut bersamaan: **Fire Factory** (alokasi amunisi, prioritas, jadwal serangan) — memperpanjang otomatisasi dari rekomendasi target ke perencanaan tembakan.

---

### Klaim “Decision Support” vs realitas lapangan

| Klaim formal | Temuan investigasi |
|--------------|-------------------|
| AI hanya membantu analis | Output sering diadopsi massal dengan sedikit cek |
| Human-in-the-loop | Review ±20 detik, kadang hanya cek gender |
| Presisi / kurangi korban sipil | Kebijakan collateral damage longgar untuk target junior (sumber sebut 15–20 sipil per target rendah; lebih tinggi untuk senior) |
| Bukan senjata otonom | Secara teknis DSS, secara efek: volume & tempo yang manusia tidak mampu verifikasi satu per satu |

Ini bukan “robot menembak sendiri”.  
Ini **mesin yang menghasilkan target dalam skala yang membuat verifikasi manusia hampir mustahil** — lalu manusia memberi stempel cepat.

---

### Hubungan langsung dengan Palestina / Gaza

- Lavender memproses data penduduk Gaza secara massal → daftar individu.  
- Gospel menandai struktur di wilayah padat penduduk.  
- Where’s Daddy? mengarahkan serangan ke rumah tinggal.  

Hasil yang terdokumentasi: volume serangan sangat tinggi di fase awal, korban sipil masif, dan pola “rumah keluarga sebagai lokasi serangan pilihan” untuk target yang ditandai AI.

HRW menilai tools digital ini memakai data cacat & perkiraan kasar, sehingga berisiko melanggar prinsip distinction dan precaution hukum humaniter.

---

### Batas bukti

**Kuat:**  
Investigasi +972/Local Call (enam perwira intelijen), liputan Guardian, analisis HRW, pengakuan IDF bahwa ada sistem bantuan targeting (dengan bantahan atas detail “kill list” otomatis).

**Lemah / tertutup:**  
Kode, dataset training, threshold skor resmi, audit error rate independen, rantai komando lengkap siapa yang mengesahkan kebijakan collateral damage.

---

**Ringkas tanpa filter:**  
- Lavender, Gospel, dan Where’s Daddy? adalah DSS yang mengubah data pengawasan massal menjadi rekomendasi target manusia & struktur, lalu waktu serangan. 
- Di Gaza, kombinasi itu memungkinkan tempo dan skala yang sebelumnya tidak mungkin — dengan human oversight yang, menurut kesaksian internal, sering hanya formalitas. 
- Itu inti kontroversinya: bukan karena AI “liar”, tapi karena AI dipakai untuk mempercepat pembunuhan dalam volume tinggi di wilayah sipil, dengan kontrol manusia yang sengaja dibuat sangat tipis.

## [[Agen AI Militer zionist israel]]