# Tutorial 2 – Menyiapkan Environment Conda `python312`

Tutorial ini menyiapkan environment conda bernama **`python312`** (Python 3.12) berisi semua library untuk menjalankan ketiga notebook: `intro-ollama-prompting.ipynb`, `demo-week-11.ipynb`, dan `self-reflection.ipynb`. Daftar library ada di file [`environment.yml`](environment.yml).

← Kembali ke [README](README.md) · Sebelumnya: [Tutorial 1 – Ollama](SETUP-OLLAMA.md)

---

## Ringkasan perintah

Untuk yang sudah terbiasa (jalankan dari folder proyek):

```bash
# belum punya env python312
conda env create -f environment.yml

# sudah punya env python312
conda env update -n python312 -f environment.yml

conda activate python312
python -m ipykernel install --user --name python312 --display-name "Python 3.12 (python312)"
jupyter lab intro-ollama-prompting.ipynb
```

> Sudah pernah membuat env ini sebelum notebook intro ditambahkan? Jalankan `conda env update` di atas sekali lagi, karena ada library baru di `environment.yml`.

---

## Isi `environment.yml`

| Library | Dipasang lewat | Dipakai untuk |
|---|---|---|
| `python=3.12` | conda | Versi Python env |
| `jupyterlab`, `ipykernel`, `ipywidgets` | conda | Menjalankan notebook dan progress bar unduhan |
| `requests` | conda | Menghubungi server Ollama lewat HTTP |
| `pypdf` | conda | Membaca PDF Bank Arunika |
| `ollama` | pip | Library Python resmi Ollama (notebook intro). Ini **bukan** aplikasi Ollama; aplikasinya diinstal lewat [Tutorial 1](SETUP-OLLAMA.md) |
| `torch` | pip | Backend komputasi embedder dan LLM fallback |
| `sentence-transformers` | pip | Embedder `all-MiniLM-L6-v2` untuk retrieval |
| `transformers` | pip | LLM fallback `Qwen2.5-1.5B-Instruct` (Opsi B) dan bagian G di notebook demo |
| `scikit-learn`, `pandas`, `matplotlib`, `networkx` | pip | Data, model sederhana, dan grafik di notebook demo |

Versi library ditulis sebagai batas minimum (`>=`), sehingga conda/pip memilih versi terbaru yang cocok dengan sistem operasi Anda. `torch` dipasang lewat pip karena wheel resminya tersedia untuk macOS (Apple Silicon), Windows, dan Linux.

Total unduhan sekitar 1–3 GB (terbesar adalah `torch`), jadi gunakan koneksi yang stabil.

---

## Langkah 1 – Pastikan conda terpasang

```bash
conda --version
```

Jika perintah tidak dikenal, instal salah satu:
- **Miniconda** (ringan): <https://docs.anaconda.com/miniconda/>
- **Anaconda** (lengkap): <https://www.anaconda.com/download>

Pengguna Windows: jalankan semua perintah di **Anaconda Prompt**, bukan Command Prompt biasa.

## Langkah 2 – Masuk ke folder proyek

```bash
cd path/ke/minggu11-DSAI
ls        # Windows: dir
```

Pastikan `environment.yml` dan ketiga file `.ipynb` terlihat.

## Langkah 3 – Buat atau lengkapi env `python312`

Cek dulu apakah env `python312` sudah ada:

```bash
conda env list
```

### Jalur A – Env `python312` belum ada

```bash
conda env create -f environment.yml
```

### Jalur B – Env `python312` sudah ada

Jangan buat ulang; cukup lengkapi library yang kurang:

```bash
conda env update -n python312 -f environment.yml
```

Perintah ini **menambah** library yang belum ada dan memperbarui yang versinya di bawah batas minimum. Library lain yang sudah ada di env tidak dihapus.

> Jika env `python312` yang sudah ada **bukan** Python 3.12 (cek dengan `conda run -n python312 python --version`), lebih aman memakai Jalur A dengan nama lain, misalnya `conda env create -f environment.yml -n dsi11`, lalu ganti `python312` dengan `dsi11` di langkah-langkah berikutnya.

## Langkah 4 – Aktifkan env dan verifikasi

```bash
conda activate python312
python --version
```

Output harus `Python 3.12.x`. Lalu cek library:

```bash
python -c "import torch, sentence_transformers, transformers, pypdf, requests, ollama, sklearn, pandas, matplotlib, networkx; print('torch', torch.__version__); print('sentence-transformers', sentence_transformers.__version__); print('transformers', transformers.__version__); print('pypdf', pypdf.__version__); print('OK')"
```

Jika baris terakhir `OK`, semua library terpasang.

Cek akselerator (opsional):

```bash
python -c "import torch; print('CUDA:', torch.cuda.is_available(), '| Apple MPS:', torch.backends.mps.is_available())"
```

Notebook demo dan tugas memilih sendiri: `cuda` (GPU NVIDIA), `mps` (Mac Apple Silicon), atau `cpu`. `Device: cpu` tidak masalah jika Anda memakai Ollama, karena Ollama mengatur pemakaian GPU sendiri. Notebook intro tidak memakai `torch` sama sekali.

## Langkah 5 – Daftarkan env sebagai kernel Jupyter

Supaya env `python312` muncul sebagai pilihan kernel di Jupyter dan VS Code:

```bash
python -m ipykernel install --user --name python312 --display-name "Python 3.12 (python312)"
```

Langkah ini cukup sekali.

## Langkah 6 – Buka notebook

**Jupyter Lab** (env harus aktif):

```bash
jupyter lab intro-ollama-prompting.ipynb
```

Mulai dari notebook intro. Notebook lain dibuka dengan cara yang sama; urutannya ada di [README](README.md#1-alur-belajar).

Browser terbuka. Di pojok kanan atas notebook, pastikan kernel bertuliskan **Python 3.12 (python312)**. Jika bukan, klik nama kernel → pilih **Python 3.12 (python312)**.

**VS Code:**
1. Pasang ekstensi **Python** dan **Jupyter**.
2. Buka folder `minggu11-DSAI`, lalu buka `intro-ollama-prompting.ipynb`.
3. Klik **Select Kernel** (kanan atas) → **Python Environments** → pilih `python312`.

## Langkah 7 – Jalankan sel setup

Sebelum menjalankan, pastikan Ollama berjalan dan nama model sudah diisi ([Tutorial 1, langkah 5](SETUP-OLLAMA.md#langkah-5--hubungkan-ke-notebook)).

| Notebook | Sel setup | Catatan |
|---|---|---|
| `intro-ollama-prompting.ipynb` | 0.1–0.2 | Tidak butuh dokumen lain |
| `demo-week-11.ipynb` | 0.1–0.4 | Butuh `bank_arunika_docs.zip` di folder yang sama. Isi `RUN_PART_G = False` di sel 0.1 untuk melewati unduhan ±6 GB |
| `self-reflection.ipynb` | 0.1–0.4 | Butuh `bank_arunika_docs.zip` di folder yang sama |

Jalankan sel setup secara berurutan. Sel 0.1 berisi `%pip install ...`. Karena library sudah terpasang dari `environment.yml`, perintah ini hanya mengecek dan selesai cepat. Pesan *you may need to restart the kernel* boleh diabaikan jika sel berjalan tanpa error. Jika ada error saat import, lakukan **Kernel → Restart Kernel**, lalu jalankan lagi dari sel 0.1.

Di notebook demo dan tugas, sel 0.3 mengunduh model embedding `all-MiniLM-L6-v2` (~90 MB) dari Hugging Face saat pertama kali dijalankan. Run berikutnya tidak mengunduh lagi.

---

## Troubleshooting conda

| Gejala | Penyebab | Solusi |
|---|---|---|
| `conda: command not found` | Conda belum terpasang atau shell belum diinisialisasi | Instal Miniconda, lalu `conda init zsh` (macOS) atau `conda init bash` (Linux), buka terminal baru |
| `CondaValueError: prefix already exists` | Env `python312` sudah ada | Pakai Jalur B (`conda env update`) |
| `ModuleNotFoundError: No module named 'ollama'` atau `'sentence_transformers'` di notebook | Kernel notebook bukan env `python312`, atau env belum diperbarui | Ganti kernel ke **Python 3.12 (python312)** (langkah 5–6), lalu Jalur B di langkah 3 |
| Kernel `python312` tidak muncul di Jupyter/VS Code | Kernel belum didaftarkan | Jalankan langkah 5, lalu reload Jupyter/VS Code |
| Instalasi `torch` gagal atau sangat lama | Koneksi terputus atau disk penuh | Ulangi `conda env update -n python312 -f environment.yml`; pastikan ruang disk ±5 GB |
| `CondaHTTPError` / gagal unduh | Jaringan kampus memblokir | Ganti jaringan (misalnya hotspot) lalu ulangi |
| Warning `torch_dtype is deprecated! Use dtype instead!` di sel 0.3 (Opsi B) | Versi `transformers` baru | Hanya peringatan, notebook tetap berjalan |
| Ingin memulai ulang dari bersih | Env rusak | `conda deactivate`, `conda env remove -n python312`, lalu Jalur A |

## Menghapus env (setelah perkuliahan)

```bash
conda deactivate
conda env remove -n python312
jupyter kernelspec uninstall python312
```

---

← Kembali ke [README](README.md)
