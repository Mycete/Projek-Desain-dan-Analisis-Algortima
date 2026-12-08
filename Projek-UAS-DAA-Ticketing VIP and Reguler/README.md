# Simulasi dan Analisis Performa Antrean Wahana Bermain Menggunakan Dual-Queue (Heap VIP & FCFS Reguler) Berbasis Algoritma Aging

Proyek Ujian Akhir Semester (UAS) mata kuliah **INF203 — Desain dan Analisis Algoritma** (Semester Gasal TA 2025/2026), Program Studi Informatika, Fakultas Teknologi dan Desain, **Universitas Pembangunan Jaya**.

* **Dosen Pengampu:** Riny Nurhajati, S.T., M.T.I.
* **Tim Peneliti:**
  * **Luthfi Asefi** (`2025071011`)
  * **Daniyal Suharya Rosyid** (`2025072026`)
* **Repositori:** [https://github.com/Mycete/Projek-Desain-dan-Analisis-Algortima](https://github.com/Mycete/Projek-Desain-dan-Analisis-Algortima)

---

## 1. Masalah & Konteks Studi Kasus

Operasional wahana taman hiburan dengan antrean jalur ganda (*dual-lane queue*: jalur prioritas **Fast-Track VIP** dan jalur umum **Reguler**) pada kereta berkapasitas tetap $K$ kursi per kloter menghadapi dua persoalan utama:
1. ***Starvation* pada Jalur Reguler:** Algoritma prioritas mutlak (*strict priority*) menahan pengunjung reguler tanpa batas waktu (*indefinite waiting*) saat kedatangan VIP berlangsung masif.
2. ***Underutilization* Kapasitas Kursi:** Pembagian kuota statis menyebabkan kereta berangkat dengan kursi kosong ketika salah satu lajur kekurangan antrean.

### Kriteria Keberhasilan Sistem
* Okupansi kursi mencapai **100%** pada setiap kloter selama total panjang kedua antrean $\ge K$.
* Tidak ada pengunjung reguler yang tertahan melebihi batas toleransi `threshold_aging` kloter berturut-turut.
* Lolos seluruh skenario pengujian unit dan kasus batas fungsional.

---

## 2. Arsitektur Solusi & Struktur Data

Sistem dirancang secara modular untuk memisahkan pemodelan entitas, struktur data antrean, logika penjadwalan, simulasi, dan pengujian:

| Komponen / Sub-Masalah | Struktur Data / Algoritma | Kompleksitas | Keterangan Implementasi |
| :--- | :--- | :---: | :--- |
| **Jalur Prioritas VIP** (`MinHeapVIP`) | Binary Min-Heap berbasis array linear (*from scratch*) | $O(\log V)$ | Menggunakan formula `priority_score = (tier_vip * 10000) + waktu_masuk` (Tier 1: Super VIP, Tier 2: VIP Biasa) tanpa modul `heapq`. |
| **Jalur Antrean Reguler** (`FIFOQueueReguler`) | *Doubly-Ended Queue* (`collections.deque`) | $O(1)$ | Melayani pengunjung umum secara murni *First-Come, First-Served* (FCFS). |
| **Mitigasi *Starvation* & Utilisasi Kursi** (`AgingDispatcher`) | *Aging Scheduling* + *Greedy Cross-Filling* | $O(K \log V)$ per kloter | Mengaktifkan *Mode Keadilan* (kuota reguler $= K$, VIP $= 0$) saat `aging_counter >= threshold_aging`, lalu mengisi sisa kursi kosong dari jalur lain. |
| **Total Eksekusi Simulasi** ($N = V + R$) | Siklus kloter deterministik non-preemptive | **$O(N \log V)$** | Kompleksitas ruang memori **$O(V + R)$**, terjamin berhenti dalam $\lceil N / K \rceil$ iterasi. |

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
4. Ringkasan Skenario Data & Trace EksekusiDataset Uji JSON (data/)visitors_normal.json: 6 pengunjung (3 VIP, 3 Reguler) untuk verifikasi alokasi rasio dasar dan cross-filling sederhana.visitors_vip_flood.json: Stress-test 16 pengunjung (4 VIP Tier 1, 8 VIP Tier 2, dan 4 Reguler R01–R04) untuk menguji pemicuan Aging.Hasil Trace Skenario VIP Flood ($K = 5$, Rasio VIP:Reguler $= 4:1$, threshold_aging $= 2$)KloterMode Keadilan (Aging)Penumpang TerangkutSisa (VIP / Reg) & aging_counter1FalseV03, V06, V09, V12, R018 / 3 | Counter: 12FalseV01, V02, V04, V05, R024 / 2 | Counter: 23TrueR03, R04, V07, V08, V101 / 0 | Counter: 0 (reset)4FalseV110 / 0 | Counter: 05. Rencana Pengujian & Hasil VerifikasiSeluruh kasus uji otomatis dijalankan menggunakan pytest (4 kasus uji utama, 100% PASS):ID & SkenarioInput UjiHasil yang DiharapkanStatusTC-01: Distribusi Normal3 VIP, 3 Reguler ($K=5$, Rasio 4:1)Kloter 1 terisi penuh 5 orang melalui kombinasi rasio & cross-filling.PASSTC-02: Batas VIP Flood12 VIP, 4 Reguler ($K=5$, Threshold=2)Mode Keadilan aktif pada Kloter 3, sisa reguler terangkut tuntas sebelum cross-filling VIP.PASSTC-03: Batas VIP Kosong0 VIP, 5 Reguler ($K=5$)Seluruh 5 kursi terisi penuh oleh pengunjung Reguler via cross-filling.PASSTC-04: Validasi InputTipe tiket tidak valid ("VVIP")Sistem menolak masukan dan membangkitkan ValueError saat parsing.PASS6. Keterbatasan & Pengembangan SelanjutnyaPola Kedatangan: Masukan pengunjung masih dimodelkan secara statis lewat file JSON, belum mensimulasikan kedatangan stokastik waktu-nyata (misalnya distribusi Poisson).Parameter Statis: Rasio kuota dan threshold_aging belum beradaptasi dinamis terhadap lonjakan panjang antrean jangka panjang (di mana gradual aging dapat menjadi alternatif agar lonjakan komplain VIP tetap terkendali).Dinamika Peron: Belum mengakomodasi pembatalan antrean mandiri (reneging) maupun pengurangan kapasitas kursi akibat kendala teknis wahana.7. Petunjuk Reproduksi ProgramPrasyarat: Pastikan Python 3.10+ terpasang (diuji pada Python 3.13.2).Clone Repositori & Masuk ke Folder Proyek:Bashgit clone [https://github.com/Mycete/Projek-Desain-dan-Analisis-Algortima.git](https://github.com/Mycete/Projek-Desain-dan-Analisis-Algortima.git)
cd Projek-Desain-dan-Analisis-Algortima/UAS-DAA-DualQueue-Aging-v2
Instal Dependensi:Bashpip install -r requirements.txt
Jalankan Simulasi Utama:Bashpython main.py
Log perjalanan kloter akan tampil di terminal dan disimpan ke data/output_simulation_log.json.Jalankan Pengujian Otomatis:Bashpython -m pytest -v

---

### Langkah Menyimpan & Push ke GitHub
1. Buka file `README.md` di dalam folder proyekmu (VS Code), ganti isinya dengan teks di atas, lalu simpan (`Ctrl + S`).
2. Di Git Bash (pada folder repositori proyekmu), jalankan:
   ```bash
   git add .
   git commit -m "Update README.md sesuai ringkasan Laporan Teknis D09"
   git push origin main
