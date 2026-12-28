# Tutorial 1 – Menyiapkan Ollama dan Model LLM

Tutorial ini menyiapkan **Ollama**, server LLM lokal yang dipakai ketiga notebook di folder ini. `intro-ollama-prompting.ipynb` **wajib** memakai Ollama. `demo-week-11.ipynb` dan `self-reflection.ipynb` memakai Ollama jika tersedia (Opsi A). Setelah selesai, lanjutkan ke [Tutorial 2 – Environment Conda](SETUP-CONDA.md).

← Kembali ke [README](README.md)

---

## Ringkasan perintah

Untuk yang sudah terbiasa:

```bash
ollama serve                         # jika Ollama tidak berjalan sebagai aplikasi/service
ollama pull llama3.2:3b              # unduh model (pilih sesuai RAM, lihat langkah 3)
ollama list                          # catat NAME model
curl http://127.0.0.1:11434/api/tags # pastikan server menjawab
```

---

## Langkah 1 – Instal Ollama

| OS | Cara |
|---|---|
| macOS | Unduh aplikasi dari <https://ollama.com/download>, atau `brew install ollama` |
| Windows | Unduh installer dari <https://ollama.com/download> lalu jalankan |
| Linux | `curl -fsSL https://ollama.com/install.sh \| sh` |

Cek instalasi:

```bash
ollama --version
```

## Langkah 2 – Jalankan server Ollama

Notebook menghubungi Ollama di `http://127.0.0.1:11434`, jadi server harus berjalan **selama notebook dipakai**.

- **Aplikasi macOS/Windows:** buka aplikasi Ollama. Server berjalan di latar belakang (ikon di menu bar/tray).
- **Homebrew (macOS):** jalankan sebagai service supaya selalu hidup:

  ```bash
  brew services start ollama
  ```

- **Linux / cara manual:** jalankan di terminal terpisah dan biarkan terminal itu terbuka:

  ```bash
  ollama serve
  ```

Pastikan server menjawab:

```bash
curl http://127.0.0.1:11434/api/tags
```

Jika keluar JSON (misalnya `{"models":[]}`), server siap. Jika muncul `Connection refused`, server belum berjalan.

> Jangan ubah port 11434 kecuali Anda juga mengubah `OLLAMA_URL` di notebook (sel 0.1 di notebook intro, sel 0.3 di notebook lain).

## Langkah 3 – Unduh model chat

Pilih **satu** model sesuai RAM komputer Anda:

| RAM | Model yang disarankan | Perintah | Ukuran unduhan |
|---|---|---|---|
| 8 GB | Llama 3.2 3B | `ollama pull llama3.2:3b` | ±2 GB |
| 8 GB (alternatif) | Qwen 2.5 3B | `ollama pull qwen2.5:3b` | ±1,9 GB |
| 16 GB atau lebih | Llama 3.1 8B | `ollama pull llama3.1:8b` | ±4,9 GB |
| 16 GB atau lebih (alternatif) | Qwen 2.5 7B | `ollama pull qwen2.5:7b` | ±4,7 GB |

Contoh:

```bash
ollama pull llama3.2:3b
```

Jika ragu, pilih `llama3.2:3b`. Output yang tersimpan di notebook intro dan demo dibuat dengan model ini, jadi hasil Anda lebih mudah dibandingkan. Pakai model yang sama di semua notebook.

Catatan tentang jenis model:
- **Model dengan kemampuan *tools*** diperlukan untuk bagian E (*tool calling* dan *agent*) di notebook intro. Keempat model di tabel mendukungnya. Untuk model lain, cek dengan `ollama show <model>`: di bagian *Capabilities* harus ada `tools`.
- **Model *thinking*** (misalnya `qwen3`, `deepseek-r1`) boleh dipakai. Notebook mematikan jejak berpikirnya secara otomatis (`think=False`).
- **Model *embedding*** (misalnya `nomic-embed-text`) **tidak** bisa dipakai sebagai LLM. Notebook memfilternya otomatis; proses embedding tetap memakai `all-MiniLM-L6-v2` dari Python.
- Notebook demo dan tugas memakai konteks `num_ctx = 8192` token (notebook intro: 4096). Ini menambah pemakaian memori dibanding pengaturan default Ollama. Jika komputer kehabisan memori, pakai model yang lebih kecil.

## Langkah 4 – Uji model

```bash
ollama list
```

Contoh output:

```
NAME           ID              SIZE      MODIFIED
llama3.2:3b    a80c4f17acd5    2.0 GB    2 minutes ago
```

**Catat isi kolom NAME persis seperti tertulis, termasuk tag setelah titik dua** (misalnya `llama3.2:3b`). Nama ini akan ditulis di notebook.

Uji model menjawab:

```bash
ollama run llama3.2:3b "In one sentence, what does a bank loan officer do?"
```

Jika model menjawab satu kalimat, Ollama siap dipakai.

## Langkah 5 – Hubungkan ke notebook

Isi nama model dari langkah 4 di notebook yang Anda buka:

| Notebook | Sel | Yang diisi |
|---|---|---|
| `intro-ollama-prompting.ipynb` | 0.1 | `MODEL = "llama3.2:3b"` |
| `demo-week-11.ipynb` dan `self-reflection.ipynb` | 0.3 | `OLLAMA_MODEL = "llama3.2:3b"` |

**Notebook intro.** Output sel 0.2 yang benar dimulai dengan `Model terpasang: ['llama3.2:3b']`, dan baris `Kemampuan` memuat `tools`.

**Notebook demo dan tugas.** Jika `OLLAMA_MODEL` dibiarkan `None`, notebook memakai model chat **pertama** yang ditemukan. Ini berisiko jika Anda punya beberapa model, jadi tulis namanya secara eksplisit.

Saat sel 0.3 dijalankan, output yang benar:

```
Model Ollama: ['llama3.2:3b'] | model chat: ['llama3.2:3b']
Opsi A: Ollama, model llama3.2:3b
```

Jika yang muncul `Opsi B: tidak ada model chat Ollama ...`, notebook tidak menemukan Ollama dan beralih ke Qwen2.5-1.5B dari Hugging Face. Lihat troubleshooting di bawah.

> Pakai model yang sama dari awal sampai akhir tugas di `self-reflection.ipynb`. Jika model berganti, hasil *before* dan *after* di tugas 2 tidak bisa dibandingkan.

---

## Ollama di Google Colab (opsional)

Wajib untuk `intro-ollama-prompting.ipynb`; opsional untuk demo dan tugas.

Colab tidak bisa mengakses Ollama di laptop Anda. Untuk memakai Ollama di Colab, tambahkan sel baru **sebelum** sel 0.2 (notebook intro) atau sel 0.3 (demo dan tugas):

```python
!curl -fsSL https://ollama.com/install.sh | sh
import subprocess, time
subprocess.Popen(["ollama", "serve"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
time.sleep(5)
!ollama pull llama3.2:3b
```

Lalu isi nama model seperti di langkah 5. Langkah ini harus diulang setiap kali runtime Colab di-restart.

---

## Troubleshooting Ollama

| Gejala | Penyebab | Solusi |
|---|---|---|
| `ConnectionError: Ollama belum berjalan` (notebook intro) | Server belum berjalan | Langkah 2, lalu ulangi sel 0.2 |
| `ValueError: ... belum terpasang` (notebook intro) | Nama `MODEL` salah atau model belum di-pull | Samakan persis dengan kolom NAME di `ollama list`, termasuk tag (`:3b`) |
| `... does not support tools` (notebook intro, bagian E) | Model tidak punya kemampuan *tools* | Pakai model lain, misalnya `llama3.2:3b` |
| `Ollama tidak bisa dihubungi: ... Connection refused` | Server belum berjalan | Langkah 2, lalu cek dengan `curl http://127.0.0.1:11434/api/tags` |
| Output sel 0.3 `Opsi B` padahal ingin Ollama | Server mati atau belum ada model chat | Jalankan server, `ollama pull <model>`, lalu **restart kernel** dan jalankan ulang notebook dari sel 0.1 |
| `ValueError: ... bukan model chat di Ollama` | Nama `OLLAMA_MODEL` salah ketik, belum di-pull, atau model embedding | Samakan persis dengan kolom NAME di `ollama list`, termasuk tag (`:3b`) |
| `RuntimeError: model requires more system memory` | RAM tidak cukup | Pakai model lebih kecil (`llama3.2:3b`, `qwen2.5:1.5b`), tutup aplikasi lain |
| `Error: listen tcp 127.0.0.1:11434: bind: address already in use` saat `ollama serve` | Ollama sudah berjalan (aplikasi/service) | Tidak perlu `ollama serve` lagi; langsung pakai |
| Jawaban pertama lambat, berikutnya cepat | Model sedang dimuat ke memori | Normal |
| Memakai proxy kampus | — | Notebook sudah mengabaikan proxy untuk Ollama (`trust_env = False`). Pastikan Ollama berjalan di komputer yang sama dengan notebook |

## Perintah Ollama yang sering dipakai

```bash
ollama list            # daftar model yang terpasang
ollama show <model>    # detail model, termasuk capabilities
ollama ps              # model yang sedang dimuat di memori
ollama pull <model>    # unduh model
ollama stop <model>    # keluarkan model dari memori
ollama rm <model>      # hapus model untuk menghemat disk
```

---

Selanjutnya: [Tutorial 2 – Environment Conda](SETUP-CONDA.md)
