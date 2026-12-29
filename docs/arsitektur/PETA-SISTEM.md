# PETA SISTEM

**Nama sistem:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Status:** Peta arsitektur awal; belum menjadi implementasi teknis.

## 1. Model empat lapisan

### Intelligence Layer
Memahami masukan dan membentuk keputusan produksi: riset, ide, fakta, cerita, storyboard, kebutuhan visual, arahan sinematik, spesifikasi animasi/audio, dan evaluasi.

### Orchestration Layer
Mengatur workflow lintas subsistem: urutan tahap, dependensi, kontrak data, status job, validasi, retry terbatas, logging, penanganan kegagalan, dan pelacakan versi.

### Execution Layer
Menjalankan pekerjaan nyata: sintesis kode, pembuatan aset, TTS, pemrosesan audio, alignment, animasi, komposisi, rendering, pemeriksaan file, dan automated tests.

### Storage & Delivery Layer
Menyimpan Skill, source, konfigurasi, schema, metadata, aset, lisensi, manifest, logs, bukti QA, dan output final.

**Pemisahan wajib:** Custom Agent Skill menyediakan pengetahuan/prosedur; Production Engine melakukan eksekusi; Orchestration mengoordinasikan keduanya. Skill tanpa engine tidak otomatis menghasilkan render. Engine tanpa orchestration bukan pipeline terintegrasi.

## 2. Delapan subsistem dalam satu Skill

| ID | Subsistem | Tanggung jawab utama | Keluaran kontraktual |
|---|---|---|---|
| 01 | Story Intelligence | Memahami input, riset, Fact Ledger, seleksi ide, arsitektur cerita, retensi, script, validasi, Story Canon | Story Package, Fact Ledger, Script, Story Canon |
| 02 | Visual Intelligence | Menerjemahkan cerita menjadi desain karakter, rig, lingkungan, prop, ruang, cahaya, aset, kontinuitas, kompleksitas | Visual Package, Character/Environment/Prop Manifest, Asset Requirements |
| 03 | Cinematic Intelligence | Shot design, framing, kamera, lintasan, timing, gerak, transisi, kontinuitas sinematik | Cinematic/Camera Manifest |
| 04 | Animation Intelligence | Rig usage, blocking, pose, ekspresi, timing, gerak karakter/objek, interaksi, lip sync | Animation Manifest |
| 05 | Audio Intelligence | AI Voice, prosodi, TTS, pemrosesan audio, SFX, ambience, musik, alignment, mix | Audio Package, Voice/Audio Timeline |
| 06 | Production Intelligence | Storyboard/Scene Manifest, timeline, sinkronisasi frame, komposisi, render specification, delivery package | Production Manifest, Render Specification |
| 07 | Orchestration Intelligence | Workflow, dependency graph, data handoff, job state, retries, logs, failure routing, versioning | Workflow State, Execution Plan, Run Log |
| 08 | Quality Assurance | Validasi enam gerbang, pengujian, inspeksi, repair loop, regression, kelulusan | QA Report, Evidence Index, Release Readiness |

Setiap subsistem harus memiliki: tujuan, trigger, prasyarat, input schema, prosedur, output schema, aturan kegagalan, handoff, batas kewenangan, test cases, acceptance criteria, dan contoh valid/invalid.

## 3. Kontrak antar subsistem

Alur logis utama:

`Input → Story Package → Visual Package + Cinematic Plan + Animation Plan + Audio Package → Scene/Production Manifest → Orchestration → Code/Engine Execution → Render → QA → Delivery`

Alur ini bukan berarti semua subsistem berjalan linear satu kali. Orchestration dapat meminta revisi pada subsistem pemilik keputusan, tetapi perubahan harus terlacak dan tervalidasi.

### Sumber kebenaran

- Story Canon menjadi sumber kebenaran untuk fakta cerita, tokoh, peristiwa, lokasi, timeline, dan kontinuitas naratif.
- Scene Manifest menjadi sumber kebenaran untuk pembagian adegan dan timeline produksi.
- Asset Registry menjadi sumber kebenaran status, versi, lokasi, lisensi, dan dependensi aset.
- Production Manifest menjadi sumber kebenaran konfigurasi satu pekerjaan produksi.
- QA Report dan Evidence Index menjadi sumber kebenaran status pemeriksaan dan bukti.
- Status Proyek menjadi register status implementasi tingkat repositori.

Data tidak boleh disalin menjadi sumber kebenaran paralel. Referensi ke ID/versi sumber harus dipertahankan.

## 4. Kontrak inti yang harus dirancang

Schema berikut masih PLANNED dan perlu ditetapkan sebelum implementasi subsistem yang saling bergantung:

1. `StoryPackage` dan `FactLedger`
2. `StoryCanon` dan `CanonChangeRecord`
3. `SceneManifest`
4. `VisualPackage`, `CharacterManifest`, `EnvironmentManifest`, `PropManifest`
5. `CinematicManifest` dan `CameraPath`
6. `AnimationManifest`
7. `AudioPackage` dan `AudioTimeline`
8. `AssetRegistry`
9. `ProductionManifest` dan `RenderSpecification`
10. `WorkflowState`, `ExecutionLog`
11. `TestCase`, `TestResult`, `QAReport`, `EvidenceRecord`

Setiap schema perlu versi, field wajib/opsional, tipe data, satuan, aturan waktu/frame, referential integrity, nilai enumerasi, dan validasi.

## 5. Aturan timeline dan render

Semua subsistem produksi harus memakai satu timebase. Target 60 FPS berarti satu frame berdurasi 1/60 detik dan durasi 60 detik berarti 3600 frame. VO, subtitle, kamera, animasi, transisi, SFX, ambience, dan musik harus sinkron terhadap timeline tersebut.

Target master:
- 60,000 detik;
- portrait 9:16, 1080×1920;
- 60 FPS constant, 3600 frame;
- MP4 H.264;
- AAC-LC 48 kHz stereo;
- Rec.709;
- nama file `FINAL_60FPS.mp4`.

Target loudness audio awal: -14 sampai -13 LUFS integrated, maksimum -1 dBTP; wajib diuji terhadap hasil master dan kebutuhan platform. Bitrate video 12–16 Mbps adalah sasaran awal yang perlu dievaluasi, bukan syarat universal yang mengalahkan kualitas atau batas teknis.

## 6. Sistem kamera yang wajib

Kamera adalah bagian aktif storytelling. **Tidak boleh ada still/dead frame; kamera tidak boleh benar-benar berhenti.** Ketika framing tampak relatif tenang, gunakan micro-movement berkelanjutan yang halus dan sesuai konteks. Nilai awal seperti sekitar ±4 px atau ±0,4° dengan siklus sekitar dua detik adalah hipotesis awal untuk pengujian, bukan konstanta global.

Cinematic Intelligence harus menetapkan per shot:
- tujuan dramaturgis;
- jenis shot, framing, sudut/FOV atau focal length;
- posisi dan orientasi kamera;
- lintasan, arah, kecepatan, easing, timing;
- hubungan dengan blocking dan geometri;
- transisi serta kontinuitas antarscene;
- batas gerak untuk menjaga keterbacaan.

Teknik yang dapat dipilih bila relevan: dolly, crane, tracking, orbit, pan, tilt, FPV dive, crash zoom, dolly zoom, Dutch angle, push-in, pull-out, rack focus. Teknik bukan efek wajib. Micro-handheld dan parallax harus kontekstual; foreground umumnya bergerak relatif lebih cepat daripada bidang yang lebih jauh karena proyeksi dan kedalaman, bukan karena angka tetap.

Visual Intelligence memasok ruang, posisi, garis pandang, depth, occlusion, dan batas spasial. Cinematic Intelligence memiliki kewenangan atas keputusan kamera final.

## 7. Prinsip visual adaptif

Bahasa visual dasar: karakter ilustrasi 2D/cutout yang ekspresif dan terbaca, dipadukan dengan lingkungan 3D stylized yang memiliki perspektif dan kedalaman.

Setiap cerita menentukan desain karakter, proporsi, pakaian, aksesori, ekspresi, properti, lokasi, arsitektur, palet, pencahayaan, komposisi, serta atmosfernya. Tidak ada aset atau lingkungan yang wajib dipakai ulang. Penggunaan ulang hanya jika sesuai cerita, kontinuitas, dan lisensi.

## 8. Storytelling, fakta, dan struktur narasi

Audiens utama Indonesia, sekunder global. Kategori cerita yang menjadi ruang eksplorasi: Audacious Con & Heist (tanpa panduan operasional kriminal), Absurd History & Butterfly Effect, Legal Loopholes & Malicious Compliance, Unbelievable Survival & Split-Second Luck, Dark Irony & Darwinian Karma, Corporate Blunders & Billion-Dollar Mistakes.

Riset harus menghasilkan Fact Ledger dengan claim ID, klaim, sumber, jenis sumber, bukti, confidence, status verifikasi, dan catatan. Kategori klaim: VERIFIED FACT, REPORTED CLAIM, INTERPRETATION, DRAMATIZATION, UNKNOWN.

Struktur narasi acuan:
- 00:00–00:03.5 Hook
- 00:03.5–00:14 Context
- 00:14–00:28 Escalation
- 00:28–00:40 Micro-twist
- 00:40–00:54 Climax/Reversal
- 00:54–01:00 Loop Bridge

135–155 kata hanya pedoman awal; durasi VO aktual, jeda, prosodi, dan intelligibility menjadi dasar sinkronisasi final. Enam audit narasi: Hook Strength, Clarity, Curiosity & Suspense, Twist Integrity, Emotional Impact, Ending & Replay Value.

## 9. QA gates

Enam gerbang wajib:
1. Storytelling Intelligence
2. Script & Prosody
3. Audio
4. Visual & Layout
5. Master & Rendering
6. Policy & Publishing

Setiap gerbang memiliki PASS, FAIL, atau NOT VERIFIED, kriteria eksplisit, hasil aktual, bukti, dan catatan. NOT VERIFIED tidak boleh diperlakukan sebagai PASS. Perbaikan harus memiliki root cause, perubahan terkendali, regression test, dan jejak versi. Kegagalan kritis tidak boleh dilewati.

## 10. Feasibility dan teknologi

Teknologi kandidat belum final. Three.js, Remotion, FFmpeg, TTS provider, forced alignment/WhisperX, cloud runtime, dan GitHub Actions harus melalui evaluasi serta PoC. Jangan mengasumsikan kombinasi teknologi kompatibel atau perangkat Android mampu menjalankan render berat. GitHub Actions untuk pemeriksaan/CI ringan bila cocok, bukan otomatis renderer utama. Uji biaya, quota, durasi job, storage, billing, lisensi, dan batas runtime sebelum mengadopsi layanan.

Prioritas free-first. Tidak ada tindakan berbayar, izin eksternal, atau publikasi tanpa persetujuan eksplisit.

## 11. Roadmap implementasi

0. Feasibility & Blueprint
1. GitHub Foundation
2. Custom Agent Skill
3. Storytelling Engine
4. Voice Engine
5. Animation Engine
6. Composition & Rendering
7. QA
8. Production Automation
9. Continuous Improvement

Setiap fase memerlukan tujuan, prasyarat, langkah konkret, file, dependensi, expected result, test, acceptance criteria, risiko, recovery, evidence, dan exit status.

## 12. Kriteria sistem siap produksi

Sistem tidak dinyatakan siap produksi sampai Skill telah dijalankan dan lulus pengujian lintas subsistem; engine benar-benar menjalankan pekerjaan; hasil render memenuhi spesifikasi; enam QA gates memiliki bukti PASS; dependensi, lisensi, keamanan, biaya, dan recovery telah diperiksa; serta seluruh status dan versi dapat ditelusuri.
