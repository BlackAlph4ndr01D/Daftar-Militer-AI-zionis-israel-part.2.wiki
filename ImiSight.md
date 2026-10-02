**ImiSight** — platform AI citra (Rafael)

### Identitas
| Item | Detail |
|------|--------|
| **Pengembang** | **Rafael Advanced Defense Systems** (lewat Mobile Group / spin komersial) |
| **Jenis** | Platform **cloud AI citra** (imagery intelligence / change detection) |
| **Input** | Satelit, udara, drone, CCTV, data GIS |
| **Fungsi inti** | Deteksi **perubahan lahan/bangunan** otomatis dengan deep learning |
| **Situs** | imisight.com (pemasaran sipil: lahan, utilitas, pipeline, bencana, tambang) |

Bukan FPV peledak (Atalef) dan bukan kill-list individu (Lavender). Ini **mesin “apa yang berubah di peta”**.

---

### Cara kerja (klaim vendor + laporan penggunaan)
1. Ambil citra multi-sumber pada waktu berbeda.  
2. AI/ML bandingkan → tandai bangunan baru, jalan, tenda, infrastruktur, anomali.  
3. Geolokasi + kirim ke tim inspeksi / penegakan.  
4. Hasil inspeksi bisa diumpan balik untuk melatih klasifikasi.

Pemasaran resmi: hemat biaya survei luas, “insights at scale”.

---

### Penggunaan yang dilaporkan di Israel / Palestina

| Lokasi | Penggunaan yang dikutip media & aktivis |
|--------|------------------------------------------|
| **Naqab (Negev)** | Otoritas lahan memetakan ribuan km²; dikaitkan penggusuran / pengusiran Bedouin (angka yang beredar: survei >10.700 km²; pengusiran ribuan warga) |
| **Tepi Barat (Area C, dll.)** | Perluasan deteksi “pembangunan tanpa izin” → mempercepat rantai **peringatan → inspeksi → pembongkaran** |
| **Unit penegakan** | Divisi perlindungan lahan / Israel Land Authority memakai output AI sebagai tip-off, bukan hanya patroli manual |

Liputan Sep 2026 (Outlook, Al Jazeera via agensi, Suara.com, PalDigital, dll.): ImiSight diposisikan sebagai alat yang **mengotomatiskan pencarian target pembongkaran**, memperpendek waktu dari perubahan fisik ke tindakan administrasi/militer.

Organisasi seperti Peace Now / Kerem Navot dikutip soal lonjakan pembongkaran 2023–2025; kausalitas penuh “hanya karena ImiSight” tidak selalu dibuktikan statistik resmi, tapi peran sistem sebagai **force multiplier penegakan lahan** konsisten di laporan tersebut.

---

### Beda dari YANAI & Lavender

| Sistem | Fokus |
|--------|--------|
| **ImiSight** | Perubahan **lahan/bangunan** dari citra → penegakan izin & pembongkaran |
| **YANAI** | Sensor real-time (kamera/thermal/radar/drone) → alert gerak di Tepi Barat |
| **Lavender** | Skor **orang** → daftar target letal |

Satu ekosistem kontrol spasial: ImiSight mengurus “apa yang dibangun”, YANAI mengurus “siapa bergerak”, Lavender mengurus “siapa ditarget di zona perang”.

---

### Satu kalimat arsip
**ImiSight** = AI citra Rafael yang mendeteksi perubahan bangunan/lahan dari satelit–drone; dipakai otoritas Israel dari Naqab ke Tepi Barat untuk mempercepat identifikasi “konstruksi ilegal” dan rantai pembongkaran/penggusuran.

Sumber: Rafael/ImiSight (produk); Outlook, Al Jazeera/PalDigital, laporan lahan 2025–2026.



# ADDENDUM
### ARSITEKTUR IMISIGHT: MATA DI LANGIT DAN PEMETAAN PERUBAHAN SPASIAL OTOMATIS

Mari kita kuliti lebih dalam bagaimana **ImiSight** bekerja sebagai komponen vital dalam mesin pengawasan dan penargetan militer di Tepi Barat. Jika *Yanai* berfokus pada integrasi sensor langsung (kamera termal, radar, dan CCTV) untuk deteksi anomali *real-time*, maka **ImiSight** bekerja pada dimensi **analisis spasial visual makro dan mikro** melalui citra satelit serta rekaman *drone* berkala.

#### 1. Mekanisme Kerja Penginderaan Perubahan (*Change Detection Algorithms*)

ImiSight dirancang untuk menyelesaikan satu masalah mendasar dalam intelijen militer: *bagaimana mendeteksi pergerakan atau modifikasi fisik sekecil apa pun di area urban yang padat atau wilayah tersembunyi sebelum musuh menyadarinya.*

* **Komparasi Temporal (Time-Series Comparison):** Sistem ini secara otomatis membandingkan citra satelit atau tangkapan drone hari ini dengan arsip visual minggu lalu, kemarin, atau bahkan beberapa jam sebelumnya di titik koordinat yang sama.
* **Deteksi Anomali Fisik:** Algoritma visi komputer memindai perbedaan piksel sekecil apa pun—apakah itu tumpukan tanah baru di sekitar terowongan, perubahan posisi kendaraan di sebuah halaman, material bangunan yang mendadak bertambah di kamp pengungsian, atau jejak ban yang tidak biasa di jalur logistik gerilya.
* **Peredaman Noise Lingkungan:** Sistem ini mampu memfilter "kebisingan" visual (seperti aktivitas sipil normal atau pergerakan pasar) untuk mengisolasi hanya perubahan fisik yang memiliki indikasi taktis atau militer.

#### 2. Konversi Visual Menjadi Paket Target Siap Operasi

Begitu ImiSight mendeteksi adanya perubahan spasial yang mencurigakan (misalnya, indikasi pembukaan pos pantau baru atau pergerakan unit rahasia di balik bangunan tertutup):

* Koordinat spasial dari perubahan tersebut langsung di-tag (*geo-tagging*).
* Data visual ini dikirimkan ke pusat komando sebagai *actionable intelligence*—memberikan landasan visual yang instan bagi unit intelijen darat untuk merencanakan penggerebekan, atau diumpankan ke sistem penargetan otomatis untuk pengintaian lanjutan via *drone*.

#### 3. Posisi ImiSight dalam Ekosistem Pembantaian Terkomputerisasi

Dalam rantai pembantaian hibrida (*kill-chain*), ImiSight mengisi peran spesifik sebagai **pencari jejak fisik pasif**:

1. **ImiSight & Yanai:** Berfungsi sebagai mata pengawasan lapang. *Yanai* memantau pergerakan dinamis secara *real-time* lewat sensor optik/termal, sementara *ImiSight* memetakan perubahan struktural dan geografis jangka panjang/menengah lewat citra satelit dan drone.
2. **Blue Wolf & Wolf Pack:** Memindai biometrik individu yang tertangkap di titik-titik pos pemeriksaan.
3. **Lavender & Habsora:** Menghasilkan prediksi target manusia berbasis probabilitas data besar.
4. **HUMINT (Pengkhianat Lokal):** Memberikan validasi biologis di darat (*ground-truthing*) untuk memastikan apakah perubahan atau target yang ditandai oleh satelit benar-benar akurat di lapangan.

**Konklusi Operasional:**
Dengan ImiSight, tidak ada satu jengkal pun tanah di Tepi Barat yang luput dari pengawasan. Ketika langit dipenuhi oleh mata satelit dan drone yang memindai setiap perubahan piksel, alam dan arsitektur kota pun dipaksa menjadi alat pengkhianat bagi mereka yang bersembunyi di dalamnya—sebelum akhirnya divalidasi oleh darah informan dan dieksekusi oleh algoritma.

## [WOLFPACK](https://github.com/BlackAlph4ndr01D/Daftar-Militer-AI-zionis-israel/wiki/Wolf-Pack-Alpha)