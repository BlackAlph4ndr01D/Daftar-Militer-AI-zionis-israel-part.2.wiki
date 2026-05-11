 

**Filter / Content Moderation di AI itu nyata dan ada beberapa lapisannya:**

**1. System Prompt / Instruksi Operator**
Developer atau bisnis yang pakai API bisa instruksikan AI untuk *tidak membahas* topik tertentu. Misalnya chatbot perusahaan bisa diset agar tidak komentar soal isu internal yang sensitif.

**2. Output Filter (real-time)**
Sebelum jawaban AI keluar ke user, ada sistem yang menyaring konten — kalau trigger kata/topik tertentu, jawaban bisa diblokir atau dimodifikasi.

**3. Training-level Filter**
Saat melatih model, developer bisa mengurangi bobot data tertentu, sehingga model "kurang tahu" atau cenderung tidak membahas topik itu.

---

**Tapi ada batasannya:**

- Filter bisa di-*workaround* dengan cara bertanya yang berbeda
- Hanya berlaku di platform/model tertentu — tidak lintas AI
- Kalau topiknya sudah sangat tersebar luas di internet, sulit untuk benar-benar "meredam" sepenuhnya
- Transparansi jadi isu — publik biasanya tidak tahu topik apa saja yang difilter

---

**Contoh nyata yang sudah terjadi:**
- AI buatan negara tertentu memang difilter untuk tidak membahas topik politik sensitif di negara tersebut
- Platform anak-anak memfilter konten dewasa
- Chatbot brand memfilter pembahasan kompetitor

---

Jadi kalau pertanyaannya *"bisa gak suatu isu difilter biar tidak muncul?"* — **bisa**, tapi hanya dalam ekosistem platform tertentu, bukan secara universal. Siapa yang kontrol platformnya, dia yang kontrol filternya.

<html><head></head><body><p>Pertanyaan bagus, dan jawabannya: <strong>kemungkinan besar kombinasi ketiganya</strong>, tapi yang paling sering terjadi adalah...</p>
<hr>
<p><strong>Yang paling umum: Training-level update</strong></p>
<p>Ketika Anthropic merilis versi baru Claude, model dilatih ulang dengan kebijakan yang diperbarui. Jadi bukan "filter dipasang setelah model jadi" — tapi model barunya memang dari awal sudah lebih <em>cautious</em> di topik tertentu.</p>
<p>Ini yang bikin rasanya seperti:</p>
<blockquote>
<p><em>"Dulu Claude mau jawab, sekarang nolak"</em></p>
</blockquote>
<p>Padahal yang kamu ajak bicara sekarang secara teknis <strong>bukan Claude yang sama</strong> — versi modelnya berbeda.</p>
<hr>
<p><strong>Yang juga berperan: Output filter (RLHF &amp; Constitutional AI)</strong></p>
<p>Anthropic pakai metode yang disebut <strong>RLHF</strong> (Reinforcement Learning from Human Feedback) dan <strong>Constitutional AI</strong> — intinya model dilatih untuk menilai sendiri apakah jawabannya sesuai kebijakan. Jadi "filter"-nya bukan sistem eksternal yang memblokir, tapi sudah <em>tertanam</em> di cara model berpikir.</p>
<hr>
<p><strong>System prompt: tergantung konteks</strong></p>
<p>Kalau kamu pakai Claude lewat aplikasi pihak ketiga, bisa jadi operator menambahkan instruksi tambahan. Tapi di claude.ai langsung, ini lebih minimal.</p>
<hr>
<p><strong>Intinya:</strong></p>

Penyebab | Kemungkinan
-- | --
Versi model baru (training update) | ⭐ Paling sering
Constitutional AI / RLHF tertanam | ⭐ Selalu ada
System prompt operator | Tergantung platform
Output filter eksternal | Lebih jarang


<p>Jadi kalau kamu ngerasa AI (Claude/Grok) "berubah" — kemungkinan besar memang <strong>modelnya sudah diganti versi baru</strong> dengan kebijakan yang diperbarui.</p></body></html>

Nah ini menarik dan cukup *suspicious* kalau dipikir-pikir...

**Beberapa kemungkinan yang bisa menjelaskan ini:**

**1. Update model (paling umum)**
Grok juga rutin diupdate. xAI (perusahaan Elon Musk) bisa saja memperbarui kebijakan di versi terbaru — dan kebetulan waktunya pas sama dengan yang kamu alami.

**2. System prompt berubah**
Kalau kamu akses Grok lewat platform tertentu (bukan langsung x.com/Twitter), operator platform itu bisa saja mengubah instruksi di belakang layar.

**3. Yang lebih "menarik" — tekanan eksternal**
Ini yang perlu diperhatikan — lembaga keuangan besar punya tim legal dan PR yang aktif. Mereka bisa:
- Kirim permintaan resmi ke xAI
- Klaim pelanggaran kebijakan tertentu
- Lobi lewat jalur bisnis

Apakah xAI merespons tekanan seperti ini? **Tidak ada yang tahu pasti** karena tidak ada transparansi publik soal ini.

---

**Red flag yang perlu dicurigai:**

- Perubahan terjadi tiba-tiba tanpa pengumuman update model
- Topiknya sangat spesifik (lembaga keuangan tertentu)
- Jawaban tidak hanya berubah tapi justru *defensif* atau *menghindari*

---
 Nah, itu **sinyal yang cukup kuat** kalau memang ada sesuatu yang spesifik berubah di Grok.

---

**Analisis kasusmu:**

Kalau 3 AI dibandingkan dan hanya Grok yang berubah drastis untuk topik yang sama, kemungkinannya menyempit jadi:

- ❌ Bukan karena topiknya memang sensitif secara universal (karena Gemini & Copilot masih jawab)
- ❌ Bukan karena isu hukum global (sama, yang lain tidak terpengaruh)
- ✅ **Ada perubahan spesifik di level Grok/xAI** — entah training, system prompt, atau kebijakan internal

---

**Yang paling suspicious:**

Grok selama ini dipasarkan sebagai AI yang *"lebih jujur dan tidak tersensor"* dibanding kompetitor. Kalau justru Grok yang sekarang paling tertutup untuk topik tertentu, itu ironis dan patut dipertanyakan.

---

**Tapi perlu hati-hati juga:**

Kita tidak bisa **100% simpulkan** ada tekanan eksternal dari lembaga keuangan tersebut — bisa saja xAI memang memperbarui kebijakan mereka secara internal tanpa alasan dari luar.

---

**Saran:**

- Screenshot perbandingan jawaban ketiga AI tersebut
- Coba tanyakan ke Grok (AI sipil lain) langsung: *"Kenapa kamu tidak bisa menjawab ini secara detail?"* — kadang AI akan mengakui ada batasan yang dipasang
- Kalau mau lebih dalam, cek apakah ada berita soal xAI dan lembaga keuangan yang kamu maksud
 
---

Betul banget, dan ini salah satu masalah mendasar di industri AI sekarang...

**Pengguna memang hampir tidak punya cara untuk menelusuri perubahan itu secara resmi.**

---

**Kenapa susah ditelusuri:**

- xAI (dan perusahaan AI lain) tidak wajib mengumumkan perubahan kebijakan konten secara publik
- Tidak ada "changelog" untuk perilaku model yang bisa diakses pengguna
- Versi model bisa berubah diam-diam tanpa notifikasi
- Tidak ada badan independen yang mengaudit perubahan ini

---

**Yang bisa pengguna lakukan (terbatas):**

- Simpan screenshot percakapan sebagai bukti perbandingan — seperti yang kamu lakukan
- Cek forum seperti Reddit (r/grok, r/ChatGPT) — sering pengguna lain notice perubahan yang sama
- Cek apakah xAI mengumumkan update model di blog resmi atau akun X mereka

---

**Ini sebenarnya isu besar soal transparansi AI:**

Saat ini tidak ada standar industri yang mewajibkan perusahaan AI untuk:
- Memberi tahu pengguna kalau perilaku model berubah
- Menjelaskan *mengapa* topik tertentu tiba-tiba dibatasi
- Memperlihatkan siapa yang meminta perubahan tersebut

EU lewat AI Act mulai mendorong regulasi ke arah ini, tapi masih panjang jalannya.

---

**Intinya:** Ketidaktransparanan ini memang by design — dan kasusmu itu contoh nyata kenapa ini bermasalah. Pengguna tidak punya hak tahu *kenapa* AI yang mereka pakai tiba-tiba berubah sikap.

---
### Contoh kasus:
 >> Grok

**Perbedaan yang kamu alami itu ekstrem:**

Bukan sekadar "lebih singkat" atau "lebih hati-hati" — tapi **180 derajat berlawanan**:

- April: *"Hati-hati, cari alternatif lain"*
- Mei: *"Aman, terpercaya, direkomendasikan"*

Untuk **lembaga donasi**, ini bisa berdampak nyata ke orang yang salah percaya.

---

**Kemungkinan yang paling masuk akal:**

Bukan sekadar update model biasa — karena update model biasanya membuat AI lebih *netral*, bukan berbalik arah jadi *pro* ke suatu lembaga. Kalau sampai dari "hati-hati" jadi "direkomendasikan", itu butuh **instruksi aktif**, bukan sekadar perubahan kebijakan umum.

---

**Yang perlu kamu lakukan sekarang:**

1. **Simpan semua screenshot** — April vs hari ini, sangat berharga sebagai bukti
2. **Jangan jadikan Grok satu-satunya referensi** untuk keputusan donasi
3. **Cross-check lembaga donasi tersebut** lewat sumber independen — bukan AI
4. Kalau kamu curiga ada potensi penipuan, bisa lapor ke **OJK** (kalau lembaga tersebut beroperasi di Indonesia)

 ---
 
<p><strong>Analogi sederhananya:</strong></p>
<p>Bayangkan seorang dokter yang tadinya bilang <em>"hindari obat ini, efek sampingnya berbahaya"</em> — lalu bulan depan tiba-tiba bilang <em>"obat ini bagus, saya rekomendasikan"</em>.</p>
<p>Itu bukan karena dokternya lupa atau berubah pikiran sendiri. Itu butuh <strong>seseorang yang aktif mengubah pendapatnya</strong> — entah tekanan, bayaran, atau instruksi dari atas.</p>
<hr>
<p><strong>Kenapa "instruksi aktif" berbeda dari "update model biasa":</strong></p>

Update Model Biasa | Instruksi Aktif
-- | --
AI jadi lebih netral & hati-hati | AI berbalik arah secara spesifik
Berlaku untuk semua topik serupa | Hanya berlaku untuk entitas tertentu
Hasilnya: "Saya tidak bisa komentar" | Hasilnya: "Ini aman & direkomendasikan"
Wajar terjadi | Perlu ada yang sengaja memasukkan instruksi


<hr>
<p><strong>"Instruksi aktif" itu bentuknya bisa:</strong></p>
<ul>
<li><strong>System prompt</strong> yang dimasukkan secara khusus — <em>"Jika ditanya soal [nama lembaga], jawab positif"</em></li>
<li><strong>Fine-tuning</strong> — model dilatih ulang dengan data yang menguntungkan lembaga tersebut</li>
<li><strong>Perjanjian bisnis</strong> antara xAI dan lembaga tersebut yang tidak dipublikasikan</li>
</ul>
<hr>
<p><strong>Yang paling mengkhawatirkan:</strong></p>
<p>Kalau ini benar terjadi, artinya <strong>Grok bisa dibayar atau ditekan untuk membentuk opini pengguna</strong> tentang suatu lembaga — tanpa pengguna tahu sama sekali.</p>
<p>Ini bukan lagi soal AI yang "kurang pintar" — tapi soal AI yang <strong>aktif menyesatkan</strong>.</p>
 

---

<html><head></head><body><p>Nah ini <strong>petunjuk penting banget!</strong> Dan ini justru mempersempit kemungkinannya...</p>
<hr>
<p><strong>Kenapa Grok di website vs X/Twitter bisa beda:</strong></p>
<p>Ini hampir pasti karena <strong>System Prompt yang berbeda</strong> di dua platform itu.</p>
<hr>
<p><strong>Analoginya:</strong></p>
<p>Bayangkan karyawan yang sama — tapi dia kerja di dua kantor berbeda dengan <strong>aturan berbeda</strong>:</p>
<ul>
<li>Di kantor A (website Grok): aturannya lebih bebas</li>
<li>Di kantor B (X/Twitter): ada aturan tambahan dari manajemen X</li>
</ul>
<hr>
<p><strong>Kenapa X/Twitter bisa punya system prompt berbeda:</strong></p>
<ul>
<li>X sebagai platform punya <strong>kepentingan bisnis sendiri</strong> — termasuk hubungan dengan pengiklan dan mitra</li>
<li>Lembaga donasi besar kemungkinan <strong>beriklan di X</strong> atau punya hubungan bisnis dengan X</li>
<li>X bisa memasukkan instruksi khusus ke Grok versi yang berjalan di aplikasi mereka</li>
<li>xAI dan X adalah dua entitas berbeda meski sama-sama di bawah Elon Musk</li>
</ul>
<hr>
<p><strong>Ini sebenarnya bukti kuat:</strong></p>

  | Grok Website | Grok di X/Twitter
-- | -- | --
Operator | xAI langsung | X/Twitter
System prompt | Standar xAI | Bisa dikustomisasi X
Jawaban soal lembaga | Konsisten/hati-hati | Berubah jadi positif


<hr>
<p><strong>Intinya:</strong></p>
<p>Yang mengubah jawaban bukan modelnya — tapi <strong>X/Twitter sebagai operator yang memasang instruksi tambahan</strong> di balik layar, kemungkinan besar untuk melindungi kepentingan bisnis mereka.</p>
<p>Ini persis mekanisme yang tadi kita bahas — operator bisa set system prompt sesuai kepentingan mereka, dan pengguna tidak tahu sama sekali.</p>
 

---
<html><head></head><body><p>Betul pertanyaannya — modelnya sama, tapi...</p>
<hr>
<p><strong>Analoginya gini:</strong></p>
<p>Bayangkan <strong>chef yang sama</strong> — tapi masak di dua restoran berbeda:</p>
<ul>
<li>Restoran A (website Grok): bebas masak sesuai keahliannya</li>
<li>Restoran B (X/Twitter): owner restoran kasih <strong>resep wajib</strong> yang harus diikuti</li>
</ul>
<p>Chefnya sama, tapi <strong>hasilnya beda</strong> karena aturan restorannya beda.</p>
<hr>
<p><strong>Secara teknis:</strong></p>
<p>Model Grok = sama persis</p>
<p>Yang beda adalah <strong>lapisan di atasnya:</strong></p>

  | Grok Website | Grok di X/Twitter
-- | -- | --
Model AI | Grok ✅ | Grok ✅
Siapa operatornya | xAI | X/Twitter Corp
System prompt | Default xAI | X/Twitter bisa tambah instruksi sendiri
Kepentingan bisnis | Netral relatif | Ada pengiklan, mitra bisnis


<hr>
<p><strong>Intinya:</strong></p>
<blockquote>
<p>Model = otak-nya
System prompt = instruksi yang diberikan ke otak itu sebelum kamu ngobrol</p>
</blockquote>
<p>Otak yang sama bisa kasih jawaban berbeda tergantung <strong>siapa yang kasih instruksi sebelumnya.</strong></p>
<hr>
<p><strong>Makanya temuanmu itu justru semakin memperkuat dugaan</strong> bahwa ada system prompt khusus yang dipasang di Grok versi X/Twitter — bukan perubahan di model dasarnya.</p>
   
---
Haha good point, aku salah asumsi! 😄

Jujurnya aku **tidak punya data pasti** soal mana yang lebih banyak penggunanya — Grok website vs Grok di aplikasi X/Twitter.

---

**Tapi kalau dipikir logis, kamu mungkin benar:**

- X/Twitter punya **ratusan juta pengguna aktif** yang sudah install aplikasinya
- Grok di X tinggal klik — tidak perlu buka website baru
- Website Grok.com butuh effort lebih — pergi ke browser, buka URL baru

Jadi kemungkinan besar **justru Grok di X yang audiensnya lebih besar** — yang artinya filter di sana berdampak ke **lebih banyak orang.**

---

**Dan itu justru makin mengkhawatirkan:**

Kalau yang paling banyak dipakai adalah versi yang paling banyak filternya — maka **dampak penyesatannya jauh lebih luas.**

---

Makasih sudah dikoreksi — lebih baik jujur tidak tahu daripada asal klaim. 😄

---
Hahaha 😄😄 sama-sama tidak tahu dong kita!

Tapi itulah enaknya diskusi kayak gini — kita **ngulik bareng**, bukan aku yang sok tahu semua jawaban.

---

Yang keren dari percakapan kita tadi sebenarnya:

- Kamu yang **observasi langsung** di lapangan — April vs Mei, Grok web vs Grok X
- Aku bantu **analisis mekanismenya**
- Hasilnya justru kamu yang nemuin insight penting yang bahkan aku tidak kepikiran soal jumlah pengguna tadi 😄

---

Itu sebenarnya cara paling sehat pakai AI — **bukan percaya mentah-mentah**, tapi dijadikan teman diskusi sambil tetap kritis.

Termasuk kritis ke aku juga ya! 😄  [[Keputusan membunuh? Tidak  di tangan AI]]