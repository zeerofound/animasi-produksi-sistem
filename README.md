# PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT

Proyek ini membangun satu sistem produksi animasi 2.5D berbantuan AI. Sistem dirancang agar dapat dijalankan, diuji, diperbaiki, dan dibuktikan secara bertahap—bukan hanya menjadi kumpulan prompt atau dokumen.

## Tujuan

Mengubah cerita menjadi produksi animasi 2.5D dan master video vertikal berdurasi tepat 60 detik, dengan proses, hasil, dan status yang dapat diperiksa.

## Prinsip proyek

1. Cerita menentukan isi setiap episode: tokoh, karakter, pakaian, properti, lokasi, lingkungan, suasana, dan kebutuhan visual.
2. Referensi pengguna menetapkan bahasa visual umum—karakter ilustrasi 2D/cutout di lingkungan 3D stylized—bukan template konten yang harus disalin.
3. Kamera selalu bergerak, termasuk micro-movement pada adegan tenang. Tidak boleh ada still/dead frame; gerak harus termotivasi cerita dan menjaga keterbacaan.
4. Hanya ada **satu Custom Agent Skill terpadu** dengan delapan subsistem modular.
5. Skill memberi instruksi; engine menjalankan pekerjaan; orkestrasi menghubungkan proses. Ketiganya bukan hal yang sama.
6. Dokumen, implementasi, eksekusi, dan verifikasi adalah tingkat bukti yang berbeda.
7. Perubahan penting, koneksi eksternal, biaya, dan publikasi memerlukan persetujuan pemilik proyek.

## Arsitektur singkat

Empat lapisan sistem: Intelligence, Orchestration, Execution, dan Storage & Delivery.

Delapan subsistem dalam satu Skill:
1. Story Intelligence
2. Visual Intelligence
3. Cinematic Intelligence
4. Animation Intelligence
5. Audio Intelligence
6. Production Intelligence
7. Orchestration Intelligence
8. Quality Assurance

Lihat [Peta Sistem](docs/arsitektur/PETA-SISTEM.md) untuk pembagian tanggung jawab dan alur data.

## Target master video

- 60,000 detik; portrait 9:16.
- 1080 × 1920; 60 FPS constant; 3600 frame.
- MP4 H.264; AAC-LC 48 kHz stereo; Rec.709.
- Nama file: `FINAL_60FPS.mp4`.

Ini adalah target penerimaan, bukan klaim bahwa renderer telah tersedia atau telah lulus pengujian.

## Dokumen utama

| Dokumen | Kegunaan |
|---|---|
| [Status Proyek](docs/STATUS-PROYEK.md) | Kondisi nyata, status, blocker, dan bukti |
| [Peta Sistem](docs/arsitektur/PETA-SISTEM.md) | Arsitektur, delapan subsistem, dan alur integrasi |
| [Story Intelligence](docs/arsitektur/story-intelligence.md) | Riset, pemilihan ide, narasi, script, dan Story Canon |
| [StoryPackage](docs/arsitektur/story-package.md) | Kontrak enam modul dan handoff produksi |
| [Visual Intelligence](docs/arsitektur/visual-intelligence.md) | Penerjemahan cerita menjadi spesifikasi visual |

Setiap dokumen memiliki satu fungsi utama. Detail tidak perlu disalin ke semua dokumen; gunakan tautan ke sumber yang berwenang.

## Struktur repositori

- `skills/`: satu Skill induk dan materi pendukungnya.
- `docs/`: arsitektur, spesifikasi subsistem, keputusan, dan status.
- `tests/`: fixtures, kasus uji, evaluator, dan hasil.
- `engine/`: perangkat lunak eksekusi.
- `evidence/`: bukti pengujian dan verifikasi.
- `.github/`: otomasi repositori bila diperlukan.

## Cara kerja

Kerjakan bertahap, satu pekerjaan utama pada satu waktu. Periksa perubahan sebelum melanjutkan. Utamakan opsi gratis; evaluasi biaya, lisensi, runtime, dan keterbatasan sebelum memilih teknologi. Jangan menyimpan credential rahasia di repositori. Tidak ada publikasi tanpa persetujuan eksplisit.

## Status

Repositori masih pada tahap fondasi dan spesifikasi. Dokumen yang selesai ditulis belum membuktikan Skill, engine, integrasi, atau rendering telah berjalan. Lihat [Status Proyek](docs/STATUS-PROYEK.md).

## Lisensi

Belum ditetapkan. Hak penggunaan source, aset, font, suara, dan musik pihak ketiga harus diperiksa sebelum penggunaan atau publikasi.
