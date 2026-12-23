# Optimasi Penugasan Karyawan dengan Python

Menugaskan 4 karyawan ke 4 tugas di Toko Sepatu SPECS Plaza Medan Fair (satu orang satu tugas) dengan total waktu paling kecil. Proyek ini mereproduksi hasil artikel Sinurat dkk. (2026), yang memakai metode Hungarian dengan QM for Windows.

## Data

Estimasi waktu pengerjaan. Artikel sumber tidak menyebutkan satuan waktunya.

| Karyawan | Pelayanan | Stok | Kasir | Display |
|---|---|---|---|---|
| A | 28 | 45 | 40 | 32 |
| B | 25 | 38 | 28 | 35 |
| C | 33 | 30 | 34 | 28 |
| D | 30 | 42 | 26 | 31 |

## Hasil

| Karyawan | Tugas | Waktu |
|---|---|---|
| A | Display | 32 |
| B | Pelayanan | 25 |
| C | Stok | 30 |
| D | Kasir | 26 |
| **Total** | | **113** |

Pengecekan semua 24 kemungkinan penugasan memberi hasil terbaik yang sama, yaitu 113. Total terburuk adalah 150 dan rata-ratanya 131,25.

## Metode

Notebook memakai `linear_sum_assignment` dari SciPy. Fungsi ini memakai algoritma Jonker-Volgenant yang dimodifikasi, yang menyelesaikan masalah penugasan yang sama dengan metode Hungarian. Hasilnya lalu diperiksa dengan brute force.

## Cara menjalankan

Buka `Hungarian_SPECS.ipynb` di Google Colab lalu pilih **Runtime > Run all**, atau jalankan di komputer sendiri:

```bash
pip install numpy pandas scipy notebook
jupyter notebook Hungarian_SPECS.ipynb
```

## Sumber data

E. W. Sinurat, S. K. Nasution, dan A. A. Tanjung, "Optimasi Penugasan Karyawan Menggunakan Metode Hungarian dengan Bantuan QM for Windows (Studi Kasus Toko Sepatu SPECS Plaza Medan Fair)," *Manis: Jurnal Manajemen dan Bisnis*, vol. 9, no. 2, hlm. 106–113, 2026. DOI: [10.30598/manis.9.2.106-113](https://doi.org/10.30598/manis.9.2.106-113)
