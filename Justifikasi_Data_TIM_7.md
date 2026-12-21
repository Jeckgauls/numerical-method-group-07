# Sumber dan Justifikasi Data — TIM 7

## Status data
Parameter pada simulasi ini **bukan data hasil pengukuran atau datasheet mesin tertentu**. Nilainya merupakan asumsi skenario untuk demonstrasi analisis kinematika. Ketentuan tugas memperbolehkan asumsi dengan justifikasi yang wajar. Jangan menyebutnya sebagai data eksperimen.

## Tabel parameter dan alasan pemilihan

| Parameter | Nilai | Dasar pemilihan / justifikasi | Sumber pendukung |
|---|---:|---|---|
| Panjang engkol, r | 50 mm | Dipilih sebagai skala geometri sederhana untuk simulasi. Ini asumsi tim, bukan ukuran komponen nyata. | Asumsi tim; literatur mendefinisikan r sebagai panjang/jari-jari engkol, bukan menetapkan angka 50 mm. |
| Panjang batang penghubung, L | 150 mm | Dipilih agar L/r = 3 dan L > r. Rasio ini membuat batang lebih panjang daripada engkol pada mekanisme inline yang dimodelkan. | Rothbart, bagian General Slider-Crank Chain; McGill MECH 314, bagian closure equation. |
| Kecepatan sudut, ω | 10 rad/s (≈95,5 rpm) | Diasumsikan konstan untuk mengisolasi hubungan sudut engkol dan gerak peluncur. Bukan spesifikasi motor tertentu. | Asumsi tim; analisis kinematika slider-crank dengan ω konstan dibahas dalam literatur mekanisme. |
| Sudut engkol | 0–360° | Satu putaran penuh untuk mengamati satu siklus gerak. | Definisi siklus rotasi penuh; lihat materi McGill MECH 314. |
| Interval sudut | 1° | Resolusi numerik pilihan tim untuk kurva yang cukup rapat. Dapat diuji ulang dengan interval lebih kecil untuk studi konvergensi. | Keputusan numerik tim, bukan konstanta fisik. |

## Rujukan
1. McGill University, *MECH 314 — Dynamics of Mechanisms: Slider-Crank Velocity Analysis*, 27 Agustus 2010. Menjelaskan skema slider-crank, geometri, dan persamaan penutupan (closure equation). https://cim.mcgill.ca/~paul/SlCrV081.pdf
2. H. A. Rothbart, *Mechanical Design Handbook*, bagian 3.9 “Kinematic Properties of Mechanisms”, subbagian “The General Slider-Crank Chain” dan “The In-Line Slider-Crank Mechanism”. https://nibmehub.com/opac-service/pdf/read/Mechanical%20Design%20Handbook%20Measurement-Rothbart.pdf
3. *Marks’ Standard Handbook for Mechanical Engineers*, bagian “Rotary and Reciprocating Elements — Slider Crank Mechanism”. Memuat persamaan perpindahan slider dan definisi parameter r, l, θ. https://gbppr.ddns.net/2600/cybertek/Wildflower_Doomsday_Disks/1_DOOMSDAY_FILES_VOLUME_ONE/USEFUL_BOOKS/MARKS_STANDARD_FOR_MECHANICAL_ENGINEER/SECT_8_MACHINE_ELEMENTS.pdf

## Batasan sumber
Referensi di atas mendukung **model geometri dan teori kinematika**, tetapi tidak menyatakan bahwa 50 mm, 150 mm, dan 10 rad/s adalah ukuran baku. Angka tersebut adalah asumsi skenario yang harus dilabeli demikian. Jika dosen meminta data komponen nyata, ganti dengan data datasheet atau hasil pengukuran komponen pilihan tim dan perbarui semua berkas terkait.
