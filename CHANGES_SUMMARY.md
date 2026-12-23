# SUMMARY PERUBAHAN - QA DOCUMENT TEMPLATES

## BELUM DIRILIS (2026-12-23) - PENGUATAN TEMPLATE 03 UAT REPORT

### TEMPLATE YANG DIUBAH: 03_UAT_REPORT.md

Struktur heading diselaraskan persis dengan template UAT asal, termasuk DAFTAR GAMBAR, DAFTAR TABEL, "1. Pendahuluan", "5. UAT Criteria", "7. Keputusan Penerimaan Bug", dan "10. Lampiran", serta kolom Traceability pada tabel scope. Dua penguatan heading dinyatakan eksplisit: INFORMASI DOKUMEN dan 6.5 Log Sesi UAT. Isi lain ditempatkan di bawah heading yang sudah ada.

**Penguatan isi:**

1. **Mode dan keputusan:** Mode A Pra-UAT, Mode B Hasil UAT, Mode C Final; status dokumen Draft/Final dipisahkan dari keputusan APPROVED/CONDITIONAL/REJECTED. Agent hanya menyusun draft dan rekomendasi; keputusan adalah tepat satu keputusan bersama Business Owner, Product Manager, dan QA Lead, terikat nomor dokumen, versi, dan tanggal. Kondisi CONDITIONAL wajib memuat PIC, deadline, cara verifikasi, jenis sebelum/sesudah rilis, dan akibat bila tidak terpenuhi.
2. **Metric:** pass rate utama Passed/Total In-Scope dengan Blocked dan Not Executed dalam denominator; descope hanya dengan persetujuan tertulis dan riwayat tetap terlihat; pass-of-executed sebagai metric sekunder; pass rate Critical wajib 100%; execution rate terdefinisi; 0/0 ditulis N/A; tampilan satu angka desimal dengan penilaian ambang memakai nilai persis; rekonsiliasi antar ringkasan, per feature, per prioritas, detail, dan log sesi.
3. **Keamanan akun:** kolom kata sandi dihapus. Test accounts memakai Account ID dummy (misalnya domain example.test), role, environment, purpose, dan referensi kredensial tanpa nilai secret atau PII.
4. **Traceability dan provenance:** Requirement ID dan AC ID dengan dokumen sumber, versi, locator, dan kutipan sumber internal; versi shared memakai locator, ringkasan teredaksi, dan hash bila ada. Hubungan REQ/AC/scenario many-to-many dengan aturan cakupan dan orphan. Usulan AC turunan dilabeli belum disetujui; prefill wajib menyebut sumber; fabrikasi requirement, hasil, evidence, dan sign-off dilarang.
5. **Criteria dan defect:** entry/exit criteria dinilai per kriteria dengan sifat mandatory/conditional, evidence, owner, status, dan waiver; blocker dibedakan dari severity; kriteria mandatory, defect Critical, dan blocker tidak dapat di-waive; defer defect Low dibatasi batas proyek dan persetujuan; waiver SIT conditional diatur terbatas. Lifecycle defect, aturan penghitungan unik/duplicate/rejected/reopened, keputusan penerimaan, dan kedaluwarsa workaround dirinci.
6. **Evidence, feedback, kesimpulan, lampiran:** register evidence dengan ID, locator, waktu, build, hash bila ada, dan status redaksi PII/secret; feedback dengan disposition; kesimpulan berbasis metric dan criteria; lampiran dirinci; kontak tanpa alamat email dan nomor telepon pribadi secara default.

**Files yang Diubah:**

1. **03_UAT_REPORT.md** - Penguatan menyeluruh di atas
2. **README.md** - Deskripsi template 03 dan entri changelog "Belum Dirilis"
3. **CHANGES_SUMMARY.md** - Bagian ini

Versi suite tidak dinaikkan; penomoran rilis berikutnya menunggu keputusan pemilik template.

---

## VERSI 2.1 (2026-12-02) - TEMPLATE 09 QATM

### TEMPLATE BARU: 09_QATM.md

**Tujuan:**
Template baru untuk QA Test Management (QATM) yang berisi standar dan guidelines lengkap untuk pengelolaan test case, execution, dan reporting.

**Konten Template 09:**

1. **Struktur QATM**
   - Definisi tab dan kolom standar (TC_Master, TC_Execution, API_Master, API_Execution, BugReport, PerfTest, Summary)
   - Naming convention untuk tab sheet, webhook, dan report channel
   - Integrasi dengan QA Dashboard

2. **Test Case Standard**
   - Format penulisan test case (Given-When-Then)
   - Kolom-kolom wajib dan opsional
   - Contoh test case untuk berbagai skenario

3. **Execution Status Standard**
   - Definisi status: TODO, IN PROGRESS, PASSED, FAILED, BLOCKED
   - Kapan menggunakan masing-masing status
   - Follow-up actions untuk setiap status

4. **Bug Report Standard**
   - Bug lifecycle: Open → In Progress → Fixed → Verified → Closed
   - Status transitions dan exception rules
   - Required fields untuk bug report
   - Severity dan priority levels

5. **Priority & Severity Standard**
   - Definisi Critical, High, Medium, Low
   - Perbedaan priority (business impact) vs severity (technical impact)
   - Open blocker calculation

6. **Testing Matrix**
   - API Testing Matrix (Authentication, Authorization, Input Validation, dll)
   - UI/Web Testing Matrix (Form Validation, Input Security, Cross-browser, dll)
   - Mobile Testing Matrix (Installation, Permissions, Offline Mode, dll)
   - Performance Testing Matrix (Load, Stress, Spike, Soak)
   - Security Testing Matrix (Authentication, Authorization, Input Validation)
   - Accessibility Testing Matrix (Keyboard, Focus, Contrast, Screen Reader)
   - Universal Validation Matrix (Required, Security, Boundary, Format)

7. **Automation Standard**
   - Rekomendasi tools (Playwright, Appium, K6, Postman)
   - Automation contract di QA Dashboard
   - Naming standards untuk webhook, report channel, Jenkins job, automation tags
   - Test environment dropdown values

8. **Evidence Standard**
   - Minimum evidence requirements per test type
   - Evidence best practices

9. **Appendix**
   - Definition of Done untuk test scenario development
   - Functional testing techniques (Boundary Value, Equivalence Partitioning, State Transition, Error Guessing)
   - Priority guide (P1-P4)
   - References (OWASP, WCAG, dll)

**Sumber:**
- Diadaptasi dari "Complete-Testing-Matrix-Guidelines-V2-QATM-Standard.md"
- Format disesuaikan dengan template lain (Bahasa Indonesia primary, technical terms English)
- Placeholder format konsisten dengan template 01-08

**Files yang Diubah:**
1. **09_QATM.md** - Template baru (~20 pages)
2. **README.md** - Ditambahkan section 09, updated struktur templates (8 → 9), updated changelog
3. **CHANGES_SUMMARY.md** - Ditambahkan section v2.1

---

## VERSI 2.0 (2026-05-19) - INDONESIAN LANGUAGE UPDATE

## PERUBAHAN YANG AKAN DITERAPKAN

### 1. BAHASA INDONESIA SEBAGAI PRIMARY LANGUAGE

**Header Sections:**
- "DOCUMENT INFORMATION" → "INFORMASI DOKUMEN"
- "DOCUMENT HISTORY" → "HISTORY PERUBAHAN"
- "APPROVAL" → "PERSETUJUAN"
- "TABLE OF CONTENTS" → "DAFTAR ISI"
- "PREPARED BY" → "DIBUAT OLEH"
- "REVIEWED BY" → "DIREVIEW OLEH"

**Common Terms:**
- "Purpose" → "Tujuan"
- "Overview" → "Ringkasan"
- "Status" → "Status" (tetap sama)
- "Priority" → "Prioritas"
- "Feature" → "Feature" (technical term, tetap English)
- "Environment" → "Environment" (technical term, tetap English)
- "Testing" → "Testing" (technical term, tetap English)

**Field Names (Table Headers):**
- "Field" → "Field" (tetap)
- "Value" → "Value" (tetap)
- "Date" → "Tanggal"
- "Version" → "Versi"
- "Name" → "Nama"
- "Role" → "Role" (tetap)
- "Signature" → "Tanda Tangan"

### 2. AUTOMATION MARK AS OPTIONAL

**Test Plan (Section 2.3):**
```markdown
### 2.3 Automation (Opsional - Tergantung Kebutuhan)

**Web/Mobile Automation:**
- Tool: [Playwright/Selenium/Appium] - jika diperlukan
- Target: [N%] automation coverage - sesuai kebutuhan project
- Scope: Regression suite untuk critical path

**API Automation:**
- Tool: [Postman/REST Assured/K6] - jika diperlukan
- Target: [N%] automation coverage - sesuai kebutuhan project
- Scope: API regression testing

**Note:** Automation tidak wajib untuk semua project. Pertimbangkan:
- Kompleksitas project
- Budget dan timeline
- Frekuensi regression testing
- ROI automation
```

**QATM TC_Master Column:**
- "Automated" column tetap ada tapi dengan note: "Opsional - isi jika ada automation"

**Exit Criteria:**
- "Automation Rate >= 60%" → "Automation Rate >= 60% (jika applicable untuk regression suite)"

### 3. TECHNICAL TERMS TETAP ENGLISH

**Tetap English (tidak diterjemahkan):**
- Feature, Bug, Test, Testing
- API, Web, Mobile
- Smoke Test, Regression Test, Sanity Test
- Performance, SLA, P95, P99, RPS, VU
- Critical, High, Medium, Low (priority/severity)
- PASS, FAIL, BLOCKED
- Open, In Progress, Fixed, Verified, Closed
- Browser, OS, Database
- JIRA, Postman, K6, Playwright
- Sprint, Backlog, Release
- Mock, Stub, Driver

**Diterjemahkan ke Indonesia:**
- Summary → Ringkasan
- Objective → Tujuan
- Scope → Scope (tetap, tapi "In Scope" → "Yang Termasuk")
- Schedule → Jadwal
- Entry Criteria → Entry Criteria (tetap)
- Exit Criteria → Exit Criteria (tetap)
- Risk → Risiko
- Mitigation → Mitigasi
- Recommendation → Rekomendasi

---

## CONTOH PERUBAHAN PER TEMPLATE

### 02_SIT_REPORT.md

**Before:**
```markdown
## 1. EXECUTIVE SUMMARY

### 1.1 Overview

System Integration Testing (SIT) for **[Nama SubModul]** has been executed...

### 1.2 Key Results

| Metric | Target | Actual | Status |
```

**After:**
```markdown
## 1. RINGKASAN EKSEKUTIF

### 1.1 Ringkasan

System Integration Testing (SIT) untuk **[Nama SubModul]** telah dilaksanakan...

### 1.2 Hasil Utama

| Metric | Target | Actual | Status |
```

### 03_UAT_REPORT.md

**Before:**
```markdown
## 1. INTRODUCTION

### 1.1 Document Purpose

This document records the results of **User Acceptance Testing (UAT)**...

### 1.2 UAT Objectives

User Acceptance Testing aims to:
- Ensure feature meets PRD requirements
```

**After:**
```markdown
## 1. PENDAHULUAN

### 1.1 Tujuan Dokumen

Dokumen ini mencatat hasil **User Acceptance Testing (UAT)**...

### 1.2 Tujuan UAT

User Acceptance Testing bertujuan untuk:
- Memastikan fitur memenuhi requirement PRD
```

### 04_PERFORMANCE_TEST_REPORT.md

**Before:**
```markdown
## 1. EXECUTIVE SUMMARY

### 1.1 Overview

Performance Test for **[Nama SubModul]** was executed on **[DD-MM-YYYY]**...

### 1.3 Status Decision

**[ ] PASS** - System meets all SLA

**Criteria:**
- Response Time P95 < SLA
```

**After:**
```markdown
## 1. RINGKASAN EKSEKUTIF

### 1.1 Ringkasan

Performance Test untuk **[Nama SubModul]** telah dilaksanakan pada **[DD-MM-YYYY]**...

### 1.3 Keputusan Status

**[ ] PASS** - Sistem memenuhi semua SLA

**Kriteria:**
- Response Time P95 < SLA
```

### 05_TEST_EXECUTION_SUMMARY.md

**Before:**
```markdown
## PURPOSE

This document summarizes internal testing results (Functional, API, Integration) before UAT starts...

## EXECUTIVE SUMMARY

### Overall Status

**Testing Completion:** [N%]
```

**After:**
```markdown
## TUJUAN

Dokumen ini merangkum hasil testing internal (Functional, API, Integration) sebelum UAT dimulai...

## RINGKASAN EKSEKUTIF

### Status Keseluruhan

**Penyelesaian Testing:** [N%]
```

---

## KONSISTENSI TRANSLATION

### Section Headers (Level 2 ##)

| English | Indonesian |
|---------|-----------|
| EXECUTIVE SUMMARY | RINGKASAN EKSEKUTIF |
| INTRODUCTION | PENDAHULUAN |
| TEST STRATEGY | STRATEGI TESTING |
| TEST SCOPE | SCOPE TESTING |
| TEST ENVIRONMENT | TEST ENVIRONMENT |
| TEST SCHEDULE | JADWAL TESTING |
| ENTRY & EXIT CRITERIA | ENTRY & EXIT CRITERIA |
| DEFECT MANAGEMENT | MANAJEMEN DEFECT |
| RISK MANAGEMENT | MANAJEMEN RISIKO |
| CONCLUSION & RECOMMENDATIONS | KESIMPULAN & REKOMENDASI |
| APPENDIX | APPENDIX |

### Subsection Headers (Level 3 ###)

| English | Indonesian |
|---------|-----------|
| Purpose | Tujuan |
| Overview | Ringkasan |
| Key Results | Hasil Utama |
| Test Objectives | Tujuan Testing |
| In Scope | Yang Termasuk (In Scope) |
| Out of Scope | Yang Tidak Termasuk (Out of Scope) |
| Environment Details | Detail Environment |
| Key Metrics | Metric Utama |
| Bug Summary | Ringkasan Bug |
| Status Decision | Keputusan Status |
| Final Decision | Keputusan Akhir |
| Recommendations | Rekomendasi |
| Contact Information | Informasi Kontak |

### Decision Frameworks

**SIT Report:**
- "PASS" tetap PASS (tidak diterjemahkan)
- "CONDITIONAL" tetap CONDITIONAL
- "NOT PASS" tetap NOT PASS

**UAT Report:**
- "APPROVED" tetap APPROVED
- "CONDITIONAL" tetap CONDITIONAL
- "REJECTED" tetap REJECTED

**Performance Report:**
- "PASS" tetap PASS
- "WARNING" tetap WARNING
- "FAIL" tetap FAIL

**Test Execution Summary:**
- "READY" tetap READY
- "NOT READY" tetap NOT READY

### Checkbox Text

| English | Indonesian |
|---------|-----------|
| [ ] Draft [ ] Review [ ] Approved | [ ] Draft [ ] Review [ ] Approved (tetap) |
| [ ] Yes [ ] No | [ ] Ya [ ] Tidak |
| [ ] Ready | [ ] Siap |
| [ ] Enabled [ ] Disabled | [ ] Enabled [ ] Disabled (tetap) |

---

## VALIDATION CHECKLIST

Setelah update, verify:

- [ ] Semua section headers konsisten
- [ ] Technical terms tetap English
- [ ] Business terms dalam Bahasa Indonesia
- [ ] Decision framework tetap English (PASS/FAIL/etc)
- [ ] Table headers konsisten
- [ ] Automation marked as optional dengan note jelas
- [ ] QATM integration references tetap akurat
- [ ] Formula dan code blocks tidak berubah
- [ ] Placeholder format tetap `[...]`
- [ ] No emojis (tetap clean)

---

## FILES TO UPDATE

1. **02_SIT_REPORT.md** - ~300 lines
2. **03_UAT_REPORT.md** - ~350 lines
3. **04_PERFORMANCE_TEST_REPORT.md** - ~400 lines
4. **05_TEST_EXECUTION_SUMMARY.md** - ~250 lines
5. **README.md** - ~200 lines

**Total:** ~1500 lines perubahan

---

## ESTIMATED TIME

- Per template: 10-15 menit
- Total: 50-75 menit untuk 5 files

---

## APPROVAL NEEDED

Silakan review changes di atas. Jika sudah OK, saya akan proceed dengan update semua template.

**Konfirmasi:**
- [ ] Section headers translation OK
- [ ] Technical terms kept in English OK
- [ ] Automation marking as optional OK
- [ ] Decision frameworks kept in English OK
- [ ] Ready to proceed with update

---

_Status: Waiting for Approval_
_Created: 19 Mei 2026_
