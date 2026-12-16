# Rencana Pembuatan Landing Page CV (Junior Web Developer)

Dokumen ini disusun sebagai panduan bertahap bagi developer pemula agar landing page CV dapat dibangun dalam **1 file tunggal** (HTML, CSS, dan JavaScript digabung di dalamnya), tetap fokus untuk kebutuhan recruiter, dan bebas dari fitur tambahan yang tidak perlu.

---

## 1. Tujuan Halaman

Menyajikan profil ringkas, keahlian teknis, bukti karya proyek, dan jalur kontak cepat seorang mahasiswa Teknologi Informasi agar recruiter perusahaan dapat menilai kecocokan kandidat untuk posisi junior web developer dalam waktu singkat.

---

## 2. Isi Tiap Section dan Alasannya

### a. Hero (Tata Letak Split + Foto)
- **Isi:** Dua kolom bersebelahan pada layar lebar (kolom teks berisi nama lengkap, label posisi yang dilamar yaitu *Junior Web Developer*, serta satu kalimat pengantar singkat; kolom sebelahnya berisi foto profil yang rapi).
- **Alasan:** Recruiter hanya meluangkan beberapa detik pertama saat membuka portofolio. Tata letak split langsung memperlihatkan identitas, fokus peran, dan wajah kandidat secara profesional tanpa perlu menggulir halaman.

### b. About (3 Kalimat Tentang Saya)
- **Isi:** Tepat tiga kalimat yang mencakup: (1) status saat ini sebagai mahasiswa Teknologi Informasi, (2) fokus dan ketertarikan di bidang pengembangan web, serta (3) kesiapan belajar dan berkontribusi sebagai junior web developer.
- **Alasan:** Recruiter membaca cepat (*skimming*). Tiga kalimat sudah cukup memberi konteks latar belakang dan motivasi tanpa membuat halaman terasa padat oleh paragraf panjang.

### c. Skills (Tag per Kategori)
- **Isi:** Kumpulan label/tag keahlian yang dikelompokkan berdasarkan kategori, misalnya kategori *Frontend*, *Backend / Pemrograman*, dan *Tools*.
- **Alasan:** Pengelompokan tag per kategori memudahkan recruiter mencocokkan kebutuhan teknis lowongan secara instan, jauh lebih objektif dan rapi dibanding diagram persentase yang sering membingungkan.

### d. Projects (Grid 3 Kartu)
- **Isi:** Tiga kartu proyek unggulan yang disusun sejajar dalam grid (tiga kolom di layar desktop, menumpuk rapi di layar ponsel). Setiap kartu berisi nama proyek, deskripsi singkat peran/fungsi aplikasi, daftar tag teknologi yang dipakai, dan tautan menuju hasil proyek atau repositori.
- **Alasan:** Untuk posisi junior, bukti karya nyata lebih meyakinkan daripada daftar teori. Jumlah tiga kartu menjaga keseimbangan visual dan mendorong kandidat hanya menampilkan proyek terbaiknya.

### e. Contact (Tombol WhatsApp + Link LinkedIn)
- **Isi:** Bagian ajakan menghubungi kandidat yang menyediakan dua akses langsung: tombol untuk membuka chat WhatsApp dan tautan menuju profil LinkedIn.
- **Alasan:** Recruiter memiliki preferensi komunikasi berbeda—WhatsApp memudahkan undangan wawancara cepat, sedangkan LinkedIn digunakan untuk verifikasi riwayat pendidikan dan aktivitas profesional.

### f. Interaksi (Dark Mode Toggle & Form ke WhatsApp)
- **Isi:**
  1. **Dark Mode Toggle:** Satu tombol pengubah tema tampilan halaman antara mode terang dan mode gelap.
  2. **Form ke WhatsApp:** Formulir singkat (misalnya nama pengirim/perusahaan dan isi pesan) yang saat dikirim langsung mengarahkan ke jendela pesan WhatsApp dengan teks terisi otomatis.
- **Alasan:** Kedua interaksi ini memberi nilai tambah fungsional sekaligus membuktikan kemampuan dasar JavaScript (manipulasi tampilan dan pengolahan input pengguna) tanpa membutuhkan server atau database karena semuanya berjalan di dalam 1 file.

---

## 3. Urutan Pengerjaan (Satu Fitur per Langkah)

Kerjakan secara berurutan di dalam **1 file** saja. Pastikan satu langkah selesai dan dicek di browser sebelum lanjut ke langkah berikutnya:

1. **Langkah 1 — Fondasi 1 File & Gaya Dasar:** Siapkan kerangka halaman kosong dalam satu file, atur jenis huruf, jarak antarbagian, warna dasar mode terang, dan lebar halaman agar rapi di layar laptop maupun ponsel.
2. **Langkah 2 — Section Hero:** Susun area paling atas dengan pembagian dua kolom, isi teks identitas di satu sisi dan pasang foto profil di sisi lainnya.
3. **Langkah 3 — Section About:** Tambahkan bagian tentang diri dan masukkan tepat 3 kalimat perkenalan yang sudah disiapkan.
4. **Langkah 4 — Section Skills:** Buat kelompok kategori keahlian dan susun tag-tag keterampilan di bawah masing-masing kategori.
5. **Langkah 5 — Section Projects:** Buat wadah grid berisi 3 kartu proyek beserta judul, deskripsi singkat, teknologi yang digunakan, dan tautannya.
6. **Langkah 6 — Section Contact (Tombol & Tautan):** Tambahkan tombol langsung ke WhatsApp dan tautan menuju profil LinkedIn.
7. **Langkah 7 — Interaksi Form ke WhatsApp:** Tambahkan form pesan di bagian kontak, lalu hubungkan tombol kirimnya dengan logika agar isi form otomatis dirangkai menjadi pesan WhatsApp.
8. **Langkah 8 — Interaksi Dark Mode Toggle:** Tambahkan tombol pengubah tema di bagian atas halaman, lalu pasang logika untuk mengganti skema warna terang dan gelap pada seluruh section.
9. **Langkah 9 — Pengecekan Akhir:** Buka file di browser, uji tampilan di ukuran layar desktop dan ponsel, serta cek semua tombol dan tautan.

---

## 4. Daftar Data yang Harus Disiapkan

Siapkan seluruh bahan berikut sebelum mulai menyusun halaman agar pengerjaan tidak terhenti di tengah jalan:

- **Foto Profil:** 1 foto diri yang jelas, berpakaian rapi, pencahayaan baik, dan siap ditempatkan di sebelah teks Hero.
- **Data Hero:** Nama lengkap, judul posisi (*Junior Web Developer*), dan 1 kalimat pengantar singkat.
- **Teks About:** Draf final berisi tepat 3 kalimat tentang latar belakang sebagai mahasiswa TI, minat di pengembangan web, dan tujuan melamar kerja.
- **Daftar Skills per Kategori:** Daftar keahlian yang benar-benar dikuasai, sudah dipilah ke dalam 2–3 kategori (misalnya *Frontend*, *Backend/Database*, *Tools*).
- **Data 3 Proyek Terbaik:** Untuk masing-masing dari 3 proyek, siapkan:
  - Nama proyek
  - Deskripsi singkat (1–2 kalimat tentang apa yang dibuat dan fungsinya)
  - Daftar teknologi yang dipakai
  - Tautan ke proyek online atau repositori (jika ada)
- **Data Kontak:**
  - Nomor WhatsApp aktif (pastikan menyertakan kode negara Indonesia tanpa tanda tambah atau spasi saat dipakai di tautan)
  - Alamat URL profil LinkedIn yang aktif dan rapi

---

## 5. Kriteria Selesai yang Bisa Dicek

Halaman dinyatakan selesai apabila seluruh poin berikut bernilai **Ya** saat diuji langsung di browser:

- [ ] Seluruh struktur, tampilan, dan interaksi berada dalam **1 file tunggal** dan dapat dibuka langsung di browser tanpa instalasi atau server tambahan.
- [ ] Tidak ada fitur tambahan di luar daftar (tidak ada section ekstra, animasi berlebihan, atau komponen lain yang tidak diminta).
- [ ] **Hero:** Tata letak split menampilkan teks identitas dan foto profil dengan proporsi rapi, serta foto termuat tanpa terpotong atau pecah.
- [ ] **About:** Berisi tepat 3 kalimat yang jelas, bebas salah ketik, dan mudah dibaca.
- [ ] **Skills:** Seluruh keahlian tampil sebagai tag yang terkelompok sesuai kategorinya.
- [ ] **Projects:** Menampilkan tepat 3 kartu proyek dalam grid yang sejajar di layar lebar dan menumpuk rapi ke bawah di layar ponsel.
- [ ] **Contact:** Tombol WhatsApp membuka obrolan ke nomor yang benar, dan tautan LinkedIn membuka halaman profil yang sesuai.
- [ ] **Form ke WhatsApp:** Saat diisi dan dikirim, halaman membuka WhatsApp dengan isi pesan yang sesuai input pengguna; jika ada kolom wajib yang kosong, form tidak mengirim pesan kosong begitu saja.
- [ ] **Dark Mode Toggle:** Tombol dapat diklik bolak-balik untuk berpindah antara mode terang dan mode gelap, dan seluruh teks tetap terbaca jelas (kontras cukup) di kedua mode.
