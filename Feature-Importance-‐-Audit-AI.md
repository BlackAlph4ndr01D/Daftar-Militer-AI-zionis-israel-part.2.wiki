**✅ Penjelasan Detail: Feature Importance**

 
## **Feature Importance** adalah teknik sederhana namun sangat berguna dalam Explainable AI untuk menjawab pertanyaan:

> **“Fitur mana yang paling berpengaruh terhadap keputusan model AI?”**

Ini adalah salah satu metode interpretasi paling dasar dan paling sering digunakan, terutama untuk model berbasis pohon keputusan (Decision Tree, Random Forest, XGBoost, dll).

### **Cara Kerja Feature Importance**

Ada beberapa cara menghitungnya, yang paling populer adalah:

1. **Mean Decrease in Impurity (MDI)** – Default di Random Forest
   - Mengukur seberapa besar setiap fitur mengurangi ketidakmurnian (impurity) di setiap split pohon.
   - Semakin besar pengurangan impurity, semakin penting fiturnya.

2. **Permutation Importance**
   - Mengacak nilai satu fitur dan melihat seberapa besar penurunan akurasi model.
   - Jika akurasi turun drastis setelah diacak → fitur tersebut penting.

3. **Coefficient-based** (untuk model linear)
   - Melihat besarnya koefisien pada regresi linear atau logistic regression.

### **Contoh Kode Python Sederhana**

```python
# =============================================
# Feature Importance Example - Threat Scoring
# =============================================

import pandas as pd
from sklearn.ensemble import RandomForestClassifier
import matplotlib.pyplot as plt

# Data simulasi
data = pd.DataFrame({
    'age': [28, 34, 19, 45, 22],
    'in_hotspot_area': [1, 0, 1, 1, 0],
    'night_communication': [1, 0, 1, 1, 0],
    'weapon_detected': [0, 1, 0, 1, 0],
    'distance_to_forces': [45, 120, 30, 80, 200]
})

target = [1, 1, 0, 1, 0]   # 1 = High Threat

model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(data, target)

# =============================================
# Menampilkan Feature Importance
# =============================================

importance = pd.Series(model.feature_importances_, index=data.columns)
importance = importance.sort_values(ascending=False)

print("Feature Importance Ranking:")
print(importance)

# Visualisasi
plt.figure(figsize=(8, 5))
importance.plot(kind='bar')
plt.title('Feature Importance - Threat Scoring AI')
plt.ylabel('Importance Score')
plt.show()
```

### **Contoh Hasil Interpretasi**

Misalnya outputnya seperti ini:

| Fitur                    | Importance Score | Arti |
|--------------------------|------------------|------|
| in_hotspot_area          | 0.42             | Paling berpengaruh |
| night_communication      | 0.28             | Sangat berpengaruh |
| age                      | 0.19             | Cukup berpengaruh |
| weapon_detected          | 0.08             | Kurang berpengaruh |
| distance_to_forces       | 0.03             | Hampir tidak berpengaruh |

**Artinya**: Model AI sangat bergantung pada **lokasi hotspot** dan **aktivitas malam hari**, bukan pada keberadaan senjata. Ini adalah bukti kuat **bias sistemik**.

### **Kelebihan & Kekurangan**

**Kelebihan**:
- Sangat cepat dan mudah dihitung.
- Mudah dipahami.
- Bagus untuk screening awal.

**Kekurangan**:
- Hanya menunjukkan **rata-rata** kepentingan (global), tidak menjelaskan satu prediksi spesifik.
- Bisa menyesatkan jika ada interaksi antar fitur yang kompleks.
- Kurang akurat dibanding SHAP untuk forensik mendalam.

### **Rekomendasi Penggunaan**

- Gunakan **Feature Importance** untuk **analisis awal** dan screening cepat.
- Gunakan **SHAP** jika butuh penjelasan yang lebih akurat dan adil.
- Gunakan **LIME** jika butuh penjelasan satu kasus yang mudah dipahami publik.

---
 **✅ Penjelasan Detail: Dampak Multicollinearity pada Hasil Feature Importance**

### **Apa itu Multicollinearity?**

**Multicollinearity** terjadi ketika dua atau lebih fitur (variabel) dalam dataset **sangat berkorelasi tinggi** satu sama lain. Artinya, fitur-fitur tersebut membawa informasi yang hampir sama.

Contoh di sistem AI militer:
- `in_hotspot_area` dan `night_communication` sangat berkorelasi (orang yang berada di hotspot biasanya aktif malam hari).

### **Dampak Multicollinearity pada Metode Interpretasi**

Berikut dampaknya secara tajam dan jelas:

| Metode Interpretasi           | Dampak Multicollinearity                                      | Akibat Praktis |
|-------------------------------|---------------------------------------------------------------|--------------|
| **Feature Importance (Built-in)** | Sangat parah                                                  | Nilai importance menjadi tidak stabil dan tidak dapat diandalkan. Satu fitur bisa "mencuri" nilai importance dari fitur lain. |
| **Permutation Importance**    | Sedang hingga Parah                                           | Penurunan akurasi saat satu fitur diacak menjadi tidak jelas karena fitur lain yang berkorelasi masih membawa informasi yang sama. |
| **SHAP**                      | Sedang                                                        | SHAP value masih relatif lebih baik, tapi distribusi kontribusi antar fitur yang berkorelasi menjadi tidak adil. |
| **LIME**                      | Sedang                                                        | Penjelasan lokal bisa berubah-ubah tergantung perturbasi. |
| **Integrated Gradients**      | Sedang                                                        | Gradient menjadi tidak stabil karena fitur yang berkorelasi sulit dibedakan. |

### **Dampak Nyata dalam Sistem Militer AI Israel**

1. **Hasil Importance Menjadi Menyesatkan**  
   Misalnya: `in_hotspot_area` dan `night_communication` sangat berkorelasi.  
   Model akan memberikan importance tinggi pada salah satu saja, padahal keduanya sebenarnya bekerja bersama. Akibatnya, kita salah memahami faktor penentu utama.

2. **Sulit Melacak Bias**  
   Multicollinearity menyembunyikan bias sebenarnya. Contoh: Model seolah-olah bergantung pada "lokasi", padahal sebenarnya juga sangat bergantung pada "pola komunikasi malam" yang berkorelasi dengan etnis atau wilayah Palestina.

3. **Ketidakstabilan Model**  
   Jika satu fitur diubah sedikit, nilai importance bisa berubah drastis, sehingga sulit diandalkan untuk forensik hukum atau audit.

4. **Kesulitan dalam Counterfactual**  
   Sulit menentukan "perubahan apa yang paling efektif" karena fitur-fitur saling bergantung.

### **Kesimpulan No Sugar Coating**

**Multicollinearity adalah musuh utama** dalam interpretasi model AI, terutama di sistem militer seperti Lavender atau Threat Scoring.

Dampaknya:
- Membuat analisis feature importance **menjadi tidak akurat dan menyesatkan**.
- Menyembunyikan bias sistemik yang sebenarnya.
- Menyulitkan forensik digital dan pembuktian di pengadilan.
- Memberi ilusi bahwa model "lebih adil" daripada kenyataannya.

Oleh karena itu, sebelum melakukan interpretasi (SHAP, Permutation Importance, dll), **multicollinearity harus dideteksi dan ditangani terlebih dahulu** (misalnya dengan VIF test atau menghapus salah satu fitur yang berkorelasi tinggi).

Next :  
- cara mendeteksi multicollinearity beserta contoh kode? 
- ke analisis [[Kerentanan sistem AI Israel]]?
---
## [[Counterfactual Explanations ‐ Audit AI]]