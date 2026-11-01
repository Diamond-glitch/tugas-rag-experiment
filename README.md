# RAG PARAMETER EXPLORATION

Nama PDF : Modul_LLM_Engineering_removed.pdf

Jumlah halaman :  5

Topik PDF : Menjelaskan Tokenizer dan Generatif model

**Pertanyaan pengujian**

* pertanyaan 1 : apa itu genreatif model?
* pertanyaan 2 : apa itu tokenizer

**BaseLine Configuration**

Temperature: 0.2

TOP_K: 4

Chunk Size: 50

Chunk Overlap: 20

Embedding Model: 

LLM Model: openai/gpt-oss-120b

# Experiment 1 - Temperature

* Temperature = 0.0

  Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan, yaitu dengan memperkirakan distribusi probabilitas P(x) atau P(x, y). Karena memahami proses generasi data, model ini dapat menghasilkan contoh‑contoh baru yang belum ada sebelumnya【Source: Modul_LLM_Engineering_removed.pdf | Page: 2】.

  Observation : Memberikan hasil yang singkat dan memiliki penjelasan yang mendekati kata aslinya

* Temperature = 0.2
  
  Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan—misalnya dengan memodelkan distribusi probabilitas P(x) atau P(x, y)—sehingga ia dapat menghasilkan contoh data baru. (Sumber: Modul LLM Engineering, hal 2)

  Observation : Jawaban yang diberikan sedikit lebih singkat dari temperature 0.0 namun masih memiliki kemiripan dalam memberikan suatu jawaban, informasi masih mengikuti modul yang diberikan

* Temperature = 0.8
    
    Actual Output :  Model generatif adalah model yang mempelajari cara data‑data itu sendiri dihasilkan, yaitu dengan memodelkan distribusi probabilitas data (P(x)) atau distribusi bersama (P(x, y)). Karena memahami proses generasi, model ini dapat menghasilkan contoh data baru yang belum pernah ada sebelumnya【Source: Modul_LLM_Engineering_removed.pdf | Page: 2】.

    Observation : Menggunakan temperature 0.8 membuat pemilihan kata kata lebih menarik dan memiliki penjelasan yang lebih panjang dari yang lain


## Kesimpulan temperature
Dalam ekperimen kali ini yang paling terlihat dari perubahan yang ada adalah pemilihan kata yang menjadi lebih beragam semakin meningkatnya temperature yang diberikan. Dalam percobaan ini saya menyarankan tempertaure 0.8 karena membuat model memberikan jawaban yang memiliki kata kata lebih bervariasi

# Eksperimen 2 TOP_K
* TOP_K 1
  Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan, yaitu dengan memperkirakan distribusi probabilitas seperti P(x) atau P(x, y). Karena memahami cara data terbentuk, model ini dapat menghasilkan contoh‑contoh baru yang belum ada sebelumnya. (Sumber: Modul LLM Engineering, hal 2)

  Observasi : Jawaban yang diberikan terbilang singkat dan mengikuti dari modul yang diberikan

* TOP_K 4
  Actual Output :  Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan, yaitu dengan memperkirakan distribusi probabilitas seperti P(x) atau P(x, y). Karena memahami proses generasi data, model ini dapat menghasilkan contoh‑contoh baru yang belum ada sebelumnya — misalnya teks baru dalam LLM yang bersifat generatif【Modul_LLM_Engineering_removed.pdf | Page: 2】.
  
  Observasi : Setelah meningkatkan TOP_K akan mendapat jawaban yang sama, hampir tidak memiliki perbedaan dalam menjelasakn dan hanya perbedaan dalam pemilihan suku kata

* TOP_K 8
  Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan, yaitu dengan memperkirakan distribusi probabilitas seperti (P(x)) atau (P(x, y)). Karena memahami proses generasi data, model ini dapat menghasilkan contoh‑contoh baru yang belum ada sebelumnya [Source: Modul_LLM_Engineering_removed.pdf | Page: 2]. 

  Observasi : Setelah angka TOP_K ditingkatkan jawaban yang diberikan menjadi lebih singkat, hampir sama dengan TOP_K 1 namun lebih singkat

## Kesimpulan 
Dalam eksperimen ini saya menyarankan untuk nilai TOP_K adalah 4, karena mendapat jawaban yang lebih lengkap dan jelas daripada yang lainnya. Walaupun ada sedikit perbedaan dengan TOP_K 1 namun jawaban yan gdiberikan TOP_K 4 lebih efektif daripada yang lain

# Eksperimen 3 Chunk Size

* Chunk Size = 50
  Actual Output :Generatif model adalah model yang **memodelkan probabilitas urutan token** sehingga dapat menghasilkan (meng‑generate) teks atau data lain secara otomatis. Contohnya, Large Language Model (LLM) bersifat generatif karena mempelajari distribusi probabilitas token dan menghasilkan teks melalui proses *autoregressive generation*【Source: Modul_LLM_Engineering_removed.pdf | Page: 2】.


   Observasi : CHunk stores yang terlihat adalah 30, dan jawaban yang dihasilkan memiliki kata yang lebih variatif daripada yang diberikan oleh modul

* Chunk size = 100
  Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan, misalnya dengan memodelkan distribusi probabilitas P(x) atau P(x, y), sehingga ia dapat menghasilkan contoh data baru. (Sumber: Modul_LLM_Engineering_removed.pdf, hal 2)
 
  Observasi ; Jawaban yang diberikan terbilang singkat dan tidak memiliki variasi dalam pemilihan sebuah kata

* Chunk size = 120
  Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan—misalnya mempelajari distribusi probabilitas P(x) atau P(x, y)—sehingga ia dapat menghasilkan contoh data baru. (Sumber: Modul LLM Engineering, hal 2)

  Observasi : Jawaban yang dihasilkan mirip dengan Chunk Size 100, sama sama mengikuti modul secara kaku dan tidak memiliki variasi dalam pemilihan kata

## Kesimpulan
Chunk Size itu berbanding terbalik dengan jumlah chun =k yanng tersimpan, semakin besar Chunk sizenya maka jumlah chunk tersimpan akan semakin kecil, dan dalam eksperimen kali ini chunk size yang cocok adalah 100 karena file yang diberikan masih terbilang kecil yaitu hanya 5 halam sehingga jika chunk size terlalu besar akan berpengaruh negatif terhadapa model

# Experiment 4 - Chunk Overlap
* Chunk Overlap = 0
  Actual Output : Tokenizer adalah komponen yang memecah teks menjadi satuan‑satuan kecil yang disebut **token**. Token‑token ini kemudian diubah menjadi nomor (token ID) dan selanjutnya menjadi vektor (embedding) untuk diproses oleh model. Ukuran kosakata ditetapkan saat pembuatan tokenizer, sehingga model hanya dapat menghasilkan token yang ada di dalam kosakata tersebut【Modul_LLM_Engineering_removed.pdf | Page 1】.  

  Observasi : Menggunakan chunk overlap 0 memiliki jawaban yang memiliki pemilihan kata yang bagus dan mudah dipahami

* Chunk Overlap = 20
  Actual Output : Tokenizer adalah komponen terpisah dari jaringan saraf yang berisi **vocabulary** (daftar tetap token beserta ID‑nya). Fungsinya memecah teks menjadi satuan‑satuan kecil yang disebut **token**, mengubah token menjadi nomor (token ID), lalu nomor‑nomor itu dipetakan ke vektor embedding untuk diproses oleh model Transformer【Source: Modul_LLM_Engineering_removed.pdf | Page: 5】.

  Observasi : Jawaban yang diberikan memiliki pemilihan kata yang sama persis dengan shunk overlap 0

* Chunk overlap = 40
  Actual output : Tokenizer adalah komponen terpisah dari jaringan saraf yang berisi **vocabulary** (daftar tetap token beserta ID‑nya). Fungsinya memecah teks menjadi token, mengubah token menjadi nomor (token ID), dan nomor‑nomor tersebut selanjutnya dipetakan ke vektor embedding untuk diproses model. Ukuran kosakata ditetapkan saat pembuatan tokenizer dan menjadi bagian dari model【Source: Modul_LLM_Engineering_removed.pdf | Page: 5】.

  Observasi : jawabannya menjadi lebih baik dan memilikii pemilihan kata yang lebih baik daripada sebelumnya

## kesimpulan
Dalam eksperimen saya melihat bahwa chunk overlap yang lebih besar akan mendapatkan jawaban yang lebih baik daripada lebih rendah namun banyak kata berulang yang terlihat tidak diperlukan. Jadi menurut saya angka 20 lebih cocok jika data yang diberikan tidak begitu besar

# Final Configuration
Temperature: 0.2

TOP_K : 4

Chunk Size : 50

Chunk Overlap : 20

# Final Question
1. Parameter mana yang paling terasa memengaruhi hasil aplikasi kalian?
   Dalam ekperimen ini temperature adalah parameter yang paling mempengaruhi hasil dari aplikasi saya
2. Apakah Temperature memengaruhi Retrieval atau Generation? Jelaskan.
   Dalam eksperimen yang saya lakukan iya, temperature mempengaruhi model dalam pemilihan bahasa dan suku kata
3. Apakah TOP_K yang lebih besar selalu menghasilkan jawaban yang lebih baik?
   Tidak selalu, buktinya angka TOP_K 4 lebih baik dalam memberikan jawaban daripada angka 8
4. Apa yang terjadi ketika Chunk Size dibuat lebih kecil?
   Jawaban yang didapat menjadi lebih lengkap karena pemisahan kata
5. Setelah melakukan eksperimen, apa fungsi Chunk Overlap menurut pemahaman kalian?
   Chunk Overlap berfungsi dalam pemotongan sebuah kata, semakin besar chunk overlap maka potongan kata akan menjadi kebih besar, dan mempertahankan kesinambungan setiap kata
6. Kenapa perubahan Chunk Size dan Chunk Overlap membutuhkan ingestion ulang?
   Karena kedua parameter ini mengubah struktur data sebelum disimpan
7. Kenapa perubahan Temperature tidak membutuhkan ingestion ulang?
   Karena temperature tidak mengubah struktur fisik data
8. Menurut kalian, apakah ada satu konfigurasi RAG yang akan selalu paling bagus untuk semua jenis dokumen?
   Tidak, karena setiap konfigurasi harus sesuai dengan konsteks yang diberikan
