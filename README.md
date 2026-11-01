**RAG PARAMETER EXPLORATION**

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

**Experiment 1 - Temperature**

* Temperature = 0.0

Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan, yaitu dengan memperkirakan distribusi probabilitas P(x) atau P(x, y). Karena memahami proses generasi data, model ini dapat menghasilkan contoh‑contoh baru yang belum ada sebelumnya【Source: Modul_LLM_Engineering_removed.pdf | Page: 2】.

Observation : Memberikan hasil yang singkat dan memiliki penjelasan yang mendekati kata aslinya

* Temperature = 0.2
  
  Actual Output : Model generatif adalah model yang mempelajari cara data itu sendiri dihasilkan—misalnya dengan memodelkan distribusi probabilitas P(x) atau P(x, y)—sehingga ia dapat menghasilkan contoh data baru. (Sumber: Modul LLM Engineering, hal 2)

  Observation : Jawaban yang diberikan sedikit lebih singkat dari temperature 0.0 namun masih memiliki kemiripan dalam memberikan suatu jawaban, informasi masih mengikuti modul yang diberikan

  * Temperature = 0.8
    
    Actual Output :  Model generatif adalah model yang mempelajari cara data‑data itu sendiri dihasilkan, yaitu dengan memodelkan distribusi probabilitas data (P(x)) atau distribusi bersama (P(x, y)). Karena memahami proses generasi, model ini dapat menghasilkan contoh data baru yang belum pernah ada sebelumnya【Source: Modul_LLM_Engineering_removed.pdf | Page: 2】.

    Observation : Menggunakan temperature 0.8 membuat pemilihan kata kata lebih menarik dan memiliki penjelasan yang lebih panjang dari yang lain




  
