# STATUS PROYEK

**Proyek:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Branch acuan:** main  
**Status keseluruhan:** FOUNDATION / PLANNING  
**Pembaruan:** 2026-12-29

## Makna status

| Status | Makna | Bukti minimum |
|---|---|---|
| PLANNED | Baru direncanakan | Tujuan dan rencana tertulis |
| IMPLEMENTED | Artefak/instruksi/kode sudah dibuat | File atau perubahan dapat diperiksa |
| EXECUTED | Implementasi sudah dijalankan | Catatan eksekusi dan input yang digunakan |
| VERIFIED | Hasil eksekusi memenuhi kriteria | Hasil aktual, kriteria, bukti, dan pemeriksaan |
| BLOCKED | Terhenti oleh kendala | Penyebab, dampak, dan kebutuhan untuk membuka blokir |

Status NOT VERIFIED digunakan pada hasil atau pemeriksaan yang belum memiliki bukti memadai. NOT VERIFIED tidak sama dengan PASS.

## Kondisi awal yang telah diaudit

Audit baca-saja pada branch main menemukan:

- `.gitignore`: templat Node.js; dipertahankan.
- `docs/arsitektur/visual-intelligence.md`: spesifikasi desain awal; dipertahankan sebagai sumber materi Visual Intelligence, belum menjadi Skill operasional.
- Belum ditemukan `README.md`, Skill utama, test suite, engine, atau evidence pada snapshot audit sebelum fondasi ini dibuat.

## Register komponen

| Komponen | Status | Catatan |
|---|---|---|
| Fondasi repositori | IMPLEMENTED | README, peta sistem, register status, dan direktori dasar dibuat bertahap |
| Custom Agent Skill utama | PLANNED | Belum ada SKILL.md operasional |
| 01 Story Intelligence | PLANNED | Sembilan kapabilitas telah disepakati pada tahap desain |
| 02 Visual Intelligence | PLANNED | Spesifikasi desain ada; belum diimplementasikan/dijalankan |
| 03 Cinematic Intelligence | PLANNED | Harus memuat protokol continuous camera movement |
| 04 Animation Intelligence | PLANNED | Belum diimplementasikan |
| 05 Audio Intelligence | PLANNED | Belum diimplementasikan |
| 06 Production Intelligence | PLANNED | Belum diimplementasikan |
| 07 Orchestration Intelligence | PLANNED | Belum diimplementasikan |
| 08 Quality Assurance | PLANNED | Enam QA gates telah ditetapkan pada blueprint; belum diimplementasikan |
| Kontrak data bersama | PLANNED | Belum ditetapkan sebagai schema tervalidasi |
| Test suite Skill | PLANNED | Belum ada eksekusi atau hasil uji |
| Production Engine | PLANNED | Belum ada engine produksi yang terbukti |
| Rendering target 60 detik | NOT VERIFIED | Belum ada render yang diuji |
| CI/otomasi | PLANNED | Tidak diasumsikan sebagai renderer utama |

## Persyaratan proyek yang mengikat

### Output

Target video: 60,000 detik; portrait 9:16; 1080×1920; 60 FPS constant/3600 frame; MP4 H.264; AAC-LC 48 kHz stereo; Rec.709; nama file utama `FINAL_60FPS.mp4`.

Berkas pendukung yang ditargetkan: `CAPTIONS.srt`, master VO, stem SFX/AMB/BGM, thumbnail, metadata publikasi, laporan QA, source, metadata aset, dan production manifest.

### Kamera

Kamera tidak boleh berhenti sepenuhnya dan tidak boleh menghasilkan still/dead frame. Pergerakan berkesinambungan dapat berupa lintasan utama atau micro-movement yang sesuai konteks. Gerak kamera harus termotivasi secara dramaturgis, memiliki spesifikasi posisi/framing/lintasan/timing/transisi/kontinuitas, dan tidak mengorbankan keterbacaan. Nilai micro-motion adalah titik awal untuk diuji, bukan angka universal. Keputusan kamera final berada pada Cinematic Intelligence; Visual Intelligence memasok kebutuhan spasial dan batas ruang.

### Bahasa visual

Karakter 2D/cutout berada di lingkungan 3D stylized. Cerita menentukan desain setiap episode. Tidak ada karakter, pakaian, lokasi, properti, palet, komposisi, atau lingkungan yang wajib diulang. Referensi visual hanya menjadi acuan bahasa visual, bukan template konten.

### Storytelling dan fakta

Audiens utama Indonesia, sekunder global. Cerita harus melalui riset dan Fact Ledger; bedakan VERIFIED FACT, REPORTED CLAIM, INTERPRETATION, DRAMATIZATION, dan UNKNOWN. Jangan menyajikan dialog/pikiran rekaan sebagai fakta. Naskah mengikuti struktur retensi blueprint dan diverifikasi terhadap durasi VO aktual.

### QA

Enam gerbang: Storytelling Intelligence; Script & Prosody; Audio; Visual & Layout; Master & Rendering; Policy & Publishing. Status PASS/FAIL/NOT VERIFIED. Kegagalan kritis tidak boleh dilewati.

## Aturan pembaruan register

Setiap perubahan status wajib mencatat:
- tanggal;
- komponen dan versi/commit;
- status sebelumnya dan status baru;
- perubahan atau pengujian yang dilakukan;
- input dan lingkungan uji;
- hasil aktual dibandingkan kriteria;
- bukti yang dapat diperiksa;
- kegagalan, batasan, dan tindak lanjut.

Jangan mengubah status menjadi VERIFIED hanya karena dokumen selesai ditulis atau kode berhasil disimpan.
