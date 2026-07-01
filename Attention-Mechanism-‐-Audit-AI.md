**✅ Perbandingan Lengkap: SHAP, LIME, Integrated Gradients, dan Attention Mechanism**

Berikut adalah tabel perbandingan yang jelas, tajam, dan mendalam:

| Aspek Perbandingan              | **SHAP**                                      | **LIME**                                          | **Integrated Gradients (IG)**                     | **Attention Mechanism**                              |
|--------------------------------|-----------------------------------------------|---------------------------------------------------|--------------------------------------------------|-----------------------------------------------------|
| **Dasar Teori**                | Game Theory (Shapley Values)                  | Surrogate Model Lokal                             | Gradient-based Attribution                        | Mekanisme Fokus (Transformer Architecture)          |
| **Cakupan Penjelasan**         | Local + Global                                | Hanya Local                                       | Local + Global                                    | Local (pada sequence data)                          |
| **Tujuan Utama**               | Menjelaskan kontribusi setiap fitur          | Menjelaskan satu prediksi dengan model sederhana | Menjelaskan kontribusi gradient fitur            | Menunjukkan bagian mana yang "diperhatikan" model  |
| **Akurasi Matematis**          | Sangat Tinggi & Konsisten                     | Sedang (bisa tidak stabil)                        | Tinggi & Konsisten                                | Sedang-Tinggi (tergantung arsitektur)               |
| **Kecepatan**                  | Lambat                                        | Cepat                                             | Sedang                                            | Cepat (saat inference)                              |
| **Kemudahan Dipahami**         | Sedang                                        | Sangat Mudah                                      | Sedang                                            | Sangat Mudah (visual heatmap)                       |
| **Model Agnostic**             | Ya                                            | Ya                                                | Tidak (harus differentiable)                      | Tidak (khusus untuk model berbasis Attention)       |
| **Kelebihan**                  | Paling adil & akurat untuk forensik           | Cepat, visual, ramah awam                         | Stabil, baik untuk Neural Network                 | Intuitif, bagus untuk data sequential (teks/gambar) |
| **Kekurangan**                 | Komputasi mahal                               | Kurang stabil                                     | Tidak bisa untuk model non-differentiable         | Hanya menjelaskan "apa yang dilihat", bukan "kenapa" |
| **Cocok untuk**                | Audit bias sistem, bukti hukum                | Penjelasan cepat ke publik                        | Analisis Deep Learning                            | Analisis visual pada gambar & teks                  |
| **Penggunaan di Militer AI**   | Sangat Baik (Lavender, Threat Scoring)        | Baik untuk visualisasi satu target                | Bagus untuk model Neural di SITS                  | Sangat Baik untuk analisis citra drone & video      |

### **Kesimpulan Perbandingan**

| Metode                     | Kekuatan Utama                              | Kelemahan Utama                              | Rekomendasi Penggunaan |
|---------------------------|---------------------------------------------|----------------------------------------------|------------------------|
| **SHAP**                  | Akurasi tinggi, konsisten, global           | Lambat                                       | **Forensik mendalam** |
| **LIME**                  | Cepat & mudah dipahami                      | Kurang stabil                                | **Edukasi publik** |
| **Integrated Gradients**  | Stabil untuk Neural Network                 | Terbatas pada model differentiable           | **Analisis Deep Learning** |
| **Attention Mechanism**   | Visual intuitif, cepat                      | Hanya menjelaskan "apa yang dilihat"         | **Analisis visual (drone, citra)** |

### **Rekomendasi Praktis untuk Forensik Militer AI Israel**

- **SHAP** → Paling kuat untuk membuktikan **bias sistemik** (Lavender, Threat Scoring).
- **LIME** → Terbaik untuk membuat **infografis** yang mudah dipahami aktivis.
- **Integrated Gradients** → Cocok jika model menggunakan Neural Network dalam.
- **Attention Mechanism** → Sangat berguna untuk menjelaskan **apa yang dilihat drone** (SITS, Unit 9900).

**Kesimpulan Utama**:  
Tidak ada satu metode yang sempurna. **SHAP** tetap yang paling direkomendasikan untuk forensik serius, sedangkan **Attention Mechanism** paling kuat untuk analisis visual pada drone dan citra.
 
## [[Counterfactual Explanations ‐ Audit AI]]