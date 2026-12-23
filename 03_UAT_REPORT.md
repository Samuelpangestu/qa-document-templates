# LAPORAN USER ACCEPTANCE TEST (UAT)

**PROYEK:** [Nama Proyek]
**MODUL:** [Nama Modul]
**SUBMODUL:** [Kode SubModul - Nama SubModul]

---

## INFORMASI DOKUMEN

> Bagian ini adalah penguatan eksplisit atas struktur template asal: tabel informasi dokumen diberi heading sendiri agar mode, status dokumen, dan keputusan tidak tercampur.

| Field | Value |
|-------|-------|
| Nomor Dokumen | UAT/[KodeProyek]/[Modul]/[Tahun] |
| Versi Dokumen | [0.1] |
| Mode Dokumen | [ ] A - Pra-UAT [ ] B - Hasil UAT [ ] C - Final |
| Status Dokumen | [ ] Draft [ ] Final |
| Keputusan UAT | [ ] Belum Diputuskan [ ] APPROVED [ ] CONDITIONAL [ ] REJECTED |
| Periode UAT | [DD-MM-YYYY] s/d [DD-MM-YYYY] |
| Tanggal Report | [DD-MM-YYYY] |
| Build / Release Candidate | [Versi build yang diuji] |
| Environment | [Nama environment] |
| Sumber Requirement | [Nama dokumen sumber + versi + tanggal] |
| Ambang Pass Rate Proyek | [95,0%] (sumber persetujuan: [referensi]) |
| Batas Defect Low Terbuka | Maksimal [N] (sumber persetujuan: [referensi]) |
| Pemilik Dokumen | [Role - Nama] |
| Klasifikasi | Internal |

**Mode dokumen (pilih tepat satu):**

- **Mode A - Pra-UAT:** persiapan sebelum eksekusi. Berisi scope, traceability, entry criteria, jadwal, environment, dan skenario yang direncanakan. Hasil eksekusi dan keputusan UAT belum ada; Keputusan UAT wajib "Belum Diputuskan" dan Status Dokumen wajib Draft.
- **Mode B - Hasil UAT:** eksekusi sedang berjalan atau sudah selesai, tetapi keputusan stakeholder belum ditandatangani. Berisi hasil aktual, defect, evidence, dan **rekomendasi** agent/QA. Keputusan UAT tetap "Belum Diputuskan" dan Status Dokumen tetap Draft sampai sign-off Mode C.
- **Mode C - Final:** keputusan stakeholder sudah diambil dan ditandatangani pada versi dokumen ini. Status Dokumen menjadi Final dan tepat satu keputusan APPROVED, CONDITIONAL, atau REJECTED dicentang.

**Status dokumen berbeda dari keputusan UAT.** Draft/Final menyatakan kematangan dokumen; APPROVED/CONDITIONAL/REJECTED menyatakan keputusan penerimaan. Dokumen Draft tidak boleh dinyatakan sebagai persetujuan, dan dokumen Final tanpa keputusan yang ditandatangani tidak sah sebagai laporan akhir.

**Peran agent:** agent hanya menyusun draft, menghitung metric dari data yang terverifikasi, memeriksa kelengkapan, dan memberi rekomendasi beserta alasannya. Agent tidak mengambil keputusan UAT, tidak menyetujui waiver atau descope, dan tidak menandatangani atas nama stakeholder.

**Provenance dan larangan fabrikasi:**

- Setiap isi yang diisi lebih dulu (prefill) wajib menyebut sumbernya dan ditandai belum terverifikasi sampai diperiksa manusia yang bertanggung jawab.
- Requirement, acceptance criteria (AC), hasil eksekusi, partisipan, tanggal, evidence, dan sign-off tidak boleh dikarang. Data yang belum diketahui ditulis `[Belum diketahui]` atau `[TBD - pemilik: Role, target: DD-MM-YYYY]`, bukan diisi tebakan.
- AC turunan yang diusulkan agent/QA dari requirement yang lebih umum wajib dilabeli **"Usulan AC turunan - belum disetujui"** dan belum dihitung sebagai cakupan requirement sampai disetujui Business Owner dan Product Manager (lihat Bagian 2.1).

## HISTORY PERUBAHAN

| Versi | Tanggal | Perubahan | Alasan / Sumber | Oleh | Status Dokumen |
|-------|---------|-----------|-----------------|------|----------------|
| 0.1 | [DD-MM-YYYY] | Draft awal Mode [A/B] | [Sumber data] | [Role - Nama] | Draft |
| 1.0 | [DD-MM-YYYY] | Final Mode C dengan keputusan stakeholder | Sign-off Bagian 9.1 | [Role - Nama] | Final |

Aturan versi: draft memakai versi 0.x; versi yang ditandatangani menjadi versi Final (umumnya 1.0). Perubahan isi setelah sign-off wajib menaikkan versi, dicatat di tabel ini, dan ditandatangani ulang; versi lama dinyatakan superseded dan tidak diedit diam-diam.

## DIBUAT OLEH

| Role | Nama | Tanggal | Tanda Tangan |
|------|------|---------|--------------|
| QA Lead | [Nama] | | |
| Penyusun / Agent (jika ada) | [Nama agent atau manusia] | | Rekomendasi saja, bukan keputusan |

## PERSETUJUAN UAT

Sign-off hanya berlaku untuk kombinasi **Nomor Dokumen + Versi Dokumen + Tanggal Report** yang tertulis di Informasi Dokumen dan diulang di Bagian 9.1. Keputusan yang ditandatangani adalah **tepat satu keputusan bersama** di Bagian 9.1; tabel ini bukan tiga keputusan terpisah yang boleh saling bertentangan.

| Role | Nama | Tanggal | Tanda Tangan | Pernyataan |
|------|------|---------|--------------|------------|
| Business Owner | [Nama] | | | Menyetujui keputusan bersama di Bagian 9.1 untuk nomor, versi, dan tanggal dokumen ini |
| Product Manager | [Nama] | | | Menyetujui keputusan bersama di Bagian 9.1 untuk nomor, versi, dan tanggal dokumen ini |
| QA Lead | [Nama] | | | Menyetujui keputusan bersama di Bagian 9.1 untuk nomor, versi, dan tanggal dokumen ini |

Jika salah satu pihak tidak sepakat, belum ada keputusan final: Status Dokumen tetap Draft, Keputusan UAT tetap "Belum Diputuskan", perbedaan pendapat dan eskalasinya dicatat di Bagian 9.1, dan tidak ada pihak yang mencentang keputusan sendiri-sendiri.

---

## DAFTAR ISI

- DAFTAR GAMBAR
- DAFTAR TABEL
- 1. Pendahuluan
  - 1.1. Tujuan Dokumen
  - 1.2. Tujuan UAT
  - 1.3. Partisipan UAT
- 2. SCOPE UAT
  - 2.1. Yang Termasuk (In Scope)
  - 2.2. Yang Tidak Termasuk (Out of Scope)
- 3. DETAIL PELAKSANAAN
  - 3.1. Periode Pelaksanaan
  - 3.2. Environment
  - 3.3. Device & Browser
  - 3.4. Test Accounts
- 4. RISIKO UAT
  - 4.1. Risk Assessment
- 5. UAT Criteria
  - 5.1. Entry Criteria
  - 5.2. Exit Criteria
- 6. HASIL TESTING
  - 6.1. Ringkasan Keseluruhan
  - 6.2. Hasil per Feature
  - 6.3. Hasil per Prioritas
  - 6.4. Detail Hasil Testing
  - 6.5. Log Sesi UAT
- 7. Keputusan Penerimaan Bug
- 8. FEEDBACK & ISSUES
  - 8.1. Feedback Stakeholder
  - 8.2. Usability Issues
  - 8.3. Feature Enhancement Requests
- 9. KESIMPULAN & KEPUTUSAN
  - 9.1. Keputusan Akhir
  - 9.2. Rekomendasi Pasca UAT
- 10. Lampiran
  - 10.1. Referensi Test Scenarios
  - 10.2. Bug Reports
  - 10.3. Test Evidence
  - 10.4. Approval Document
  - 10.5. Referensi PRD
  - 10.6. Informasi Kontak

---

## DAFTAR GAMBAR

Daftarkan setiap gambar yang dipakai sebagai evidence atau ilustrasi. Beri caption bernomor urut di lokasi gambar (misalnya "Gambar 1 - [Judul]") dan samakan nomornya di tabel ini. Jika tidak ada gambar, tulis satu baris "Tidak ada gambar" beserta alasannya; jangan biarkan bagian ini kosong tanpa keterangan.

| No | Judul Gambar | Lokasi (Bagian) | Evidence ID | Sumber / Keterangan |
|----|--------------|-----------------|-------------|---------------------|
| Gambar 1 | [Judul gambar] | [6.4] | [EV-001] | [Sumber, tanggal pengambilan, status redaksi] |

## DAFTAR TABEL

Daftarkan setiap tabel bernomor yang dirujuk dalam teks. Beri caption bernomor urut di lokasi tabel (misalnya "Tabel 1 - [Judul]") dan samakan nomornya di tabel ini. Jika tidak ada tabel bernomor di luar tabel baku template, tulis satu baris "Tidak ada tabel bernomor tambahan" beserta alasannya.

| No | Judul Tabel | Lokasi (Bagian) | Sumber Data | Keterangan |
|----|-------------|-----------------|-------------|------------|
| Tabel 1 | [Judul tabel] | [6.1] | [Sumber data + versi/tanggal] | [Keterangan] |

---

## 1. Pendahuluan

### 1.1. Tujuan Dokumen

Dokumen ini berfungsi untuk mencatat hasil **User Acceptance Testing (UAT)** dan memastikan bahwa fitur memenuhi kebutuhan bisnis yang didefinisikan dalam PRD sebelum rilis ke Production.

Dokumen ini menjelaskan UAT untuk **[Nama SubModul]** yang merupakan bagian dari **[Nama Modul]** dalam proyek **[Nama Proyek]**.

Isi dokumen mengikuti mode yang dipilih di Informasi Dokumen: Mode A untuk persiapan Pra-UAT, Mode B untuk hasil eksekusi dan rekomendasi, Mode C untuk keputusan final yang ditandatangani. Pembaca harus dapat membedakan dengan jelas mana rencana, mana hasil aktual, mana rekomendasi agent/QA, dan mana keputusan stakeholder.

### 1.2. Tujuan UAT

User Acceptance Testing bertujuan untuk:

**1. Memastikan kesesuaian fitur dengan PRD**

- Validasi semua requirement bisnis terpenuhi
- Verifikasi acceptance criteria sesuai dokumentasi

**2. Memvalidasi business flow dari perspektif end-user**

- Testing real-world scenarios
- Validasi usability & user experience
- Konfirmasi workflow sesuai kebutuhan bisnis

**3. Menentukan apakah fitur layak rilis**

- Final approval dari business stakeholder
- Go/No-go decision untuk production release

### 1.3. Partisipan UAT

| Role | Nama | Organisasi / Unit | Tanggung Jawab | Sesi yang Diikuti | Status Konfirmasi |
|------|------|-------------------|----------------|-------------------|-------------------|
| Business Owner | [Nama] | [Unit] | Final approval, business requirement validation | [SES-01] | [Terkonfirmasi/Belum] |
| Product Manager | [Nama] | [Unit] | Feature acceptance, PRD alignment check | [SES-01] | [Terkonfirmasi/Belum] |
| End User Representative | [Nama] | [Unit] | Real-world scenario testing | [SES-01] | [Terkonfirmasi/Belum] |
| QA Lead | [Nama] | [Unit] | Koordinasi UAT, facilitation, sign-off bersama | [SES-01] | [Terkonfirmasi/Belum] |
| QA Engineer | [Nama] | [Unit] | Dukungan eksekusi test, bug tracking | [SES-01] | [Terkonfirmasi/Belum] |

Nama partisipan hanya diisi dari konfirmasi aktual, bukan prefill tebakan. Kontak pribadi tidak ditulis di tabel ini (lihat Bagian 10.6).

---

## 2. SCOPE UAT

### 2.1. Yang Termasuk (In Scope)

**Fitur/Fungsi yang Ditest:**

| No | Feature | Sub-Feature | User Role | Prioritas | Traceability |
|----|---------|-------------|-----------|-----------|--------------|
| 1 | [Feature 1] | [Sub-feature 1.1], [Sub-feature 1.2] | Admin/User | Critical | REQ-001, AC-001, AC-002, UAT-001, UAT-002 |
| 2 | [Feature 2] | [Sub-feature 2.1], [Sub-feature 2.2] | User | High | REQ-002, AC-003, UAT-003 |
| 3 | [Feature 3] | [Sub-feature 3.1] | Admin | Medium | REQ-003, AC-004, UAT-004 |

Kolom Traceability wajib berisi ID yang dapat ditelusuri, bukan hanya kode scenario. Setiap feature terhubung ke Requirement ID, Acceptance Criteria ID, dan Scenario ID yang mengujinya.

**Register sumber requirement:**

| Source ID | Dokumen Sumber | Versi / Tanggal | Locator | Requirement ID | AC ID | Kutipan Sumber (sourceQuote, internal) |
|-----------|----------------|-----------------|---------|----------------|-------|----------------------------------------|
| SRC-01 | [Nama PRD/dokumen] | [Versi, DD-MM-YYYY] | [Bab/halaman/paragraf/anchor] | REQ-001 | AC-001 | "[Kutipan singkat persis dari sumber]" |

Aturan register sumber:

- Setiap requirement dan AC in-scope wajib punya ID unik (REQ-xxx, AC-xxx), dokumen sumber, versi atau tanggal sumber, dan locator yang cukup spesifik untuk menemukan teks aslinya.
- `sourceQuote` adalah kutipan singkat persis dari sumber untuk pemakaian **internal** agar penafsiran AC dapat diaudit. Jangan mengubah redaksi kutipan; penafsiran ditulis terpisah sebagai AC.
- Untuk versi dokumen yang dibagikan ke pihak luar (shared), kutipan sumber diganti dengan locator + ringkasan teredaksi (redacted) dan, bila perlu, hash dokumen sumber (algoritme dan nilai hash dicatat, misalnya SHA-256: [nilai]) agar penerima dapat memastikan versi sumber yang sama tanpa menerima isi internal.
- Jika sumber berubah versi selama UAT, catat versi lama dan baru di History Perubahan, nilai dampaknya ke AC dan scenario, dan jangan menimpa traceability lama tanpa jejak.

**Matriks traceability (many-to-many):**

| Requirement ID | AC ID | Scenario ID | Feature | Prioritas Scenario | Status Cakupan |
|----------------|-------|-------------|---------|--------------------|----------------|
| REQ-001 | AC-001 | UAT-001, UAT-002 | [Feature 1] | Critical | [Ter-cover/Belum ter-cover/Descope disetujui] |
| REQ-001 | AC-002 | UAT-001 | [Feature 1] | Critical | [Ter-cover/Belum ter-cover/Descope disetujui] |

Aturan traceability:

- Hubungan bersifat many-to-many: satu AC boleh diuji banyak scenario, dan satu scenario boleh menguji banyak AC. Tulis semua ID terkait; jangan memaksa hubungan satu-satu.
- Setiap AC in-scope wajib terhubung ke minimal satu scenario, atau dinyatakan eksplisit sebagai gap atau descope yang disetujui (Bagian 2.2). AC tanpa scenario dan scenario tanpa AC (orphan) wajib dilaporkan, bukan disembunyikan.
- Cakupan AC = jumlah AC in-scope yang ter-cover minimal satu scenario dibagi total AC in-scope. Jika total AC in-scope 0, cakupan ditulis **N/A (0/0)**, bukan 100% dan bukan 0%.
- **Usulan AC turunan:** AC yang diturunkan agent/QA dari requirement umum (bukan tertulis eksplisit di sumber) dilabeli "Usulan AC turunan - belum disetujui", menyebut REQ induk dan locator-nya, dan baru dihitung sebagai cakupan setelah disetujui Business Owner dan Product Manager. Persetujuan dicatat dengan nama role, tanggal, dan referensi.
- Scenario eksploratori (exploratory) tanpa AC tetap boleh dicatat, dilabeli exploratory, dan hasilnya tidak dihitung sebagai bukti pemenuhan AC tertentu.

**Business Flow yang Divalidasi:**

**1. [Business Flow 1]** (Traceability: REQ-001, AC-001, UAT-001)

- Step 1: [Deskripsi]
- Step 2: [Deskripsi]
- Expected Outcome: [Outcome]

**2. [Business Flow 2]** (Traceability: REQ-002, AC-003, UAT-003)

- Step 1: [Deskripsi]
- Step 2: [Deskripsi]
- Expected Outcome: [Outcome]

**User Roles yang Ditest:**

- [ ] Super Admin - Full access, system configuration
- [ ] Admin - User management, content moderation
- [ ] User - Standard user operations
- [ ] Guest - Limited access (jika applicable)

### 2.2. Yang Tidak Termasuk (Out of Scope)

**Yang TIDAK Termasuk UAT:**

- Performance Testing - Sudah covered di Performance Test Report
- Security Testing - Sudah covered di VAPT Report
- Integration Testing - Sudah covered di SIT Report
- Cross-browser Compatibility - Sudah covered di E2E Testing
- Load Testing - Sudah covered di Performance Test
- Backend API Testing - Sudah covered di API Testing

**Alasan:**
UAT fokus pada **business acceptance** dari perspektif end-user, bukan technical validation.

**Descope (pengeluaran dari scope selama UAT):**

Descope hanya sah jika disetujui tertulis oleh Business Owner, Product Manager, dan QA Lead sebelum keputusan final. Scenario atau AC yang di-descope dikeluarkan dari denominator metric sejak versi dokumen yang memuat persetujuan itu, tetapi baris aslinya tidak dihapus: statusnya diubah menjadi "Descope disetujui" dan riwayatnya tetap terlihat agar denominator dapat diaudit.

| Descope ID | Requirement / AC / Scenario ID | Alasan | Dampak Bisnis & Risiko | Disetujui Oleh (BO, PM, QA Lead) | Tanggal & Referensi Persetujuan | Berlaku Sejak Versi |
|------------|--------------------------------|--------|------------------------|----------------------------------|---------------------------------|---------------------|
| DSC-01 | [UAT-xxx / AC-xxx] | [Alasan] | [Dampak] | [Nama/role ketiganya] | [DD-MM-YYYY, referensi] | [Versi dokumen] |

Descope tidak boleh dipakai untuk menaikkan pass rate secara retroaktif tanpa persetujuan dan jejak di atas. Jumlah descope dilaporkan terpisah di Bagian 6.1 dan tidak dihitung sebagai Passed.

---

## 3. DETAIL PELAKSANAAN

### 3.1. Periode Pelaksanaan

| Item | Detail |
|------|--------|
| Tanggal Mulai | [DD-MM-YYYY] |
| Tanggal Selesai | [DD-MM-YYYY] |
| Total Hari | [N] hari kerja |
| Jumlah Sesi UAT | [N] sessions (rincian di Bagian 6.5) |
| Zona Waktu Acuan | [Asia/Jakarta] |

### 3.2. Environment

| Item | Detail |
|------|--------|
| Environment | Staging / Pre-Production |
| URL | [URL] |
| Build / Release Candidate | [Versi build] |
| Database | [Nama database] (production-like data, tanpa data pribadi asli) |
| VPN Required | [ ] Ya [ ] Tidak |
| Perubahan Environment Selama UAT | [Tidak ada / uraian + tanggal + dampak ke hasil] |

Hasil eksekusi hanya sah untuk build dan environment yang tercatat. Jika build berubah di tengah UAT, scenario yang terdampak wajib di-retest dan run barunya dicatat di Bagian 6.4.

### 3.3. Device & Browser

**Hardware:**

| Jenis Device | Model | Versi OS | Screen Resolution |
|--------------|-------|----------|-------------------|
| Desktop | [Model] | Windows 10/11 / macOS | 1920x1080 |
| Mobile Android | [Model] | Android 11+ | [Resolution] |
| Mobile iOS | [Model] | iOS 14+ | [Resolution] |

**Software:**

| Software | Versi | Tujuan |
|----------|-------|--------|
| Browser | Chrome 120+, Firefox 115+, Safari 16+ | Web testing |
| Mobile App | Version [X.Y.Z] | Mobile testing |

### 3.4. Test Accounts

| Account ID | Role | Environment | Tujuan (Purpose) | Referensi Kredensial | Pemilik / Penanggung Jawab | Masa Berlaku |
|------------|------|-------------|------------------|----------------------|----------------------------|--------------|
| uat.admin01@example.test | Super Admin | [Staging] | Full access testing | [Nama item di vault/referensi pengelolaan kredensial] | [Role] | [DD-MM-YYYY] |
| uat.user01@example.test | User | [Staging] | Standard user testing | [Nama item di vault/referensi pengelolaan kredensial] | [Role] | [DD-MM-YYYY] |

Aturan test accounts:

- Tabel ini **tidak memuat kolom kata sandi** dan tidak boleh memuat nilai secret apa pun: tidak ada kata sandi, token, OTP, kunci API, atau nilai kredensial lain dalam dokumen ini, lampiran, evidence, maupun screenshot.
- Account ID memakai identitas dummy, misalnya domain `example.test`, bukan alamat email pribadi asli dan bukan data pribadi (PII) orang sungguhan.
- Kolom Referensi Kredensial hanya menyebut nama item atau locator di sistem pengelolaan kredensial yang berwenang, tanpa nilainya. Akses ke nilai kredensial mengikuti proses sistem tersebut, bukan dokumen ini.
- Setiap akun menyebut role, environment, dan purpose; terapkan least privilege sesuai skenario yang diuji.
- Jangan gunakan akun production untuk UAT. Akun bersama (shared account) dinyatakan eksplisit beserta alasannya, dan akun dinonaktifkan atau dirotasi setelah UAT selesai; status penonaktifan dicatat di Bagian 9.2.

---

## 4. RISIKO UAT

### 4.1. Risk Assessment

| No | Risk ID | Deskripsi Risiko | Probabilitas | Dampak | Mitigasi | Owner | Trigger / Indikator | Risiko Residual |
|----|---------|------------------|--------------|--------|----------|-------|---------------------|-----------------|
| 1 | RSK-01 | Kegagalan UAT - Ditemukan defect kritis yang menghambat proses bisnis utama | Low | High | Feature-complete sebelum UAT; Internal QA regression sebelum handover; Daily bug triage selama UAT | [Role] | [Indikator] | [Low/Medium/High] |
| 2 | RSK-02 | Environment tidak stabil - Staging downtime atau data issues | Low | High | Environment readiness checklist; Dedicated DevOps support; Backup environment tersedia | [Role] | [Indikator] | [Low/Medium/High] |
| 3 | RSK-03 | Perubahan requirement saat UAT | Low | High | Freeze scope saat UAT dimulai; Change Request process untuk perubahan; Impact assessment untuk setiap CR | [Role] | [Indikator] | [Low/Medium/High] |
| 4 | RSK-04 | UAT participant tidak available | Medium | Medium | Flexible schedule; Record UAT sessions untuk review; Backup UAT participants | [Role] | [Indikator] | [Low/Medium/High] |
| 5 | RSK-05 | Misalignment antara PRD vs Implementation | Low | High | PRD walkthrough sebelum UAT; QA validate vs PRD sebelum handover; Early stakeholder demo | [Role] | [Indikator] | [Low/Medium/High] |

Risiko yang benar-benar terjadi selama UAT dicatat sebagai issue aktual di Bagian 8, dengan rujukan Risk ID terkait, bukan hanya dibiarkan sebagai risiko teoritis.

---

## 5. UAT Criteria

Setiap kriteria dinilai satu per satu pada tabel penilaian, bukan hanya dicentang. Status yang sah: **Met**, **Not Met**, **Waived** (hanya untuk kriteria yang boleh di-waive), atau **N/A** dengan alasan. Setiap penilaian menyebut evidence, owner, dan tanggal penilaian.

**Blocker berbeda dari severity.** Blocker adalah hambatan yang mencegah eksekusi atau keputusan (misalnya environment down, akses tidak tersedia, data uji tidak ada, defect yang menghentikan business flow utama). Severity adalah tingkat dampak defect (Critical/High/Medium/Low). Defect Critical dapat menjadi blocker jika menghentikan flow utama, tetapi keduanya dicatat sebagai field terpisah dan tidak boleh dipertukarkan.

### 5.1. Entry Criteria

UAT dapat dimulai jika kriteria mandatory terpenuhi, atau kriteria conditional yang belum terpenuhi memperoleh waiver tertulis sesuai aturan di bawah tabel.

| ID | Kriteria | Sifat | Evidence | Owner | Status | Waiver (Pemberi, Tanggal, Kedaluwarsa) |
|----|----------|-------|----------|-------|--------|----------------------------------------|
| ENT-01 | Development selesai: semua feature terimplementasi sesuai PRD dan code freeze untuk scope UAT | Mandatory | [Referensi build/release note] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| ENT-02 | SIT/Internal QA selesai dan PASS pada build yang sama atau build yang dinyatakan setara | Mandatory, waiver conditional terbatas | [SIT Report nomor + versi + tanggal] | [Role] | [Met/Not Met/Waived] | [Lihat aturan waiver SIT] |
| ENT-03 | Tidak ada blocker terbuka yang menghentikan scope UAT (open blocker = 0 untuk scope ini) | Mandatory | [Daftar blocker + tanggal cek] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| ENT-04 | Test scenarios direview dan disetujui Product Manager dan Business Owner, termasuk traceability REQ/AC | Mandatory | [Referensi persetujuan scenario] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| ENT-05 | Environment siap dan stabil, test data production-like tanpa PII asli, referensi kredensial tersedia | Mandatory | [Checklist environment + tanggal] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| ENT-06 | Partisipan UAT terkonfirmasi dan jadwal sesi disepakati; training/walkthrough selesai bila diperlukan | Conditional | [Konfirmasi jadwal] | [Role] | [Met/Not Met/Waived/N/A] | [Pemberi, tanggal, kedaluwarsa] |

**Waiver SIT (conditional):** UAT hanya boleh dimulai walau SIT belum PASS penuh jika waiver tertulis disetujui Business Owner, Product Manager, dan QA Lead, memuat: hasil SIT aktual, scope yang terdampak, risiko, mitigasi, rencana penyelesaian dan retest, serta tanggal kedaluwarsa waiver. Waiver SIT tidak sah jika kegagalan SIT adalah blocker pada business flow utama yang masuk scope UAT; dalam keadaan itu entry criteria dinyatakan Not Met dan UAT tidak dimulai untuk scope tersebut.

### 5.2. Exit Criteria

UAT dianggap complete dan dapat direkomendasikan APPROVED jika semua kriteria mandatory Met. Keputusan akhir tetap milik stakeholder di Bagian 9.1; terpenuhinya exit criteria adalah dasar rekomendasi, bukan keputusan itu sendiri.

| ID | Kriteria | Sifat | Evidence | Owner | Status | Waiver (Pemberi, Tanggal, Kedaluwarsa) |
|----|----------|-------|----------|-------|--------|----------------------------------------|
| EXT-01 | Execution rate scenario in-scope = 100% (semua scenario in-scope berstatus Passed atau Failed; tidak ada Blocked atau Not Executed) | Mandatory | [Bagian 6.1 + 6.4] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| EXT-02 | Pass rate utama memenuhi ambang proyek (default 95,0%) dengan rumus Bagian 6.1 | Mandatory | [Bagian 6.1] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| EXT-03 | Pass rate prioritas Critical = 100% (semua scenario Critical in-scope Passed) | Mandatory | [Bagian 6.3] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| EXT-04 | Tidak ada defect Critical terbuka dan tidak ada blocker terbuka | Mandatory | [Bagian 7] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| EXT-05 | Setiap defect High/Medium yang masih terbuka memiliki keputusan penerimaan tertulis, workaround yang masih berlaku atau fix plan bertanggal | Mandatory | [Bagian 7] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| EXT-06 | Traceability lengkap: setiap AC in-scope ter-cover scenario atau descope disetujui; tidak ada orphan tanpa penjelasan | Mandatory | [Bagian 2.1] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| EXT-07 | Evidence untuk setiap scenario dan defect tersedia di register evidence dan dapat diakses reviewer | Mandatory | [Bagian 10.3] | [Role] | [Met/Not Met] | Tidak dapat di-waive |
| EXT-08 | Defect Low yang di-defer tidak melebihi batas proyek dan setiap defer disetujui tertulis | Conditional | [Bagian 7 + batas di Informasi Dokumen] | [Role] | [Met/Not Met/Waived/N/A] | [Pemberi, tanggal, kedaluwarsa] |
| EXT-09 | Keputusan bersama stakeholder ditandatangani untuk nomor, versi, dan tanggal dokumen ini | Mandatory untuk Mode C | [Bagian 9.1] | [Role] | [Met/Not Met] | Tidak dapat di-waive |

Aturan waiver dan conditional:

- Kriteria mandatory, defect Critical, dan blocker **tidak dapat di-waive** dan tidak dapat dijadikan kondisi CONDITIONAL untuk tetap rilis. Jika salah satunya Not Met, rekomendasi agent/QA tidak boleh APPROVED atau CONDITIONAL yang mengizinkan rilis sebelum terpenuhi.
- Defect Low boleh di-defer ke rilis berikutnya hanya dengan persetujuan tertulis Business Owner, Product Manager, dan QA Lead per defect, dan jumlah Low terbuka tidak melebihi batas proyek yang dicatat di Informasi Dokumen. Jika batas terlampaui, EXT-08 dinyatakan Not Met.
- Waiver hanya sah untuk kriteria conditional, wajib menyebut pemberi persetujuan, alasan, risiko residual, mitigasi, dan tanggal kedaluwarsa. Waiver yang kedaluwarsa tanpa penyelesaian membuat kriteria kembali Not Met.
- Status N/A hanya sah bila kriteria memang tidak berlaku untuk scope ini, dengan alasan tertulis dan persetujuan QA Lead; N/A tidak boleh dipakai untuk menyembunyikan kriteria yang gagal.

---

## 6. HASIL TESTING

### 6.1. Ringkasan Keseluruhan

**Definisi status scenario:** Passed (memenuhi expected result), Failed (dieksekusi dan tidak memenuhi expected result), Blocked (tidak dapat dieksekusi sampai verdict karena hambatan), Not Executed (belum dieksekusi). Scenario yang di-descope dengan persetujuan berstatus "Descope disetujui" dan dilaporkan terpisah.

**Rumus metric (wajib dipakai apa adanya):**

- **Total In-Scope** = Passed + Failed + Blocked + Not Executed. Descope yang disetujui tidak masuk Total In-Scope sejak versi persetujuannya.
- **Pass Rate (utama)** = Passed / Total In-Scope x 100%. Blocked dan Not Executed masuk denominator dan tidak masuk numerator, sehingga keduanya menurunkan pass rate.
- **Execution Rate** = (Passed + Failed) / Total In-Scope x 100%. Blocked tidak dihitung tereksekusi karena belum menghasilkan verdict.
- **Pass-of-Executed (sekunder)** = Passed / (Passed + Failed) x 100%. Metric sekunder ini hanya informasi tambahan dan **tidak pernah** menggantikan pass rate utama untuk exit criteria atau rekomendasi keputusan.
- **Pass Rate Critical** = Passed prioritas Critical / Total Critical In-Scope x 100%, dan wajib 100% untuk rekomendasi APPROVED.
- Jika denominator 0 (0/0), metric ditulis **N/A**, bukan 100% dan bukan 0%. Metric N/A pada scope mandatory berarti kriteria terkait belum dapat dinyatakan Met.
- Persentase ditampilkan dengan **satu angka desimal** (misalnya 95,0%). Penilaian terhadap ambang memakai nilai pecahan persis sebelum pembulatan: hasil yang tampil 95,0% karena pembulatan tetapi nilai persisnya di bawah 95% dinyatakan belum memenuhi ambang. Jumlah scenario (count) adalah sumber kebenaran; persentase tidak boleh dihitung dari persentase lain yang sudah dibulatkan.

| Metric | Count | Persentase | Rumus |
|--------|-------|------------|-------|
| Total Scenario Awal (sebelum descope) | [N] | - | - |
| Descope Disetujui | [N] | - | Bagian 2.2 |
| **Total In-Scope** | **[N]** | **100,0%** | Passed + Failed + Blocked + Not Executed |
| Passed | [N] | [N,N%] | Passed / Total In-Scope |
| Failed | [N] | [N,N%] | Failed / Total In-Scope |
| Blocked | [N] | [N,N%] | Blocked / Total In-Scope |
| Not Executed | [N] | [N,N%] | Not Executed / Total In-Scope |
| **PASS RATE (utama)** | **[Passed] / [Total In-Scope]** | **[N,N%]** | **Passed / Total In-Scope** |
| Execution Rate | [Passed + Failed] / [Total In-Scope] | [N,N%] | (Passed + Failed) / Total In-Scope |
| Pass-of-Executed (sekunder) | [Passed] / [Passed + Failed] | [N,N% atau N/A] | Passed / (Passed + Failed) |
| Pass Rate Critical | [Passed Critical] / [Total Critical In-Scope] | [N,N% atau N/A] | Wajib 100,0% |

**Rekonsiliasi wajib:** Passed + Failed + Blocked + Not Executed harus sama dengan Total In-Scope; total per feature (Bagian 6.2) dan total per prioritas (Bagian 6.3) harus sama dengan total di bagian ini; jumlah scenario di Detail Hasil Testing (6.4) dan Log Sesi (6.5) harus dapat ditelusuri ke angka yang sama. Selisih apa pun dijelaskan tertulis sebelum dokumen naik ke Mode C, bukan dibiarkan.

**Catatan hasil:** [Ringkasan faktual hasil, hambatan utama, dan rujukan scenario/defect terkait. Tulis "Belum dieksekusi" pada Mode A; jangan mengisi angka rencana seolah hasil aktual.]

### 6.2. Hasil per Feature

Pass rate per feature memakai rumus utama yang sama: Passed feature tersebut dibagi Total In-Scope feature tersebut. Feature dengan Total In-Scope 0 ditulis N/A (0/0).

| Feature | Total In-Scope | Passed | Failed | Blocked | Not Executed | Pass Rate | Status |
|---------|----------------|--------|--------|---------|--------------|-----------|--------|
| [Feature 1] | [N] | [N] | [N] | [N] | [N] | [N,N%] | [Memenuhi ambang/Di bawah ambang/N/A] |
| [Feature 2] | [N] | [N] | [N] | [N] | [N] | [N,N%] | [Memenuhi ambang/Di bawah ambang/N/A] |
| [Feature 3] | [N] | [N] | [N] | [N] | [N] | [N,N%] | [Memenuhi ambang/Di bawah ambang/N/A] |
| **TOTAL** | **[N]** | **[N]** | **[N]** | **[N]** | **[N]** | **[N,N%]** | **[Memenuhi ambang/Di bawah ambang]** |

### 6.3. Hasil per Prioritas

Pass rate per prioritas memakai rumus utama yang sama. Baris Critical wajib 100,0% untuk rekomendasi APPROVED; satu saja scenario Critical Failed, Blocked, atau Not Executed membuat EXT-03 Not Met.

| Prioritas | Total In-Scope | Passed | Failed | Blocked | Not Executed | Pass Rate | Status |
|-----------|----------------|--------|--------|---------|--------------|-----------|--------|
| Critical | [N] | [N] | [N] | [N] | [N] | [N,N%] | [100,0% terpenuhi/Di bawah 100,0%/N/A] |
| High | [N] | [N] | [N] | [N] | [N] | [N,N%] | [Memenuhi ambang/Di bawah ambang/N/A] |
| Medium | [N] | [N] | [N] | [N] | [N] | [N,N%] | [Memenuhi ambang/Di bawah ambang/N/A] |
| Low | [N] | [N] | [N] | [N] | [N] | [N,N%] | [Memenuhi ambang/Di bawah ambang/N/A] |
| **TOTAL** | **[N]** | **[N]** | **[N]** | **[N]** | **[N]** | **[N,N%]** | **[Memenuhi ambang/Di bawah ambang]** |

### 6.4. Detail Hasil Testing

Satu blok per scenario. Status akhir scenario adalah hasil run terakhir yang sah pada build yang tercatat; riwayat run dan retest tetap dicantumkan, bukan ditimpa. Scenario Blocked wajib menyebut blocker-nya; scenario Not Executed wajib menyebut alasannya.

#### Scenario UAT-001: [Nama Scenario]

| Field | Value |
|-------|-------|
| Scenario ID | UAT-001 |
| Feature | [Nama feature] |
| Prioritas | Critical/High/Medium/Low |
| Traceability | REQ-001, AC-001, AC-002 (Source ID: SRC-01) |
| Asal Scenario (Provenance) | [Dari AC sumber / Usulan AC turunan - status persetujuan / Exploratory] |
| Prefill | [Tidak ada / Diisi dari sumber X, diverifikasi oleh Role pada DD-MM-YYYY] |
| Account ID yang Dipakai | [uat.user01@example.test] |
| Environment / Build | [Environment, versi build] |
| Tested By | [Nama dan role UAT participant] |
| Sesi | [SES-01] |
| Tanggal dan Waktu Test | [DD-MM-YYYY HH:MM zona waktu] |
| Durasi | [N] menit |
| Status Akhir | Passed / Failed / Blocked / Not Executed / Descope disetujui |
| Defect Terkait | [DEF-001 / Tidak ada] |
| Evidence ID | [EV-001, EV-002] |

**Business Flow:**

```
Given [precondition]
When [user action]
Then [expected outcome]
```

**Langkah Test dan Hasil per Langkah:**

| Langkah | Tindakan | Expected Result | Actual Result | Hasil |
|---------|----------|-----------------|---------------|-------|
| 1 | [Langkah 1] | [Expected] | [Actual] | [Sesuai/Tidak sesuai/Tidak dapat dijalankan] |
| 2 | [Langkah 2] | [Expected] | [Actual] | [Sesuai/Tidak sesuai/Tidak dapat dijalankan] |

**Expected Result (keseluruhan):**
[Deskripsi expected result yang diturunkan dari AC terkait]

**Actual Result (keseluruhan):**
[Deskripsi actual result faktual; pada Mode A tulis "Belum dieksekusi"]

**Blocker (jika Blocked):**
[Hambatan, sejak kapan, owner penyelesaian, dan dampak ke scenario lain; kosongkan dengan "Tidak ada" bila tidak blocked]

**Riwayat Run / Retest:**

| Run | Tanggal | Build | Status | Catatan |
|-----|---------|-------|--------|---------|
| 1 | [DD-MM-YYYY] | [Build] | [Failed] | [Defect terkait] |
| 2 (retest) | [DD-MM-YYYY] | [Build] | [Passed] | [Evidence retest] |

**Evidence:**
- [EV-001] Screenshot: [locator/link di register Bagian 10.3]
- [EV-002] Video/log: [locator/link di register Bagian 10.3]

**Notes/Comments:**
[Catatan dari UAT participant, dibedakan antara kutipan langsung dan parafrase]

---

#### Scenario UAT-002: [Nama Scenario]

[Struktur sama dengan Scenario UAT-001]

---

### 6.5. Log Sesi UAT

> Bagian ini adalah penguatan eksplisit atas struktur template asal: setiap sesi eksekusi dicatat agar hasil dapat ditelusuri ke waktu, partisipan, dan evidence-nya.

| Session ID | Tanggal | Waktu (Zona Waktu) | Fasilitator | Partisipan (Role) | Scenario ID yang Diuji | Hasil Sesi | Defect ID | Evidence ID | Blocker / Catatan | Tindak Lanjut |
|------------|---------|--------------------|-------------|-------------------|------------------------|------------|-----------|-------------|-------------------|---------------|
| SES-01 | [DD-MM-YYYY] | [HH:MM-HH:MM Asia/Jakarta] | [Nama/role] | [BO, PM, End User, QA] | [UAT-001, UAT-002] | [N Passed, N Failed, N Blocked] | [DEF-001] | [EV-001] | [Catatan] | [Aksi, PIC, target] |
| SES-02 | [DD-MM-YYYY] | [HH:MM-HH:MM Asia/Jakarta] | [Nama/role] | [Role] | [UAT-xxx] | [N Passed, N Failed, N Blocked] | [DEF-xxx] | [EV-xxx] | [Catatan] | [Aksi, PIC, target] |

Aturan log sesi: sesi yang dibatalkan tetap dicatat dengan alasan; jumlah hasil per sesi harus rekonsiliasi dengan Bagian 6.1 (scenario yang di-retest di sesi lain dihitung satu kali pada status akhirnya, dengan riwayat run di Bagian 6.4); rekaman sesi, bila ada, didaftarkan sebagai evidence dengan persetujuan partisipan dan tanpa secret atau PII yang tidak perlu.

---

## 7. Keputusan Penerimaan Bug

Bagian ini memuat statistik defect, rincian defect Critical dan High, dan keputusan penerimaan untuk setiap defect yang masih terbuka. Istilah defect dan bug dipakai bergantian; ID yang dipakai konsisten (DEF-xxx dan/atau ID tracker eksternal).

**Lifecycle defect:** New, Triaged, Open, In Progress, Fixed, Ready for Retest, Verified, Closed. Transisi khusus: **Reopened** (defect yang sudah Verified/Closed muncul lagi, kembali ke Open dengan riwayat reopened dicatat), **Duplicate** (sama dengan defect induk yang dirujuk), **Rejected** (bukan defect, dengan alasan dan penyetuju), dan **Deferred / Won't Fix** (keputusan penerimaan tertulis, bukan status diam-diam). Defect hanya boleh Closed setelah retest Passed pada build yang tercatat, atau setelah keputusan Deferred/Won't Fix/Rejected/Duplicate yang sah.

**Aturan penghitungan defect:**

| Metric | Count | Keterangan |
|--------|-------|------------|
| Total defect dilaporkan | [N] | Semua laporan yang masuk selama UAT |
| Duplicate | [N] | Dirujuk ke defect induk; tidak dihitung sebagai defect unik |
| Rejected | [N] | Bukan defect; alasan dan penyetuju dicatat |
| **Defect unik valid** | **[N]** | Total dilaporkan dikurangi Duplicate dan Rejected |
| Reopened | [N] | Jumlah defect unik yang pernah Reopened; tetap satu defect unik |
| Closed (Verified) | [N] | Retest Passed |
| Masih terbuka | [N] | Defect unik valid dikurangi Closed dan keputusan Deferred/Won't Fix yang sah |

Rekonsiliasi: jumlah defect unik valid per severity harus sama dengan jumlah defect unik valid per status. Duplicate dan Rejected dilaporkan terpisah dan tidak masuk denominator severity defect terbuka.

**Per Severity (defect unik valid):**

| Severity | Ditemukan | Closed (Verified) | Deferred / Won't Fix Disetujui | Masih Terbuka | Reopened |
|----------|-----------|-------------------|-------------------------------|---------------|----------|
| Critical | [N] | [N] | 0 (tidak dapat di-defer untuk rilis) | [N] | [N] |
| High | [N] | [N] | [N] | [N] | [N] |
| Medium | [N] | [N] | [N] | [N] | [N] |
| Low | [N] | [N] | [N] | [N] | [N] |
| **TOTAL** | **[N]** | **[N]** | **[N]** | **[N]** | **[N]** |

**Blocker terbuka:** [N] (daftar ID dan scenario terdampak). Blocker dicatat terpisah dari severity sesuai definisi Bagian 5.

**Rincian defect Critical dan High (satu blok per defect; defect Medium dan Low cukup di tabel keputusan di bawah, kecuali berdampak ke business flow utama):**

#### Defect DEF-001: [Judul Defect]

| Field | Value |
|-------|-------|
| Defect ID | DEF-001 ([ID tracker eksternal, misalnya JIRA-XXX]) |
| Severity | Critical/High/Medium/Low |
| Priority | P0/P1/P2/P3 |
| Blocker | [Ya - scenario/flow terdampak / Tidak] |
| Status Lifecycle | New/Triaged/Open/In Progress/Fixed/Ready for Retest/Verified/Closed/Reopened/Duplicate/Rejected/Deferred |
| Feature | [Nama feature] |
| Traceability | REQ-001, AC-001, UAT-001 |
| Reported By | [Nama dan role] |
| Tanggal Report | [DD-MM-YYYY] |
| Environment / Build Ditemukan | [Environment, versi build] |
| Evidence ID | [EV-xxx] |
| Defect Induk (jika Duplicate) | [DEF-xxx / Tidak berlaku] |
| Alasan Rejected (jika Rejected) | [Alasan + penyetuju + tanggal / Tidak berlaku] |
| Jumlah Reopened | [N] |

**Deskripsi:**
[Deskripsi detail dari defect]

**Business Impact:**
[Impact pada business process, termasuk siapa yang terdampak dan seberapa sering]

**Langkah Reproduksi:**

1. [Langkah 1]
2. [Langkah 2]
3. [Langkah 3]

**Expected Behavior:**
[Apa yang seharusnya terjadi menurut AC terkait]

**Actual Behavior:**
[Apa yang sebenarnya terjadi]

**Workaround:**
[Uraian workaround, keterbatasannya, siapa yang menjalankannya, cara verifikasinya, owner, dan **tanggal kedaluwarsa workaround**. Tulis "Tidak ada" bila tidak ada. Workaround yang sudah kedaluwarsa tidak sah menjadi dasar keputusan CONDITIONAL.]

**Resolusi dan Keputusan:**

- [ ] Fixed dan retest Passed - [build, tanggal, Evidence ID retest]
- [ ] Akan diperbaiki sebelum rilis - [PIC, target tanggal]
- [ ] Diperbaiki setelah rilis dengan workaround yang masih berlaku - [PIC, target tanggal, kedaluwarsa workaround]
- [ ] Deferred / Won't Fix - [justifikasi dan persetujuan tertulis]
- [ ] Duplicate dari [DEF-xxx] / Rejected - [alasan dan penyetuju]

**Evidence:**
- Tracker: [locator/link]
- [EV-xxx] Screenshot/video/log: [locator/link di register Bagian 10.3]

---

**Tabel keputusan penerimaan semua defect terbuka dan defect dengan keputusan khusus:**

| Defect ID | Severity | Blocker | Status | Keputusan Penerimaan | Justifikasi | Workaround & Kedaluwarsa | PIC & Target | Disetujui Oleh & Tanggal |
|-----------|----------|---------|--------|----------------------|-------------|--------------------------|--------------|--------------------------|
| DEF-001 | Critical | [Ya/Tidak] | [Closed] | Accepted setelah fix | Fixed dan retest Passed | Tidak berlaku | [PIC, tanggal] | [BO, PM, QA Lead, tanggal] |
| DEF-002 | High | [Ya/Tidak] | [Open] | Conditional | Workaround tersedia, fix setelah rilis | [Workaround, kedaluwarsa DD-MM-YYYY] | [PIC, tanggal] | [BO, PM, QA Lead, tanggal] |
| DEF-003 | Medium | Tidak | [Open] | Deferred | Non-blocking, defer ke rilis berikutnya | [Workaround/tidak ada, kedaluwarsa] | [PIC, tanggal] | [BO, PM, QA Lead, tanggal] |
| DEF-004 | Low | Tidak | [Open] | Deferred | Minor UI issue, dalam batas Low proyek | Tidak berlaku | [PIC, tanggal] | [BO, PM, QA Lead, tanggal] |

Keputusan penerimaan defect Critical yang masih terbuka atau blocker yang masih terbuka tidak sah untuk rilis: keduanya membuat exit criteria Not Met (Bagian 5.2) dan tidak dapat diubah menjadi CONDITIONAL.

---

## 8. FEEDBACK & ISSUES

Feedback dibedakan dari defect: feedback adalah masukan stakeholder, sedangkan defect adalah penyimpangan dari AC yang disepakati. Feedback yang menunjukkan pelanggaran AC wajib dibuatkan defect dan dirujuk silang; feedback lain tidak mengubah status Passed/Failed scenario. Setiap feedback dicatat sumbernya, dibedakan kutipan langsung dan parafrase, dan diberi disposition agar tidak hilang tanpa keputusan.

### 8.1. Feedback Stakeholder

**Feedback dari Business Owner:**

| Feedback ID | Kategori | Feedback | Terkait (Scenario/AC/Defect) | Prioritas | Disposition | Action Plan, PIC & Target |
|-------------|----------|----------|------------------------------|-----------|-------------|---------------------------|
| FB-01 | [Usability] | [Detail feedback; tandai kutipan langsung atau parafrase] | [UAT-001 / AC-001 / DEF-001] | High/Medium/Low | [Accepted/Deferred/Rejected/Perlu keputusan] | [Action plan, PIC, target tanggal] |
| FB-02 | [Performance] | [Detail feedback] | [ID terkait] | High/Medium/Low | [Disposition] | [Action plan, PIC, target tanggal] |

**Feedback dari Product Manager:**

| Feedback ID | Kategori | Feedback | Terkait (Scenario/AC/Defect) | Prioritas | Disposition | Action Plan, PIC & Target |
|-------------|----------|----------|------------------------------|-----------|-------------|---------------------------|
| FB-03 | [Kategori] | [Detail feedback] | [ID terkait] | High/Medium/Low | [Disposition] | [Action plan, PIC, target tanggal] |

**Feedback dari End User:**

| Feedback ID | Kategori | Feedback | Terkait (Scenario/AC/Defect) | Prioritas | Disposition | Action Plan, PIC & Target |
|-------------|----------|----------|------------------------------|-----------|-------------|---------------------------|
| FB-04 | [Kategori] | [Detail feedback] | [ID terkait] | High/Medium/Low | [Disposition] | [Action plan, PIC, target tanggal] |

Feedback yang disposition-nya Rejected atau Deferred wajib menyebut alasan dan penyetuju. Feedback tanpa disposition tidak boleh tersisa pada Mode C.

### 8.2. Usability Issues

| Issue ID | Issue | Dampak ke Pengguna | Terkait (Scenario/AC/Defect/Feedback) | Rekomendasi | Disposition, PIC & Target |
|----------|-------|--------------------|--------------------------------------|-------------|---------------------------|
| UX-01 | [Deskripsi issue] | High/Medium/Low - [uraian] | [ID terkait] | [Rekomendasi] | [Disposition, PIC, target tanggal] |
| UX-02 | [Deskripsi issue] | High/Medium/Low - [uraian] | [ID terkait] | [Rekomendasi] | [Disposition, PIC, target tanggal] |

### 8.3. Feature Enhancement Requests

Enhancement adalah permintaan kemampuan baru di luar AC yang disepakati. Enhancement tidak dihitung sebagai kegagalan UAT dan tidak masuk denominator metric; enhancement yang ternyata merupakan AC yang belum terpenuhi dipindahkan menjadi defect atau gap traceability.

| Request ID | Request | Sumber (Role) | Prioritas | Feasibility | Disposition | Target Release |
|------------|---------|---------------|-----------|-------------|-------------|----------------|
| ENH-01 | [Detail request] | [Role] | High/Medium/Low | [Analisis] | [Accepted/Deferred/Rejected/Perlu keputusan] | [Version X.Y] |
| ENH-02 | [Detail request] | [Role] | High/Medium/Low | [Analisis] | [Disposition] | [Version X.Y] |

---

## 9. KESIMPULAN & KEPUTUSAN

### 9.1. Keputusan Akhir

**Ringkasan kesimpulan berbasis evidence:**

- Pass rate utama: [Passed]/[Total In-Scope] = [N,N%] (ambang proyek [95,0%]); pass rate Critical [N,N%]; execution rate [N,N%]; pass-of-executed sekunder [N,N% atau N/A].
- Exit criteria: [N] Met, [N] Not Met, [N] Waived, [N] N/A (rincian Bagian 5.2). Kriteria Not Met: [daftar ID atau "Tidak ada"].
- Defect: [N] unik valid, [N] Critical terbuka, [N] blocker terbuka, [N] Low terbuka dari batas [N] (rincian Bagian 7).
- Traceability: cakupan AC [N,N% atau N/A], gap/orphan [daftar atau "Tidak ada"], descope disetujui [N] (Bagian 2.1 dan 2.2).
- Risiko residual utama: [uraian singkat dan mitigasinya].

**Rekomendasi agent/QA (bukan keputusan):**

[ ] Rekomendasi APPROVED / [ ] Rekomendasi CONDITIONAL / [ ] Rekomendasi REJECTED / [ ] Belum dapat merekomendasikan (Mode A atau data belum lengkap)

Alasan rekomendasi: [dasar metric, exit criteria, defect, dan risiko; sebutkan ID terkait]. Rekomendasi ini disusun oleh [nama agent/manusia penyusun] dan tidak menggantikan keputusan stakeholder di bawah.

**Keputusan stakeholder (tepat satu kotak dicentang, hanya pada Mode C):**

Keputusan ini berlaku untuk Nomor Dokumen [UAT/...], Versi Dokumen [1.0], Tanggal Report [DD-MM-YYYY], dan Build [versi build].

**[ ] APPROVED** - Feature disetujui untuk rilis ke Production

Justifikasi wajib: pass rate utama memenuhi ambang, pass rate Critical 100,0%, execution rate 100,0%, tidak ada defect Critical atau blocker terbuka, dan semua exit criteria mandatory Met.

**Rencana Production Release (jika APPROVED atau CONDITIONAL yang mengizinkan rilis):**

- Go Live Date: [DD-MM-YYYY]
- Deployment Window: [HH:MM - HH:MM zona waktu]
- Rollback Plan: [Ready/Documented - referensi]
- Monitoring Plan: [referensi atau uraian Bagian 9.2]

**[ ] CONDITIONAL** - Disetujui dengan kondisi tertulis

CONDITIONAL hanya sah bila semua exit criteria mandatory Met dan tidak ada defect Critical atau blocker terbuka. Setiap kondisi wajib lengkap; kondisi yang tidak lengkap membuat keputusan belum sah.

| Condition ID | Kondisi | Jenis (Sebelum/Sesudah Rilis) | PIC | Deadline | Cara Verifikasi & Evidence | Akibat Jika Tidak Terpenuhi | Status |
|--------------|---------|-------------------------------|-----|----------|----------------------------|-----------------------------|--------|
| COND-01 | [Kondisi yang harus dipenuhi] | [Sebelum rilis/Sesudah rilis] | [Nama/role] | [DD-MM-YYYY] | [Cara verifikasi, Evidence ID] | [Rilis ditunda/rollback/eskalasi] | [Open/Met/Overdue] |
| COND-02 | [Kondisi yang harus dipenuhi] | [Sebelum rilis/Sesudah rilis] | [Nama/role] | [DD-MM-YYYY] | [Cara verifikasi, Evidence ID] | [Akibat] | [Open/Met/Overdue] |

Kondisi "sebelum rilis" wajib berstatus Met dan terverifikasi sebelum deployment. Kondisi "sesudah rilis" wajib punya deadline, monitoring, dan akibat yang disepakati bila terlewat, termasuk kedaluwarsa workaround terkait.

**[ ] REJECTED** - Tidak disetujui untuk rilis

Alasan rejection: [pass rate di bawah ambang / pass rate Critical di bawah 100,0% / defect Critical atau blocker terbuka / business flow yang tidak berfungsi, dengan ID terkait].

**Required Actions Sebelum Re-UAT:**

| No | Action | Terkait (Scenario/Defect/Criteria ID) | PIC | Target Date | Prioritas |
|----|--------|--------------------------------------|-----|-------------|-----------|
| 1 | [Deskripsi action] | [ID terkait] | [Nama/role] | [DD-MM-YYYY] | Critical/High |
| 2 | [Deskripsi action] | [ID terkait] | [Nama/role] | [DD-MM-YYYY] | Critical/High |

**Rencana Re-UAT:**

- Re-UAT Date: [DD-MM-YYYY]
- Scope: [Full re-test atau partial, dengan daftar Scenario ID]
- Participants: [Role yang sama atau berbeda, dengan alasan]
- Entry criteria re-UAT: [rujukan Bagian 5.1 yang dinilai ulang]

**Sign-off keputusan bersama:**

| Role | Nama | Tanggal | Tanda Tangan | Keputusan yang Ditandatangani |
|------|------|---------|--------------|-------------------------------|
| Business Owner | [Nama] | | | Keputusan bersama di atas untuk nomor, versi, dan tanggal dokumen ini |
| Product Manager | [Nama] | | | Keputusan bersama di atas untuk nomor, versi, dan tanggal dokumen ini |
| QA Lead | [Nama] | | | Keputusan bersama di atas untuk nomor, versi, dan tanggal dokumen ini |

Perbedaan pendapat (jika ada): [nama role, pendapat, dan tindak lanjut eskalasi; selama perbedaan belum selesai, dokumen tetap Draft dan keputusan belum final].

### 9.2. Rekomendasi Pasca UAT

**A. Immediate Actions (Sebelum Go Live)**

| No | Action | Terkait (Condition/Defect ID) | PIC | Target Date | Prioritas | Status |
|----|--------|-------------------------------|-----|-------------|-----------|--------|
| 1 | [Deskripsi action] | [COND-01] | [Nama/role] | [DD-MM-YYYY] | Critical | [Open/Done] |
| 2 | [Deskripsi action, termasuk penonaktifan/rotasi test accounts] | [Bagian 3.4] | [Nama/role] | [DD-MM-YYYY] | High | [Open/Done] |

**B. Post-Release Monitoring**

Minggu 1 Setelah Release:

- [ ] Monitor production logs untuk errors
- [ ] Track user adoption & feedback
- [ ] Monitor performance metrics
- [ ] Daily stand-up untuk issue resolution
- [ ] Periksa kondisi CONDITIONAL dan kedaluwarsa workaround yang jatuh tempo

Minggu 2-4 Setelah Release:

- [ ] Weekly review of production bugs
- [ ] User feedback analysis
- [ ] Performance optimization (jika needed)
- [ ] Tutup atau eskalasi kondisi CONDITIONAL yang melewati deadline

**C. Improvements untuk Masa Depan**

**1. Automation (Opsional - Jika Diperlukan)**

- Automate regression scenarios dari UAT
- Target: [N%] automation coverage - sesuai kebutuhan project

**2. Dokumentasi**

- User guide/manual based on UAT feedback
- FAQ based on UAT questions

**3. Training**

- End-user training based on UAT learnings
- Admin training untuk new features

---

## 10. Lampiran

### 10.1. Referensi Test Scenarios

- **QATM Spreadsheet:** [locator/link]
- **Spreadsheet ID:** [ID, hanya jika memang perlu dibagikan dan klasifikasinya sesuai]
- **UAT Test Scenarios:** [link ke dokumen scenario, dengan versi dan tanggal]
- **Register scenario:** daftar Scenario ID beserta prioritas dan status akhir harus sama dengan Bagian 6.4; selisih dijelaskan tertulis.

### 10.2. Bug Reports

- **Defect Tracker / Jira Board:** [locator/link]
- **Filter defect UAT:** [locator/link ke tampilan terfilter UAT, dengan tanggal pengambilan data]
- **Ekspor defect (jika ada):** [locator, tanggal ekspor, jumlah baris yang harus rekonsiliasi dengan Bagian 7]

### 10.3. Test Evidence

**Register evidence (satu baris per evidence; semua Evidence ID yang dirujuk di dokumen ini wajib ada di register ini):**

| Evidence ID | Terkait (Scenario/Defect/Session ID) | Jenis | Judul | Locator / Link | Tanggal & Waktu (Zona Waktu) | Diambil Oleh (Role) | Environment / Build | Hash (jika ada) | Redaksi & Cek PII/Secret | Status Verifikasi |
|-------------|--------------------------------------|-------|-------|----------------|------------------------------|---------------------|---------------------|-----------------|--------------------------|-------------------|
| EV-001 | UAT-001, SES-01 | Screenshot | [Judul] | [Locator/link] | [DD-MM-YYYY HH:MM Asia/Jakarta] | [Role] | [Environment, build] | [SHA-256: nilai / Tidak ada] | [Sudah diredaksi, tanpa secret/PII] | [Terverifikasi/Belum] |
| EV-002 | DEF-001 | Video/Log | [Judul] | [Locator/link] | [DD-MM-YYYY HH:MM Asia/Jakarta] | [Role] | [Environment, build] | [SHA-256: nilai / Tidak ada] | [Sudah diredaksi, tanpa secret/PII] | [Terverifikasi/Belum] |

Aturan evidence:

- Evidence tidak boleh menampilkan secret, nilai kredensial, token, OTP, atau PII yang tidak diperlukan; crop atau redaksi sebelum dibagikan dan catat status redaksinya.
- Locator harus dapat diakses reviewer yang berwenang pada saat sign-off; link yang tidak dapat diakses membuat evidence dinyatakan belum terverifikasi.
- Evidence untuk retest dan verifikasi kondisi CONDITIONAL didaftarkan dengan ID baru, bukan menimpa evidence run sebelumnya.
- Retensi evidence mengikuti kebijakan proyek: [masa retensi dan pemilik arsip]. Rekaman sesi UAT hanya disimpan dengan persetujuan partisipan.

### 10.4. Approval Document

- **Persetujuan scenario dan entry criteria:** [referensi, tanggal]
- **Waiver yang disetujui:** [daftar waiver Bagian 5, pemberi, tanggal, kedaluwarsa; atau "Tidak ada"]
- **Descope yang disetujui:** [daftar DSC Bagian 2.2; atau "Tidak ada"]
- **Keputusan penerimaan defect dan defer Low:** [referensi Bagian 7]
- **Formal Approval / Sign-off:** [referensi dokumen atau email persetujuan untuk nomor, versi, dan tanggal dokumen ini; lampirkan salinan teredaksi bila dibagikan]
- **Change Request terkait:** [daftar CR dan dampaknya ke scope; atau "Tidak ada"]

### 10.5. Referensi PRD

- **Product Requirements Document (PRD):** [nama dokumen, versi, tanggal, locator]
- **Dokumen sumber lain:** [daftar Source ID Bagian 2.1 beserta versi dan locator]

**Acceptance Criteria Checklist:**

- [ ] Semua requirement in-scope memiliki Requirement ID dan AC ID
- [ ] Semua AC in-scope ter-cover scenario atau descope disetujui
- [ ] Matriks traceability many-to-many lengkap, orphan dilaporkan
- [ ] Usulan AC turunan sudah disetujui atau dikeluarkan dari cakupan
- [ ] Versi sumber yang dipakai sama dengan versi di register sumber; untuk versi shared, locator, ringkasan teredaksi, dan hash (bila ada) tercatat

### 10.6. Informasi Kontak

Secara default tabel kontak **tidak memuat alamat email dan nomor telepon pribadi**. Gunakan kanal resmi atau referensi direktori internal. Email atau nomor telepon hanya ditambahkan bila memang diperlukan, disetujui pemiliknya, dan klasifikasi dokumen sesuai.

| Role | Nama | Organisasi / Unit | Kanal Kontak Resmi / Referensi Direktori | PIC Untuk | Zona Waktu |
|------|------|-------------------|------------------------------------------|-----------|------------|
| Business Owner | [Nama] | [Unit] | [Kanal resmi/referensi direktori] | Keputusan bisnis | [Asia/Jakarta] |
| Product Manager | [Nama] | [Unit] | [Kanal resmi/referensi direktori] | Scope dan AC | [Asia/Jakarta] |
| QA Lead | [Nama] | [Unit] | [Kanal resmi/referensi direktori] | Koordinasi UAT dan laporan | [Asia/Jakarta] |
| Project Manager | [Nama] | [Unit] | [Kanal resmi/referensi direktori] | Jadwal dan eskalasi | [Asia/Jakarta] |

---

**END OF REPORT**

_Versi Dokumen: [0.1 - Draft / 1.0 - Final]_
_Template: UAT Report - penguatan fase 2 (belum dirilis)_
_© QA INA Digital_
