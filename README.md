# ACO-CNN MNIST Flask — Versi Training dari UI

Versi ini memungkinkan pengguna mengubah parameter ACO dari halaman web dan menjalankan training langsung dari UI.

## Fitur

- UI HTML/CSS bergaya dashboard.
- Slider parameter ACO: jumlah semut, iterasi, epoch ACO, epoch final, alpha, rho, dan Q.
- Tombol `Jalankan Training ACO` dari UI.
- Log training muncul pada halaman web.
- Dataset dibagi menjadi 70% data latih, 15% data validasi, dan 15% data uji.
- Model disimpan otomatis ke folder `model/`.
- Upload gambar digit untuk prediksi setelah model selesai training.

## Struktur Dataset

Letakkan dataset yang sudah diextract ke:

```text
data/raw/
```

Contoh:

```text
data/raw/trainingSet/0
data/raw/trainingSet/1
...
data/raw/trainingSet/9
```

## Cara Menjalankan

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python check_dataset.py
python app.py
```

Lalu buka:

```text
http://127.0.0.1:5000
```

Pada UI, atur parameter ACO lalu klik `Jalankan Training ACO`.

## Catatan

Training dari UI bisa cukup lama karena TensorFlow menjalankan training CNN. Untuk awal, gunakan parameter kecil dulu:

```text
Semut = 3
Iterasi = 2
Epoch ACO = 1
Epoch final = 5
```
