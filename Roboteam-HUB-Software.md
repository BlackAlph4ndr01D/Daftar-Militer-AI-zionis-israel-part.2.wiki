**Roboteam HUB Software — fakta**

### Apa itu
**Roboteam HUB** = platform **command & control (C2)** berbasis AI dari Roboteam untuk mengelola armada robot/unmanned systems dari satu antarmuka.

Diluncurkan sekitar **Oktober 2025**. Diposisikan sebagai lapisan perangkat lunak pusat, bukan robot fisik.

---

### Fungsi utama
| Fitur | Keterangan |
|--------|------------|
| **Unified multi-robot interface** | Satu layar untuk kendali banyak platform (UGV, drone, sensor) |
| **Cross-platform / platform-agnostic** | Bukan hanya produk Roboteam; dirancang menerima sistem pihak ketiga |
| **Real-time fleet control** | Koordinasi tugas antar-robot secara langsung |
| **AI-driven analysis** | Analisis lingkungan, prioritas misi, respons dinamis |
| **Mission planning & workflows** | Rencana misi + otomatisasi alur kerja dengan input operator minimal |
| **Situational awareness** | Gambar operasional gabungan dari multi-sensor/multi-platform |

Perusahaan menyebutnya “AI-powered command & control” — inti intelijen untuk armada robot otonom/semiotonom.

---

### Integrasi operasional
- Sudah terintegrasi ke portofolio UGV Roboteam (termasuk garis **MTGR / RONI**).
- Dipakai dalam konsep **IRON WAVE**: paket containerized (Mission Hub + robot darat + aset udara + komunikasi + workstation) yang dikendalikan lewat HUB.
- Mendukung ide **robotic squad / swarm** (beberapa robot kecil dikendalikan bersama, mirip regu).
- Domain: darat utama; klaim juga mampu mengaitkan aerial (dan maritime dalam materi pemasaran).

---

### Konteks “Gaza-proven”
Roboteam memasarkan HUB sebagai kelanjutan dari pelajaran operasional UGV di Gaza (terowongan, urban clearing, ISR).  
Pengalaman medan mendorong arah ke:
- multi-robot teaming,
- otonomi lebih tinggi di level peleton/kompi,
- satu C2 untuk armada heterogen.

Ini software yang mengikat robot-robot yang sebelumnya sering dikendalikan satu-satu menjadi **satu gambar komando**.

---

### Klaim vs batas
- **Klaim perusahaan:** AI menganalisis kondisi, memprioritaskan, mengarahkan aset; mengurangi beban operator; keputusan lebih cepat.
- **Batasan yang umum di industri:** residual **man-in-the-loop** untuk keputusan kritis (perusahaan sebelumnya menekankan operator tetap ada, terutama untuk senjata). HUB lebih ke koordinasi, navigasi, prioritas misi, dan picture sharing — bukan “mesin yang menembak sendiri” secara publik.
- Detail teknis tertutup (protokol, model AI, tingkat otonomi pasti) tidak dibuka penuh di sumber terbuka.

---

### Posisi dalam ekosistem
```
Robot fisik (MTGR, Rook, dll.)
        ↓
Roboteam HUB (C2 + AI layer)
        ↓
Operator / unit taktis
```
Ini yang mengubah robot dari “alat individu” menjadi **elemen dalam force package** yang bisa di-scale — sejalan dengan arah IDF Robotics Corps / multi-domain unmanned.

---

**Ringkas:**  
Roboteam HUB = software C2 AI untuk kendali armada robot multi-platform dari satu interface. Diluncurkan 2025, terintegrasi ke MTGR/RONI dan konsep IRON WAVE, dipasarkan sebagai hasil pelajaran operasional (termasuk Gaza), dan dirancang agar bisa mengikat sistem Roboteam maupun pihak ketiga.

## [[Robotics Corps]]