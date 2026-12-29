# SUBSISTEM 02 — VISUAL INTELLIGENCE

**Skill induk:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Jenis:** Spesifikasi modul dalam satu Custom Agent Skill terpadu  
**Status dokumen:** IMPLEMENTED sebagai spesifikasi  
**Status implementasi:** PLANNED  
**Status pengujian:** NOT VERIFIED

Visual Intelligence (VI) menerjemahkan Story Package dan Story Canon menjadi rancangan visual yang dapat digunakan subsistem produksi. VI bukan Skill terpisah. Cerita adalah sumber keputusan untuk isi setiap episode; referensi visual hanya menetapkan bahasa visual umum.

## 1. Tujuan dan batas tanggung jawab

VI menghasilkan desain karakter, spesifikasi rig, lingkungan, properti, ruang, cahaya/material, kebutuhan aset, kontinuitas, dan Visual Package untuk Fase 3 (Hilir). VI juga menyusun spesifikasi procedural scene-building yang dapat diterjemahkan menjadi kode oleh Production Engine.

VI tidak mengubah fakta, urutan, sebab-akibat, atau Story Canon; tidak mengarang detail yang tidak didukung cerita; tidak menetapkan shot/lintasan kamera final; tidak menyatakan aset tersedia tanpa bukti; dan tidak mengklaim kualitas/performa tanpa pengujian aktual.

Story Intelligence memiliki kebenaran cerita. Cinematic Intelligence memiliki keputusan kamera final. Orchestration mengatur handoff. Execution Layer membuat/menjalankan aset dan kode. QA memeriksa hasil aktual.

## 2. Aturan visual

**Cerita menentukan desain setiap episode.** Tokoh, proporsi, pakaian, aksesori, ekspresi, properti, lokasi, arsitektur, palet, pencahayaan, komposisi, dan atmosfer diturunkan dari cerita. Tidak ada bentuk karakter, pakaian, lokasi, properti, atau lingkungan yang wajib digunakan ulang.

Bahasa visual umum proyek adalah karakter ilustrasi 2D/cutout yang ekspresif dan terbaca di lingkungan 3D stylized yang memiliki perspektif dan kedalaman. Referensi pengguna bukan template karakter atau adegan untuk disalin.

Prioritas keputusan: akurasi Story Canon → kejelasan aksi/informasi → kebutuhan tokoh dan adegan → konteks lokasi/periode/objek → bahasa visual umum → keterbacaan dan kelayakan teknis → variasi estetika.

Detail yang tidak diketahui harus ditandai UNKNOWN atau NEEDS CLARIFICATION. Interpretasi visual dan dramatisasi harus diberi label, bukan disajikan sebagai fakta.

## 3. Input dan output

**Input minimum:** Story Package dan versinya; Story Canon; beat/Scene Manifest bila tersedia; batas format produksi; Asset Registry; serta profil runtime jika telah diukur.

**Output:** Visual Package berversi yang berisi Story-to-Visual Mapping per beat/scene, Visual Brief, Character Manifest dan Rig Specification, Environment Manifest dan Prop Manifest, Spatial Layout, Lighting & Material Manifest, Asset Requirements, Visual Continuity Rules, Complexity Profile, Cinematic Handoff, serta Validation Report.

Paket visual tidak berarti aset telah dibuat. Status aset harus dinyatakan: PLANNED, IN_PROGRESS, AVAILABLE, VALIDATED, atau BLOCKED. AVAILABLE memerlukan bukti keberadaan; VALIDATED memerlukan pemeriksaan kesesuaian, integritas, kompatibilitas, dan lisensi.

## 4. Prosedur operasional

1. **Intake:** periksa ID/versi Story Package, canon, scene, format, referensi, dan kelengkapan data.
2. **Story mapping:** pahami cerita utuh; petakan beat, fakta/aksi, sebab-akibat, tujuan naratif, visual anchor, informasi yang ditahan/diungkap, dan ketidakpastian.
3. **Character & rig:** rancang identitas, siluet, proporsi, wajah, pakaian, aksesori, ekspresi, bagian rig, pivot, dan batas gerak sesuai kebutuhan aksi.
4. **Environment & props:** turunkan lokasi, periode, arsitektur, ruang, objek, material, cuaca, dan atmosfer dari cerita.
5. **Spatial & lighting:** tetapkan koordinat/satuan, posisi, skala, depth, sightline, occlusion, ruang gerak, cahaya, dan material.
6. **Procedural scene specification:** tetapkan struktur scene, geometri, material, posisi/transform, billboard atau image plane karakter 2D bila sesuai, kebutuhan shadow/cast shadow, ekspresi/stepped keyframe, dan relasi objek. Spesifikasi ini menjadi input code-synthesis; VI tidak mengklaim kode telah dieksekusi atau scene telah dirender.
7. **Assets & continuity:** catat ID, sumber, lokasi file, versi, lisensi, dependensi, status; periksa kontinuitas antaradegan dan episode.
8. **Complexity & validation:** optimasi hanya berdasarkan profiling runtime; validasi referensi, field, alasan desain, ketidakpastian, dan konflik sebelum menerbitkan Visual Package.

Setiap keputusan penting harus dapat ditelusuri ke Story Package/Canon, scene, alasan, status ketidakpastian, dan referensi aset.

## 5. Sebelas kapabilitas internal

| ID | Kapabilitas | Fungsi |
|---|---|---|
| VI-01 | Visual Requirement Analysis | Menurunkan kebutuhan visual dari cerita |
| VI-02 | Character Design Intelligence | Merancang karakter adaptif |
| VI-03 | Character Rigging Specification | Menentukan struktur rig dan kontrol |
| VI-04 | Environment Design Intelligence | Merancang lingkungan sesuai konteks |
| VI-05 | Procedural Asset Intelligence | Menentukan kebutuhan/strategi aset |
| VI-06 | Visual Style Management | Menjaga bahasa visual tanpa menyeragamkan konten |
| VI-07 | Spatial Composition | Menetapkan ruang, skala, depth, occlusion |
| VI-08 | Lighting & Material Intelligence | Menentukan cahaya/material dan keterbacaan |
| VI-09 | Asset Registry & Dependency | Melacak aset, lisensi, versi, dependensi |
| VI-10 | Visual Continuity Validation | Memeriksa kontinuitas visual |
| VI-11 | Adaptive Visual Complexity Control | Mengoptimalkan berdasarkan pengukuran runtime |

Kapabilitas tersebut adalah modul internal subsistem VI, bukan Skill tambahan.

## 6. Kontrak dengan Cinematic Intelligence

**Kamera wajib terus bergerak dan tidak boleh benar-benar berhenti. Tidak boleh ada still/dead frame**, termasuk saat dialog, jeda, dan adegan tenang. Adegan tenang tetap memiliki micro-movement yang halus, terukur, dan kontekstual. Gerak tidak boleh acak atau merusak keterbacaan.

Cinematic Intelligence memiliki keputusan final untuk shot, framing, focal length/FOV, posisi, lintasan, durasi, speed profile, akselerasi, micro-movement, transisi, dan kontinuitas kamera. Setiap shot harus memiliki tujuan naratif dan Camera Plan yang dapat ditelusuri.

VI memasok koordinat/transform, geometri, posisi karakter/objek, depth, sightline, occlusion, interaction zones, ruang kamera, visual anchor, dan area yang harus tetap terbaca. VI tidak menetapkan lintasan final, tetapi wajib menandai layout yang menghalangi kamera bergerak kontinu. Ritme pergantian shot 1,5–2,5 detik dapat dipakai sebagai guideline storyboard, bukan aturan pemotongan otomatis; Cinematic Intelligence menyesuaikannya dengan tujuan shot dan keterbacaan.

Nilai micro-motion seperti ±4 px atau ±0,4° dengan siklus sekitar dua detik hanya titik awal eksperimen, bukan angka universal. Parallax mengikuti geometri, kedalaman, proyeksi, dan lintasan kamera; tidak ada rasio tetap untuk semua adegan.

## 7. Kasus uji dan penerimaan

Semua kasus berikut masih PLANNED; belum ada fixtures, evaluator, atau hasil eksekusi yang membuktikannya.

| ID | Kasus uji | Kriteria penerimaan |
|---|---|---|
| VI-T01 | Satu karakter dalam satu adegan | Desain memiliki alasan dan story reference |
| VI-T02 | Dua tokoh dengan peran berbeda | Keduanya mudah dibedakan sesuai cerita |
| VI-T03 | Dua cerita dengan lokasi/periode berbeda | Lingkungan mengikuti konteks masing-masing |
| VI-T04 | Karakter di ruang 3D | Skala, transform, orientasi, dan kontak valid |
| VI-T05 | Layout dengan occluder dan depth | Aksi utama tetap terlihat |
| VI-T06 | Adegan siang dan malam | Mood berubah, aksi tetap terbaca |
| VI-T07 | Karakter pada adegan berurutan | Perubahan penampilan tercatat |
| VI-T08 | Lokasi yang sama di beberapa adegan | Geometri/prop penting konsisten |
| VI-T09 | Aset tanpa bukti lisensi | Tidak boleh berstatus VALIDATED |
| VI-T10 | Runtime belum diprofiling | Tidak mengarang budget performa |
| VI-T11 | Story Canon berubah | Konflik terdeteksi; VI tidak mengubah canon sendiri |
| VI-T12 | Visual Package kehilangan field wajib | Validasi menolak dan menunjukkan field gagal |
| VI-T13 | Referensi memuat detail tak relevan | Detail tersebut tidak disalin sebagai template |
| VI-T14 | Dua cerita dengan kebutuhan visual berbeda | Masing-masing menghasilkan desain yang sesuai |
| VI-T15 | Cerita tanpa kebutuhan aksesori | Aksesori tidak ditambahkan tanpa alasan |
| VI-T16 | Aksi/emosi terdefinisi | Pose mendukung aksi tanpa mengarang keadaan batin |
| VI-T17 | Tracking dan dialog tenang | Handoff spasial mendukung gerak kontinu |
| VI-T18 | Dua episode berlatar berbeda | Tidak memaksakan lokasi yang sama |
| VI-T19 | Dua adegan dengan transisi | Handoff mendukung kontinuitas kamera tanpa dead frame |
| VI-T20 | Aset lama cocok dan berlisensi | Reuse memiliki alasan dan riwayat |
| VI-T21 | Detail lokasi tidak diketahui | UNKNOWN/NEEDS CLARIFICATION, tanpa mengarang |
| VI-T22 | Riwayat desain episode | Pengulangan terdeteksi tanpa memaksa variasi yang salah |

Setiap hasil tes wajib mencatat test ID/versi, Skill commit, fixture, runtime, langkah, expected result, actual result, PASS/FAIL/NOT VERIFIED, dan evidence reference.

Uji teks membuktikan kepatuhan prosedur, bukan kualitas render. Uji schema membuktikan struktur, bukan integrasi. Kualitas visual memerlukan gambar/render aktual. Integrasi memerlukan uji lintas subsistem.

## 8. Status dan bukti

Spesifikasi modul ini telah ditulis. Implementasi VI dalam Skill induk, schema tervalidasi, fixtures, evaluator, integrasi, code-synthesis runtime, dan eksekusi belum dilakukan. Blender Python dan Three.js/WebGL dapat dievaluasi sebagai kandidat implementasi, tetapi belum dipilih atau dibuktikan kompatibilitasnya. Karena itu status implementasi tetap PLANNED dan pengujian NOT VERIFIED.

VI hanya dapat dinyatakan VERIFIED setelah kasus wajib lulus, kontrak dan integrasi diperiksa, hasil visual aktual diperiksa untuk klaim visual, dan seluruh bukti/versi dapat ditelusuri. Dokumen ini sendiri bukan bukti bahwa sistem visual telah berjalan.
