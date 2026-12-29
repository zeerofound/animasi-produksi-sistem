# Subsystem 02 — Visual Intelligence

**Produk:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Status dokumen:** Spesifikasi desain awal  
**Status implementasi:** BELUM DIIMPLEMENTASIKAN  
**Status pengujian:** BELUM DIUJI  
**Bahasa:** Indonesia

---

## 1. Tujuan dan prinsip pengendali

Visual Intelligence (VI) menerjemahkan Story Package dan Story Canon dari Story Intelligence menjadi rancangan visual yang dapat dipakai oleh subsistem sinematik, animasi, orkestrasi produksi, sintesis kode, dan QA.

Prinsip pengendali yang tidak boleh dilanggar:

> **CERITA MENENTUKAN SELURUH ISI DESAIN. REFERENSI VISUAL MENENTUKAN BAHASA VISUAL, BUKAN TEMPLATE.**

Cerita menentukan siapa karakter, peran dan penampilannya; lokasi, periode, lingkungan, properti, suasana, warna, pencahayaan, serta kebutuhan visual setiap adegan. Referensi pengguna hanya menjadi acuan cara karakter 2D dan lingkungan 3D dipadukan serta karakteristik visual umum yang terlihat pada referensi.

VI tidak boleh menyalin karakter, pakaian, lokasi, objek, tata letak, atau adegan pada gambar referensi kecuali cerita baru memang membutuhkan unsur tersebut. VI juga tidak boleh memaksakan satu karakter, satu lingkungan, satu palet warna, atau satu komposisi untuk semua cerita.

Jika kebutuhan cerita bertentangan dengan detail dekoratif pada referensi, kebutuhan cerita menjadi prioritas. Identitas bahasa visual dasar tetap dipertahankan sejauh tidak merusak akurasi cerita, keterbacaan, atau kelayakan teknis.

## 2. Analisis gambar referensi pengguna

Gambar yang diberikan pengguna merupakan kolase beberapa cuplikan adegan. Pengamatan berikut dibatasi pada hal yang benar-benar tampak pada gambar:

### 2.1 Karakter

- Karakter ditampilkan sebagai ilustrasi 2D atau cutout datar yang kontras terhadap lingkungan 3D.
- Kepala relatif besar, dengan bentuk sederhana dan outline gelap yang jelas.
- Wajah menggunakan elemen minimal: mata, alis, dan mulut sederhana; ekspresi tetap terbaca.
- Badan dan pakaian menggunakan bidang bentuk serta warna yang sederhana.
- Lengan dan kaki tampak ramping dan disederhanakan, dengan garis luar yang tegas.
- Beberapa karakter memiliki rambut, topi, pakaian, bentuk wajah, dan ekspresi yang berbeda. Artinya, referensi memperlihatkan variasi desain karakter, bukan satu model karakter wajib.
- Karakter berdiri atau ditempatkan di dalam adegan, bukan diperlakukan sebagai gambar terpisah yang tidak berhubungan dengan ruang.

### 2.2 Lingkungan

- Lingkungan tampak sebagai ruang 3D bergaya stylized, dengan perspektif, geometri, objek, dan kedalaman.
- Cuplikan memperlihatkan konteks tempat yang berbeda, antara lain area hiburan terbuka, suasana luar ruang pada malam hari, dan area kios atau ruang beratap.
- Lingkungan memiliki warna yang relatif kuat dan bentuk yang mudah dibaca.
- Pencahayaan dan suasana dapat berubah, termasuk kondisi siang dan malam.
- Kamera memperlihatkan variasi sudut pandang dan jarak karakter terhadap lingkungan.

### 2.3 Hubungan karakter dengan lingkungan

- Kontras antara karakter ilustratif 2D dan lingkungan 3D merupakan ciri utama referensi.
- Karakter ditempatkan dalam komposisi yang membuatnya tampak menjadi bagian dari adegan.
- Skala, posisi, perspektif kamera, kedalaman, pencahayaan, serta hubungan dengan objek sekitar perlu dirancang agar karakter tidak terasa sekadar ditempel di atas latar.
- Gambar referensi tidak cukup untuk memastikan teknik implementasi aslinya, jenis rig, renderer, atau metode pencahayaan. Hal-hal tersebut harus diputuskan melalui prototipe teknis, bukan diasumsikan dari gambar.

### 2.4 Batas penggunaan referensi

Referensi ini **bukan** instruksi untuk selalu membuat taman hiburan, kios, karakter berkepala bundar, topi merah, pakaian tertentu, atau susunan adegan seperti kolase. Unsur-unsur tersebut hanya contoh konten dalam gambar.

Yang dijadikan acuan adalah pendekatan visual umum: **karakter ilustrasi 2D/cutout yang sederhana dan ekspresif, berada di dalam lingkungan 3D stylized yang memiliki perspektif serta kedalaman.**

## 3. Masukan dan keluaran

### 3.1 Masukan wajib

VI menerima sekurang-kurangnya:

- Story Package yang telah disetujui.
- Story Canon dan perubahan canon yang tercatat.
- Scene Manifest atau rancangan adegan yang relevan.
- Kebutuhan format keluaran dan batas teknis produksi.
- Profil kemampuan runtime/perangkat jika sudah tersedia.
- Asset Registry dan lisensi aset yang sudah diketahui.

Jika data cerita, periode, lokasi, atau identitas visual belum cukup, VI harus menandai ketidakpastian dan meminta klarifikasi melalui alur orkestrasi. VI tidak boleh mengarang fakta sejarah untuk melengkapi desain.

### 3.2 Keluaran utama: Visual Package

Visual Package adalah kontrak data bagi subsistem lanjutan. Isinya:

1. Visual Brief: bahasa visual dan tujuan visual cerita.
2. Character Manifest: identitas, tampilan, ekspresi, kostum, dan variasi karakter.
3. Character Rig Manifest: bagian karakter, hierarki, pivot, dan kemampuan gerak.
4. Environment Manifest: lokasi, ruang, geometri, material, atmosfer, dan objek lingkungan.
5. Prop Manifest: objek yang diperlukan beserta fungsi naratifnya.
6. Spatial Layout: posisi, skala, orientasi, dan hubungan kedalaman.
7. Lighting Manifest: sumber cahaya, arah, intensitas, warna, serta kebutuhan bayangan.
8. Asset Requirements: daftar aset yang harus dibuat, dicari, atau diprosedurkan.
9. Asset Registry References: ID dan lokasi aset yang benar-benar tersedia.
10. Visual Continuity Rules: aturan kesinambungan karakter dan lingkungan.
11. Complexity Profile: batas dan pilihan kualitas visual untuk runtime sasaran.
12. Validation Report: hasil pemeriksaan, ketidakpastian, kegagalan, dan status.

Setiap keluaran harus memiliki identitas versi dan hubungan ke Story Canon/adegan sumbernya. Perubahan yang memengaruhi desain harus dapat ditelusuri.

## 4. Kemampuan internal

### VI-01 — Visual Requirement Analysis

Mengubah kebutuhan naratif menjadi daftar kebutuhan visual per adegan. Mengidentifikasi karakter, lokasi, objek, aksi yang harus terbaca, perubahan suasana, serta elemen yang tidak boleh ditampilkan karena tidak didukung cerita.

### VI-02 — Character Design Intelligence

Merancang karakter berdasarkan peran dan konteks cerita. Menentukan siluet, proporsi, wajah, ekspresi, rambut, pakaian, aksesori, warna, dan bahasa tubuh. Variasi karakter diperbolehkan dan diharapkan bila cerita membutuhkannya.

Karakter harus mengikuti bahasa visual referensi pada tingkat pendekatan ilustrasi 2D/cutout, outline yang jelas, bentuk sederhana, dan ekspresi terbaca. Detail desain spesifik tidak boleh disalin secara otomatis dari gambar referensi.

### VI-03 — Character Rigging Specification

Menentukan apakah karakter membutuhkan rig modular, misalnya kepala, badan, lengan, kaki, mata, alis, dan mulut. Menentukan hierarki, titik pivot, orientasi, batas deformasi, ekspresi, dan gerak yang dibutuhkan. SVG modular merupakan kandidat format awal, bukan keputusan final sebelum prototipe.

### VI-04 — Environment Design Intelligence

Merancang lokasi dan lingkungan 3D sesuai tempat, periode, konteks, serta kebutuhan adegan. Menentukan struktur ruang, arsitektur, geometri, material, tekstur, objek, kondisi cuaca/waktu, atmosfer, dan kedalaman. Lingkungan tidak dibatasi pada taman hiburan, kios, atau contoh lokasi di gambar referensi.

### VI-05 — Procedural Asset Intelligence

Memilih metode pembuatan aset berdasarkan kebutuhan dan ketersediaan: geometri prosedural, SVG, model 3D, tekstur, atau aset eksternal berlisensi. Mencatat dependensi dan kebutuhan optimasi. Aset tidak boleh dinyatakan tersedia tanpa file atau referensi yang dapat diverifikasi.

### VI-06 — Visual Style Management

Memisahkan:
- bahasa visual dasar produksi;
- interpretasi gaya khusus cerita;
- desain karakter individual;
- desain lingkungan individual;
- perlakuan visual khusus adegan.

Menjaga ciri integrasi karakter 2D/cutout dengan lingkungan 3D stylized tanpa menyeragamkan semua cerita. Palet, bentuk, detail, dan atmosfer ditentukan oleh cerita dan dapat berubah antarproyek.

### VI-07 — Spatial Composition

Mengintegrasikan karakter dan objek dalam ruang 3D. Menentukan posisi, skala, orientasi, perspektif, bidang lantai, jarak kamera, kedalaman Z, parallax, bayangan kontak, occlusion, dan interaksi objek.

Pembagian kedalaman awal:
- Z-0: foreground dan occluder.
- Z-1: karakter serta aksi utama.
- Z-2: midground/background dan lingkungan.

Pembagian ini merupakan panduan komposisi, bukan kewajiban membuat tiga bidang gambar datar. Kedalaman harus berasal dari posisi spasial dan kamera. Rasio parallax tidak boleh dipaksakan; hasilnya harus mengikuti jarak, proyeksi, dan gerak kamera.

### VI-08 — Lighting & Material Intelligence

Menentukan pencahayaan lingkungan dan perlakuan karakter agar keduanya terbaca sebagai satu adegan. Mengatur arah, intensitas, warna cahaya, ambient, bayangan, material, kontras, dan keterbacaan siluet. Karakter 2D tidak harus diberi shading 3D penuh; perlakuannya dipilih agar identitas ilustratif tetap terjaga sekaligus menyatu dengan lingkungan.

### VI-09 — Asset Registry & Dependency

Mencatat Asset ID, nama, kategori, deskripsi, format, lokasi, versi, lisensi, dependensi, parameter, kompatibilitas, dan riwayat penggunaan. Memisahkan status aset: direncanakan, sedang dibuat, tersedia, tervalidasi, atau diblokir.

### VI-10 — Visual Continuity Validation

Memeriksa konsistensi desain karakter, kostum, proporsi, warna, lokasi, properti, orientasi, waktu, dan pencahayaan antaradegan. Perubahan hanya boleh terjadi bila didukung cerita atau keputusan produksi yang tercatat. Perubahan yang memengaruhi Story Canon harus dikembalikan ke Story Intelligence melalui alur perubahan resmi; VI tidak boleh mengubah canon secara diam-diam.

### VI-11 — Adaptive Visual Complexity Control

Menyesuaikan kompleksitas dengan kemampuan runtime sasaran melalui jumlah polygon/objek/lampu, resolusi tekstur, LOD, transparansi, material, bayangan, efek, dan beban animasi. Adaptasi harus mempertahankan prioritas visual cerita: karakter utama, aksi, siluet, keterbacaan, dan komposisi tidak boleh dikorbankan secara sembarangan.

Profil kualitas dan batas performa harus ditetapkan melalui pengukuran pada runtime target. Angka optimasi tidak boleh diklaim sebagai batas universal tanpa hasil pengujian.

## 5. Aturan integrasi 2D–3D

1. Karakter menggunakan pendekatan ilustrasi 2D/cutout sebagai bahasa visual dasar.
2. Lingkungan dibangun sebagai ruang 3D stylized.
3. Karakter harus memiliki skala dan posisi yang masuk akal terhadap lantai, objek, serta kamera.
4. Kamera dan perspektif menentukan penempatan karakter; bukan sekadar menaruh gambar pada koordinat layar.
5. Bayangan kontak, occlusion, dan interaksi objek digunakan bila dibutuhkan untuk menyatukan karakter dengan ruang.
6. Orientasi billboard (misalnya camera-facing atau cylindrical) dipilih sesuai kebutuhan adegan dan diuji agar tidak merusak perspektif.
7. Parallax harus timbul dari hubungan kedalaman dan gerak kamera, bukan angka tetap yang diterapkan tanpa pengukuran.
8. Gerak kamera yang berkesinambungan mengikuti arahan sinematik proyek, tetapi harus tetap termotivasi oleh cerita dan tidak mengganggu keterbacaan.
9. Teknik rendering, rigging, dan komposisi final harus dibuktikan melalui prototipe. Gambar referensi bukan bukti tentang teknologi yang digunakan pembuat aslinya.

## 6. Aturan adaptasi berbasis cerita

Untuk setiap cerita baru, VI harus memulai analisis dari Story Package. Urutannya:

1. Identifikasi periode, lokasi, konteks, tokoh, dan peristiwa.
2. Tentukan apa yang harus dilihat penonton agar memahami cerita.
3. Rancang karakter yang sesuai dengan identitas dan peran.
4. Rancang lingkungan yang sesuai dengan lokasi dan peristiwa.
5. Tentukan properti dan detail yang memiliki fungsi naratif.
6. Susun komposisi dan kedalaman 2.5D.
7. Tentukan pencahayaan, warna, dan atmosfer.
8. Periksa kesinambungan dan kelayakan teknis.
9. Hasilkan Visual Package beserta ketidakpastian dan kebutuhan aset.

VI dilarang menggunakan kembali karakter, kostum, lokasi, atau tata letak dari cerita sebelumnya hanya demi kemudahan. Penggunaan ulang aset hanya boleh jika memang sesuai cerita, lisensi mengizinkan, dan kontinuitasnya benar.

## 7. Batas tanggung jawab subsistem

- Story Intelligence menentukan apa yang terjadi, siapa yang terlibat, konteks, fakta, dan canon.
- Visual Intelligence menentukan bagaimana kebutuhan cerita diwujudkan secara visual.
- Cinematic Intelligence menentukan framing, shot, dan gerak kamera.
- Animation Intelligence menentukan gerak karakter dan objek.
- Production Orchestration mengatur urutan, dependensi, status, dan eksekusi.
- Code Synthesis menerjemahkan spesifikasi tervalidasi menjadi kode.
- Quality Assurance memeriksa hasil aktual dan bukti kelulusan.

VI dapat menyatakan kebutuhan visual kamera, tetapi tidak mengambil alih keputusan sinematik. VI dapat menentukan kebutuhan gerak karakter, tetapi tidak mengambil alih spesifikasi animasi terperinci.

## 8. Rencana pengujian

Semua tes berikut masih berstatus **BELUM DIUJI**. Pengujian awal menggunakan kasus sintetis, bukan cerita produksi pengguna.

| ID | Pengujian | Kriteria penerimaan |
|---|---|---|
| VI-T01 | Desain karakter baru | Karakter mengikuti peran dan konteks kasus, bukan menyalin karakter referensi |
| VI-T02 | Variasi karakter | Tokoh berbeda memiliki desain yang dapat dibedakan dan sesuai cerita |
| VI-T03 | Lingkungan berbeda | Lokasi dan periode menghasilkan lingkungan yang relevan, bukan mengulang lokasi contoh |
| VI-T04 | Integrasi 2D–3D | Skala, perspektif, posisi, dan hubungan karakter-lingkungan masuk akal |
| VI-T05 | Kedalaman ruang | Z-depth, parallax, dan occlusion konsisten dengan struktur adegan |
| VI-T06 | Pencahayaan | Karakter tetap terbaca dan terintegrasi dengan suasana lingkungan |
| VI-T07 | Kontinuitas karakter | Tidak ada perubahan tanpa dasar naratif atau catatan perubahan |
| VI-T08 | Kontinuitas lingkungan | Lokasi, waktu, dan properti konsisten antaradegan |
| VI-T09 | Registry aset | Status, lokasi, lisensi, dan dependensi aset dapat ditelusuri |
| VI-T10 | Kompleksitas adaptif | Profil kompleksitas memiliki alasan dan hasil ukur runtime |
| VI-T11 | Perubahan Story Canon | Dampak perubahan cerita diteruskan ke rancangan visual secara terlacak |
| VI-T12 | Validitas Visual Package | Bidang wajib tersedia, referensi konsisten, dan ketidakpastian ditandai |

Status hasil hanya boleh berupa PASS, FAIL, atau NOT VERIFIED. NOT VERIFIED bukan PASS. Setiap hasil harus menyertakan metode, hasil aktual, bukti, alasan kegagalan, dan tindakan perbaikan.

## 9. Kriteria penerimaan subsystem

Visual Intelligence belum dapat dinyatakan selesai sebelum:

- sebelas kemampuan internal memiliki spesifikasi yang dapat ditindaklanjuti;
- kontrak masukan dan keluaran disepakati;
- prinsip referensi visual dan prioritas cerita diterapkan secara eksplisit;
- integrasi 2D–3D memiliki prototipe teknis yang dapat diuji;
- pengelolaan aset dan kontinuitas dapat ditelusuri;
- kompleksitas adaptif memiliki profil dan pengukuran runtime;
- seluruh pengujian memiliki hasil dan bukti;
- tidak ada kegagalan kritis yang disamarkan sebagai keberhasilan.

## 10. Risiko dan penanganan

| Risiko | Penanganan |
|---|---|
| Referensi disalahartikan sebagai template | Terapkan aturan “cerita menentukan desain”; audit hasil terhadap Story Package |
| Karakter terlihat ditempel di latar | Periksa perspektif, skala, orientasi, bayangan, occlusion, dan interaksi |
| Gaya visual berubah antaradegan | Gunakan Visual Style Rules dan continuity validation |
| Detail sejarah direka | Tandai ketidakpastian dan minta verifikasi Story Intelligence |
| Aset tidak memiliki lisensi jelas | Blokir penggunaan sampai lisensi diverifikasi |
| Performa perangkat buruk | Ukur runtime, lalu turunkan kompleksitas secara terarah |
| Asumsi teknis tidak terbukti | Buat prototipe dan tandai NOT VERIFIED sampai diuji |

## 11. Status dan riwayat

- Spesifikasi ini adalah rancangan arsitektur, bukan implementasi.
- Gambar referensi pengguna dianalisis sebagai contoh bahasa visual karakter 2D/cutout dalam lingkungan 3D stylized.
- Cerita tetap menjadi penentu desain karakter, lingkungan, properti, dan suasana setiap produksi.
- Tidak ada klaim bahwa rendering, rigging, atau integrasi sudah berjalan.
- Setiap perubahan dokumen dan keputusan arsitektur berikutnya harus memiliki alasan serta riwayat yang dapat ditelusuri.

**Status akhir dokumen:** SPESIFIKASI DESAIN AWAL — MENUNGGU TINJAUAN DAN PENGUJIAN.

---

## 12. Story-Driven Visual & Cinematic Adaptation Protocol

### 12.1 Aturan tertinggi

**CERITA MENENTUKAN DESAIN DAN PENYAJIAN SETIAP EPISODE. REFERENSI HANYA MENJADI ACUAN BAHASA VISUAL.**

Setiap episode harus dianalisis berdasarkan Story Package dan Story Canon miliknya sendiri. VI tidak boleh menganggap desain episode sebelumnya sebagai desain baku untuk episode berikutnya.

Referensi visual pengguna yang dianalisis pada Bagian 2 menunjukkan pendekatan karakter ilustrasi 2D/cutout yang ekspresif dan jelas, dipadukan dengan lingkungan 3D stylized yang memiliki perspektif serta kedalaman. Referensi tersebut bukan model karakter, kostum, lokasi, tata letak, palet warna, properti, komposisi, atau gerakan kamera yang wajib diulang.

### 12.2 Keputusan yang harus diturunkan dari cerita

Untuk setiap episode dan adegan, keputusan berikut harus diturunkan dari kebutuhan cerita, bukan disalin dari referensi atau episode sebelumnya:

- Identitas, peran, ciri visual, proporsi, siluet, wajah, rambut, dan penampilan karakter.
- Pakaian, aksesori, perlengkapan, serta properti yang benar-benar relevan dengan tokoh dan peristiwa.
- Ekspresi wajah, emosi yang dapat diamati, pose, bahasa tubuh, dan kebutuhan gerak karakter.
- Lokasi, periode, arsitektur, tata ruang, objek lingkungan, kendaraan, dan detail tempat.
- Kondisi waktu, cuaca, atmosfer, palet warna, material, dan pencahayaan.
- Komposisi, penempatan karakter, skala, sudut pandang, ukuran shot, serta hubungan foreground/midground/background.
- Kebutuhan kamera dan gerak kamera: misalnya mengikuti aksi, pan, tilt, orbit, push-in, pull-out, tracking, reveal, atau shot statis yang memang diperlukan.
- Transisi, ritme visual, dan perubahan ruang atau suasana antaradegan.

Daftar gerak kamera di atas adalah pilihan teknik, bukan daftar efek yang wajib digunakan. Pemilihan, durasi, arah, kecepatan, dan kesinambungan gerak kamera harus mengikuti tujuan naratif, geometri ruang, blocking, serta kebutuhan keterbacaan.

### 12.3 Pembagian kewenangan kamera

VI bertanggung jawab menyediakan kebutuhan visual dan spasial bagi kamera: geometri lingkungan, posisi dan orientasi karakter/objek, garis pandang, ruang gerak, kedalaman, potensi occlusion, serta batas komposisi.

Cinematic Intelligence bertanggung jawab menetapkan keputusan sinematik final: shot, framing, sudut kamera, lintasan, kecepatan, timing, transisi, dan motivasi gerak kamera.

Animation Intelligence dan Production Orchestration menerima spesifikasi yang relevan untuk mengoordinasikan gerak, timeline, serta pelaksanaan. Pembagian ini mencegah VI mengambil alih subsistem kamera, tetapi memastikan desain visual sejak awal menyediakan ruang yang dibutuhkan oleh kamera.

Kamera dapat memiliki gerakan berkesinambungan atau micro-movement sesuai arahan sinematik proyek, tetapi tidak boleh bergerak tanpa tujuan hingga mengganggu pemahaman aksi, komposisi, atau emosi adegan.

### 12.4 Variasi dan pencegahan monoton

Sistem harus membedakan konsistensi identitas visual dari pengulangan konten visual.

- Konsistensi berarti pendekatan karakter 2D/cutout dan integrasi lingkungan 3D stylized tetap dikenali.
- Variasi berarti desain spesifik karakter, lingkungan, properti, warna, pencahayaan, komposisi, dan kamera dapat berubah mengikuti cerita.
- Penggunaan ulang aset diperbolehkan hanya jika masuk akal secara naratif, cocok secara visual, memiliki lisensi yang sesuai, dan tercatat.
- Lokasi yang sama tidak mengharuskan komposisi, pencahayaan, blocking, atau gerakan kamera yang sama.
- Sistem tidak boleh sengaja mengganti detail hanya demi variasi jika perubahan itu bertentangan dengan fakta atau kontinuitas cerita.
- Sistem harus menghindari pengulangan tanpa alasan, bukan mengejar kebaruan yang merusak akurasi.

Jika tersedia riwayat episode, VI dapat membandingkan desain dan komposisi sebelumnya untuk mendeteksi pengulangan. Riwayat tersebut merupakan alat pemeriksaan, bukan larangan mutlak untuk menggunakan kembali elemen yang memang dibutuhkan cerita.

### 12.5 Adaptasi dan prioritas keputusan

Urutan keputusan per episode:

1. Baca Story Package, Story Canon, fakta terverifikasi, periode, lokasi, tokoh, dan peristiwa.
2. Tentukan kebutuhan informasi visual dan emosi yang harus dipahami penonton.
3. Susun kebutuhan karakter, kostum, aksesori, ekspresi, properti, dan gerakan.
4. Susun lokasi, lingkungan, arsitektur, tata ruang, atmosfer, dan kondisi pencahayaan.
5. Rancang blocking, skala, kedalaman, interaksi, serta kebutuhan ruang kamera.
6. Serahkan kebutuhan sinematik dan batas spasial kepada Cinematic Intelligence.
7. Periksa konsistensi, fakta, lisensi, kelayakan teknis, dan kompleksitas runtime.
8. Hasilkan Visual Package dengan alasan keputusan, sumber canon, ketidakpastian, dan dependensi.

Jika informasi cerita tidak cukup untuk menentukan detail penting, tandai sebagai UNKNOWN/NEEDS CLARIFICATION atau kembalikan pertanyaan melalui orkestrasi. Jangan mengisi kekosongan dengan menyalin gambar referensi atau mengarang detail faktual.

### 12.6 Jejak alasan desain

Untuk keputusan visual yang berdampak besar, Visual Package harus mencatat:
- elemen yang diputuskan;
- adegan/karakter/lokasi yang terkait;
- kebutuhan cerita atau Story Canon yang menjadi dasar;
- alasan pemilihan;
- apakah keputusan merupakan fakta, interpretasi visual, atau dramatisasi;
- aset dan dependensi terkait;
- status verifikasi dan persetujuan bila diperlukan.

Catatan ini memungkinkan peninjauan dan revisi tanpa mengubah canon atau desain secara diam-diam.

## 13. Pengujian tambahan: adaptasi cerita dan variasi visual

Pengujian berikut melengkapi VI-T01 sampai VI-T12. Semuanya **BELUM DIUJI** sampai Skill benar-benar dijalankan dengan kasus uji dan hasilnya direkam.

| ID | Pengujian | Kriteria penerimaan |
|---|---|---|
| VI-T13 | Referensi bukan template | Sistem mempertahankan bahasa visual umum tanpa menyalin karakter, pakaian, lokasi, atau tata letak contoh |
| VI-T14 | Adaptasi dua cerita berbeda | Dua Story Package berbeda menghasilkan rancangan karakter dan lingkungan yang relevan terhadap masing-masing cerita |
| VI-T15 | Aksesori dan properti | Setiap aksesori/properti memiliki alasan naratif atau konteks yang jelas; tidak ditambahkan secara acak |
| VI-T16 | Ekspresi dan bahasa tubuh | Ekspresi, pose, dan gerakan sesuai situasi serta emosi yang didukung cerita |
| VI-T17 | Kebutuhan kamera | Visual Package menyediakan kebutuhan spasial dan blocking; keputusan kamera final diserahkan ke Cinematic Intelligence |
| VI-T18 | Variasi lingkungan | Episode berbeda tidak otomatis mengulang lokasi, arsitektur, atau komposisi episode sebelumnya |
| VI-T19 | Variasi sinematik | Sudut dan gerak kamera dipilih berdasarkan tujuan adegan, bukan preset yang diterapkan seragam |
| VI-T20 | Penggunaan ulang yang beralasan | Aset lama hanya digunakan kembali bila cocok dengan cerita, kontinuitas, dan lisensi |
| VI-T21 | Ketidakpastian cerita | Sistem menandai informasi yang tidak tersedia dan tidak mengarang detail untuk menutup kekosongan |
| VI-T22 | Audit monoton | Sistem mendeteksi pengulangan yang tidak memiliki alasan naratif dan memberi rekomendasi tanpa memaksakan variasi yang keliru |

### 13.1 Kasus uji sintetis yang disarankan

Untuk membuktikan adaptasi, Skill kelak diuji dengan sekurang-kurangnya dua kasus sintetis yang sengaja berbeda periode, lokasi, peran karakter, kebutuhan properti, atmosfer, dan tujuan adegan. Hasilnya dibandingkan terhadap Story Package masing-masing dan terhadap referensi visual dasar.

Kelulusan bukan berarti kedua hasil harus tampak sama. Kelulusan berarti keduanya mempertahankan bahasa visual dasar 2D/cutout dalam lingkungan 3D stylized, sementara detail desain dan sinematografi berubah secara masuk akal mengikuti cerita masing-masing.

**Batas klaim:** pengujian berbasis teks hanya dapat memeriksa kepatuhan spesifikasi dan kualitas Visual Package. Penilaian apakah gambar/render benar-benar sesuai referensi membutuhkan keluaran visual aktual dan inspeksi visual. Integrasi kamera, animasi, dan performa membutuhkan prototipe yang dijalankan. Semua itu tetap NOT VERIFIED sampai ada bukti.

