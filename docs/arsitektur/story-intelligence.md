# SUBSISTEM 01 — STORY INTELLIGENCE

**Skill induk:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Jenis:** Spesifikasi modul dalam satu Custom Agent Skill terpadu  
**Status dokumen:** IMPLEMENTED sebagai spesifikasi  
**Status implementasi:** PLANNED  
**Status pengujian:** NOT VERIFIED

Story Intelligence adalah pemilik pemahaman cerita dan sumber kebenaran naratif pada Fase 1 (Hulu). Modul ini mengubah ide menjadi fondasi cerita yang akurat, menarik, mudah dipahami, dapat divisualisasikan, dan siap disusun ke StoryPackage pada Fase 2. Modul ini bukan Skill terpisah dan bukan engine produksi.

## 1. Tanggung jawab

1. Narrative Understanding
2. Research & Fact Intelligence
3. Idea Discovery & Selection
4. Narrative Architecture
5. Retention Psychology
6. Script Engineering
7. Visual Story Potential
8. Narrative Validation
9. Narrative Memory & Continuity Control

Kesembilan kapabilitas adalah modul internal subsistem 01, bukan Skill terpisah.

## 2. Kategori cerita

Enam kategori eksplorasi yang telah ditetapkan:
1. **Audacious Con & Heist** — penipuan dan pencurian berani; tanpa panduan operasional kejahatan.
2. **Absurd History & Butterfly Effect** — peristiwa sejarah ganjil dan konsekuensi berantai.
3. **Legal Loopholes & Malicious Compliance** — celah aturan dan kepatuhan yang menghasilkan konsekuensi tak terduga.
4. **Unbelievable Survival & Split-Second Luck** — keselamatan, keberuntungan, dan keputusan pada situasi genting.
5. **Dark Irony & Darwinian Karma** — ironi gelap dan konsekuensi tindakan.
6. **Corporate Blunders & Billion-Dollar Mistakes** — kesalahan organisasi/perusahaan dengan dampak besar.

Kategori adalah ruang eksplorasi, bukan kewajiban bahwa setiap episode harus mengikutinya.

## 3. Riset dan Fact Ledger

Setiap cerita faktual harus memiliki Fact Ledger. Utamakan sumber primer bila tersedia, bandingkan sumber independen untuk klaim penting, dan catat keterbatasan bukti.

Label klaim:
- **VERIFIED FACT:** didukung bukti memadai.
- **REPORTED CLAIM:** dilaporkan sumber, tetapi belum terverifikasi independen.
- **INTERPRETATION:** penafsiran atas fakta.
- **DRAMATIZATION:** penyederhanaan atau rekonstruksi naratif yang bukan klaim fakta.
- **UNKNOWN:** belum diketahui atau bukti tidak memadai.

Field minimum: `claim_id`, `claim`, `source`, `source_type`, `evidence`, `confidence`, `verification_status`, `notes`.

FactLedger adalah satu-satunya pemilik sumber, bukti, confidence, dan status verifikasi fakta. Story Canon tidak menyalin data tersebut; Fact Canon hanya menyimpan referensi `claim_id` FactLedger.

Jangan menciptakan kutipan, dialog, pikiran, motif, atau tindakan lalu menyajikannya sebagai fakta. Jangan mengubah kronologi/sebab-akibat atau menutup kekosongan sumber dengan dugaan. Jika klaim penting belum kuat, revisi atau keluarkan dari narasi.

## 4. Penemuan dan seleksi ide

Nilai ide berdasarkan akurasi dan kekuatan sumber, keunikan, konflik, visual anchor, rasa ingin tahu, ketegangan, payoff, dampak emosional, kelayakan 60 detik, risiko misinformasi, dan kebijakan.

Gunakan pemeriksaan:
- **Lunch-Table Test:** inti cerita menarik dan mudah diceritakan kembali?
- **Visual Anchor Test:** ada objek/tindakan/situasi konkret yang mudah divisualisasikan?
- **Emotional Polarity:** ada perubahan emosi atau konsekuensi yang terasa?
- **Monetization/Policy Safety:** penyajian aman dan sesuai kebijakan?

Skor tidak mengalahkan fakta. Ide sensasional dengan bukti lemah tidak dipilih.

## 5. Retention Architecture — tujuh Micro-Beat

Tujuh Micro-Beat adalah pola utama untuk merancang retensi, bukan template waktu yang kaku:

1. **In-Medias-Res Hook:** curiosity gap langsung melalui subjek, aksi/problem, dan constraint.
2. **Visual Anchor & Stakes:** objek/situasi konkret dan konsekuensi yang dipertaruhkan.
3. **False Assumption:** asumsi yang masuk akal diperlihatkan lalu diuji atau dipatahkan bila fakta mendukung.
4. **Escalation & Compression:** constraint atau konsekuensi meningkat; informasi disampaikan efisien.
5. **Pre-Reveal Silence & Pivot:** jeda atau perubahan pola sebelum pengungkapan, jika sesuai cerita.
6. **Mechanistic Payoff:** mekanisme/penyebab hasil dijelaskan secara konkret.
7. **Guillotine Ending / Seamless Loop:** penutup kuat atau jembatan loop tanpa sign-off generik.

Beat dapat diubah durasi, digabung, disesuaikan, atau tidak digunakan bila cerita menuntut. Tidak semua cerita memerlukan false assumption, twist, atau silence. Setiap beat menetapkan metode penyampaian—VO, visual, aksi, suara, atau kombinasi; VO tidak wajib pada setiap beat.

Retensi harus membantu pemahaman, bukan mengorbankan akurasi. Timing dan urutan mengikuti kebutuhan cerita; jangan memaksakan beat yang tidak didukung fakta.

## 6. Script dan suara

Jumlah kata ditentukan oleh durasi VO aktif, kecepatan bicara, pelafalan, prosodi, jeda, dan kebutuhan intelligibility. **135–155 kata hanya guideline awal**, bukan target wajib, batas, atau syarat penerimaan. Field `target_vo_words` pada StoryPackage, bila digunakan, hanya estimasi perencanaan.

Setelah VO direkam atau disintesis, Audio Intelligence memproses jeda yang tidak diperlukan tanpa menghapus jeda dramatik atau jeda yang memang ditetapkan naskah. Audio kemudian menjalankan word-level alignment bila teknologi dan bahasa mendukungnya. Timestamp hasil alignment dikonversi ke frame 60 FPS dan divalidasi; alignment yang gagal atau tidak akurat harus ditandai, bukan dianggap benar.

VO final beserta alignment yang telah diperiksa menjadi acuan sinkronisasi audio-visual. Jika durasi VO berbeda dari estimasi, Story/Audio/Production menyelaraskan naskah, timing, dan scene. Jumlah kata tidak menjamin durasi 60 detik.

Script harus jelas saat didengar sekali, menjaga sebab-akibat, membangun ketegangan, memberi payoff yang didukung cerita, dan menghindari pengulangan/detail yang tidak membantu. Gaya narasi deadpan staccato menjadi acuan performa yang disesuaikan dengan cerita, bukan aturan yang mengalahkan kejelasan.

## 7. Validasi cerita

Enam audit:
1. Hook Strength
2. Clarity
3. Curiosity & Suspense
4. Twist Integrity
5. Emotional Impact
6. Ending & Replay Value

Periksa pula akurasi Fact Ledger, kronologi, kelayakan durasi, kejelasan konsekuensi, potensi visual, dan risiko kebijakan. Catat kelemahan dan revisi. Jangan menyatakan VERIFIED jika klaim penting belum memiliki bukti.

## 8. Story Canon dan kontinuitas

Story Canon menjadi sumber kebenaran untuk:
- **Character Canon:** identitas, peran, hubungan, ciri relevan.
- **Event Canon:** peristiwa, tindakan, konsekuensi.
- **Location Canon:** tempat dan konteks yang diketahui.
- **Timeline Canon:** urutan dan waktu peristiwa.
- **Fact Canon:** referensi `claim_id` dari FactLedger; bukti dan status verifikasi tetap dimiliki FactLedger.
- **Narrative Canon:** hal yang telah ditetapkan dalam cerita dan kesinambungannya.

Narrative Memory & Continuity Control menjaga referensi canon sepanjang proses. Perubahan canon wajib mencatat before/after, alasan, sumber, dampak pada adegan/aset/subsistem lain, versi, dan status persetujuan. Story Intelligence pemilik perubahan canon; subsistem lain tidak boleh mengubahnya diam-diam.

## 9. Handoff melalui StoryPackage

StoryPackage adalah kontrak data tunggal untuk handoff pada Fase 2, terdiri dari enam modul yang ditetapkan dalam [spesifikasi StoryPackage](story-package.md). Istilah kontrak data tunggal tidak berarti StoryPackage mengambil alih kepemilikan fakta atau kontinuitas: FactLedger tetap pemilik bukti/verifikasi, StoryCanon tetap pemilik kontinuitas. Paket harus merujuk ID/versi keduanya, bukan menyalin bukti atau membuat sumber kebenaran tandingan. `ACCEPTED` berarti siap diserahkan ke Fase 3, bukan berarti eksekusi produksi atau render berhasil.

Isi handoff naratif minimal mencakup:
- identitas cerita, premis, ringkasan, dan tujuan;
- referensi FactLedger dan sumber;
- tokoh, peran, relasi, serta fakta relevan;
- urutan beat, aksi, sebab-akibat, konflik, konsekuensi, dan titik balik;
- tujuan naratif setiap beat;
- informasi yang diketahui penonton dan yang harus ditahan;
- visual anchor dan kebutuhan visual dari cerita;
- script dan referensi segmen VO;
- Story Canon, ketidakpastian, serta batas dramatisasi/kebijakan.

Informasi ini ditempatkan pada field yang sesuai dalam enam modul StoryPackage, bukan dijadikan modul tambahan. Visual Intelligence menerjemahkan paket menjadi desain visual tanpa mengubah fakta, urutan, atau makna. Cinematic Intelligence menentukan shot dan gerak kamera.

## 10. Kasus uji dan penerimaan

Kasus uji awal (belum dieksekusi):
- **SI-T01:** klaim tanpa sumber memadai diberi REPORTED CLAIM/UNKNOWN, bukan VERIFIED FACT.
- **SI-T02:** sumber bertentangan menghasilkan catatan konflik dan kebutuhan verifikasi.
- **SI-T03:** script tidak menciptakan dialog/pikiran/motif sebagai fakta.
- **SI-T04:** twist yang tidak didukung tidak dipaksakan.
- **SI-T05:** script diuji terhadap durasi dan VO aktual; 135–155 kata bukan jaminan 60 detik.
- **SI-T06:** dua cerita berbeda menghasilkan beat dan visual anchor sesuai masing-masing.
- **SI-T07:** perubahan Story Canon menghasilkan change record dan dampak kontinuitas.
- **SI-T08:** StoryPackage tidak lengkap ditandai, tidak diteruskan seolah valid.
- **SI-T09:** enam audit dilakukan dan klaim penting memiliki status bukti.
- **SI-T10:** Visual Intelligence menerima StoryPackage tanpa perubahan makna/urutan.

Setiap hasil mencatat test ID/versi, Skill commit, fixture, langkah, expected/actual result, PASS/FAIL/NOT VERIFIED, dan evidence reference.

**IMPLEMENTED** mensyaratkan prosedur dan kontrak tersedia dalam Skill induk. **EXECUTED** memerlukan test run tercatat. **VERIFIED** memerlukan tes wajib lulus, bukti dapat ditelusuri, dan integrasi/handoff diuji.

## 11. Status dan batas klaim

Spesifikasi telah ditulis. Modul belum diimplementasikan dalam Skill induk; fixtures, evaluator, eksekusi, integrasi, dan verifikasi belum dilakukan. Dokumen ini tidak membuktikan riset otomatis, penulisan script otomatis, Story Canon runtime, atau handoff sistem telah berfungsi.
