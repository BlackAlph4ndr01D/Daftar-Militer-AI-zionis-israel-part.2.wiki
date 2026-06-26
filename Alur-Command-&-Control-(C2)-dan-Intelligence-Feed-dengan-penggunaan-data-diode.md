 
 
## 📌 Alur Lengkap

### 1. **Sensor Drone**
- Kamera optik, thermal, radar, dan sinyal komunikasi dikumpulkan.  
- Data mentah ini masuk ke **jaringan internal UAV** yang bersifat tertutup (*air‑gapped*).  

---

### 2. **Air‑Gapped Processing**
- Server militer memproses data: deteksi objek, klasifikasi ancaman, geolokasi.  
- Semua perhitungan dilakukan di jaringan aman tanpa koneksi internet publik.  

---

### 3. **Data Diode Layer**
- Perangkat data diode dipasang di antara **jaringan UAV** dan **pusat komando eksternal**.  
- Fungsinya: **satu arah saja** → data sensor bisa keluar, tapi tidak ada jalur balik.  
- Artinya: pusat analisis bisa menerima feed real‑time, tapi tidak bisa mengirim perintah langsung ke drone.  

---

### 4. **Command & Control (C2)**
- Pusat komando menerima feed sensor lewat jalur diode.  
- Analisis dilakukan di ruang kendali: identifikasi target, situasi lapangan, intelijen tambahan.  
- Perintah ke drone (misalnya “lock target” atau “return to base”) **tidak lewat diode**, tapi lewat kanal aman militer (radio terenkripsi, satcom khusus).  

---

### 5. **Intelligence Feed**
- Data yang keluar dari drone bisa dipakai untuk:  
  - **Intelijen real‑time** → situasi medan, pergerakan musuh.  
  - **Audit & log** → bukti operasi, analisis pasca misi.  
  - **Distribusi terbatas** → ke unit lain tanpa membuka akses balik ke UAV.  

---

## 🎯 Intinya
Data diode di tahap **C2 & intelligence feed** berfungsi sebagai **katup satu arah**:  
- Drone → pusat komando (data keluar).  
- Pusat komando → drone (perintah masuk) **tidak lewat diode**, tapi lewat kanal aman lain.  

Dengan begitu, **musuh atau malware tidak bisa menyusup balik** ke jaringan UAV, meski feed sensor dibagikan ke luar.  
 
---

## [[Hierarki komando AI militer Israel]]
