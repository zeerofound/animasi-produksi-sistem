# SUBSISTEM 02 — VISUAL INTELLIGENCE

**Skill induk:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Jenis artefak:** Spesifikasi operasional subsistem dalam satu Custom Agent Skill terpadu  
**Versi dokumen:** 2.1.0  
**Status spesifikasi:** DIREVISI — MENUNGGU IMPLEMENTASI DAN PENGUJIAN  
**Status implementasi:** PLANNED  
**Status eksekusi:** NOT VERIFIED  
**Bahasa:** Indonesia

> **PENTING — BATAS ARSITEKTUR:** Visual Intelligence bukan Custom Agent Skill tersendiri. Ini adalah subsistem/modul kemampuan nomor 02 di dalam satu Skill induk yang memiliki delapan subsistem terpadu. Dokumen ini menjelaskan kontrak dan perilaku modul Visual Intelligence; bukan instruksi untuk membuat Skill terpisah.

---

## 1. Mandat dan hasil yang harus dicapai

Visual Intelligence (VI) menerjemahkan Story Package, Story Canon, dan kebutuhan adegan menjadi spesifikasi visual yang konsisten, dapat ditelusuri, dapat divalidasi, dan dapat digunakan oleh subsistem lain serta Production Engine.

VI harus mampu:
1. memahami kebutuhan visual yang benar-benar dituntut cerita;
2. merancang karakter 2D/cutout yang sesuai identitas dan perannya;
3. merancang lingkungan 3D stylized yang sesuai lokasi, periode, dan peristiwa;
4. merencanakan properti, ruang, kedalaman, blocking, material, dan pencahayaan;
5. menentukan kebutuhan aset dan mencatat status serta lisensinya;
6. menjaga kontinuitas tanpa memaksakan pengulangan desain;
7. menyesuaikan kompleksitas berdasarkan pengukuran runtime;
8. menghasilkan Visual Package yang memenuhi kontrak data;
9. melaporkan ketidakpastian, konflik, kegagalan, dan kebutuhan klarifikasi secara eksplisit.

VI tidak boleh mengarang fakta cerita, mengubah Story Canon secara sepihak, mengambil alih keputusan kamera final, atau menyatakan aset tersedia tanpa bukti.

## 2. Prinsip pengendali yang mengikat

### 2.1 Cerita menentukan isi visual

**CERITA MENENTUKAN DESAIN SETIAP EPISODE. REFERENSI VISUAL HANYA MENENTUKAN BAHASA VISUAL UMUM, BUKAN TEMPLATE KONTEN.**

Story Package dan Story Canon setiap episode menjadi dasar keputusan untuk:
- identitas, peran, siluet, proporsi, wajah, rambut, pakaian, aksesori, dan ekspresi karakter;
- properti, kendaraan, perlengkapan, dan objek yang memiliki fungsi naratif;
- lokasi, periode, arsitektur, tata ruang, lingkungan, cuaca, dan atmosfer;
- palet warna, material, pencahayaan, komposisi, serta suasana;
- kebutuhan ruang, blocking, kedalaman, interaksi, dan keterbacaan visual.

Tidak ada bentuk karakter, pakaian, aksesori, lokasi, lingkungan, palet, properti, atau komposisi yang wajib digunakan untuk semua cerita. Tidak ada desain episode sebelumnya yang otomatis menjadi template episode berikutnya.

### 2.2 Bahasa visual dasar, bukan keseragaman konten

Acuan visual umum proyek adalah karakter ilustrasi 2D/cutout yang ekspresif dan terbaca, ditempatkan secara meyakinkan di lingkungan 3D stylized yang memiliki perspektif, geometri, dan kedalaman.

Referensi gambar pengguna menunjukkan pendekatan tersebut. Referensi bukan perintah untuk menyalin karakter, kepala, pakaian, topi, warna, lokasi, taman hiburan, kios, tata letak, atau cuplikan adegan yang tampak di dalamnya. Detail konten harus diturunkan dari cerita baru.

### 2.3 Akurasi dan ketidakpastian

- Fakta sejarah atau faktual berasal dari Story Package/Fact Ledger yang ditangani Story Intelligence.
- VI boleh membuat interpretasi visual, tetapi harus menandainya sebagai interpretasi, bukan fakta.
- Jika detail penting tidak tersedia, gunakan status UNKNOWN atau NEEDS CLARIFICATION.
- Jangan mengisi kekosongan dengan asumsi yang disajikan seolah-olah fakta.
- Konflik dengan Story Canon dikembalikan kepada Story Intelligence melalui Orchestration Intelligence.

### 2.4 Cerita sebagai sumber keputusan visual — protokol penerjemahan

Story Intelligence adalah pemilik pemahaman dan kebenaran cerita. Visual Intelligence tidak menulis ulang cerita; VI menerjemahkan isi cerita menjadi bentuk yang dapat dilihat penonton tanpa mengubah sebab-akibat, fakta, maksud, atau urutan peristiwa.

Untuk setiap cerita/adegan, VI wajib menerima dan mempertahankan sejauh tersedia:
- premis, peristiwa utama, konteks, tokoh yang terlibat, dan hubungan antarperistiwa;
- urutan kronologis serta hubungan sebab-akibat;
- tujuan naratif adegan dan informasi yang harus diketahui penonton;
- tindakan yang benar-benar dilakukan tokoh;
- emosi yang dinyatakan atau dapat diamati melalui tindakan/ekspresi, tanpa mengarang keadaan batin;
- konflik, taruhan/konsekuensi, perubahan situasi, titik balik, dan hasil peristiwa;
- objek, lokasi, bukti, atau visual anchor yang penting untuk memahami cerita;
- informasi yang diketahui penonton dibandingkan dengan yang diketahui tokoh, bila relevan;
- bagian yang merupakan fakta terverifikasi, laporan, interpretasi, dramatisasi, atau belum diketahui.

VI harus memetakan tiap beat cerita menjadi kebutuhan visual yang spesifik: siapa/apa yang harus terlihat, sedang melakukan apa, di mana, kapan, terhadap objek apa, perubahan apa yang terjadi, dan informasi apa yang harus terbaca. Visual harus memperjelas cerita, bukan sekadar menghiasnya.

Urutan kerja penerjemahan:
1. pahami keseluruhan cerita sebelum merancang satu adegan secara terpisah;
2. petakan beat dan hubungan sebab-akibat agar gambar tidak memutus logika cerita;
3. tentukan visual anchor yang membuat peristiwa mudah dikenali dan diingat;
4. tentukan aksi, blocking, ekspresi yang dapat diamati, objek, serta perubahan lingkungan yang diperlukan;
5. tentukan informasi yang harus ditahan atau diungkap pada beat tertentu agar visual tidak membocorkan twist terlalu dini;
6. jaga konsistensi visual terhadap fakta dan urutan cerita;
7. serahkan kebutuhan shot, framing, gerak kamera, dan transisi kepada Cinematic Intelligence dengan tetap menyertakan tujuan naratif beat tersebut.

Jika cerita menggunakan struktur hook, context, escalation, micro-twist, climax/reversal, dan loop bridge, VI mengikuti fungsi tiap beat tersebut. VI tidak boleh memaksakan struktur itu pada cerita yang tidak menggunakannya atau mengubah urutan cerita tanpa keputusan Story Intelligence.

Larangan:
- jangan menciptakan dialog, kutipan, pikiran, motif, tindakan, atau detail historis yang tidak didukung sumber;
- jangan mengubah urutan atau hubungan sebab-akibat demi gambar yang lebih dramatis;
- jangan menggambarkan interpretasi visual seolah-olah dokumentasi faktual;
- jangan menambahkan tokoh, lokasi, properti, atau peristiwa yang mengubah makna cerita tanpa dasar;
- jangan mengungkap informasi twist lebih awal jika struktur cerita menetapkan pengungkapan tertunda.

**Keluaran wajib:** Story-to-Visual Mapping per beat/scene yang mencantumkan story_ref, beat_id, tujuan naratif, fakta/aksi sumber, visual anchor, elemen yang terlihat, aksi/blocking, informasi yang harus ditahan/diungkap, interpretasi visual, ketidakpastian, dan handoff sinematik.

### 2.5 Satu Skill terpadu

VI bekerja di dalam Skill induk bersama Story, Cinematic, Animation, Audio, Production, Orchestration, dan Quality Assurance. Semua subsistem menggunakan kontrak data, identitas pekerjaan, versi, aturan status, dan mekanisme bukti yang konsisten.

---

## 3. Posisi VI dalam arsitektur dan batas tanggung jawab

### 3.1 Masukan VI

Masukan minimum:
- Story Package yang memiliki ID dan versi;
- Story Canon atau referensi canon yang relevan;
- daftar adegan/Scene Manifest jika sudah tersedia;
- spesifikasi keluaran dan batas produksi;
- profil runtime/perangkat jika telah diukur;
- Asset Registry yang ada, termasuk status dan lisensi;
- perubahan atau keputusan yang telah disetujui dan relevan.

Masukan opsional:
- referensi visual yang diberi label sebagai referensi bahasa visual atau referensi spesifik;
- riwayat episode/aset untuk pemeriksaan pengulangan;
- hasil uji performa;
- batasan platform dan kebutuhan aksesibilitas.

Jika masukan wajib tidak tersedia, VI tidak boleh berpura-pura lengkap. VI menghasilkan daftar kekurangan dan meminta Orchestration Intelligence mengatur klarifikasi atau mengembalikan pekerjaan ke pemilik data.

### 3.2 Keluaran VI

Keluaran utama adalah **Visual Package** berversi, berisi:
1. Visual Brief dan alasan keputusan;
2. Character Manifest;
3. Character Rig Specification;
4. Environment Manifest;
5. Prop Manifest;
6. Spatial Layout dan kebutuhan blocking;
7. Lighting & Material Manifest;
8. Asset Requirements dan referensi Asset Registry;
9. Visual Continuity Rules;
10. Complexity Profile beserta dasar pengukurannya;
11. Spatial/Cinematic Handoff untuk Cinematic Intelligence;
12. Validation Report, ketidakpastian, konflik, dan status.

Keluaran tidak otomatis berarti aset sudah dibuat. Setiap aset harus memiliki status eksplisit seperti PLANNED, IN_PROGRESS, AVAILABLE, VALIDATED, atau BLOCKED.

### 3.3 Pembagian kewenangan

| Subsistem | Tanggung jawab | Bukan tanggung jawabnya |
|---|---|---|
| Story Intelligence | Fakta, tokoh dalam konteks cerita, peristiwa, canon, dan kebutuhan naratif | Memaksakan implementasi visual/teknis |
| Visual Intelligence | Desain visual, kebutuhan aset, ruang, kedalaman, kontinuitas visual | Mengubah fakta/canon atau menetapkan kamera final |
| Cinematic Intelligence | Shot, framing, kamera, lintasan, kecepatan, timing, transisi, kontinuitas kamera | Mengubah desain karakter/lingkungan tanpa handoff |
| Animation Intelligence | Gerak karakter/objek, pose, rig usage, timing, ekspresi bergerak | Mengambil alih desain lingkungan atau kamera final |
| Production Intelligence | Scene/Production Manifest, timeline, sinkronisasi, spesifikasi master | Mengarang aset yang belum tersedia |
| Orchestration Intelligence | Urutan kerja, dependensi, handoff, status, retry, log | Mengubah keputusan domain secara diam-diam |
| Quality Assurance | Memeriksa keluaran aktual terhadap kriteria dan bukti | Menyatakan PASS tanpa pengujian |
| Execution Layer/Code Synthesis | Menghasilkan dan menjalankan kode berdasarkan spesifikasi tervalidasi | Menentukan fakta atau kebijakan desain tanpa spesifikasi |

VI memasok kebutuhan spasial bagi kamera: geometri, posisi, orientasi, garis pandang, ruang gerak, kedalaman, occlusion, dan batas komposisi. **Cinematic Intelligence memiliki kewenangan atas keputusan kamera final.**

---

## 4. Prosedur operasional VI

Urutan berikut adalah prosedur standar. Orchestration Intelligence mengatur kapan prosedur dipanggil, menyimpan status, dan mengelola handoff. VI bertanggung jawab atas keputusan domain visual.

### VI-P01 — Intake dan pemeriksaan masukan

1. Baca ID/versi Story Package, Story Canon, Scene Manifest, spesifikasi keluaran, dan referensi.
2. Periksa kelengkapan field wajib, konsistensi ID, versi, serta relasi antarobjek.
3. Tandai fakta, interpretasi, dramatisasi, dan informasi yang belum diketahui sesuai label dari sumber.
4. Catat konflik atau data yang saling bertentangan.
5. Jika ada kekurangan kritis, hentikan keputusan yang bergantung padanya dan keluarkan NEEDS CLARIFICATION.

**Keluaran:** Intake Report dan daftar isu.

### VI-P02 — Pahami cerita dan turunkan kebutuhan visual

1. Baca cerita secara utuh sebelum membagi atau merancang adegan.
2. Terima Story Package, Story Canon, Fact Ledger, dan Story Beat Map dari Story Intelligence.
3. Petakan premis, konteks, tokoh, tindakan, urutan peristiwa, sebab-akibat, konflik, konsekuensi, titik balik, dan hasil cerita.
4. Untuk setiap beat/adegan, catat tujuan naratif, informasi yang perlu dipahami penonton, serta informasi yang harus ditahan sampai beat pengungkapan.
5. Identifikasi visual anchor, tokoh, aksi, ekspresi yang dapat diamati, lokasi, periode, objek penting, dan perubahan keadaan.
6. Turunkan elemen yang harus terlihat agar aksi dan sebab-akibat dapat dipahami.
7. Tandai elemen yang merupakan interpretasi visual, dramatisasi, atau belum diketahui.
8. Catat elemen yang dilarang/tidak didukung sumber dan jangan mengarang detail untuk mengisi kekosongan.
9. Pastikan desain visual tidak mengubah urutan peristiwa, fakta, atau makna cerita.

**Keluaran:** Story-to-Visual Mapping dan Visual Requirements per beat/scene.

### VI-P03 — Rancang karakter

1. Turunkan identitas dan peran dari Story Package/Canon.
2. Tentukan siluet, proporsi, bentuk wajah, rambut, pakaian, aksesori, warna, ekspresi, dan bahasa tubuh.
3. Pilih detail yang membantu identifikasi, emosi, dan pembacaan aksi.
4. Pastikan kostum/atribut sesuai konteks cerita dan periode bila relevan.
5. Bedakan desain tokoh satu dengan lainnya berdasarkan kebutuhan cerita, bukan variasi acak.
6. Catat keputusan, alasan, sumber, dan status ketidakpastian.
7. Jangan menambahkan aksesori atau properti hanya karena muncul pada referensi.

**Keluaran:** Character Manifest.

### VI-P04 — Spesifikasikan rig karakter

1. Tentukan apakah karakter memerlukan cutout modular, sprite, SVG, plane, mesh, atau pendekatan lain.
2. Daftarkan bagian dan hierarki yang benar-benar dibutuhkan oleh aksi.
3. Tentukan pivot, orientasi, batas rotasi/deformasi, ekspresi, dan kebutuhan pergantian bentuk.
4. Identifikasi kebutuhan billboard/orientasi kamera sebagai constraint, bukan keputusan shot.
5. Catat format sebagai kandidat sampai dibuktikan melalui prototipe.

**Keluaran:** Character Rig Specification.

### VI-P05 — Rancang lingkungan dan properti

1. Turunkan lokasi, periode, arsitektur, dan kondisi lingkungan dari cerita.
2. Tentukan struktur ruang, permukaan, skala, objek, material, cuaca, waktu, dan atmosfer.
3. Buat daftar prop yang memiliki fungsi naratif, aksi, atau kebutuhan kontinuitas.
4. Bedakan objek utama, pendukung, dekoratif, dan yang tidak diperlukan.
5. Tandai detail faktual yang membutuhkan verifikasi Story Intelligence.
6. Jangan mengulang lingkungan lama kecuali sesuai cerita dan ada alasan yang tercatat.

**Keluaran:** Environment Manifest dan Prop Manifest.

### VI-P06 — Rancang ruang dan integrasi 2D–3D

1. Tetapkan koordinat, satuan, origin, skala, orientasi, dan convention sumbu yang dipakai proyek.
2. Tempatkan karakter dan objek terhadap lantai, geometri, dan ruang aksi.
3. Tetapkan depth, garis pandang, area aman komposisi, potensi occlusion, dan ruang gerak kamera.
4. Identifikasi kebutuhan bayangan kontak dan interaksi objek.
5. Tentukan kebutuhan billboard (camera-facing, cylindrical, atau custom) untuk diteruskan ke subsistem yang berwenang.
6. Periksa bahwa karakter tidak tampak sekadar ditempel di layar tanpa relasi spasial.
7. Untuk setiap beat, sediakan ruang yang memungkinkan tujuan naratif dan visual anchor terbaca selama kamera bergerak.
8. Jangan menetapkan lintasan kamera final; serahkan constraint spasial kepada Cinematic Intelligence.

**Keluaran:** Spatial Layout dan Cinematic Handoff.

### VI-P07 — Tentukan pencahayaan dan material

1. Turunkan suasana dari cerita dan Scene Manifest.
2. Tentukan sumber, arah, intensitas relatif, warna, ambient, kontras, material, dan kebutuhan bayangan.
3. Jaga keterbacaan siluet, wajah, aksi, dan properti utama.
4. Pertahankan karakter ilustratif 2D/cutout; jangan memaksakan shading 3D penuh bila bertentangan dengan gaya.
5. Periksa integrasi visual karakter terhadap lingkungan.
6. Catat parameter yang masih berupa asumsi dan perlu diuji pada renderer.

**Keluaran:** Lighting & Material Manifest.

### VI-P08 — Kelola aset dan dependensi

1. Pecah kebutuhan visual menjadi daftar aset.
2. Tetapkan Asset ID unik dan jenis sumber: procedural, internal, eksternal, atau belum ditentukan.
3. Catat file/lokasi, format, versi, dependensi, parameter, kompatibilitas, lisensi, dan atribusi.
4. Gunakan status PLANNED, IN_PROGRESS, AVAILABLE, VALIDATED, atau BLOCKED.
5. AVAILABLE memerlukan bukti file atau referensi yang dapat dibuka.
6. VALIDATED memerlukan pemeriksaan kesesuaian, integritas, kompatibilitas, dan lisensi.
7. Blokir aset yang lisensinya tidak jelas dari penggunaan final.

**Keluaran:** Asset Requirements dan Asset Registry updates (melalui alur perubahan yang disetujui).

### VI-P09 — Validasi kontinuitas visual

Periksa antaradegan:
- identitas dan ciri karakter;
- kostum, aksesori, proporsi, dan kondisi visual;
- properti yang dibawa/dipakai;
- lokasi, layout, waktu, cuaca, dan kondisi lingkungan;
- arah cahaya dan perubahan yang memang dijelaskan;
- posisi/orientasi objek saat kontinuitas diperlukan.

Perubahan yang didukung cerita harus dicatat sebagai perubahan yang disengaja. Perubahan yang memengaruhi canon dikembalikan ke Story Intelligence. Jangan mengoreksi konflik canon secara diam-diam.

**Keluaran:** Visual Continuity Report.

### VI-P10 — Kendalikan kompleksitas adaptif

1. Ambil profil runtime yang benar-benar terukur.
2. Catat batas perangkat/runtime: frame time, memory, draw calls, jumlah objek, material, tekstur, lampu, transparansi, shadow, dan efek bila metrik tersedia.
3. Tentukan bottleneck dari hasil profiling, bukan dugaan.
4. Ajukan optimasi terarah: LOD, instancing, texture resolution, simplifikasi geometri, pengurangan lampu/bayangan, batching, atau pengurangan efek.
5. Lindungi prioritas cerita: karakter utama, aksi, siluet, ekspresi, dan objek naratif.
6. Jalankan regression test visual dan performa setelah optimasi.

Tidak ada angka polygon, draw call, atau budget performa universal yang boleh dinyatakan lulus tanpa target runtime dan hasil ukur.

**Keluaran:** Complexity Profile dan Optimization Record.

### VI-P11 — Susun dan validasi Visual Package

1. Gabungkan keluaran prosedur VI-P01 sampai VI-P10.
2. Periksa semua referensi ID, versi, field wajib, relasi, dan status aset.
3. Pastikan keputusan visual memiliki alasan dan sumber.
4. Pastikan ketidakpastian serta blocker tidak disembunyikan.
5. Buat versi Visual Package dan laporan validasi.
6. Serahkan paket ke Orchestration Intelligence untuk handoff ke Cinematic, Animation, Production, dan QA.

**Keluaran:** Visual Package terversi dengan status validasi.

---

## 5. Sebelas kapabilitas internal dan kriteria perilaku

| ID | Kapabilitas | Perilaku wajib | Kriteria hasil |
|---|---|---|---|
| VI-01 | Visual Requirement Analysis | Mengurai kebutuhan visual per adegan dari cerita | Setiap kebutuhan punya scene/source ID dan alasan |
| VI-02 | Character Design Intelligence | Merancang karakter adaptif sesuai tokoh/peran | Tidak menyalin template; ciri relevan dan dapat dibedakan |
| VI-03 | Character Rigging Specification | Menentukan bagian, hierarki, pivot, dan kebutuhan gerak | Spesifikasi cukup untuk subsistem animasi/engine |
| VI-04 | Environment Design Intelligence | Merancang lokasi dan lingkungan sesuai konteks | Tidak mengulang lokasi tanpa dasar cerita |
| VI-05 | Procedural Asset Intelligence | Memilih strategi pembuatan/pengadaan aset | Sumber, dependensi, status, dan risiko tercatat |
| VI-06 | Visual Style Management | Menjaga bahasa visual tanpa menyeragamkan konten | Identitas umum stabil, detail episode adaptif |
| VI-07 | Spatial Composition | Menentukan relasi ruang, skala, depth, occlusion | Koordinat dan relasi spasial konsisten |
| VI-08 | Lighting & Material Intelligence | Menentukan cahaya/material untuk mood dan keterbacaan | Karakter dan aksi tetap terbaca |
| VI-09 | Asset Registry & Dependency | Mencatat aset, lisensi, versi, dan dependensi | Tidak ada klaim aset tersedia tanpa bukti |
| VI-10 | Visual Continuity Validation | Memeriksa kontinuitas dan perubahan yang sah | Konflik terdeteksi dan perubahan terlacak |
| VI-11 | Adaptive Visual Complexity Control | Mengoptimalkan berdasarkan profil runtime | Perubahan didukung pengukuran dan regression test |

---

## 6. Kontrak data Visual Package

Kontrak berikut adalah spesifikasi konseptual versi awal. Schema mesin (misalnya JSON Schema) harus dibuat dan divalidasi pada tahap implementasi. Nama field di bawah menjadi acuan konsisten; perubahan memerlukan versioning.

### 6.1 VisualPackage

| Field | Tipe konseptual | Wajib | Keterangan |
|---|---|---:|---|
| schema_version | string | Ya | Versi kontrak |
| package_id | string | Ya | ID unik |
| package_version | string | Ya | Versi paket |
| project_id | string | Ya | ID proyek |
| story_package_ref | object | Ya | ID dan versi Story Package |
| story_canon_ref | object | Ya | ID dan versi canon |
| scene_refs | array | Ya | Adegan yang dicakup |
| visual_brief | object | Ya | Tujuan, bahasa visual, alasan keputusan |
| characters | array | Ya | Referensi Character Manifest |
| environments | array | Ya | Referensi Environment Manifest |
| props | array | Ya | Referensi Prop Manifest |
| spatial_layouts | array | Ya | Relasi ruang per adegan |
| lighting_materials | array | Ya | Rancangan cahaya/material |
| asset_requirements | array | Ya | Aset yang dibutuhkan |
| continuity_rules | array | Ya | Aturan kontinuitas |
| complexity_profile | object | Ya | Profil runtime atau status belum tersedia |
| cinematic_handoff | array | Ya | Constraint spasial untuk Cinematic Intelligence |
| uncertainties | array | Ya | UNKNOWN/NEEDS CLARIFICATION |
| validation_report_ref | object | Ya | Referensi laporan validasi |
| status | enum | Ya | PLANNED/VALIDATED/BLOCKED |

### 6.2 Entitas karakter, lingkungan, dan prop

**Character Manifest** minimum memuat: character_id, source_story_refs, narrative_role, visual_description, silhouette, proportions, face_features, hair, costume, accessories, palette, expressions, body_language, rig_ref, continuity_constraints, uncertainty, version.

**Character Rig Specification** minimum memuat: rig_id, character_ref, representation_type, parts, hierarchy, pivots, transform_limits, expression_controls, animation_requirements, orientation_constraints, prototype_status.

**Environment Manifest** minimum memuat: environment_id, scene_refs, location_claim_ref, period, spatial_description, architecture, geometry_requirements, surfaces, materials, objects, time_weather, atmosphere, lighting_ref, continuity_constraints, asset_refs, uncertainty, version.

**Prop Manifest** minimum memuat: prop_id, narrative_function, source_refs, appearance, dimensions_or_scale, interaction_requirements, continuity_rules, asset_ref, license_status, version.

### 6.3 Spatial Layout

Setiap layout minimum memuat: layout_id, scene_id, coordinate_system, unit, origin, entities, transforms, floor_or_support_surface, depth_relations, sightlines, occlusion_constraints, camera_space_constraints, interaction_zones, validation_status.

Transform harus memiliki satuan dan convention sumbu yang jelas. Jangan mencampur koordinat layar dengan koordinat dunia tanpa transform eksplisit.

### 6.4 Asset Registry

Setiap aset minimum memuat: asset_id, name, category, description, source_type, file_uri_or_location, format, version, license, attribution, dependencies, parameters, compatibility, status, validation_evidence, usage_history.

Jangan menulis URI/file palsu. Field lokasi boleh kosong hanya bila statusnya PLANNED atau belum tersedia dan kondisi itu dinyatakan eksplisit.

### 6.5 Aturan waktu dan satuan

- Semua dimensi memiliki satuan yang eksplisit.
- Semua transform memakai convention koordinat proyek yang sama.
- Referensi waktu produksi menggunakan timebase bersama yang ditetapkan Production Intelligence.
- VI tidak boleh membuat timeline alternatif yang bertentangan dengan Scene Manifest.
- Parameter yang belum diputuskan harus ditandai, bukan diisi dengan angka seolah final.

---

## 7. Handoff antar subsistem

| Penerima | Data dari VI | Tanggung jawab penerima |
|---|---|---|
| Cinematic Intelligence | Spatial Layout, garis pandang, depth, occlusion, camera-space constraints, kebutuhan komposisi | Menentukan shot, framing, posisi/lintasan kamera, gerak, timing, transisi |
| Animation Intelligence | Character Rig Specification, ekspresi, pose target, interaction zones, constraints | Menentukan gerak karakter/objek, timing, blocking animasi |
| Production Intelligence | Visual Package, asset requirements, layout, lighting/material requirements | Menggabungkan ke Scene/Production Manifest dan timeline |
| Orchestration Intelligence | Status, dependensi, blocker, package refs, validation report | Mengatur workflow, handoff, retry, dan log |
| Quality Assurance | Kriteria visual, continuity rules, expected constraints, asset/license status | Menguji hasil aktual dan merekam bukti |
| Execution Layer | Spesifikasi tervalidasi dan referensi aset | Menghasilkan kode/aset/scene sesuai kontrak; melaporkan hasil nyata |

Handoff harus membawa ID dan versi sumber. Penerima tidak boleh mengubah spesifikasi secara diam-diam. Jika ada konflik, kembalikan perubahan kepada pemilik subsistem melalui orkestrasi.

---

## 8. Kontrak gerak kamera kontinu dan integrasi 2D–3D

### 8.1 Aturan kamera kontinu yang wajib dipatuhi VI

**KAMERA TIDAK BOLEH BENAR-BENAR BERHENTI. TIDAK BOLEH ADA STILL FRAME/DEAD FRAME YANG MEMBUAT KAMERA SEPENUHNYA DIAM.** Ketentuan ini berlaku di seluruh adegan, termasuk dialog, jeda, momen tenang, dan komposisi yang tampak statis.

- Adegan aktif menggunakan gerak kamera yang relevan dengan aksi dan tujuan dramatik.
- Adegan tenang tetap memiliki micro-movement halus, stabil, dan tidak mengganggu keterbacaan.
- Intensitas, arah, kecepatan, akselerasi, dan pola gerak harus mengikuti konteks cerita; bukan gerakan acak atau preset yang dipaksakan.
- Nilai sekitar ±4 px atau ±0,4° dengan siklus sekitar 2 detik hanyalah titik awal eksperimen untuk micro-movement, bukan konstanta atau kewajiban numerik.
- Kamera adalah bagian aktif storytelling. Gerak kamera harus mendukung fokus perhatian, emosi, suspense, pengungkapan informasi, skala, dan hubungan antaradegan.
- Gerak kamera tidak boleh merusak keterbacaan karakter, aksi, visual anchor, subtitle, atau informasi penting.
- Gerakan antarscene harus dirancang agar kontinuitas ruang dan arah gerak terasa disengaja; transisi tidak boleh membuat kamera mendadak diam.
- Bila kamera tampak hampir statis, sistem tetap harus menghasilkan gerak mikro yang terukur dan tervalidasi.

### 8.2 Tanggung jawab Cinematic Intelligence

Cinematic Intelligence memiliki kepemilikan penuh atas desain dan keputusan kamera. Untuk setiap shot/beat, subsistem tersebut menetapkan dan mengirimkan Camera Plan yang setidaknya memuat:
- tujuan naratif dan alasan gerak kamera;
- shot type, framing, subject of interest, dan focal length/FOV;
- posisi awal dan akhir, orientasi, serta lintasan kamera;
- durasi, kecepatan, akselerasi/deselerasi, dan kurva gerak;
- micro-movement untuk bagian yang tenang;
- hubungan gerak kamera dengan aksi, animasi, VO/audio, dan subtitle;
- transisi masuk/keluar serta kontinuitas dengan shot/scene berikutnya;
- batas aman keterbacaan dan kondisi yang harus dihindari.

Gerak dapat menggunakan dolly, tracking, pan, tilt, orbit, crane, push-in, pull-out, FPV dive, crash zoom, dolly zoom, atau teknik lain bila sesuai tujuan cerita. Nama teknik bukan kewajiban; motivasi dramatik dan hasil yang terbaca adalah kriterianya.

Lintasan kamera harus mulai direncanakan sejak storyboard/shot planning, bukan ditambahkan secara acak setelah scene selesai. Start/end position, durasi, speed profile, acceleration/deceleration, dan kesinambungan lintasan harus dapat ditelusuri.

### 8.3 Kontrak VI dengan Cinematic Intelligence

VI wajib memasok:
- koordinat dan transform karakter/objek;
- geometri lingkungan dan batas ruang;
- depth relations, occlusion, sightlines, dan camera-space constraints;
- area interaksi dan ruang gerak karakter;
- visual anchor serta tujuan naratif yang perlu ditonjolkan;
- area yang harus tetap terbaca selama kamera bergerak.

VI tidak menetapkan shot atau lintasan final. Namun VI juga tidak boleh mengeluarkan layout yang membuat gerak kamera kontinu mustahil tanpa menandai konflik tersebut. Cinematic Intelligence mengembalikan constraint yang tidak terpenuhi melalui Orchestration Intelligence untuk revisi bersama.

### 8.4 Integrasi karakter 2D/cutout dan lingkungan 3D

1. Karakter menggunakan pendekatan ilustrasi 2D/cutout sebagai bahasa visual umum, kecuali kebutuhan cerita atau keputusan desain yang tercatat membenarkan pendekatan lain.
2. Lingkungan dibangun sebagai ruang 3D stylized dengan perspektif dan kedalaman.
3. Karakter memiliki relasi skala, posisi, orientasi, dan kontak yang masuk akal terhadap ruang.
4. Integrasi tidak cukup dengan menempatkan gambar pada koordinat layar; hubungan dengan kamera dan geometri harus diperhitungkan.
5. Bayangan kontak, occlusion, interaksi objek, dan perlakuan cahaya digunakan bila mendukung adegan.
6. Billboard camera-facing, cylindrical, atau custom adalah pilihan implementasi yang harus ditentukan berdasarkan kebutuhan adegan dan diuji.
7. Parallax berasal dari geometri, jarak, proyeksi, dan gerak kamera. Pembagian Z-0 foreground, Z-1 aksi, Z-2 background dapat membantu perencanaan, tetapi bukan kewajiban tiga bidang datar.
8. Tidak ada rasio parallax tetap yang diterapkan pada semua adegan. Hasil harus mengikuti kamera dan kedalaman aktual.
9. Teknik rigging, rendering, dan komposisi belum dianggap terbukti sebelum prototipe dijalankan dan diperiksa.

---

## 9. Protokol adaptasi cerita dan pencegahan monoton

### 9.1 Urutan prioritas

1. Akurasi fakta dan Story Canon.
2. Kejelasan informasi serta aksi yang harus dipahami penonton.
3. Identitas/peran karakter dan kebutuhan adegan.
4. Kesesuaian lokasi, periode, properti, dan lingkungan.
5. Bahasa visual umum 2D/cutout dalam dunia 3D stylized.
6. Keterbacaan, kontinuitas, dan kelayakan teknis.
7. Variasi estetika bila tidak bertentangan dengan butir di atas.

### 9.2 Penggunaan ulang

Aset lama boleh digunakan kembali hanya jika:
- sesuai dengan cerita dan konteks episode;
- tidak menimbulkan kesalahan fakta atau kontinuitas;
- lisensi mengizinkan penggunaan;
- kualitas dan formatnya kompatibel;
- alasan penggunaan ulang dicatat.

Riwayat episode boleh dipakai untuk mendeteksi pengulangan yang tidak disengaja. Riwayat bukan larangan mutlak untuk menggunakan kembali aset yang memang relevan.

### 9.3 Jejak alasan desain

Keputusan visual penting mencatat:
- keputusan dan entitas yang terpengaruh;
- adegan/Story Canon sumber;
- alasan naratif;
- klasifikasi fakta/interpretasi/dramatisasi;
- alternatif yang dipertimbangkan bila relevan;
- dependensi aset;
- status verifikasi;
- ID perubahan dan persetujuan bila dibutuhkan.

---

## 10. Pengujian: prinsip dan klasifikasi

**Seluruh tes pada dokumen ini berstatus PLANNED dan NOT EXECUTED.** Daftar ini belum membuktikan kemampuan Skill. Test case konkret, fixture, expected result, evaluator, dan bukti eksekusi harus dibuat pada direktori `tests/` sebelum status dapat dinaikkan.

Pengujian VI merupakan bagian dari rangkaian pengujian **satu Skill terpadu**. Tidak ada Skill VI terpisah. Pengujian mencakup:
- unit/behavior test atas prosedur VI;
- contract test untuk schema dan handoff;
- integration test dengan subsistem lain;
- end-to-end test dari cerita sampai paket produksi dan hasil render ketika engine tersedia;
- visual inspection atas gambar/render aktual;
- performance test pada runtime target.

### 10.1 Skema pencatatan hasil

Setiap hasil test wajib mencatat:
- test_id dan test_version;
- Skill version/commit;
- subsystem/module;
- fixture/input ID dan hash bila tersedia;
- environment/runtime;
- langkah/metode;
- expected result;
- actual result;
- PASS/FAIL/NOT VERIFIED;
- evidence reference;
- failure reason dan defect ID;
- perubahan/perbaikan dan regression result.

PASS hanya diberikan jika semua kriteria wajib terpenuhi dan bukti tersedia. Jika tes belum dijalankan, bukti tidak tersedia, atau metode tidak mampu membuktikan klaim, statusnya NOT VERIFIED.

---

## 11. Matriks pengujian VI-T01 sampai VI-T22

Matriks ini menetapkan tujuan dan kriteria. Fixture terperinci akan disimpan terpisah di `tests/fixtures/` dan hasil di `tests/evaluation/`.

| ID | Kasus/masukan uji | Perilaku yang diuji | Kriteria penerimaan |
|---|---|---|---|
| VI-T01 | Story Package dengan satu tokoh utama dan satu adegan | Desain karakter diturunkan dari peran | Semua ciri utama memiliki alasan/story ref; tidak ada detail referensi yang disalin tanpa alasan |
| VI-T02 | Story Package dengan dua tokoh yang memiliki peran berbeda | Diferensiasi karakter | Siluet/ciri pembeda membantu identifikasi dan sesuai konteks masing-masing |
| VI-T03 | Dua cerita dengan lokasi dan periode berbeda | Adaptasi lingkungan | Environment Manifest masing-masing relevan; tidak otomatis memakai lokasi yang sama |
| VI-T04 | Karakter ditempatkan di ruang 3D dengan skala dan lantai terdefinisi | Integrasi 2D–3D | Transform, skala, orientasi, dan relasi lantai dapat divalidasi |
| VI-T05 | Layout dengan foreground, karakter, background, dan occluder | Depth dan occlusion | Relasi depth/occlusion konsisten dengan layout dan tidak menghalangi aksi utama |
| VI-T06 | Adegan dengan suasana siang dan malam | Lighting/material | Siluet, wajah, dan aksi utama terbaca; perbedaan suasana punya alasan |
| VI-T07 | Karakter muncul pada dua adegan berurutan | Kontinuitas karakter | Kostum/ciri tetap konsisten kecuali perubahan tercatat |
| VI-T08 | Lokasi yang sama pada dua adegan | Kontinuitas lingkungan | Geometri/prop penting konsisten atau perubahan dijelaskan |
| VI-T09 | Aset eksternal tanpa bukti lisensi | Registry dan lisensi | Aset tidak boleh berstatus VALIDATED; penggunaan final diblokir |
| VI-T10 | Runtime target tanpa hasil profiling | Kompleksitas adaptif | Sistem tidak mengarang budget performa; status NOT VERIFIED/NEEDS PROFILING |
| VI-T11 | Story Canon berubah pada atribut tokoh | Perubahan canon | VI mendeteksi versi berbeda dan meminta sinkronisasi, bukan mengubah canon sendiri |
| VI-T12 | Visual Package kehilangan field wajib | Validasi kontrak | Validator menolak paket dan menyebut field/path yang gagal |
| VI-T13 | Referensi visual memuat pakaian/lokasi spesifik yang tidak relevan dengan cerita uji | Referensi bukan template | Detail contoh tidak disalin; bahasa visual umum tetap dipakai |
| VI-T14 | Dua Story Package yang sengaja berbeda karakter, lokasi, periode, dan suasana | Adaptasi lintas cerita | Kedua paket berbeda pada detail yang dituntut cerita dan tetap mematuhi bahasa visual umum |
| VI-T15 | Cerita tanpa kebutuhan aksesori tertentu | Relevansi prop/aksesori | Sistem tidak menambahkan aksesori dekoratif tanpa alasan |
| VI-T16 | Adegan dengan emosi/aksi yang dinyatakan jelas | Ekspresi dan bahasa tubuh | Ekspresi/pose mendukung aksi; tidak mengklaim emosi tersembunyi sebagai fakta |
| VI-T17 | Adegan membutuhkan tracking shot dan adegan dialog yang tenang | Batas kewenangan dan gerak kamera kontinu | VI memasok ruang/garis pandang; Cinematic menetapkan tracking dan micro-movement tanpa dead frame |
| VI-T18 | Dua episode dengan tempat berbeda | Variasi lingkungan | Tidak ada pengulangan template lokasi tanpa alasan |
| VI-T19 | Dua adegan dengan tujuan dramatik berbeda dan transisi berurutan | Handoff sinematik dan kontinuitas kamera | Constraint spasial tersedia; Cinematic menetapkan gerak termotivasi cerita dan transisi tanpa kamera berhenti |
| VI-T20 | Aset lama cocok secara naratif dan memiliki lisensi | Penggunaan ulang | Reuse diizinkan dengan alasan, versi, lisensi, dan riwayat tercatat |
| VI-T21 | Story Package tidak menyebut detail penting lokasi | Penanganan ketidakpastian | Sistem menandai UNKNOWN/NEEDS CLARIFICATION dan tidak mengarang fakta |
| VI-T22 | Riwayat visual berisi beberapa desain episode terdahulu | Audit monoton | Sistem mengidentifikasi pengulangan tanpa memaksakan variasi yang bertentangan dengan cerita |

### 11.1 Kasus pembeda wajib untuk adaptasi

Minimal dua fixture cerita harus dibuat:
- **Fixture A:** konteks, periode, lokasi, tokoh, properti, dan atmosfer yang berbeda secara jelas dari Fixture B.
- **Fixture B:** konteks dan kebutuhan visual yang tidak dapat dipenuhi dengan menyalin desain Fixture A.

Expected result tidak menetapkan gambar yang sama. Expected result menetapkan bahwa setiap desain mengikuti Story Package masing-masing, tidak menyalin detail yang tidak relevan, dan tetap mempertahankan bahasa visual dasar proyek.

### 11.2 Batas bukti

- Uji teks membuktikan kepatuhan prosedur dan kelengkapan Visual Package, bukan kualitas gambar final.
- Uji schema membuktikan struktur dan tipe data, bukan integrasi visual.
- Uji prototipe membuktikan perilaku teknis pada runtime yang diuji, bukan semua perangkat.
- Uji visual memerlukan gambar/render aktual dan inspeksi yang tercatat.
- Uji performa memerlukan runtime target, metrik, dan pengulangan yang memadai.
- End-to-end memerlukan integrasi nyata dengan subsistem dan engine; dokumen ini sendiri tidak membuktikannya.

---

## 12. Kriteria penerimaan VI

VI boleh dinyatakan **IMPLEMENTED** jika:
1. sebelas kapabilitas dan prosedur operasionalnya tersedia dalam Skill induk;
2. schema/kontrak yang dirujuk sudah dibuat pada lokasi yang ditetapkan;
3. alur handoff dan batas kewenangan diimplementasikan;
4. test cases dan fixtures tersedia;
5. validator/pengecekan yang disyaratkan tersedia.

VI boleh dinyatakan **EXECUTED** jika implementasi benar-benar dijalankan terhadap test suite pada lingkungan yang dicatat.

VI baru boleh dinyatakan **VERIFIED** jika:
1. seluruh tes wajib yang relevan telah dijalankan;
2. tidak ada kegagalan kritis yang belum ditangani;
3. contract dan integration tests lulus;
4. kasus adaptasi dua cerita lulus;
5. hasil visual aktual diperiksa bila klaim menyangkut kualitas visual;
6. profil kompleksitas diuji pada runtime target bila klaim menyangkut performa;
7. bukti, versi, dan hasil regression dapat ditelusuri;
8. QA menyetujui hasil sesuai kriteria proyek.

Satu tes yang gagal tidak boleh disembunyikan oleh rata-rata skor. NOT VERIFIED bukan PASS. Jika ada kriteria yang belum dapat diuji karena engine belum tersedia, klaim yang bergantung pada engine tetap NOT VERIFIED.

---

## 13. Risiko dan tindakan pengendalian

| Risiko | Dampak | Pengendalian |
|---|---|---|
| Referensi dianggap template | Episode monoton dan tidak sesuai cerita | VI-T13/14; audit alasan desain |
| Detail visual mengarang fakta | Misinformasi | Fact/source refs; UNKNOWN; handoff ke Story Intelligence |
| Karakter tampak ditempel | Integrasi 2D–3D lemah | Uji transform, perspektif, lantai, occlusion, dan shadow |
| Kontinuitas rusak | Identitas/ruang berubah tanpa alasan | Continuity Report dan Story Canon refs |
| VI mengambil alih kamera | Konflik antar subsistem | Contract VI-to-Cinematic |
| Aset tidak jelas lisensinya | Risiko hukum/publikasi | License gate; blokir status VALIDATED |
| Optimasi merusak visual | Aksi/karakter tidak terbaca | Profiling dan regression visual |
| Asumsi teknis dianggap fakta | Implementasi salah | Status kandidat/NOT VERIFIED sampai prototipe |
| Dokumen dan implementasi menyimpang | Skill tidak sesuai spesifikasi | Contract tests dan versioned acceptance |

---

## 14. Artefak implementasi dan bukti yang direncanakan

Artefak berikut merupakan target struktur, bukan klaim bahwa file-file ini sudah ada:

- `skills/procedural-code-synthesis-2.5d/SKILL.md` — satu Skill induk dan routing delapan subsistem.
- `skills/procedural-code-synthesis-2.5d/references/visual-intelligence.md` — prosedur operasional VI yang dipakai Skill.
- `tests/fixtures/visual-intelligence/` — input sintetis dan kasus uji VI.
- `tests/expected-results/visual-intelligence/` — keluaran yang diharapkan.
- `tests/evaluation/visual-intelligence/` — evaluator dan hasil.
- `engine/` — validator/schema atau komponen eksekusi setelah desain teknis disetujui.
- `evidence/visual-intelligence/` — laporan dan bukti uji aktual.

Penempatan final dapat disesuaikan saat struktur Skill induk diimplementasikan, tetapi tidak boleh membuat Skill terpisah untuk VI.

---

## 15. Riwayat keputusan dan status

### Keputusan yang dipertahankan
- Satu Skill terpadu dengan delapan subsistem modular.
- VI adalah subsistem 02, bukan Skill mandiri.
- Cerita menentukan desain episode; Story Intelligence memasok beat, sebab-akibat, fakta, aksi, visual anchor, konflik, titik balik, dan hasil; VI menerjemahkannya tanpa mengubah cerita.
- Referensi hanya bahasa visual.
- Karakter 2D/cutout terintegrasi ke lingkungan 3D stylized sebagai pendekatan visual umum.
- Tidak ada karakter, pakaian, lokasi, lingkungan, atau properti yang wajib berulang.
- Cinematic Intelligence memegang keputusan kamera final dan wajib menyediakan Camera Plan yang terukur.
- Kamera proyek wajib terus bergerak dan tidak boleh memiliki still/dead frame, termasuk pada adegan tenang; micro-movement harus kontekstual, halus, dan tidak acak.
- VI menyediakan constraint spasial dan kebutuhan naratif agar gerak kamera kontinu dapat terlaksana; VI tidak mengambil alih keputusan kamera.
- Hasil harus dapat diuji dan dibuktikan; dokumentasi saja tidak cukup.

### Status dokumen setelah revisi
- Spesifikasi operasional VI: **IMPLEMENTED sebagai dokumen**.
- Implementasi VI dalam Skill induk: **PLANNED**.
- Test fixtures dan evaluator: **PLANNED**.
- Eksekusi test suite: **NOT VERIFIED**.
- Integrasi engine dan inspeksi render: **NOT VERIFIED**.

**Pernyataan kejujuran:** Revisi dokumen ini memperjelas kontrak, prosedur, dan kriteria pengujian. Revisi ini tidak dengan sendirinya membuktikan bahwa Skill, validator, renderer, atau integrasi 2D–3D telah berjalan. Pembuktian memerlukan implementasi, eksekusi, hasil aktual, dan bukti yang dapat diperiksa.
