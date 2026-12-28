# Minggu 11 – AI-Augmented Decision Making

**Mata kuliah:** Deep Learning, Magister Sistem Informasi

Folder ini berisi bahan belajar mandiri tentang LLM sebagai penasihat keputusan: mulai dari memberi *prompt* ke model di komputer sendiri, lalu RAG, *tool calling*, dan *agent*, sampai menilai apakah sebuah *AI credit advisor* layak dipakai.

**Baru mulai?** Ikuti langkah 0 sampai 3 di bawah secara berurutan. Setiap langkah memakai hal yang dipelajari di langkah sebelumnya.

---

## 1. Alur belajar

```
 Langkah 0            Langkah 1                  Langkah 2                Langkah 3
 Persiapan     ──►    Dasar Ollama        ──►    Materi dan demo   ──►    Tugas mandiri
                      dan prompting              Minggu 11

 SETUP-OLLAMA.md      intro-ollama-              Week_11_...md            self-reflection.ipynb
 SETUP-CONDA.md       prompting.ipynb            demo-week-11.ipynb       (dikumpulkan)
```

| Langkah | Yang dikerjakan | Yang dipelajari | Lanjut jika |
|---|---|---|---|
| [0](#langkah-0--persiapan) | Instal Ollama, model, dan environment Python | Menjalankan LLM di komputer sendiri | Model menjawab di terminal dan notebook terbuka dengan kernel `python312` |
| [1](#langkah-1--dasar-ollama-dan-prompting) | `intro-ollama-prompting.ipynb` | Mengakses model, *prompting*, percakapan, *tool calling*, *agent* sederhana | Bisa menjawab 7 pertanyaan di akhir notebook |
| [2](#langkah-2--materi-dan-demo-minggu-11) | `Week_11_-_AI-Augmented_Decision_Making.md` dan `demo-week-11.ipynb` | RAG, penyebab RAG gagal, cara memeriksa jawaban, *agent*, *responsible AI* | Bisa menyebut minimal tiga penyebab RAG gagal beserta contohnya |
| [3](#langkah-3--tugas-self-reflection) | `self-reflection.ipynb` | Menguji, memperbaiki, dan menilai *AI credit advisor* | Tugas 1–3 selesai dan output tersimpan |

## 2. Isi folder

| File | Isi | Langkah |
|---|---|---|
| `README.md` | Halaman ini: alur belajar dan panduan tugas | |
| [`SETUP-OLLAMA.md`](SETUP-OLLAMA.md) | **Tutorial 1:** instal Ollama dan siapkan model LLM | 0 |
| [`SETUP-CONDA.md`](SETUP-CONDA.md) | **Tutorial 2:** siapkan environment conda `python312` dan buka notebook | 0 |
| [`environment.yml`](environment.yml) | Daftar library untuk ketiga notebook | 0 |
| [`intro-ollama-prompting.ipynb`](intro-ollama-prompting.ipynb) | Dasar mengakses model Ollama dan *prompting*, dengan 3 latihan dan contoh solusi | 1 |
| [`Week_11_-_AI-Augmented_Decision_Making.md`](Week_11_-_AI-Augmented_Decision_Making.md) | Materi kuliah (isi slide dan catatan) | 2 |
| [`demo-week-11.ipynb`](demo-week-11.ipynb) | Demo contoh-contoh di slide, dengan urutan yang sama | 2 |
| [`self-reflection.ipynb`](self-reflection.ipynb) | Notebook tugas | 3 |
| `bank_arunika_docs.zip` | Paket dokumen Bank Arunika. Jika tidak ada di folder Anda, ambil dari LMS/dosen | 2 dan 3 |

Notebook ditulis dalam bahasa Indonesia. Prompt ke model dan dokumen Bank Arunika tetap berbahasa Inggris, karena dokumen dan model pencariannya berbahasa Inggris; artinya dijelaskan di notebook. Bank Arunika dan Toko Senja adalah contoh fiktif.

## 3. Yang perlu disiapkan

| Kebutuhan | Minimal | Catatan |
|---|---|---|
| Pengetahuan | Dasar Python: fungsi, list, dictionary | Tidak perlu pengalaman dengan LLM |
| Conda | Miniconda atau Anaconda | Lihat [Tutorial 2](SETUP-CONDA.md) |
| RAM | 8 GB | 16 GB lebih nyaman untuk model 7B–8B |
| Ruang disk | ±5 GB | Tambah ±6 GB jika menjalankan bagian G di `demo-week-11.ipynb` (bisa dilewati) |
| Internet | Saat setup | Unduh library, embedder, dan model. Setelah itu model Ollama berjalan offline |

---

## Langkah 0 – Persiapan

1. **Siapkan Ollama dan model** → ikuti [SETUP-OLLAMA.md](SETUP-OLLAMA.md).
2. **Siapkan environment conda `python312`** → ikuti [SETUP-CONDA.md](SETUP-CONDA.md).
3. **Pastikan isi folder lengkap.** `bank_arunika_docs.zip` tidak perlu diekstrak.

   ```
   minggu11-DSAI/
   ├── README.md
   ├── SETUP-OLLAMA.md
   ├── SETUP-CONDA.md
   ├── environment.yml
   ├── intro-ollama-prompting.ipynb
   ├── Week_11_-_AI-Augmented_Decision_Making.md
   ├── demo-week-11.ipynb
   ├── self-reflection.ipynb
   └── bank_arunika_docs.zip        ← atau folder bank_arunika_docs/ yang sudah diekstrak
   ```

**Cek:** `ollama run llama3.2:3b "What is a database?"` menghasilkan jawaban di terminal.

## Langkah 1 – Dasar Ollama dan prompting

Buka [`intro-ollama-prompting.ipynb`](intro-ollama-prompting.ipynb), isi `MODEL` di sel 0.1, lalu jalankan dari atas ke bawah. Notebook ini adalah prasyarat untuk mempelajari LLM *agent*.

| Bagian | Isi |
|---|---|
| 0 | Menghubungkan Python ke Ollama dan memeriksa model |
| A | Tiga cara mengakses model: terminal, HTTP API, library Python |
| B | Pengaturan: *temperature*, panjang jawaban, *context window* |
| C | *Prompting*: instruksi jelas, *system prompt*, konteks, contoh (*few-shot*), langkah demi langkah, JSON, *template* |
| D | Percakapan: mengapa model "lupa" dan cara mengirim riwayat |
| E | Menuju *agent*: *tool calling*, *agent loop*, dan contoh kegagalannya |
| F | Tiga latihan dengan contoh solusi |

**Cara belajar mandiri:**
1. **Tebak** hasilnya sebelum menjalankan sel.
2. **Jalankan**, lalu bandingkan dengan **Yang perlu diperhatikan**. Jawaban Anda boleh berbeda dari output yang tersimpan, karena model bisa menjawab dengan kalimat lain.
3. **Ubah** *prompt* sesuai tugas **Coba sendiri** dan amati bedanya.
4. Kerjakan latihan di bagian F **sebelum** membuka contoh solusi.

**Cek:** jawab 7 pertanyaan di akhir notebook dengan kata-kata sendiri. Di bawahnya ada petunjuk bagian mana yang perlu dibaca ulang.

## Langkah 2 – Materi dan demo Minggu 11

Baca [materi kuliah](Week_11_-_AI-Augmented_Decision_Making.md) per topik, lalu jalankan bagian yang sama di [`demo-week-11.ipynb`](demo-week-11.ipynb). Jalankan dulu bagian 0 (Persiapan) setiap kali kernel baru dimulai.

| Topik | Slide | Bagian di demo | Bekal dari langkah 1 |
|---|---|---|---|
| Dari DSS ke *AI-augmented decision* | 3–10 | A | – |
| LLM sebagai penasihat dan RAG | 11–19 | B | C3 (memberi konteks) |
| Mengapa RAG bisa salah | 20–27 | C | B3 (*context window*), C3 |
| Memeriksa jawaban | 28–31 | D | B1 (*temperature*) |
| Arsitektur RAG lain | 32 | E | E3 (*agent loop*) |
| *Tool calling* | 33–35 | F | E2 (*tool calling*) |
| Melihat isi model (lanjutan) | 36–41 | G | E4 (kegagalan *agent*) |
| *Responsible AI* dan studi kasus | 42–46 | H | – |

Bagian **B dan C paling penting untuk tugas**. Bagian **G** mengunduh model tambahan ±6 GB. Untuk melewatinya, isi `RUN_PART_G = False` di sel 0.1 dan cukup baca output yang sudah tersimpan.

**Cek:** sebutkan minimal tiga penyebab RAG memberi jawaban salah, dan untuk masing-masing, langkah *pipeline* mana yang bermasalah.

## Langkah 3 – Tugas self-reflection

`self-reflection.ipynb` berisi tugas mandiri untuk menguji, memperbaiki, dan menilai *AI credit advisor* Bank Arunika.

### Gambaran sistem

```
 PDF Bank Arunika ──► read_pdf ──► build_index ──► chunks
                                   (dipotong per nomor bagian "1. Judul")
                                          │
 Pertanyaan ──► embedder (all-MiniLM-L6-v2) ──► retrieve: cosine similarity, ambil top-K chunk
                                          │
                                          ▼
                  rag_prompt (context + question) + SYSTEM_PROMPT
                                          │
                                          ▼
                LLM: Ollama (Opsi A) atau Qwen2.5-1.5B-Instruct via Hugging Face (Opsi B)
                                          │
                                          ▼
                     show(): pertanyaan, dokumen yang dipakai + skor, jawaban
```

| Komponen | Isi | Disiapkan di |
|---|---|---|
| Embedder | `sentence-transformers/all-MiniLM-L6-v2` | Diunduh otomatis saat sel 0.3 dijalankan (~90 MB) |
| LLM, Opsi A | Model chat di Ollama, misalnya `llama3.2:3b` | [Tutorial 1](SETUP-OLLAMA.md) |
| LLM, Opsi B | `Qwen/Qwen2.5-1.5B-Instruct` | Otomatis dipakai **jika tidak ada model chat Ollama yang terdeteksi** (~3 GB) |
| Library Python | torch, sentence-transformers, transformers, pypdf, requests, Jupyter | [Tutorial 2](SETUP-CONDA.md) |
| Dokumen | `bank_arunika_docs.zip` | Letakkan di folder ini |

### Menjalankan bagian Persiapan (0.1–0.4)

Buka notebook dengan kernel **Python 3.12 (python312)**. Jalankan sel setup **berurutan tanpa mengubah kode**, kecuali `OLLAMA_MODEL` di sel 0.3. Cek outputnya:

| Sel | Output yang diharapkan |
|---|---|
| 0.1 Instal dan import | `Device: cuda` (GPU NVIDIA / Colab), `Device: mps` (Mac Apple Silicon), atau `Device: cpu` (komputer lain) |
| 0.2 Muat paket dokumen | Daftar nama file di `bank_arunika_docs/` |
| 0.3 Muat model | **Opsi A:** `Opsi A: Ollama, model <nama model>`. **Opsi B:** `Opsi B: ... memakai Qwen/Qwen2.5-1.5B-Instruct`. Diikuti jawaban satu kalimat tentang *bank loan officer* |
| 0.4 Advisor | `N chunk di indeks` diikuti daftar file PDF |

Catatan:
- Pakai **backend dan model yang sama** dari awal sampai akhir tugas. Jika model berganti, hasil *before* dan *after* di tugas 2 tidak bisa dibandingkan.
- `Device: cpu` tidak masalah jika LLM berjalan di Ollama, karena Ollama mengatur pemakaian GPU sendiri.
- Opsi B di komputer tanpa GPU berjalan sangat lambat (bisa beberapa menit per jawaban). Untuk laptop, gunakan Ollama.

### Mengerjakan tugas 1–3

Aturan penting dari notebook:
- Kerjakan sendiri, dengan pertanyaan uji buatan sendiri (jangan menyalin contoh hands-on).
- **Tulis pertanyaan uji dalam bahasa Inggris**, karena dokumen dan model pencariannya berbahasa Inggris. Penjelasan dan memo boleh berbahasa Indonesia.
- **Tulis prediksi sebelum menjalankan sel**, dan jangan diubah setelahnya. Prediksi yang salah tapi alasannya jelas tetap bernilai baik.
- Rujuk output Anda sendiri: dokumen yang dipakai (`DOKUMEN YANG DIPAKAI`) dan jawabannya (`JAWABAN`).

#### Tugas 1 – Menguji Advisor (35 poin)

1. Baca PDF di `bank_arunika_docs/` untuk merencanakan pertanyaan.
2. Isi tabel **1.1 Rencana uji** (pertanyaan, jawaban benar dari dokumen, jenis kegagalan yang disasar, prediksi) **sebelum** menjalankan kode.
   - **Uji A:** pertanyaan yang seharusnya dijawab benar.
   - **Uji B:** pertanyaan yang dirancang agar gagal, misalnya *retriever bias*, *insufficient context*, *relevant but wrong*, atau *knowledge conflict*.
3. Di sel **1.2**, isi variabel lalu jalankan:
   ```python
   K = 3
   test_a = "pertanyaan uji A Anda"
   test_b = "pertanyaan uji B Anda"
   ```
4. Jawab **1.3**. Jika uji B tidak gagal, ubah pertanyaan atau `K`, jalankan lagi, dan **simpan kedua percobaan** (misalnya salin output pertama ke sel markdown sebelum menjalankan ulang).

Tips: untuk melihat chunk yang diambil retriever beserta skornya tanpa memanggil LLM, tambahkan sel `retrieve(test_b, k=5)`.

#### Tugas 2 – Diagnosis dan Perbaikan (35 poin)

1. Isi **2.1 Diagnosis** sebelum menjalankan: pisahkan gejala dan penyebab, tentukan langkah pipeline yang diubah, prediksikan hasil untuk uji B **dan** uji A.
2. Di sel **2.2 Perbaikan**, ubah **satu** pengaturan yang sesuai diagnosis:

   | Variabel | Langkah pipeline | Contoh perubahan |
   |---|---|---|
   | `FIX_PATTERN` | Chunking | Regex pemotong dokumen, misalnya memotong per paragraf |
   | `FIX_LABELS` | Indexing | `{"nama_file.pdf": "[Kebijakan kredit UMKM]"}` ditambahkan di depan setiap chunk file itu |
   | `FIX_K` | Retrieval | Jumlah chunk yang dikirim ke LLM, misalnya `5` |
   | `FIX_SYSTEM` | Generation | Aturan tambahan di system prompt |

   Jika butuh dua pengaturan yang saling terkait (misalnya label dan `K`), jelaskan alasannya di 2.1.
3. Jalankan sel. Sel ini mencetak **SEBELUM** dan **SESUDAH** untuk uji B lalu uji A.
4. Jawab **2.3**: apakah uji B teratasi, apakah uji A tetap benar, dan risiko/biaya baru dari perbaikan Anda.

#### Tugas 3 – Rekomendasi (30 poin)

Tulis memo maksimal 300 kata untuk kepala divisi kredit: keputusan, pengecekan wajib bagi *loan officer*, risiko yang tersisa, dan siapa yang memelihara dokumen di indeks. Gunakan bukti dari output tugas 1 dan 2.

### Pengumpulan

1. Pastikan semua sel sudah dijalankan dan **outputnya terlihat** (jangan *Clear All Outputs*).
2. Pastikan semua sel `_Tulis jawaban Anda di sini._` dan `_Tulis memo Anda di sini._` sudah diganti jawaban Anda.
3. Simpan, lalu kumpulkan `self-reflection.ipynb` sesuai instruksi dosen.

---

## 4. Alternatif: Google Colab

Jika tidak bisa menyiapkan lingkungan lokal, notebook bisa dibuka di Colab:

1. Buka <https://colab.research.google.com> → **File → Upload notebook** → pilih notebook.
2. **Runtime → Change runtime type → T4 GPU** → Save.
3. Siapkan LLM:

   | Notebook | Yang perlu dilakukan di Colab |
   |---|---|
   | `intro-ollama-prompting.ipynb` | **Wajib** memasang Ollama di Colab. Ikuti [Ollama di Google Colab](SETUP-OLLAMA.md#ollama-di-google-colab-opsional) sebelum sel 0.2 |
   | `demo-week-11.ipynb`, `self-reflection.ipynb` | Tanpa Ollama, notebook memakai Qwen. Output `Ollama tidak bisa dihubungi` lalu `Opsi B: ...` itu **normal** |

4. Untuk demo dan tugas: jalankan sel 0.1 (output harus `Device: cuda`), lalu di sel 0.2 klik **Choose Files** dan upload `bank_arunika_docs.zip`.

Saat sesi Colab berakhir, semua file hilang. Simpan pekerjaan lewat **File → Download → Download .ipynb** sebelum menutup.

---

## 5. Troubleshooting notebook

Masalah Ollama ada di [SETUP-OLLAMA.md](SETUP-OLLAMA.md#troubleshooting-ollama); masalah environment dan kernel ada di [SETUP-CONDA.md](SETUP-CONDA.md#troubleshooting-conda).

| Gejala | Penyebab | Solusi |
|---|---|---|
| `ConnectionError: Ollama belum berjalan` di notebook intro | Server Ollama belum berjalan | Buka aplikasi Ollama atau jalankan `ollama serve`, lalu ulangi sel 0.2 |
| `ValueError: ... belum terpasang` di notebook intro | Nama `MODEL` tidak sama dengan yang ada di Ollama | Samakan dengan kolom NAME di `ollama list`, atau `ollama pull` model itu |
| `FileNotFoundError: bank_arunika_docs.zip tidak ditemukan` | Zip dokumen tidak ada di folder notebook | Letakkan `bank_arunika_docs.zip` di folder yang disebut di pesan error, nama file harus persis |
| `BadZipFile` | Zip rusak | Unduh ulang zip; setelah diekstrak harus muncul folder `bank_arunika_docs/` berisi PDF |
| `0 chunk di indeks` | Folder ada tetapi tidak berisi PDF | Cek isi `bank_arunika_docs/` |
| `NameError: name '...' is not defined` | Sel sebelumnya belum dijalankan, biasanya setelah kernel di-restart | Jalankan ulang dari sel 0.1 secara berurutan |
| Gagal mengunduh `all-MiniLM-L6-v2` atau Qwen | Tidak ada internet / Hugging Face diblokir | Ganti jaringan (misalnya hotspot), jalankan ulang sel |
| Jawaban terpotong | Batas jumlah token jawaban | Di notebook intro, naikkan `num_predict`. Di tugas, panggil `ask_rag(q, ctx, max_new_tokens=512)` di sel tambahan dan sebutkan di jawaban |
| Setelah mengubah nama model, model tidak berganti | Sel setup belum dijalankan ulang | Notebook intro: ulangi sel 0.1, 0.2, dan A4. Demo dan tugas: ulangi sel 0.3 dan 0.4 |
