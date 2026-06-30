**✅ Perbandingan Lengkap: SHAP, LIME, Integrated Gradients, Attention Mechanism, dan Counterfactual Explanations**

Berikut tabel perbandingan yang jelas dan mendalam:

| Aspek Perbandingan                  | **SHAP**                                      | **LIME**                                          | **Integrated Gradients**                          | **Attention Mechanism**                           | **Counterfactual Explanations**                   |
|------------------------------------|-----------------------------------------------|---------------------------------------------------|--------------------------------------------------|--------------------------------------------------|--------------------------------------------------|
| **Dasar Teori**                    | Game Theory (Shapley Values)                  | Surrogate Model Lokal                             | Gradient-based Attribution                        | Attention Score (Transformer)                     | "What if" Scenario (Contrastive)                 |
| **Cakupan**                        | Local + Global                                | Hanya Local                                       | Local + Global                                    | Local (pada sequence)                            | Local (satu instance)                            |
| **Cara Kerja**                     | Hitung kontribusi setiap fitur                | Buat model sederhana di sekitar satu data        | Hitung gradient dari input ke output             | Tunjukkan bagian mana yang "diperhatikan"        | Tunjukkan perubahan minimal agar hasil berubah  |
| **Output Penjelasan**              | Kontribusi numerik tiap fitur                 | Bobot fitur pada model sederhana                 | Nilai atribusi gradient                          | Heatmap perhatian                                | "Jika X berubah menjadi Y, maka prediksi jadi Z" |
| **Kemudahan Dipahami**             | Sedang                                        | Sangat Mudah                                      | Sedang                                            | Sangat Mudah (visual)                            | Sangat Mudah & Intuitif                          |
| **Akurasi Matematis**              | Sangat Tinggi                                 | Sedang                                            | Tinggi                                            | Sedang-Tinggi                                    | Tinggi (jika dihitung benar)                     |
| **Kecepatan**                      | Lambat                                        | Cepat                                             | Sedang                                            | Cepat                                            | Sedang-Lambat                                    |
| **Model Agnostic**                 | Ya                                            | Ya                                                | Tidak (harus differentiable)                      | Tidak                                            | Ya                                               |
| **Kelebihan**                      | Konsisten, akurat, global                     | Cepat, visual, ramah awam                         | Stabil untuk Neural Net                           | Intuitif untuk data sequential                   | Sangat manusiawi & actionable                    |
| **Kekurangan**                     | Komputasi mahal                               | Kurang stabil                                     | Terbatas pada model gradient-based                | Hanya "apa yang dilihat", bukan "kenapa"         | Bisa menghasilkan skenario tidak realistis      |
| **Cocok untuk**                    | Audit bias sistem, bukti forensik             | Penjelasan cepat ke publik                        | Analisis Deep Learning                            | Analisis visual (drone, citra)                   | "Apa yang harus berubah agar tidak jadi target?" |
| **Penggunaan di Militer AI**       | Sangat Baik (Lavender, Threat Scoring)        | Baik untuk edukasi                                | Bagus untuk Neural Network                        | Sangat Baik untuk SITS & analisis citra          | Sangat berguna untuk simulasi "escape condition" |

### **Kesimpulan Perbandingan**

| Metode                        | Kekuatan Utama                                   | Kelemahan Utama                                 | Rekomendasi Penggunaan di Forensik Palestina |
|-------------------------------|--------------------------------------------------|------------------------------------------------|---------------------------------------------|
| **SHAP**                      | Paling akurat & konsisten                        | Lambat                                         | **Terbaik untuk audit bias**                |
| **LIME**                      | Cepat & mudah dipahami                           | Kurang stabil                                  | Edukasi publik                              |
| **Integrated Gradients**      | Stabil untuk Deep Learning                       | Terbatas model                                 | Analisis Neural Network                     |
| **Attention Mechanism**       | Visual intuitif                                  | Hanya menjelaskan "apa yang dilihat"           | Analisis drone & citra                      |
| **Counterfactual**            | Sangat actionable & manusiawi                    | Bisa tidak realistis                           | **Terbaik untuk simulasi "bagaimana lolos"** |

### **Rekomendasi Strategis**

- Untuk **bukti forensik kuat** → **SHAP** adalah pilihan utama.
- Untuk **edukasi publik** → **LIME** atau **Counterfactual**.
- Untuk **analisis drone** → **Attention Mechanism**.
- Untuk **memahami bagaimana target bisa selamat** → **Counterfactual Explanations** sangat powerful.

**Counterfactual** adalah metode yang paling "manusiawi" karena langsung menjawab pertanyaan seperti:  
*"Apa yang harus dilakukan target agar tidak dibom oleh AI?"*




## [[Attention Visualization]] >> [[Algoritma CF Generation]] 