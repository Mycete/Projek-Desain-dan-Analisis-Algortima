# Simulasi dan Analisis Performa Antrean Wahana Bermain Menggunakan Dual-Queue (Heap VIP & FCFS Reguler) Berbasis Algoritma Aging

Proyek Ujian Akhir Semester (UAS) mata kuliah **INF203 — Desain dan Analisis Algoritma** (Semester Gasal TA 2025/2026), Program Studi Informatika, Fakultas Teknologi dan Desain, **Universitas Pembangunan Jaya**.

* **Dosen Pengampu:** Riny Nurhajati, S.T., M.T.I.
* **Anggota Kelompok:**
  * **Luthfi Asefi** (`2025071011`) — Perancangan arsitektur sistem, implementasi struktur data *Binary Min-Heap VIP* mandiri (`min_heap_vip.py`), pemodelan entitas (`models.py`), diagram alur, serta penyusunan laporan teknis.
  * **Daniyal Suharya Rosyid** (`2025072026`) — Implementasi antrean *FIFO Reguler* (`fifo_queue_reguler.py`), logika penjadwalan *Aging & Greedy Cross-Filling* (`aging_dispatcher.py`), dataset simulasi JSON, serta *unit testing* (`pytest`).
* **Repositori GitHub:** [https://github.com/Mycete/Projek-Desain-dan-Analisis-Algortima](https://github.com/Mycete/Projek-Desain-dan-Analisis-Algortima)

---

## 1. Latar Belakang & Rumusan Masalah

Operasional wahana taman hiburan dengan antrean jalur ganda (*dual-lane queue*: jalur prioritas **Fast-Track VIP** dan jalur umum **Reguler**) pada kereta berkapasitas tetap $K$ kursi per kloter menghadapi dua tantangan algoritmik utama:

1. ***Starvation* pada Jalur Reguler:** Penerapan prioritas mutlak (*strict priority*) membuat pengunjung reguler tertahan tanpa batas waktu (*indefinite waiting*) ketika terjadi lonjakan kedatangan pengunjung VIP secara masif (*VIP flood*).
2. ***Underutilization* Kapasitas Kursi:** Pembagian kuota statis menyebabkan kereta berangkat dengan kursi kosong apabila salah satu jalur antrean sedang sepi.

### Kriteria Keberhasilan Sistem
* **Utilisasi Kursi Optimal:** Okupansi kereta mencapai **100%** pada setiap kloter selama total panjang kedua antrean $\ge K$.
* **Mitigasi *Starvation* Terukur:** Tidak ada pengunjung reguler yang tertahan melebihi batas toleransi `threshold_aging` kloter berturut-turut saat antrean reguler tersedia.
* **Validitas Fungsional:** Lolos seluruh skenario pengujian unit, kasus batas (*boundary*), dan penanganan masukan tidak valid.

---

## 2. Arsitektur Solusi & Struktur Data

Sistem dirancang secara modular untuk memisahkan pemodelan data pengunjung, struktur data antrean, logika penjadwalan, mesin simulasi, dan pengujian otomatis:

| Komponen / Modul | Struktur Data & Algoritma | Kompleksitas Waktu | Keterangan Implementasi |
| :--- | :--- | :---: | :--- |
| **`MinHeapVIP`** (`src/algorithms/min_heap_vip.py`) | Binary Min-Heap berbasis array linear (*from scratch*) | $O(\log V)$ | Diimplementasikan mandiri tanpa modul `heapq`. Prioritas dihitung dengan formula `priority_score = (tier_vip * 10000) + waktu_masuk` (`Tier 1`: Super VIP, `Tier 2`: VIP Biasa). |
| **`FIFOQueueReguler`** (`src/algorithms/fifo_queue_reguler.py`) | *Doubly-Ended Queue* (`collections.deque`) | $O(1)$ | Melayani pengunjung umum secara adil berdasarkan urutan kedatangan (*First-Come, First-Served* / FCFS). |
| **`AgingDispatcher`** (`src/algorithms/aging_dispatcher.py`) | *Aging Scheduling* + *Greedy Cross-Filling* | $O(K \log V)$ per kloter | Mengaktifkan **Mode Keadilan** (kuota reguler $= K$, VIP $= 0$) saat `aging_counter >= threshold_aging`, lalu mengisi sisa kursi kosong dari jalur lain. |
| **`RideSimulator`** (`src/simulator.py`) | Siklus kloter deterministik non-preemptive | **$O(N \log V)$** | Memproses seluruh $N = V + R$ pengunjung hingga kedua antrean kosong dalam $\lceil N / K \rceil$ kloter dengan kompleksitas ruang **$O(V + R)$**. |

---

## 3. Struktur Direktori Proyek

```text
Projek-Desain-dan-Analisis-Algortima/
└── UAS-DAA-DualQueue-Aging-v2/
    ├── data/
    │   ├── output_simulation_log.json
    │   ├── visitors_normal.json
    │   └── visitors_vip_flood.json
    ├── docs/
    │   └── D09_Laporan_Teknis_INF203.pdf
    ├── images/
    │   └── flowchart_dual_queue_aging_bw.png
    ├── src/
    │   ├── __init__.py
    │   ├── models.py
    │   ├── simulator.py
    │   └── algorithms/
    │       ├── __init__.py
    │       ├── aging_dispatcher.py
    │       ├── fifo_queue_reguler.py
    │       └── min_heap_vip.py
    ├── tests/
    │   ├── __init__.py
    │   └── test_simulation.py
    ├── .gitignore
    ├── main.py
    ├── README.md
    └── requirements.txt
```

---

## 4. Ringkasan Dataset & Trace Eksekusi

### Dataset Simulasi (`data/`)
* **`visitors_normal.json`:** Berisi 6 pengunjung (3 VIP dan 3 Reguler) untuk memverifikasi pembagian kuota rasio normal serta mekanisme *greedy cross-filling*.
* **`visitors_vip_flood.json`:** Berisi 16 pengunjung (4 VIP Tier 1, 8 VIP Tier 2, dan 4 Reguler `R01`–`R04`) sebagai *stress-test* lonjakan VIP ekstrem untuk memicu aktivasi *Mode Keadilan (Aging)*.

### Trace Eksekusi Skenario *VIP Flood* ($K = 5$, Rasio VIP:Reguler $= 4:1$, `threshold_aging` $= 2$)
| Kloter | *Mode Keadilan* (`Aging`) | Penumpang Terangkut | Sisa Antrean (VIP / Reguler) | `aging_counter` |
| :---: | :---: | :--- | :---: | :---: |
| **1** | `False` | `V03, V06, V09, V12, R01` | `8 / 3` | `1` |
| **2** | `False` | `V01, V02, V04, V05, R02` | `4 / 2` | `2` |
| **3** | `True` | `R03, R04, V07, V08, V10` | `1 / 0` | `0` *(reset)* |
| **4** | `False` | `V11` | `0 / 0` | `0` |

---

## 5. Rencana Pengujian & Hasil Verifikasi

Pengujian fungsional otomatis dijalankan menggunakan `pytest` pada `tests/test_simulation.py` dengan tingkat keberhasilan **100% (4/4 PASS)**:

| ID | Skenario Uji | Kondisi & Masukan | Hasil yang Diharapkan | Status |
| :--- | :--- | :--- | :--- | :---: |
| **TC-01** | Distribusi Normal | 3 VIP, 3 Reguler ($K=5$, Rasio 4:1) | Kloter 1 terisi penuh 5 penumpang melalui kombinasi alokasi rasio dan *cross-filling*. | **PASS** |
| **TC-02** | *Boundary*: VIP Flood | 12 VIP (Tier 1 & 2), 4 Reguler ($K=5$, Threshold=2) | *Mode Keadilan* aktif pada Kloter 3; sisa pengunjung reguler terangkut sebelum *cross-filling* VIP. | **PASS** |
| **TC-03** | *Boundary*: VIP Kosong | 0 VIP, 5 Reguler ($K=5$) | Seluruh 5 kursi terisi penuh oleh pengunjung Reguler melalui mekanisme *cross-filling*. | **PASS** |
| **TC-04** | *Invalid Input* | Tipe tiket tidak valid (`"VVIP"`) | Sistem menolak masukan dan membangkitkan pengecualian `ValueError`. | **PASS** |

---

## 6. Keterbatasan & Pengembangan Selanjutnya

1. **Pola Kedatangan Statis:** Masukan pengunjung saat ini dimuat secara statis melalui berkas JSON dan belum memodelkan kedatangan stokastik waktu-nyata (misalnya proses Poisson).
2. **Parameter Penjadwalan Tetap:** Rasio alokasi kursi dan nilai `threshold_aging` bersifat konstan; pengembangan berikutnya dapat menerapkan *adaptive aging* atau *gradual aging* berdasarkan laju pertumbuhan antrean.
3. **Dinamika Operasional Peron:** Simulasi belum mengakomodasi pembatalan antrean mandiri (*reneging*) maupun pengurangan kapasitas kursi kereta akibat kendala teknis.

---

## 7. Petunjuk Instalasi & Reproduksi

1. **Prasyarat:**
   * **Python 3.10** atau lebih baru (diuji pada Python 3.13.2).
2. **Clone Repositori & Masuk ke Direktori Proyek:**
   ```bash
   git clone https://github.com/Mycete/Projek-Desain-dan-Analisis-Algortima.git
   cd Projek-Desain-dan-Analisis-Algortima/UAS-DAA-DualQueue-Aging-v2
   ```
   *(Sesuaikan nama subfolder jika kamu telah mengganti nama folder proyek di dalam repositori).*
3. **Instal Dependensi:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Menjalankan Simulasi Utama:**
   ```bash
   python main.py
   ```
   Ringkasan manifest per kloter akan ditampilkan di terminal dan seluruh log hasil eksekusi disimpan ke `data/output_simulation_log.json`.
5. **Menjalankan Unit Testing (`pytest`):**
   ```bash
   python -m pytest -v
   ```
