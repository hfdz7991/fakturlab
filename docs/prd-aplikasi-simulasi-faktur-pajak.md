# Product Requirements Document (PRD): Aplikasi Simulasi Faktur Pajak (Coretax & UU HPP)

**Versi:** 1.0\
**Target Platform:** Web Browser Desktop & Mobile (*Standalone Single-File HTML*, 100% *Client-Side*, Tanpa Akun)\
**Basis Regulasi Acuan:** UU PPN s.t.d.t.d. UU No. 7 Tahun 2021 (UU HPP), PMK 81/2024 (Ketentuan Perpajakan dalam Rangka Coretax), PMK 131/2024 (Tarif PPN 12% & DPP Nilai Lain 11/12), serta PMK teknis DPP Nilai Lain dan Besaran Tertentu.

> **Catatan Arsitektur Regulasi:** Seluruh daftar tarif, aturan kunci kode transaksi, kode barang/jasa, satuan ukur, dan redaksi cap fasilitas disimpan dalam satu objek konfigurasi terpusat (`TAX_RULES_CONFIG`) di dalam script, sehingga mudah diaudit dan diperbarui bila terdapat perubahan ketentuan teknis atau Peraturan Dirjen Pajak (PER) terbaru.

---

## 1. Ringkasan Eksekutif & Ruang Lingkup

Aplikasi ini adalah simulator pembuatan Faktur Pajak berbasis satu file HTML tunggal (*standalone*) untuk membantu pengguna—seperti staf pajak, pelaku usaha, peserta brevet, maupun mahasiswa—berlatih menyusun Faktur Pajak yang sesuai dengan struktur **Coretax** dan aturan tarif **UU HPP + PMK 131/2024**, lengkap dengan validasi aturan secara *real-time* dan keluaran cetak (*printout*) A4 yang menyerupai format Faktur Pajak Coretax.

### Tujuan Utama

* **Kepatuhan Aturan secara Real-Time (Sandbox + Validator):** Mengunci kombinasi kode transaksi dan skema tarif yang keliru, sambil memberikan penjelasan dasar hukum singkat secara kontekstual.
* **Kemiripan Visual & Keamanan:** Menghasilkan keluaran cetak/PDF yang proporsional dan familier dengan tata letak Faktur Pajak Coretax, namun dilengkapi pengaman permanen agar tidak dapat disalahgunakan sebagai dokumen pajak resmi.
* **Portabilitas Maksimal:** Berjalan tanpa instalasi, tanpa server/database, tanpa login, dan dapat dibuka langsung secara *offline* dari satu file `.html`.

### Di Luar Ruang Lingkup (*Non-Goals*)

* Tidak terhubung ke API Coretax/DJP, tidak menerbitkan NSFP asli, dan tidak melakukan tanda tangan elektronik tersertifikasi.
* Tidak mencakup pelaporan SPT Masa PPN, pembuatan Nota Retur/Nota Pembatalan, atau fitur manajemen multi-user berbasis cloud.

---

## 2. Arsitektur Teknis & Persyaratan Non-Fungsional

| Aspek | Spesifikasi Teknis |
| --- | --- |
| **Distribusi File** | Satu file tunggal `index.html` berisi HTML, CSS, Vanilla JavaScript, dataset bawaan, dan generator QR Code SVG ringan (*zero external CDN dependency*). Nama lama `simulasi-faktur-pajak.html` dipertahankan sebagai pengalihan permanen ke halaman utama. |
| **Kompatibilitas Offline** | Harus berjalan penuh melalui protokol `file://` maupun static hosting tanpa koneksi internet. |
| **Penyimpanan Lokal** | Menggunakan `localStorage` untuk menyimpan daftar draft faktur (*Save Draft*, *Load Draft*, *Duplicate*, *Delete*) serta *Auto-Save* sesi aktif. |
| **Portabilitas Data** | Mendukung **Export/Import JSON** untuk satu faktur atau seluruh draft agar pengguna/pengajar dapat membagikan skenario simulasi antarperangkat. |
| **Mesin Cetak** | Menggunakan `window.print()` dengan stylesheet `@media print` khusus kertas **A4 Portrait**, menjaga ketajaman teks vektor untuk fitur *"Save as PDF"* di browser. |
| **Responsivitas UI** | Pada layar desktop menggunakan tata letak *split-screen* (Form & Validator di kiri, *Live Preview* A4 di kanan); pada layar sempit beralih ke mode tab (*Form* / *Preview*). |

---

## 3. Alur Pengguna & Pengalaman Sandbox Validator

1. **Inisialisasi Sesi:** Pengguna membuka file HTML dan langsung masuk ke ruang kerja (*sandbox*) dengan form faktur baru (atau memilih tombol **Muat Draft** / **Muat Contoh Kasus**).
2. **Pengisian Berpandu Validator:**
   * Saat pengguna memilih **Kode Transaksi (01–10)**, sistem otomatis menyesuaikan skema tarif yang tersedia, mengunci opsi yang bertentangan dengan regulasi, serta menampilkan atau menyembunyikan bidang wajib (seperti **Cap Fasilitas** untuk kode 07 dan 08).
   * Panel **Keterangan Dasar Hukum** di dekat pilihan kode transaksi dan tarif menampilkan ringkasan singkat alasan aturan tersebut berlaku (misalnya perbedaan penggunaan tarif 12% penuh untuk BKP mewah vs. DPP Nilai Lain 11/12 pada PMK 131/2024).
3. **Panel Validasi Real-Time (Compliance Meter):**
   * **Status Hijau (Valid):** Seluruh aturan wajib terpenuhi; tombol cetak aktif penuh.
   * **Status Kuning (Peringatan / Soft Warning):** Terdapat anomali administratif yang tidak memblokir simulasi (misalnya format NPWP belum 16 digit atau NITKU belum 22 digit, karena identitas dibuat bebas isi).
   * **Status Merah (Error Kritis / Blocking):** Terdapat pelanggaran aturan substantif (misalnya kode 07/08 belum memilih cap fasilitas, total item bernilai nol, atau tanggal Faktur Pengganti mendahului tanggal Faktur Normal). Tombol cetak menampilkan peringatan atau tetap menandai status belum valid.
4. **Simpan Draft & Alur Faktur Pajak Pengganti:**
   * Pengguna dapat menyimpan faktur sebagai draft dengan label khusus.
   * Dari draft berstatus **Normal (`00`)** atau **Pengganti (`01`, dst.)**, pengguna dapat mengeklik **"Buat Faktur Pajak Pengganti"** untuk menyalin seluruh data, menaikkan kode status otomatis, mempertahankan 13 digit nomor seri pokok, dan mencatat tautan referensi ke faktur yang diganti.
5. **Cetak / Simpan PDF:** Pengguna mengeklik **"Cetak / Simpan PDF"** untuk memicu dialog cetak browser yang hanya merender kanvas A4 Faktur Pajak beserta watermark simulasi.

---

## 4. Spesifikasi Fungsional & Mesin Aturan Perpajakan

### 4.1 Identitas PKP Penjual & Pembeli (Bebas Isi + Asistensi Format)

Seluruh bidang identitas dapat diisi bebas untuk memudahkan simulasi cepat, namun tetap mengikuti struktur Coretax dan memberi *soft warning* jika formatnya tidak standar:

* **Identitas Penjual (PKP):** Nama PKP, Alamat Lengkap, NPWP (16 digit), NITKU (22 digit, otomatis menyarankan `NPWP + 000000` namun dapat diubah), Kota Penandatanganan, Nama Penandatangan, Jabatan.
* **Identitas Pembeli / Penerima JKP:**
  * Jenis Identitas: `NPWP (16 Digit)` | `NIK (16 Digit)` | `Paspor` | `Identitas Lainnya`.
  * Nomor Identitas (bebas isi; *soft warning* jika NPWP/NIK tidak berjumlah 16 digit).
  * NITKU Pembeli (opsional/otomatis jika NPWP diisi, 22 digit).
  * Nama Pembeli, Alamat Pembeli, Email Pembeli (opsional, untuk tampilan referensi Coretax).

### 4.2 Penomoran Seri (NSFP Dummy) & Faktur Pajak Pengganti

* **Struktur NSFP Coretax (17 Digit):** `[KK][SS][YY][11 Digit Urut]`
  * `KK` = 2 digit Kode Transaksi (`01` s.d. `10`).
  * `SS` = 2 digit Kode Status (`00` untuk Normal; `01`, `02`, dst. untuk Faktur Pajak Pengganti).
  * `YY` + 11 digit = Nomor seri *dummy* yang dapat digenerate otomatis (contoh: `04002600000000001` dengan penanda jelas bahwa ini nomor seri simulasi) atau diketik manual oleh pengguna.
* **Aturan Faktur Pajak Pengganti:**
  * Mempertahankan 13 digit nomor seri belakang yang sama dengan Faktur Pajak yang diganti.
  * Mengubah `SS` dari `00` menjadi `01` (atau naik satu tingkat dari pengganti sebelumnya).
  * Kode Transaksi `KK` tetap boleh diubah jika kesalahan transaksi memang terjadi pada kode transaksi (sesuai praktik penggantian faktur), sambil tetap menjaga nomor seri pokok.
  * Validasi: **Tanggal Faktur Pengganti** harus sama dengan atau setelah tanggal Faktur yang diganti.
  * Pada printout, sistem otomatis mencetak keterangan referensi penggantian (contoh: *"Mengganti Faktur Pajak Nomor \[NSFP Lama\] tanggal \[Tanggal Lama\]"*).

### 4.3 Matriks Penguncian Kode Transaksi (01–10)

Mesin aturan mengunci kombinasi skema DPP, tarif, dan cap fasilitas berdasarkan kode transaksi berikut:

| Kode | Peruntukan Transaksi | Skema DPP & Tarif yang Diizinkan | Aturan Kunci & Catatan Coretax |
| --- | --- | --- | --- |
| **01** | Penyerahan BKP/JKP kepada selain Pemungut PPN (umum non-DPP Nilai Lain) | Tarif Umum **12% Penuh** (BKP Tergolong Mewah + opsi PPnBM). | **Mengunci** opsi DPP Nilai Lain 11/12 dan Besaran Tertentu; jika pengguna memilih BKP Non-Mewah/JKP biasa, validator menyarankan pindah ke **Kode 04**. |
| **02** | Penyerahan kepada Pemungut PPN **Instansi Pemerintah** | Tarif 12% Penuh (BKP Mewah) **atau** DPP Nilai Lain 11/12 × 12% (BKP Non-Mewah/JKP) **atau** DPP Nilai Lain Khusus. | Prioritas kode transaksi mengalahkan Kode 04: penyerahan non-mewah ke instansi pemerintah tetap memakai **Kode 02** dengan sakelar **DPP Nilai Lain 11/12 aktif**. Mengunci Besaran Tertentu. |
| **03** | Penyerahan kepada Pemungut PPN **Lainnya** (BUMN tertentu, Kontraktor Migas, dll.) | Tarif 12% Penuh **atau** DPP Nilai Lain 11/12 × 12% **atau** DPP Nilai Lain Khusus. | Sama seperti Kode 02: prioritas kode tetap **03** dengan opsi DPP Nilai Lain 11/12 aktif pada rincian barang. Mengunci Besaran Tertentu. |
| **04** | Penyerahan yang menggunakan **DPP Nilai Lain** (kepada selain Pemungut 02/03 & tanpa fasilitas 07/08) | **DPP Nilai Lain 11/12 × 12%** (umum BKP non-mewah & JKP sesuai PMK 131/2024) **atau** **DPP Nilai Lain Khusus** (pemakaian sendiri, pemberian cuma-cuma, dll.). | **Mengunci** tarif 12% penuh tanpa DPP Nilai Lain dan mengunci Besaran Tertentu. Kolom DPP Nilai Lain wajib tampil di tabel item & total. |
| **05** | Penyerahan yang PPN-nya dipungut dengan **Besaran Tertentu** (Pasal 9A UU PPN) | **Hanya Besaran Tertentu** (tarif efektif sektoral sesuai PMK teknis). | **Mengunci** tarif 12% umum, DPP Nilai Lain 11/12, dan PPnBM. Menampilkan catatan regulasi bahwa Pajak Masukan atas transaksi ini umumnya tidak dapat dikreditkan oleh pembeli. |
| **06** | Penyerahan lainnya kepada turis asing (*VAT Refund* Pasal 16E UU PPN) / penyerahan khusus tertentu | Tarif 12% Penuh **atau** DPP Nilai Lain 11/12 × 12% (sesuai jenis barang yang diserahkan). | Menyarankan penggunaan identitas **Paspor** pada data pembeli jika skenario adalah turis asing (*VAT Refund*). |
| **07** | Penyerahan yang PPN/PPnBM-nya **Tidak Dipungut** atau **Ditanggung Pemerintah (DTP)** | Tarif 12% Penuh **atau** DPP Nilai Lain 11/12 × 12% **atau** DPP Nilai Lain Khusus. | **Wajib memilih Keterangan Tambahan / Cap Fasilitas** dan dapat mengisi Nomor Dokumen Fasilitas. PPN tetap terhitung dan tampil di faktur, namun berstatus tidak dipungut/DTP sesuai cap. |
| **08** | Penyerahan yang **Dibebaskan** dari pengenaan PPN/PPnBM | Tarif 12% Penuh **atau** DPP Nilai Lain 11/12 × 12% **atau** DPP Nilai Lain Khusus. | **Wajib memilih Keterangan Tambahan / Cap Fasilitas** dan opsional Nomor Dokumen/SKB. Menampilkan cap pembebasan PPN secara otomatis di badan faktur. |
| **09** | Penyerahan Aktiva yang menurut tujuan semula tidak untuk diperjualbelikan (Pasal 16D UU PPN) | Tarif 12% Penuh **atau** DPP Nilai Lain 11/12 × 12% (sesuai objek aktiva mewah vs. non-mewah). | Mengunci Besaran Tertentu. Menampilkan keterangan singkat Pasal 16D UU PPN. |
| **10** | Penyerahan lainnya (kode tambahan di sistem Coretax untuk transaksi khusus di luar 01–09) | Fleksibel terkendali: Tarif 12% Penuh **atau** DPP Nilai Lain 11/12 × 12% **atau** DPP Nilai Lain Khusus. | Menampilkan *info-note* bahwa Kode 10 di Coretax digunakan untuk penyerahan khusus sesuai ketentuan teknis DJP yang tidak tercakup pada kode 01–09. |

### 4.4 Variasi Skema Tarif, Uang Muka/Termin, & Rumus Perhitungan

Aplikasi mendukung seluruh skema perhitungan berikut pada level baris (*line item*) dan agregasi total:

1. **Tarif Umum 12% Penuh (BKP Tergolong Mewah):**
   * $\text{Total Baris} = (\text{Harga Satuan} \times \text{Kuantitas}) - \text{Potongan Harga}$
   * $\text{DPP} = \text{Total Baris}$
   * $\text{PPN} = 12\% \times \text{DPP}$
   * $\text{PPnBM} = \text{Tarif PPnBM} \times \text{DPP}$ (opsional sesuai kategori barang mewah)
2. **DPP Nilai Lain 11/12 (PMK 131/2024 — BKP Non-Mewah & JKP):**
   * $\text{Total Baris} = (\text{Harga Satuan} \times \text{Kuantitas}) - \text{Potongan Harga}$
   * $\text{DPP Nilai Lain} = \frac{11}{12} \times \text{Total Baris}$
   * $\text{PPN} = 12\% \times \text{DPP Nilai Lain}$ *(menghasilkan beban efektif 11% dari Total Baris)*
3. **DPP Nilai Lain Khusus (Pasal 8A UU PPN):**
   * Menyediakan *preset* cepat (misalnya: Pemakaian Sendiri / Pemberian Cuma-Cuma = Harga Jual dikurangi laba kotor; Penyerahan melalui juru lelang; dll.) atau input manual **DPP Nilai Lain** yang divalidasi tidak melebihi Total Baris (kecuali untuk skenario tertentu dengan peringatan).
   * $\text{PPN} = 12\% \times \text{DPP Nilai Lain Khusus}$
4. **PPN Besaran Tertentu (Pasal 9A UU PPN — Khusus Kode 05):**
   * Menyediakan dropdown *preset* kategori umum (seperti jasa pengiriman paket, jasa biro perjalanan/agen wisata, penyerahan kendaraan bermotor bekas, penyerahan emas perhiasan, jasa *freight forwarding*, dll.) dengan tarif efektif sesuai PMK teknisnya (umumnya berkisar pada persentase efektif seperti 1,1%, 1,2%, 1,65%, 2,2%, 2,4%, dst. — plus opsi input persentase *custom* tervalidasi agar tetap relevan jika ada PMK sektoral baru).
   * $\text{PPN} = \text{Tarif Besaran Tertentu} \times \text{Total Baris}$
5. **Jenis Pembayaran (Penuh / Uang Muka / Pelunasan / Termin):**
   * **Penyerahan Penuh:** Menghitung dari total seluruh baris barang/jasa dikurangi potongan harga.
   * **Uang Muka / Termin:** Pengguna dapat memasukkan persentase atau nominal Uang Muka/Termin sehingga teks label pada printout otomatis berubah menyoroti *"Uang Muka"* atau *"Termin"* dan DPP dihitung dari nilai yang diterima saat itu.
   * **Pelunasan:** Menyediakan kolom *"Dikurangi Uang Muka yang telah diterima"* yang mengurangi nilai dasar sebelum dihitung DPP Nilai Lain / PPN akhirnya.
6. **Aturan Pembulatan (*Rounding*):**
   * Kalkulasi internal menggunakan presisi floating-point yang distabilkan (minimal 2 desimal pada kalkulasi per baris untuk menghindari distorsi pecahan $11/12$).
   * Pada nilai **Jumlah PPN** dan **Jumlah PPnBM** di ringkasan faktur, hasil akhir dibulatkan sesuai pengaturan default (pembulatan ke bawah / *floor* ke satuan rupiah penuh atau pembulatan 2 desimal dengan opsi toggle *"Mode Pembulatan Coretax"* dan catatan transparan di panel validator).

### 4.5 Searchable Dropdown & Dataset Tertanam

Seluruh komponen dropdown besar harus mendukung pencarian instan (*searchable combobox* berbasis Vanilla JS, mendukung navigasi keyboard `ArrowUp`/`ArrowDown`/`Enter`/`Esc`):

1. **Kode Barang / Jasa (6 Digit Coretax):**
   * Dipisah berdasarkan tipe baris: **Barang** atau **Jasa**.
   * Berisi fallback umum `000000` (Barang/Jasa Lainnya) ditambah daftar kurasi minimal 40–60 kode barang/jasa populer lintas sektor (perdagangan umum, elektronik, konstruksi, konsultasi, IT/software, logistik, otomotif, F&B, dll.) serta opsi ketik kode 6 digit manual.
2. **Satuan Ukur Standar Coretax:**
   * Berisi daftar satuan standar (seperti `Unit`, `Piece/Buah`, `Kilogram`, `Gram`, `Liter`, `Meter`, `Meter Persegi`, `Box/Kotak`, `Lusin`, `Paket`, `Jam`, `Hari`, `Bulan`, `Tahun`, `Lainnya`) lengkap dengan kode satuan referensi Coretax.
3. **Keterangan Tambahan & Cap Fasilitas (Khusus Kode 07 & 08):**
   * *Searchable dropdown* daftar fasilitas resmi yang umum digunakan, masing-masing otomatis memetakan **teks Cap Fasilitas lengkap** ke badan printout:
     * **Contoh Kode 07 (Tidak Dipungut / DTP):** Kawasan Berikat, Kawasan Perdagangan Bebas dan Pelabuhan Bebas (FTZ/Batam-Bintan-Karimun), Kawasan Ekonomi Khusus (KEK), Proyek Pemerintah yang dibiayai hibah/pinjaman luar negeri, Penyerahan terkait IKN, Penyerahan alat angkutan tertentu / BBM avtur penerbangan internasional, serta PPN DTP (misalnya properti/kendaraan listrik sesuai PMK aktif).
     * **Contoh Kode 08 (Dibebaskan):** BKP Tertentu yang Bersifat Strategis, Buku Pelajaran Umum/Kitab Suci/Buku Pelajaran Agama, Perwakilan Negara Asing/Badan Internasional (dengan asas timbal balik), Rumah Umum/Pondok Boro/Asrama Mahasiswa, serta Vaksin/Obat/Alat Kesehatan tertentu sesuai PP/PMK terkait.
   * Dilengkapi field **Nomor Dokumen Pendukung / SKB / SKTD** yang ikut tercetak di bawah teks Cap Fasilitas bila diisi.

### 4.6 Panel Keterangan Dasar Hukum Singkat (Contextual Legal Hints)

Setiap kali pengguna memilih Kode Transaksi, Skema Tarif, atau Cap Fasilitas, sebuah kotak informasi ringkas (*collapsible info card*) di antarmuka input menampilkan:

* **Ringkasan Aturan (1–2 kalimat):** Penjelasan praktis kapan skema tersebut dipakai.
* **Rumus Aktif:** Menampilkan rumus yang sedang berjalan dengan angka aktual pengguna secara *live*.
* **Rujukan Regulasi:** Pasal/PMK acuan utama (misalnya *Pasal 7 & 8A UU PPN s.t.d.t.d. UU HPP*, *PMK 131/2024*, *PMK 81/2024*, atau *Pasal 9A UU PPN*).

---

## 5. Spesifikasi Printout A4 Ala Coretax & Pengamanan Dokumen

### 5.1 Struktur Tata Letak Cetak (A4 Portrait)

Layout cetak disusun dengan tipografi sans-serif bersih (*Arial / Helvetica / system-ui*, ukuran 8.5pt–10pt) dan garis batas tabel tegas 1px hitam agar menyerupai PDF Faktur Pajak Coretax:

1. **Header Dokumen:**
   * Judul rata tengah: **FAKTUR PAJAK** (bold).
   * Baris identitas nomor: **Kode dan Nomor Seri Faktur Pajak:** `[17 Digit NSFP Dummy]`.
   * Jika berstatus Pengganti (`01`+), tampilkan baris kecil di bawahnya: *"Mengganti Faktur Pajak Nomor \[NSFP Asli\] tanggal \[Tanggal Asli\]"*.
2. **Blok Pengusaha Kena Pajak (Penjual):**
   * Nama, Alamat, NPWP (16 digit), dan NITKU (22 digit).
3. **Blok Pembeli Barang Kena Pajak / Penerima Jasa Kena Pajak:**
   * Nama, Alamat, NPWP / NIK / Paspor, NITKU (bila ada), serta Email (bila diisi).
4. **Tabel Rincian Penyerahan:**
   * Kolom: `No.` | `Kode Barang/Jasa` | `Nama Barang Kena Pajak / Jasa Kena Pajak` | `Harga Jual / Penggantian / Uang Muka / Termin (Rp)`.
   * Di dalam sel `Nama Barang Kena Pajak / Jasa Kena Pajak`, cetak rincian terstruktur bergaya Coretax: Nama Item, baris perhitungan `Rp [Harga Satuan] x [Qty] [Satuan]`, Potongan Harga (jika ada), DPP Nilai Lain per item (jika aktif), serta PPN/PPnBM per item.
5. **Blok Ringkasan Kalkulasi:**
   * `Harga Jual / Penggantian / Uang Muka / Termin` (dengan strikethrough pada label yang tidak relevan sesuai jenis transaksi).
   * `Dikurangi Potongan Harga`
   * `Dikurangi Uang Muka yang telah diterima`
   * `Dasar Pengenaan Pajak` *(menampilkan keterangan/nilai DPP Nilai Lain apabila skema 11/12 atau DPP Nilai Lain Khusus aktif)*
   * `Jumlah PPN (Pajak Pertambahan Nilai)`
   * `Jumlah PPnBM (Pajak Penjualan atas Barang Mewah)`
6. **Blok Cap Fasilitas (Kondisional Kode 07 & 08):**
   * Kotak berbingkai khusus bertuliskan redaksi cap fasilitas secara kapital/tebal (misalnya: *"PPN TIDAK DIPUNGUT BERDASARKAN PP NOMOR ... / KAWASAN BERIKAT"*), lengkap dengan nomor dokumen fasilitas bila diinput.
7. **Blok Pengesahan & QR Code:**
   * **Sisi Kiri:** QR Code SVG (dihasilkan lokal secara offline) yang jika dipindai menampilkan teks: `SIMULASI FAKTUR PAJAK (BUKAN DOKUMEN RESMI DJP) | NSFP: ... | PENJUAL: ... | PEMBELI: ... | DPP: ... | PPN: ...`, ditambah catatan *Referensi* (No. Invoice/PO internal jika diisi).
   * **Sisi Kanan:** `[Kota], [Tanggal DD Bulan YYYY]`, keterangan *"Ditandatangani secara elektronik \[SIMULASI\]"*, Nama Penandatangan, dan Jabatan.
8. **Footer Coretax Adaptasi:**
   * Catatan kaki standar yang dimodifikasi: *"Dokumen ini dihasilkan oleh Aplikasi Simulasi Faktur Pajak untuk tujuan edukasi dan latihan. Tidak diterbitkan oleh Direktorat Jenderal Pajak dan tidak berlaku sebagai bukti pemungutan PPN atau pengkreditan Pajak Masukan."*

### 5.2 Pengaman Anti-Penyalahgunaan (Wajib & Tidak Dapat Dimatikan)

* **Watermark Diagonal Permanen:** Teks berulang atau besar di tengah halaman dengan rotasi `-35deg`, opasitas `0.12–0.16`, bertuliskan **"SIMULASI — BUKAN FAKTUR PAJAK RESMI"**. Menggunakan CSS `print-color-adjust: exact; -webkit-print-color-adjust: exact;` agar tetap ikut tercetak ke PDF/printer.
* **Penandaan NSFP & QR Code:** QR Code tidak pernah menggunakan URL domain resmi DJP; isinya selalu berupa *plain-text disclaimer* simulasi.

### 5.3 Aturan Pagination Multi-Halaman (`@media print`)

* Margin halaman dikunci melalui `@page { size: A4 portrait; margin: 12mm; }`.
* `thead { display: table-header-group; }` agar judul kolom tabel barang otomatis muncul kembali di halaman ke-2 dan seterusnya bila jumlah item banyak.
* `tr, .summary-block, .facility-stamp, .signature-block { break-inside: avoid; page-break-inside: avoid; }` untuk mencegah baris barang, blok total, cap fasilitas, atau blok tanda tangan terbelah di antara dua halaman.

---

## 6. Skema Struktur Data (State & Draft JSON)

Kontrak data utama untuk penyimpanan `localStorage` dan fitur Export/Import JSON:

```json
{
  "schemaVersion": "1.0",
  "id": "draft-1766060000000",
  "draftName": "Latihan BKP Non-Mewah PT Maju",
  "updatedAt": "2026-12-18T20:15:00+07:00",
  "header": {
    "kodeTransaksi": "04",
    "kodeStatus": "00",
    "nomorSeriPokok": "2600000000001",
    "nsfpFull": "04002600000000001",
    "tanggalFaktur": "2026-12-18",
    "referensi": "INV/2026/XII/001",
    "jenisPembayaran": "penuh",
    "uangMukaDiterima": 0,
    "isPengganti": false,
    "replacedRef": {
      "nsfpLama": "",
      "tanggalLama": ""
    },
    "fasilitas": {
      "kodeCap": "",
      "labelCap": "",
      "nomorDokumen": ""
    }
  },
  "penjual": {
    "nama": "PT CONTOH SIMULASI SEJAHTERA",
    "alamat": "Jl. Jenderal Sudirman Kav. 1, Jakarta Pusat",
    "npwp16": "0012345678901234",
    "nitku": "0012345678901234000000",
    "kota": "Jakarta Selatan",
    "penandatangan": "Budi Santoso",
    "jabatan": "Direktur Keuangan"
  },
  "pembeli": {
    "jenisId": "NPWP",
    "nomorId": "0098765432109876",
    "nitku": "0098765432109876000000",
    "nama": "PT PEMBELI NUSANTARA",
    "alamat": "Jl. Ahmad Yani No. 10, Surabaya",
    "email": "tax@pembeli.example"
  },
  "taxConfig": {
    "skemaTarif": "DPP_NILAI_LAIN_11_12",
    "tarifPpn": 0.12,
    "tarifBesaranTertentu": 0,
    "kodeBesaranTertentu": "",
    "modePembulatan": "floor_total"
  },
  "items": [
    {
      "id": "item-1",
      "tipe": "Barang",
      "kodeBarangJasa": "000000",
      "nama": "Laptop Kerja Profesional 14 Inch",
      "satuan": "Unit",
      "hargaSatuan": 12000000,
      "kuantitas": 2,
      "potonganHarga": 0,
      "dppNilaiLainManual": null,
      "tarifPpnbm": 0
    }
  ]
}
```

---

## 7. Kriteria Penerimaan (*Acceptance Criteria*)

Aplikasi dinyatakan memenuhi standar PRD jika seluruh skenario uji berikut lulus:

| No | Skenario Uji | Perilaku yang Diharapkan |
| --- | --- | --- |
| **1** | **BKP Non-Mewah (Kode 04, PMK 131/2024)** | Input Harga Jual Rp12.000.000 → DPP Nilai Lain otomatis terhitung Rp11.000.000 ($11/12$), PPN 12% = Rp1.320.000 (efektif 11%). Opsi 12% penuh tanpa DPP 11/12 terkunci. |
| **2** | **BKP Tergolong Mewah (Kode 01)** | Input Harga Jual Rp100.000.000 + PPnBM 20% → DPP = Rp100.000.000, PPN 12% = Rp12.000.000, PPnBM = Rp20.000.000. Opsi DPP 11/12 dan Besaran Tertentu terkunci. |
| **3** | **Pemungut Instansi Pemerintah (Kode 02) Non-Mewah** | Tetap menggunakan Kode `02` dengan sakelar DPP Nilai Lain 11/12 aktif; validator mengonfirmasi kode valid dan tidak memaksa pindah ke Kode `04`. |
| **4** | **Besaran Tertentu (Kode 05)** | Memilih kategori mis. Jasa Pengiriman Paket → hanya skema Besaran Tertentu yang aktif; PPnBM & DPP 11/12 terkunci; muncul keterangan Pasal 9A UU PPN (Pajak Masukan tidak dapat dikreditkan). |
| **5** | **Fasilitas Tidak Dipungut / Dibebaskan (Kode 07 & 08)** | Jika cap fasilitas belum dipilih, validator menampilkan status **Error Merah**. Setelah dipilih (mis. Kawasan Berikat), teks Cap Fasilitas + Nomor Dokumen tercetak jelas di area badan faktur. |
| **6** | **Faktur Pajak Pengganti** | Klik *"Buat FP Pengganti"* dari draft Normal `04002600000000001` → status berubah menjadi `01` (`04012600000000001`), nomor seri belakang identik, teks referensi faktur lama muncul di printout, dan tanggal yang lebih awal dari FP lama ditolak validator. |
| **7** | **Uji Offline & Cetak Multi-Halaman** | File dibuka tanpa internet (`file://`), QR Code tetap ter-render sebagai SVG valid, 20 baris barang tercetak ke PDF A4 dengan header tabel berulang di halaman 2, blok tanda tangan tidak terpotong, dan watermark simulasi tampil di setiap halaman. |
| **8** | **Simpan & Muat Draft** | Draft yang disimpan tetap tersedia setelah browser ditutup/di-refresh, dan hasil Export JSON dapat di-Import kembali dengan seluruh item & status pengganti utuh. |

---

## 8. SEO & Deployment (Cloudflare Pages)

* **URL kanonis:** `https://fakturlab.hansdev.web.id/` yang dilayani dari `index.html`.
* **File SEO statis:** `sitemap.xml`, `robots.txt`, `_redirects` (pengalihan 301 dari `/simulasi-faktur-pajak.html` ke `/`), `og-image.png` (1200×630), dan `icon-512.png`.
* **Metadata di `index.html`:** title, meta description, canonical, robots, Open Graph, Twitter Card, serta JSON-LD (`WebSite`, `Organization`, `WebApplication`, `HowTo`, `FAQPage`).
* **Konten terindeks:** bagian fitur, langkah penggunaan, dan FAQ di bawah ruang kerja, ditambah tautan internal di footer.
* **Setelah deploy:** daftarkan properti di Google Search Console, kirim `https://fakturlab.hansdev.web.id/sitemap.xml`, lalu minta pengindeksan URL utama.