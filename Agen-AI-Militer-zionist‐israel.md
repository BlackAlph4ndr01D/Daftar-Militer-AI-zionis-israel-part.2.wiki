### **Agen AI militer Zionis Israel adalah sistem berbasis kecerdasan buatan yang dipakai oleh  militer zionis israel (IOF) untuk mengotomatisasi pengumpulan data, analisis target, dan eksekusi serangan.**

- Sistem ini mengintegrasikan sensor, big data, dan algoritma prediktif sehingga bisa menghasilkan daftar target dalam jumlah besar dengan cepat, namun sering menimbulkan risiko bias dan salah sasaran.  

---

## 🔎 Definisi Agen AI Militer Israel
- **[[AI Division IDF]]**: Unit baru dalam Direktorat C4I & Cyber Defense yang menggabungkan proyek AI militer ke dalam satu struktur operasional. Fokusnya pada big data, cloud, dan software untuk mendukung keputusan tempur.  [autonomyglobal.co](https://www.autonomyglobal.co/new-ai-division-in-idf-fuses-big-data-c4i-and-autonomous-combat-systems/)  
- **[[AI Agents]]**: Sistem otomatis yang mendeteksi peluncur misil, menghasilkan intelijen udara real‑time, dan mempercepat koordinasi serangan. Digunakan dalam operasi di Gaza, Iran, dan Lebanon.  [Asharq Al-Awsat](https://english.aawsat.com/world/5257513-israel-deploys-ai-agents-across-multiple-fronts)  
- **[[AI DSS (Decision Support Systems)]]**: Contoh sistem seperti *Lavender* (menghasilkan daftar target individu), *The Gospel/Habsora* (mesin intelijen dan rekomendasi serangan), dan *Where’s Daddy?* (melacak lokasi target).  [The International Institute for Strategic Studies](https://www.iiss.org/online-analysis/charting-middle-east/2026/04/the-proliferation-of-ai-enabled-military-technology-in-the-middle-east/)  

---

## ⚙️ Fungsi Utama Agen AI
| **Lapisan** | **Fungsi** | **Implementasi Militer Israel** | **Risiko Audit** |
|-------------|------------|---------------------------------|------------------|
| **Perception** | Data ingestion, parsing | Intersepsi CDR seluler, Wi‑Fi, facial recognition (Red Wolf) | Kehilangan validasi asal‑usul data (*Amnesia Provenance*) |
| **Memory** | Vector DB, knowledge graph | Pemetaan jaringan sosial, similarity search | *Graph Poisoning* → korelasi salah menaikkan risiko |
| **Reasoning** | Planning, scoring | Lavender menghitung probabilitas target | *Threshold Manipulation* → ambang batas diturunkan sepihak |
| **Action & Control** | API, C2 integration | Fire Factory → eksekusi serangan | *HITL Degradation* → human oversight jadi formalitas |
| **Observability** | Tracing, evaluasi | Laporan pasca‑serangan, evaluasi bias | *Feedback Blindness* → bukti fisik dihancurkan |

---

## ⚠️ Risiko & Kontroversi
- **Targeting bias**: Sistem seperti *Lavender* menghasilkan puluhan ribu target dalam waktu singkat, sering tanpa verifikasi manusia memadai.  
- **Collateral damage**: Spatial proxies (geohash, Wi‑Fi density) bisa salah mengklasifikasikan warga sipil sebagai target.  
- **Human oversight minim**: Human‑in‑the‑loop hanya diberi waktu 20–30 detik per target, sehingga pengawasan jadi sekadar stempel administratif.  
- **Audit transparency collapse**: Bukti fisik sering dihancurkan, membuat evaluasi pasca‑serangan tidak mungkin dilakukan.  

---
### Lebih lengkap [Agen AI Militer zionist](https://github.com/BlackAlph4ndr01D/xai-audit-protocol/wiki/Agen-AI-Militer-zionist-israel) 