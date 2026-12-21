# TIM 7 — Analisis Gerak Mekanisme Penghubung (Crank-Slider)

## 1. Latar belakang
Mekanisme engkol-peluncur mengubah gerak rotasi engkol menjadi gerak translasi bolak-balik pada peluncur. Mekanisme ini banyak dijumpai pada mesin torak dan sistem penggerak bolak-balik.

## 2. Tujuan
1. Menentukan posisi peluncur untuk satu siklus putaran engkol.
2. Menghitung kecepatan dan percepatan peluncur secara numerik.
3. Memeriksa ketepatan solusi numerik melalui persamaan geometri dan pembanding analitik.
4. Mengamati karakteristik gerak sepanjang satu siklus.

## 3. Geometri, asumsi, dan data
Mekanisme yang dipilih adalah **engkol-peluncur segaris (inline slider-crank)**.

| Parameter | Simbol | Nilai | Keterangan |
|---|---:|---:|---|
| Panjang engkol | r | 50 mm | Jarak pusat putar ke pin engkol |
| Panjang batang penghubung | L | 150 mm | Jarak pin engkol ke pin peluncur |
| Kecepatan sudut engkol | ω | 10 rad/s | Konstan, berlawanan/ searah jarum jam mengikuti konvensi sudut positif |
| Rentang sudut | θ | 0–360° | Satu siklus penuh |
| Langkah sudut | Δθ | 1° | Diskretisasi perhitungan |

Nilai di atas merupakan **asumsi skenario rekayasa untuk tugas**, bukan hasil pengukuran komponen tertentu. Rasio L/r = 3 sehingga batang penghubung lebih panjang daripada engkol dan konfigurasi dapat bergerak sepanjang satu putaran penuh. Semua perhitungan internal memakai meter, detik, dan radian; tabel keluaran posisi ditampilkan dalam mm.

## 4. Model matematis
Pusat engkol ditetapkan di O = (0, 0), sumbu peluncur berada pada sumbu-x. Posisi pin engkol:
- x_A = r cos θ
- y_A = r sin θ

Peluncur B berada di (x, 0). Panjang batang penghubung tetap L, sehingga:
\[
(x-r\cos\theta)^2+(r\sin\theta)^2=L^2
\]

Bentuk fungsi akar:
\[
f(x;\theta)=(x-r\cos\theta)^2+r^2\sin^2\theta-L^2=0
\]

Cabang fisik yang dipilih untuk peluncur di sebelah kanan engkol:
\[
x(\theta)=r\cos\theta+\sqrt{L^2-r^2\sin^2\theta}
\]

Sudut harus dalam radian saat dihitung. Karena L > r, nilai di dalam akar selalu positif pada satu putaran.

## 5. Metode numerik yang digunakan
1. **Metode akar persamaan — Bisection (bagi dua).** Untuk setiap θ, akar f(x;θ)=0 dicari pada interval [r cos θ, r cos θ + L]. Pada batas kiri f ≤ 0 dan pada batas kanan f ≥ 0, sehingga interval mengurung akar cabang yang dipilih.
2. **Diferensiasi numerik — beda hingga pusat periodik.** Dengan θ(t)=ωt dan langkah waktu Δt=Δθ/ω, kecepatan dihitung dengan (x[i+1]-x[i-1])/(2Δt), sedangkan percepatan dihitung dengan (x[i+1]-2x[i]+x[i-1])/Δt². Indeks dibuat periodik untuk menyambungkan 360° ke 0°.
3. **Interpolasi linear.** `numpy.interp` digunakan untuk memperkirakan posisi, kecepatan, dan percepatan pada sudut evaluasi tertentu yang tidak harus menjadi titik grid.

Metode dipilih sesuai kebutuhan: akar persamaan menyelesaikan kendala geometri, diferensiasi memperoleh besaran kinematika dari data posisi, dan interpolasi mengambil nilai pada sudut yang diminta.

## 6. Validasi
- **Validasi geometri:** hitung kembali panjang batang `sqrt((x-r cosθ)^2+(r sinθ)^2)` dan bandingkan dengan L pada setiap sudut.
- **Pembanding posisi analitik:** bandingkan hasil Bisection dengan bentuk eksplisit x(θ) di Bagian 4.
- **Pembanding pustaka:** bila SciPy tersedia, bandingkan akar Bisection dengan `scipy.optimize.brentq` pada beberapa sudut. SciPy hanya menjadi pemeriksaan tambahan; kode utama tetap dapat dijalankan tanpa SciPy.

Selisih maksimum dan galat panjang batang dicetak saat program dijalankan dan disimpan dalam `hasil/validasi.txt`.

## 7. Cara menjalankan
### Google Colab
1. Unggah `notebooks/Tim_7_Crank_Slider_Colab.ipynb` ke Google Colab.
2. Pilih **Runtime → Run all**.
3. Grafik dan tabel akan ditampilkan. File CSV dan PNG dapat diunduh dari panel Files atau dibuat ulang dengan menjalankan kode.

### Lokal
Pasang dependensi:
```bash
pip install numpy pandas matplotlib
```
Jalankan dari folder repository:
```bash
python src/main.py
```
Opsional untuk pembanding akar SciPy:
```bash
pip install scipy
```

## 8. Ringkasan keluaran
Program menghasilkan:
- `hasil/data_kinematika.csv`: posisi, kecepatan, dan percepatan terhadap sudut.
- `hasil/grafik_posisi.png`, `hasil/grafik_kecepatan.png`, `hasil/grafik_percepatan.png`.
- `hasil/ringkasan_sudut.csv`: interpolasi pada sudut 45°, 90°, 135°, 180°, 225°, 270°, dan 315°.
- `hasil/validasi.txt`: galat maksimum pemeriksaan geometri dan pembanding analitik.

## 9. Referensi
- Norton, R. L. *Design of Machinery: An Introduction to the Synthesis and Analysis of Mechanisms and Machines*. McGraw-Hill. (Rujukan konsep analisis kinematika mekanisme).
- Chapra, S. C., & Canale, R. P. *Numerical Methods for Engineers*. McGraw-Hill. (Rujukan metode akar persamaan, diferensiasi numerik, dan interpolasi).

Persamaan kendala panjang batang pada proyek ini juga diturunkan langsung dari teorema Pythagoras berdasarkan geometri koordinat titik A dan B.
