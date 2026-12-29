# STORYPACKAGE — Spesifikasi Inti

**Status:** DISETUJUI SEBAGAI KONTRAK ARSITEKTUR  
**Pemilik:** Story Intelligence  
**Konsumen:** Visual, Cinematic, Animation, Audio, Production, Orchestration, dan Quality Assurance

StoryPackage adalah satu kontrak data handoff pada Fase 2 yang menggabungkan enam modul. Paket ini bukan enam Skill atau subsistem terpisah dan bukan pemilik bukti fakta atau kontinuitas cerita: paket merujuk FactLedger dan StoryCanon beserta versinya. Status `ACCEPTED` berarti siap diserahkan ke Fase 3, bukan berarti aset, audio, animasi, integrasi, atau render telah berhasil dibuat.

## 1. Kontrak induk

```yaml
story_package:
  package_id: string
  version: string
  status: REJECT | HOLD | ACCEPTED | STALE

  story_canon:
    id: string
    version: string

  fact_ledger:
    id: string
    version: string

  production_spec:
    duration_frames: 3600
    frame_rate: 60
    width: 1080
    height: 1920

  retention_architecture: object
  phonetic_cadence_script: object
  asset_manifest: object
  sonic_architecture: object
  master_av_split_sheet: object
  quality_control: object
```

Spesifikasi keluaran: 60 detik, portrait 9:16, 1080×1920, 60 FPS konstan, 3.600 frame, MP4 H.264, audio AAC-LC 48 kHz stereo. Rentang frame memakai `start_frame` inklusif dan `end_frame` eksklusif: `[start_frame, end_frame)`. Rentang keseluruhan adalah 0–3600.

## 2. Enam modul

### 2.1 Retention Architecture & Metadata

Field inti:
- `production_code`, `title`, `category`, `premise`, `hook_type`
- `target_vo_words` (opsional, estimasi saja), `micro_beats`, `loop_bridge`, `narrative_audit`

Tujuh Micro-Beat utama: In-Medias-Res Hook; Visual Anchor & Stakes; False Assumption; Escalation & Compression; Pre-Reveal Silence & Pivot; Mechanistic Payoff; Guillotine Ending / Seamless Loop.

Urutan dan durasi beat bersifat fleksibel mengikuti cerita. Beat dapat digabung, diperpanjang, dipersingkat, atau disesuaikan. Bukan template waktu yang kaku. Setiap beat menjelaskan metode penyampaian—VO, visual, aksi, suara, atau kombinasi. VO tidak wajib pada setiap beat.

Isi handoff naratif minimal: ringkasan dan tujuan, tokoh/relasi, urutan aksi dan sebab-akibat, konflik/konsekuensi/titik balik, tujuan beat, informasi yang diungkap atau ditahan, visual anchor, ketidakpastian, serta batas dramatisasi/kebijakan.

### 2.2 Phonetic & Cadence Script

Field inti:
- `active_script_id`, `script_version`, `language`, `narrator_style`
- `lines`, `vo_segments`, `performance_notes`

Setiap line memuat `line_id`, `text`, `beat_id`, `vo_segment_id`, `emphasis`, `cadence`, `pause_after_frames`, dan `shot_refs`.

Notasi performa yang diizinkan: `[EMPHASIS]`, `[UP-15%]`, `(↓)`, `(→)`, `[BREATH_GAP:2f]`, dan `[SILENCE:12f]`. `BREATH_GAP` adalah jeda napas; bukan camera cut atau audio cut.

Jumlah kata mengikuti durasi VO aktif dan kebutuhan cerita. 135–155 kata hanya guideline awal, bukan target wajib atau syarat penerimaan; `target_vo_words` bila diisi hanyalah estimasi. Satu baris naskah tidak otomatis berarti satu shot. Gaya narasi deadpan staccato menjadi acuan performa, bukan alasan memaksakan kalimat atau tempo yang merusak cerita.

### 2.3 3D & 2D Asset Manifest

Field inti:
- `asset_id`, `asset_name`, `asset_type`, `description`, `story_function`
- `visual_spec`, `spatial_spec`, `interaction_spec`, `required_shots`, `availability_status`

Mencakup karakter 2D, pose, ekspresi, rig, environment 3D, properti, lighting, material, dan motion graphics sesuai kebutuhan cerita. Tidak ada desain karakter, pakaian, lokasi, properti, atau lingkungan yang wajib digunakan ulang pada setiap episode.

Status aset bersama: `PLANNED`, `IN_PROGRESS`, `AVAILABLE`, `VALIDATED`, `BLOCKED`. `AVAILABLE` memerlukan bukti keberadaan; `VALIDATED` memerlukan pemeriksaan kesesuaian, integritas, kompatibilitas, dan lisensi. Rencana aset tidak berarti aset sudah dibuat. Untuk karakter 2D, `castShadow` tidak otomatis menghasilkan bayangan fisik; metode bayangan mengikuti kemampuan engine dan harus diuji.

### 2.4 Sonic Architecture & SFX Cue Sheet

Field inti:
- `audio_id`, `audio_type`, `asset_ref`
- `start_frame`, `end_frame`, `gain_spec`, `automation`
- `sync_target`, `processing_spec`

Bedakan VO, BGM, SFX, ambience, dan total silence. Nilai gain harus menyebut acuannya secara jelas, misalnya dBFS, loudness, atau track gain. Semua cue memakai timebase 60 FPS dan referensi sinkronisasi yang dapat ditelusuri.

Urutan produksi audio-first: hasilkan/rekam VO, periksa kualitasnya, proses jeda napas yang tidak diperlukan tanpa menghapus jeda dramatik, lalu lakukan word-level alignment bila didukung. Simpan referensi hasil alignment dan status validasinya agar timestamp kata dapat dipetakan ke frame. Timestamp otomatis bukan bukti akurasi; bahasa, pelafalan, dan hasil alignment harus diperiksa. SFX dan BGM dirakit mengikuti cue sheet, bukan dengan menggeser VO tanpa memperbarui sinkronisasi.

Preset audio seperti HPF 85 Hz, 24 dB/oct, presence +3.5 dB pada 4.2 kHz, compressor 5:1 dengan attack 5 ms dan release 40 ms, atau BGM 110–125 BPM hanyalah titik awal eksperimen. Bukan nilai universal; wajib diuji terhadap sumber audio dan hasil mix.

### 2.5 Master A/V Split-Sheet

Field inti:
- `segment_id`, `start_frame`, `end_frame`, `beat_refs`, `vo_refs`
- `shot_refs`, `camera_refs`, `blocking_refs`, `asset_refs`
- `animation_refs`, `audio_refs`, `transition_ref`

Semua rentang menggunakan interval `[start_frame, end_frame)`, dengan awal inklusif dan akhir eksklusif. Total timeline harus tepat 3.600 frame. Format tampilan timecode adalah `HH:MM:SS:FF`; frame berada pada rentang 00–59. VO final dan alignment yang tervalidasi menjadi acuan sinkronisasi; bila alignment tidak tersedia atau tidak dapat dipercaya, gunakan metode sinkronisasi alternatif yang dicatat dan diperiksa.

Satu baris naskah dapat melintasi beberapa shot dan satu shot dapat memuat beberapa baris. Split-sheet menyimpan referensi ID, bukan menduplikasi keputusan milik subsistem lain. Cinematic Intelligence memiliki keputusan final kamera: framing, focal length/FOV, posisi, lintasan, durasi, dan transisi. Durasi shot 1,5–2,5 detik hanya guideline; pemotongan tidak boleh dipaksakan jika merusak cerita.

### 2.6 Quality Control & Sign-Off Protocol

Field inti:
- `audit_id`, `audit_type`, `status`, `criteria`, `evidence_refs`
- `issues`, `corrective_actions`, `approved_by`, `approved_at`

Audit minimum pada Modul 6:
1. Zero-Dead-Air.
2. Silhouette Contrast.
3. Loop-Seamlessness — periksa minimal tiga pengulangan.
4. A/V Synchronization.
5. Narrative Integrity.

Status audit: `PASS`, `FAIL`, `BLOCKED`, `WAIVED`. Setiap hasil harus memiliki kriteria dan bukti. Lima audit ini adalah pemeriksaan minimum StoryPackage/handoff, bukan pengganti enam QA gates tingkat proyek atau pemeriksaan teknis final MP4. Animatic yang PASS tidak sama dengan final render yang lulus QA. Perbaikan otomatis hanya boleh dilakukan berdasarkan temuan dan batas yang tercatat; hasil perbaikan wajib diuji ulang.

## 3. Aturan lintas modul dan validasi

1. FactLedger adalah satu-satunya sumber status verifikasi dan bukti fakta. StoryPackage hanya merujuk ID/versinya.
2. StoryCanon adalah pemilik kontinuitas cerita. StoryPackage hanya merujuk ID/versinya.
3. Perubahan versi FactLedger atau StoryCanon yang dirujuk membatalkan status penerimaan StoryPackage dan membuatnya `STALE`. Orchestration/validator harus mendeteksi ketidakcocokan versi dan menandai paket sebelum handoff atau render; ini perilaku sistem yang harus diimplementasikan dan diuji, bukan klaim bahwa mekanisme otomatis sudah tersedia.
4. Semua ID dan referensi silang harus valid; referensi yang hilang atau tidak cocok menyebabkan validasi gagal.
5. Semua timestamp berada dalam rentang 0–3600 dan memakai timebase 60 FPS.
6. Hanya satu script/version yang berstatus aktif.
7. Aset yang belum tersedia atau belum diverifikasi tidak boleh ditandai siap.
8. Keputusan produksi penting harus dapat ditelusuri ke sumber, alasan, dan bukti.
9. Ketidakpastian non-kritis boleh didokumentasikan; ketidakpastian kritis yang memengaruhi fakta inti atau sebab-akibat menyebabkan status `HOLD`.
10. Status `ACCEPTED` menyatakan kesiapan handoff, bukan keberhasilan implementasi, eksekusi, atau render.

Makna status paket:
- `REJECT`: struktur atau isi tidak memenuhi syarat dan perlu diperbaiki.
- `HOLD`: ada informasi/keputusan kritis yang belum terselesaikan.
- `ACCEPTED`: seluruh syarat handoff terpenuhi.
- `STALE`: sumber kanonis yang dirujuk berubah; perlu validasi ulang.

## 4. Kriteria penerimaan

StoryPackage hanya dapat berstatus `ACCEPTED` jika:
- keenam modul tersedia dan lolos validasi struktur;
- spesifikasi produksi dan timebase konsisten;
- arsitektur narasi dan script aktif telah ditetapkan;
- referensi StoryCanon dan FactLedger valid serta versinya cocok;
- kebutuhan aset dan audio tercatat dengan status yang jujur;
- Master A/V Split-Sheet lengkap dan total tepat 3.600 frame;
- keputusan penting dapat ditelusuri;
- audit naratif selesai dan tidak ada masalah kritis yang belum ditangani.

Kelulusan kontrak atau validasi dokumen tidak membuktikan kualitas visual, audio, animasi, integrasi, maupun render final. Klaim tersebut memerlukan eksekusi dan bukti pengujian aktual.

## 5. Batas fase dan handoff

StoryPackage menutup Fase 2. Setelah `ACCEPTED`, Fase 3 dapat memulai produksi audio-first dan code-synthesis dengan mengacu pada enam modul serta kontrak lintas subsistem. StoryPackage tidak menetapkan pilihan engine tertentu. Fase 4 menerima animatic dan hasil render untuk QA; kelulusan audit handoff tidak otomatis meluluskan final video.
