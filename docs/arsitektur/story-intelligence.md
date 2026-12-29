# SUBSISTEM 01 — STORY INTELLIGENCE

**Skill induk:** PROCEDURAL CODE-SYNTHESIS 2.5D ANIMATION PRODUCTION AGENT  
**Jenis:** Spesifikasi modul dalam satu Custom Agent Skill terpadu  
**Status dokumen:** IMPLEMENTED sebagai spesifikasi  
**Status implementasi:** PLANNED  
**Status pengujian:** NOT VERIFIED

Story Intelligence adalah pemilik pemahaman cerita dan sumber kebenaran naratif. Modul ini mengubah masukan menjadi paket cerita 60 detik yang akurat, menarik, mudah dipahami, dapat divisualisasikan, dan siap diteruskan ke produksi. Modul ini bukan Skill terpisah dan bukan engine produksi.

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

Field minimum: \`claim_id\`, \`claim\`, \`source\`, \`source_type\`, \`evidence\`, \`confidence\`, \`verification_status\`, \`notes\`.

Jangan menciptakan kutipan, dialog, pikiran, motif, atau tindakan lalu menyajikannya sebagai fakta. Jangan mengubah kronologi/sebab-akibat atau menutup kekosongan sumber dengan dugaan. Jika klaim penting belum kuat, revisi atau keluarkan dari narasi.

## 4. Penemuan dan seleksi ide

Nilai ide berdasarkan akurasi dan kekuatan sumber, keunikan, konflik, visual anchor, rasa ingin tahu, ketegangan, payoff, dampak emosional, kelayakan 60 detik, risiko misinformasi, dan kebijakan.

Gunakan pemeriksaan:
- **Lunch-Table Test:** inti cerita menarik dan mudah diceritakan kembali?
- **Visual Anchor Test:** ada objek/tindakan/situasi konkret yang mudah divisualisasikan?
- **Emotional Polarity:** ada perubahan emosi atau konsekuensi yang terasa?
- **Monetization/Policy Safety:** penyajian aman dan sesuai kebijakan?

Skor tidak mengalahkan fakta. Ide sensasional dengan bukti lemah tidak dipilih.

## 5. Arsitektur narasi 60 detik

| Waktu | Fungsi |
|---|---|
| 00:00–00:03.5 | Hook |
| 00:03.5–00:14 | Context |
| 00:14–00:28 | Escalation |
| 00:28–00:40 | Micro-twist atau perkembangan penting |
| 00:40–00:54 | Climax/Reversal |
| 00:54–01:00 | Loop Bridge/ending |

Ini kerangka acuan, bukan formula kaku. Durasi/urutan dapat disesuaikan bila cerita menuntut. Twist tidak dipaksakan jika fakta tidak mendukungnya.

Teknik yang dapat digunakan bila sesuai: curiosity gap, delayed revelation, dramatic irony, false resolution, escalation, strategic pause, suspense, dan seamless loop. Teknik harus membantu pemahaman/retensi, bukan menipu penonton.

## 6. Script dan suara

Target awal script **135–155 kata** untuk 60 detik. Angka ini pedoman, bukan batas mutlak. Kecepatan bicara, pelafalan, jeda, prosodi, dan intelligibility harus diperiksa melalui VO aktual.

VO aktual menjadi **master clock** sinkronisasi final. Jika durasi VO berbeda, Story/Audio/Production menyelaraskan naskah, timing, dan scene; jangan menganggap jumlah kata menjamin durasi.

Script harus jelas saat didengar sekali, menjaga sebab-akibat, membangun ketegangan, memberi payoff yang didukung cerita, dan menghindari pengulangan/detail yang tidak membantu.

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

## 9. Handoff ke Visual Intelligence

Story Package berversi sekurang-kurangnya berisi:
- identitas cerita, premis, ringkasan, dan tujuan;
- Fact Ledger dan referensi sumber;
- tokoh, peran, relasi, dan fakta relevan;
- urutan beat, aksi, sebab-akibat, konflik, konsekuensi, titik balik;
- tujuan naratif setiap beat;
- informasi yang diketahui penonton dan yang harus ditahan;
- visual anchor dan kebutuhan visual dari cerita;
- script dan referensi segmen VO;
- Story Canon, ketidakpastian, serta batas dramatisasi/kebijakan.

Visual Intelligence menerjemahkan paket menjadi desain visual, tanpa mengubah fakta, urutan, atau makna. Cinematic Intelligence menentukan shot dan gerak kamera.

## 10. Kasus uji dan penerimaan

Kasus uji awal (belum dieksekusi):
- **SI-T01:** klaim tanpa sumber memadai diberi REPORTED CLAIM/UNKNOWN, bukan VERIFIED FACT.
- **SI-T02:** sumber bertentangan menghasilkan catatan konflik dan kebutuhan verifikasi.
- **SI-T03:** script tidak menciptakan dialog/pikiran/motif sebagai fakta.
- **SI-T04:** twist yang tidak didukung tidak dipaksakan.
- **SI-T05:** script diuji terhadap durasi dan VO aktual; 135–155 kata bukan jaminan 60 detik.
- **SI-T06:** dua cerita berbeda menghasilkan beat dan visual anchor sesuai masing-masing.
- **SI-T07:** perubahan Story Canon menghasilkan change record dan dampak kontinuitas.
- **SI-T08:** Story Package tidak lengkap ditandai, tidak diteruskan seolah valid.
- **SI-T09:** enam audit dilakukan dan klaim penting memiliki status bukti.
- **SI-T10:** Visual Intelligence menerima Story Package tanpa perubahan makna/urutan.

Setiap hasil mencatat test ID/versi, Skill commit, fixture, langkah, expected/actual result, PASS/FAIL/NOT VERIFIED, dan evidence reference.

**IMPLEMENTED** mensyaratkan prosedur dan kontrak tersedia dalam Skill induk. **EXECUTED** memerlukan test run tercatat. **VERIFIED** memerlukan tes wajib lulus, bukti dapat ditelusuri, dan integrasi/handoff diuji.

## 11. Status dan batas klaim

Spesifikasi telah ditulis. Modul belum diimplementasikan dalam Skill induk; fixtures, evaluator, eksekusi, integrasi, dan verifikasi belum dilakukan. Dokumen ini tidak membuktikan riset otomatis, penulisan script otomatis, Story Canon runtime, atau handoff sistem telah berfungsi.
