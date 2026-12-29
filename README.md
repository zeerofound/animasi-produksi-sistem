# PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT

Repositori ini mengembangkan sistem produksi animasi 2.5D berbantuan AI yang bertahap, dapat dijalankan, diuji, diperbaiki, dan diverifikasi. Repositori bukan sekadar kumpulan prompt atau dokumen arsitektur.

## Tujuan

Membangun alur dari pemahaman cerita sampai keluaran video vertikal berdurasi tepat 60 detik, dengan kualitas dan status yang dapat diperiksa. Implementasi dilakukan bertahap berdasarkan kelayakan teknis, bukti pengujian, biaya, lisensi, dan kemampuan perangkat/runtime.

## Prinsip utama

1. Cerita menentukan isi setiap episode: tokoh, desain karakter, pakaian, aksesori, ekspresi, properti, lokasi, lingkungan, suasana, pencahayaan, komposisi, dan kebutuhan sinematik.
2. Referensi visual pengguna hanya menetapkan bahasa visual umum: karakter ilustrasi 2D/cutout yang terintegrasi ke lingkungan 3D stylized. Referensi bukan template konten yang wajib diulang.
3. Kamera merupakan bagian aktif storytelling dan harus memiliki gerak berkesinambungan; tidak boleh ada still/dead frame. Gerak harus termotivasi oleh cerita, terukur, dan tidak mengganggu keterbacaan.
4. Custom Agent Skill berisi instruksi dan prosedur. Production Engine menjalankan pekerjaan nyata. Orchestration mengoordinasikan proses. Ketiganya tidak boleh dianggap sebagai hal yang sama.
5. Setiap subsistem memiliki kontrak masukan/keluaran, prosedur, batas kewenangan, kasus uji, kriteria penerimaan, dan bukti.
6. PLANNED, IMPLEMENTED, EXECUTED, dan VERIFIED adalah status berbeda. Tidak ada klaim lulus tanpa hasil dan bukti.
7. Tidak ada perubahan penting, tindakan eksternal, biaya, atau publikasi tanpa persetujuan eksplisit pemilik proyek.

## Arsitektur

Sistem dibagi menjadi empat lapisan:

- **Intelligence Layer:** memahami input, riset, storytelling, perencanaan visual/sinematik, spesifikasi produksi, evaluasi.
- **Orchestration Layer:** mengatur urutan, dependensi, pertukaran data, status job, retry, log, dan penanganan kegagalan.
- **Execution Layer:** menjalankan sintesis kode, pembuatan aset, TTS/audio, animasi, komposisi, rendering, dan pemeriksaan otomatis.
- **Storage & Delivery Layer:** menyimpan source, Skill, dokumen, konfigurasi, metadata, aset, hasil uji, dan output.

Satu Custom Agent Skill utama menggunakan delapan subsistem modular:

1. Story Intelligence
2. Visual Intelligence
3. Cinematic Intelligence
4. Animation Intelligence
5. Audio Intelligence
6. Production Intelligence
7. Orchestration Intelligence
8. Quality Assurance

## Spesifikasi target video

- Durasi: tepat 60,000 detik.
- Orientasi: portrait 9:16.
- Resolusi: 1080 × 1920.
- Frame rate: 60 FPS constant, 3600 frame.
- Kontainer/codec: MP4 / H.264.
- Audio: AAC-LC, 48 kHz, stereo.
- Warna: Rec.709.
- Nama file utama: `FINAL_60FPS.mp4`.

Spesifikasi tersebut adalah target penerimaan, bukan klaim bahwa renderer sudah tersedia atau mampu memenuhinya.

## Struktur repositori

- `skills/`: Custom Agent Skill dan referensi operasional.
- `tests/`: kasus uji, fixture, hasil yang diharapkan, evaluasi.
- `engine/`: perangkat lunak eksekusi nyata; diisi setelah desain dan PoC membuktikan kelayakan.
- `docs/`: arsitektur, peta sistem, keputusan, panduan, dan status.
- `evidence/`: bukti eksekusi, laporan, hasil inspeksi, dan verifikasi.
- `.github/`: otomasi repositori/CI setelah kebutuhan dan batasannya ditetapkan.

## Status saat ini

Repositori masih pada fondasi awal. Visual Intelligence tersedia sebagai spesifikasi desain awal di `docs/arsitektur/visual-intelligence.md`; dokumen tersebut belum merupakan implementasi Skill dan belum diuji. Lihat [Status Proyek](docs/STATUS-PROYEK.md) dan [Peta Sistem](docs/arsitektur/PETA-SISTEM.md).

## Cara kerja dan tata kelola

- Kerjakan satu tahap utama pada satu waktu.
- Sebelum mutasi repositori, jelaskan cakupan dan minta persetujuan.
- Jangan meminta atau menyimpan credential rahasia di source.
- Utamakan opsi gratis; biaya dan layanan eksternal harus dievaluasi dan disetujui.
- Jangan mengklaim fitur, aset, integrasi, atau hasil render tersedia tanpa pemeriksaan.
- Gunakan kasus sintetis untuk validasi Skill sebelum cerita produksi.
- Tidak ada publikasi YouTube tanpa persetujuan eksplisit.

## Lisensi

Belum ditetapkan. Jangan menganggap source atau aset pihak ketiga otomatis boleh digunakan secara komersial.
