# Zenithera Hackathon - Group 8
## ML Predictive Analytics Project

### Deskripsi Project
Project ini dikembangkan untuk Zenithera Hackathon dengan fokus pada predictive analytics menggunakan machine learning.

### Struktur Repository

```
project/
├─ data/              → Dataset mentah & dataset hasil preprocessing
├─ notebooks/         → Eksplorasi data (EDA), eksperimen awal
├─ src/               → Source code utama (pipeline, utils, training script)
├─ models/            → Model yang sudah dilatih / checkpoint
├─ outputs/           → Hasil evaluasi, grafik, laporan metric
├─ requirements.txt   → Daftar dependency
└─ README.md          → Penjelasan project & cara menjalankan
```

### Instalasi

1. Clone repository ini:
```bash
git clone <repository-url>
cd zenithera-hackaton-group8
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

### Cara Menjalankan

1. **Persiapan Data**
   - Letakkan dataset mentah di folder `data/`
   - Jalankan preprocessing script (akan dibuat di `src/`)

2. **Eksplorasi Data**
   - Buka notebook di folder `notebooks/` untuk EDA
   - Gunakan Jupyter Notebook atau JupyterLab

3. **Training Model**
   - Jalankan training script dari folder `src/`
   - Model hasil training akan disimpan di folder `models/`

4. **Evaluasi**
   - Hasil evaluasi dan visualisasi akan disimpan di folder `outputs/`

### Tim
Group 8 - Zenithera Hackathon

### Lisensi
[Tambahkan lisensi sesuai kebutuhan]
