# PETA SISTEM

**Sistem:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Status:** Rancangan arsitektur; integrasi belum diverifikasi.

Dokumen ini menjelaskan komponen, tanggung jawab, dan hubungan antarmodul. Rincian cerita ada di [Story Intelligence](story-intelligence.md), kontrak handoff di [StoryPackage](story-package.md), rincian visual di [Visual Intelligence](visual-intelligence.md), dan status nyata di [Status Proyek](../STATUS-PROYEK.md).

## 1. Empat lapisan

| Lapisan | Fungsi |
|---|---|
| Intelligence | Memahami cerita dan menghasilkan keputusan/spesifikasi produksi |
| Orchestration | Mengatur urutan, dependensi, pertukaran data, status, retry, dan log |
| Execution | Menjalankan kode, aset, TTS/audio, animasi, komposisi, render, dan pemeriksaan |
| Storage & Delivery | Menyimpan Skill, source, schema, aset, metadata, bukti, dan hasil |

**Pemisahan wajib:** satu Custom Agent Skill berisi pengetahuan dan prosedur. Production Engine menjalankan pekerjaan. Orchestration mengoordinasikan keduanya. Skill saja tidak otomatis merender video.

## 2. Satu Skill, delapan subsistem

| ID | Subsistem | Tanggung jawab | Keluaran utama |
|---|---|---|---|
| 01 | Story Intelligence | Riset, fakta, ide, narasi, script, Story Canon | StoryPackage, FactLedger, StoryCanon |
| 02 | Visual Intelligence | Karakter, rig, lingkungan, prop, ruang, cahaya, aset, kontinuitas | VisualPackage |
| 03 | Cinematic Intelligence | Shot, framing, kamera, lintasan, gerak, transisi | Cinematic/Camera Plan |
| 04 | Animation Intelligence | Pose, blocking, rig use, timing, gerak karakter/objek | Animation Manifest |
| 05 | Audio Intelligence | Voice, prosodi, TTS, SFX, ambience, musik, alignment, mix | Audio Package/Timeline |
| 06 | Production Intelligence | Scene Manifest, timeline, sinkronisasi, render/delivery specification | Production Manifest |
| 07 | Orchestration Intelligence | Workflow, handoff, job state, retry, log, versioning | Execution Plan/Run Log |
| 08 | Quality Assurance | Pengujian, inspeksi, enam QA gates, repair dan regression | QA Report/Evidence Index |

Delapan subsistem adalah modul internal dari **satu Skill**, bukan delapan Skill terpisah. Dokumen, schema, test, fixture, dan engine adalah artefak pendukung.

## 3. Empat fase produksi terpadu

Empat fase berikut adalah alur produksi dari ide hingga MP4. Fase bukan subsistem atau Skill baru; setiap fase memakai satu atau lebih dari delapan subsistem di atas.

| Fase | Cakupan | Pemilik utama | Gerbang keluaran |
|---|---|---|---|
| 1. Hulu — Story Intelligence | Pemahaman ide, riset, FactLedger, StoryCanon, retensi, script, validasi cerita | Story Intelligence | Materi cerita terverifikasi dan siap disusun menjadi StoryPackage |
| 2. Jantung — StoryPackage | Enam modul, referensi berversi, validasi ID, timebase 3600 frame, status handoff | Story Intelligence; Orchestration memvalidasi versi dan status | `ACCEPTED` untuk handoff; `HOLD`, `REJECT`, atau `STALE` menghentikan handoff |
| 3. Hilir — Production Execution | Audio-first, word alignment, scene/asset synthesis, kamera, animasi, komposisi, animatic | Audio, Visual, Cinematic, Animation, Production, Orchestration | Artefak dan animatic tersedia untuk pemeriksaan |
| 4. Gerbang akhir — QA & Final Assembly | Pemeriksaan, perbaikan terkontrol, regression, final render, FFmpeg assembly, verifikasi MP4 | Quality Assurance dan Production Intelligence | MP4 hanya dinyatakan lulus setelah pemeriksaan final dan bukti tersedia |

Fase 1 dan 2 tidak menghasilkan render. Status `ACCEPTED` pada Fase 2 hanya menyatakan kesiapan handoff. Fase 3 menghasilkan artefak produksi/pratinjau; Fase 4 memverifikasi hasil akhir. Kegagalan QA mengembalikan pekerjaan ke pemilik subsistem terkait melalui Orchestration, bukan mengubah keputusan domain secara diam-diam.

## 4. Alur kerja dan pemilik data

`Input → StoryPackage → Visual/Cinematic/Animation/Audio Plans → Scene & Production Manifest → Orchestration → Engine Execution → Render → QA → Delivery`

Alur dapat berulang ketika QA menemukan masalah. Revisi harus kembali ke subsistem pemilik keputusan; orkestrasi mencatat perubahan dan mengatur pengujian ulang.

Sumber data utama:
- **FactLedger:** satu-satunya pemilik klaim, sumber, bukti, confidence, dan status verifikasi fakta.
- **StoryCanon:** pemilik kontinuitas naratif—tokoh, peristiwa, lokasi, timeline, dan keputusan cerita; Fact Canon hanya merujuk `claim_id` FactLedger.
- **StoryPackage:** paket handoff berversi yang merujuk ID/versi FactLedger dan StoryCanon; bukan sumber tandingan untuk bukti atau canon.
- **Scene Manifest:** pembagian adegan dan waktu produksi.
- **Asset Registry:** identitas, versi, lokasi, lisensi, dan dependensi aset.
- **Production Manifest:** konfigurasi pekerjaan produksi.
- **QA Report/Evidence Index:** hasil pemeriksaan dan bukti.
- **Status Proyek:** status implementasi tingkat repositori.

Gunakan ID dan versi referensi; jangan membuat salinan yang menjadi sumber kebenaran tandingan.

## 5. Kontrak antarmodul

| Pengirim → penerima | Data/handoff | Batas keputusan |
|---|---|---|
| Story → Visual | StoryPackage, FactLedger/StoryCanon refs, beat, aksi, sebab-akibat | Visual menerjemahkan, tidak mengubah cerita |
| Visual → Cinematic | Geometri, posisi, depth, sightline, occlusion, camera-space constraints | Cinematic menentukan shot dan kamera final |
| Cinematic → Animation/Production | Camera Plan, timing, framing, transisi | Penerima menjaga kesesuaian gerak dan timeline |
| Animation/Audio → Production | Animation Manifest, Audio Package/Timeline | Production menyelaraskan timeline |
| Semua subsistem → Orchestration | Paket berversi, status, blocker, dependensi | Orchestration mengatur proses, tidak mengubah keputusan domain |
| Semua keluaran → QA | Kriteria, hasil, versi, referensi sumber | QA menilai bukti aktual, bukan asumsi |

Kontrak bersama yang perlu dibuat sebelum integrasi: StoryPackage, FactLedger, StoryCanon, SceneManifest, VisualPackage, CinematicManifest, AnimationManifest, AudioPackage, AssetRegistry, ProductionManifest, WorkflowState, TestResult, dan QAReport. Schema mesin belum tersedia.

## 6. Kamera dan timebase

Kamera wajib terus bergerak; tidak boleh ada still/dead frame. Adegan tenang menggunakan micro-movement yang halus dan kontekstual. Cinematic Intelligence memiliki keputusan final. Visual Intelligence memasok ruang dan constraint agar gerak kamera dapat dilakukan. Nilai micro-motion harus diuji, bukan dianggap angka universal.

Target video: 60 detik = 3600 frame pada 60 FPS constant. VO, subtitle, kamera, animasi, transisi, SFX, ambience, dan musik harus memakai satu timebase yang dikelola Production Intelligence.

Format master: 1080×1920, 9:16, MP4 H.264, AAC-LC 48 kHz stereo, Rec.709, `FINAL_60FPS.mp4`. Ini target penerimaan, bukan bukti kemampuan renderer.

## 7. Prinsip visual

Bahasa visual umum: karakter ilustrasi 2D/cutout yang terbaca di lingkungan 3D stylized. Detail desain setiap episode mengikuti cerita. Tidak ada bentuk karakter, pakaian, lokasi, properti, palet, atau lingkungan yang wajib dipakai ulang. Reuse hanya jika sesuai cerita, kontinuitas, lisensi, dan kebutuhan produksi.

## 8. Pembuktian sistem

Pengujian dilakukan pada tiga tingkat:
1. **Modul:** prosedur dan tanggung jawab setiap subsistem diuji.
2. **Integrasi:** kontrak dan pertukaran data antarsubsistem diuji.
3. **End-to-end:** satu input cerita melewati empat fase hingga keluaran produksi yang dapat diperiksa.

Lima audit minimum pada Modul 6 StoryPackage menilai kesiapan dan integritas handoff. Enam QA gates proyek menilai keseluruhan produksi dan delivery; keduanya berbeda cakupan dan tidak saling menggantikan. QA final harus mencakup pemeriksaan teknis file, audio-visual, kebijakan, lisensi, dan bukti sesuai kriteria proyek.

Uji teks tidak membuktikan kualitas render. Uji schema tidak membuktikan integrasi. Animatic yang lulus tidak membuktikan final render lulus QA.

Sistem baru dapat dinyatakan siap produksi jika Skill, engine, integrasi, hasil render, enam QA gates proyek, lisensi, keamanan, biaya, dan bukti telah diperiksa. Status aktual dicatat di [Status Proyek](../STATUS-PROYEK.md).
