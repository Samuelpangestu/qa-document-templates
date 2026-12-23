# QA DOCUMENT TEMPLATES v2.1 - CLEAN & PROFESSIONAL

**Status:** Production Ready
**Versi:** 2.1 - QATM Standard Added
**Terakhir Diperbarui:** 2 Desember 2026
**Dibuat Oleh:** QA INA Digital Team

---

## APA YANG BARU DI V2.1

### Peningkatan Utama

**1. Template 09 - QATM Standard**
- Ditambahkan template baru: 09_QATM.md
- Berisi standar QA Test Management lengkap
- Mencakup: test case structure, execution status, bug lifecycle, priority & severity, testing matrix, automation standard, evidence standard
- Diadaptasi dari "Complete Testing Matrix & Guidelines V2 - QATM Standard"
- Bahasa Indonesia primary, technical terms English
- Integrasi dengan QA Dashboard dan automation contract

---

## APA YANG BARU DI V2.0

### Peningkatan Utama

**1. NO EMOJIS - Format Professional**
- Menghapus SEMUA emojis dari semua template (termasuk emoticon checklist dan cross)
- Tampilan bersih dan professional, cocok untuk dokumentasi formal
- Kompatibilitas lebih baik dengan standar dokumen korporat

**2. Format Terstandarisasi 100% Seragam**
- Struktur header konsisten di SEMUA template (INFORMASI DOKUMEN, HISTORY PERUBAHAN, dll)
- Format tabel seragam di semua dokumen
- Format checkbox standar: `[ ]` (tanpa emoticon)
- Pattern approval sections konsisten

**3. Complete Testing Coverage**
- Setiap testing type di Test Plan memiliki output document tersendiri
- Clear mapping: Test Plan → Testing Activities → Output Reports
- Zero redundancy - no overlap antar dokumen

**4. Integrasi QATM Lengkap**
- Integrasi seamless dengan QATM spreadsheet
- Referensi ke QATM tabs terjaga
- Auto-calculated metrics dari QATM Summary
- Dashboard aggregation ready

**5. Bahasa Indonesia sebagai Primary Language**
- Semua section headers dan content dalam Bahasa Indonesia
- Technical terms tetap dalam Bahasa Inggris (Feature, Bug, API, Testing, dll)
- Decision frameworks tetap English (PASS/FAIL, APPROVED/REJECTED, GO/NO-GO)

**6. Automation sebagai Opsional**
- Automation testing tidak wajib untuk semua project
- Marked sebagai opsional dengan note jelas
- Pertimbangkan: kompleksitas project, budget, timeline, ROI

---

## STRUKTUR TEMPLATES (9 TEMPLATES)

### Testing Lifecycle Mapping

```
1. PLANNING PHASE
   └─> Test Plan (01)

2. EXECUTION PHASE - Test Levels
   ├─> Unit Testing → Code coverage (automated)
   ├─> Integration + System Testing → SIT Report (02)
   └─> User Acceptance Testing → UAT Report (03)

3. EXECUTION PHASE - Test Types
   ├─> Functional Testing → SIT Report (02)
   ├─> Performance Testing → Performance Test Report (04)
   ├─> Security Testing → Security Test Report (07)
   └─> Regression Testing → Regression Test Report (08)

4. SUPPORTING PHASE
   ├─> Pre-UAT Check → Test Execution Summary (05)
   ├─> QATM Standard → QATM Guidelines (09)
   └─> Final Wrap-Up → Test Closure Report (06)

5. PRODUCTION RELEASE
```

### Template Mapping Table

| Testing Activity | Output Document | Template # | Type |
|-----------------|-----------------|------------|------|
| Planning & Strategy | Test Plan | 01 | Planning |
| Integration + System Test | SIT Report | 02 | Test Results |
| User Acceptance Test | UAT Report | 03 | Stakeholder Approval |
| Performance Test | Performance Report | 04 | Test Results |
| Pre-UAT Status | Test Execution Summary | 05 | Status Summary |
| Final Wrap-Up | Test Closure Report | 06 | Final Summary |
| Security Test (VAPT) | Security Test Report | 07 | Test Results |
| Regression Test | Regression Report | 08 | Test Results |
| QATM Standard | QATM Guidelines | 09 | Standard & Guidelines |

---

## TEMPLATE DESCRIPTIONS

### 01. Test Plan
**Tujuan:** Comprehensive testing strategy & planning
**Kapan:** Di awal project, sebelum test execution
**Type:** Planning Document
**Unique Value:** Satu-satunya planning document, berisi strategy + mapping ke output documents

---

### 02. SIT Report
**Tujuan:** System Integration Test results (Integration + System + Functional)
**Kapan:** Setelah internal QA testing selesai
**Type:** Test Results Report
**Unique Value:** Menggabungkan Integration Testing dan System Testing dalam satu report
**Decision:** PASS / CONDITIONAL / NOT PASS

---

### 03. UAT Report
**Tujuan:** User Acceptance Test results & stakeholder approval
**Kapan:** Sejak persiapan Pra-UAT sampai keputusan final stakeholder
**Type:** Stakeholder Approval Document
**Unique Value:** Satu-satunya dokumen dengan formal stakeholder approval
**Decision:** APPROVED / CONDITIONAL / REJECTED
**Mode:** A - Pra-UAT (persiapan), B - Hasil UAT (hasil dan rekomendasi agent/QA), C - Final (keputusan bersama Business Owner, Product Manager, dan QA Lead yang ditandatangani). Status dokumen Draft/Final dibedakan dari keputusan UAT. Pass rate utama adalah Passed dibagi Total In-Scope; kolom kata sandi tidak ada, traceability REQ/AC/scenario dan register evidence wajib.

---

### 04. Performance Test Report
**Tujuan:** Performance testing results & SLA compliance
**Kapan:** Setelah load/stress/endurance test selesai
**Type:** Test Results Report
**Unique Value:** Fokus eksklusif pada performance metrics dan bottleneck analysis
**Decision:** PASS / WARNING / FAIL

---

### 05. Test Execution Summary
**Tujuan:** Pre-UAT summary & readiness check
**Kapan:** Sebelum UAT, saat stakeholder request status update
**Type:** Quick Status Summary
**Unique Value:** Quick snapshot untuk stakeholder decision: proceed ke UAT atau tidak?
**Decision:** READY / NOT READY

---

### 06. Test Closure Report
**Tujuan:** Final comprehensive wrap-up setelah SEMUA testing phases
**Kapan:** Setelah SIT, UAT, Performance, Security tests selesai
**Type:** Final Project Summary & Handover
**Unique Value:** Consolidate semua testing phases + production readiness + lessons learned
**Decision:** GO / NO-GO for Production

---

### 07. Security Test Report
**Tujuan:** Security testing results (VAPT - Vulnerability Assessment & Penetration Testing)
**Kapan:** Setelah security testing selesai (setiap 3 bulan atau major release)
**Type:** Test Results Report
**Unique Value:** OWASP Top 10 coverage, vulnerability analysis, risk assessment
**Decision:** PASS / FAIL

---

### 08. Regression Test Report
**Tujuan:** Regression testing results untuk verify changes tidak break existing functionality
**Kapan:** Setelah bug fixes, feature additions, atau code changes
**Type:** Test Results Report
**Unique Value:** Impact analysis, regression health tracking, comparison dengan previous cycles
**Decision:** PASS / FAIL

---

### 09. QATM Standard
**Tujuan:** QA Test Management (QATM) guidelines dan standard untuk test case management, execution, dan reporting
**Kapan:** Digunakan sebagai acuan selama test planning, execution, dan reporting
**Type:** Standard & Guidelines
**Unique Value:** Comprehensive guidelines untuk QATM implementation, termasuk test case structure, execution status, bug lifecycle, priority & severity, testing matrix, automation standard, dan evidence standard
**Scope:** Test case management, execution tracking, defect management, automation integration

---

## ZERO REDUNDANCY - UNIQUE PURPOSE

| Template | Primary Focus | When to Use | Output |
|----------|---------------|-------------|--------|
| Test Plan (01) | Strategy & planning | Before testing starts | Test strategy |
| SIT Report (02) | Technical integration | After internal QA | PASS/CONDITIONAL/NOT PASS |
| UAT Report (03) | Business acceptance | After UAT sessions | APPROVED/REJECTED |
| Performance (04) | Performance & SLA | After performance test | PASS/WARNING/FAIL |
| Test Exec Summary (05) | Readiness check | Before UAT | READY/NOT READY |
| Test Closure (06) | Final production decision | After all testing | GO/NO-GO |
| Security (07) | Security vulnerabilities | After VAPT | PASS/FAIL |
| Regression (08) | Change impact | After code changes | PASS/FAIL |

**Tidak ada overlap:** Setiap dokumen punya timing, focus, dan decision framework yang BERBEDA.

---

## QUICK START

### 1. Pilih Template
Gunakan mapping table di atas untuk pilih template sesuai testing phase

### 2. Copy Template
```bash
cp 01_TEST_PLAN.md MyProject_TestPlan_v1.0.md
```

### 3. Isi Placeholders
Search dan replace:
- `[Nama Proyek]` → Nama project sebenarnya
- `[Nama Modul]` → Nama module sebenarnya
- `[Kode SubModul]` → Kode submodule sebenarnya
- `[DD-MM-YYYY]` → Tanggal sebenarnya
- `[N]` → Angka/metrics sebenarnya
- `[URL]` → URL sebenarnya
- `[Nama]` → Nama sebenarnya

### 4. Isi Sections
Ikuti struktur template, isi setiap section dengan data aktual dari QATM.

### 5. Review & Approve
- Self-review
- Peer review
- Tech Lead review
- PM/Stakeholder approval

---

## INTEGRASI QATM

Semua template terintegrasi seamless dengan QATM:

**Test Cases:**
- TC_Master tab (Web/Mobile test cases)
- API_Master tab (API test cases)

**Hasil Eksekusi:**
- TC_Execution tab
- API_Execution tab

**Bug Tracking:**
- BugReport tab (Jira sync)

**Performance:**
- PerfTest tab (K6/JMeter results)

**Security:**
- Detail Finding - VAPT tab
- Evidence - VAPT tab

**Metrics:**
- Summary tab (auto-calculated KPIs)

**PENTING:** Jangan hitung metrics manual. Ambil langsung dari QATM Summary tab untuk konsistensi.

---

## TIPS PENGISIAN

### General Tips

**DO:**
- Isi semua mandatory fields
- Gunakan data aktual dari QATM (jangan hitung manual)
- Include evidence links (screenshots, Jira, K6 reports)
- Spesifik dan concise
- Gunakan checkboxes `[ ]` untuk track completion (tanpa emoticon)

**DON'T:**
- Leave placeholders tidak terisi
- Membuat data fiktif
- Copy-paste dokumen lama tanpa update
- Skip approval section
- Lupa version document
- Tambahkan emoticon atau emoji apapun

### Quality Checklist

Sebelum submit:
- [ ] Semua placeholders `[...]` diganti
- [ ] Semua tabel terisi
- [ ] QATM URL dan Spreadsheet ID benar
- [ ] Evidence links working
- [ ] Metrics match QATM Summary (jangan hitung manual)
- [ ] Status decision jelas
- [ ] Approval section terisi
- [ ] Dokumen formatted konsisten
- [ ] Tidak ada emoticon atau emoji

---

## VERSION NAMING

```
[DocType]_[ProjectCode]_[Module]_v[Major].[Minor].md

Contoh:
- TestPlan_ProjectA_Module1_v1.0.md
- SIT_Report_ProjectA_1.1_v1.0.md
- UAT_Report_ProjectB_Talenta_v2.1.md
- PerfTest_Report_ProjectA_API_v1.0.md
- TestClosure_Report_ProjectA_v1.0.md
- SecurityTest_Report_ProjectA_v1.0.md
- RegressionTest_Report_ProjectA_Cycle3_v1.0.md
```

---

## STANDARDISASI PATTERN

### Header Sections (Sama di Semua Template)

**Wajib ada:**
1. Title (H1)
2. Project info (bold fields)
3. INFORMASI DOKUMEN (table)
4. HISTORY PERUBAHAN (table)
5. DIBUAT OLEH / PERSETUJUAN (table) - tergantung type dokumen
6. DIREVIEW OLEH (table) - untuk report docs
7. DAFTAR ISI (numbered list)

**Approval Pattern:**
- **Planning docs (Test Plan):** PERSETUJUAN (single table, approval before execution)
- **Report docs (SIT, Performance, Security, Regression, Test Exec Summary, Test Closure):** DIBUAT OLEH + DIREVIEW OLEH
- **Special case (UAT):** DIBUAT OLEH + PERSETUJUAN UAT (butuh stakeholder decision)

### Table Format
Semua tabel menggunakan format:
```markdown
| Column1 | Column2 |
|---------|---------|
| Value1  | Value2  |
```

### Checkbox Format
Hanya gunakan: `[ ]` (tanpa emoticon, tanpa ✓ atau ✗)

### Decision Frameworks
Tetap dalam English:
- PASS / FAIL / CONDITIONAL / NOT PASS
- APPROVED / REJECTED
- READY / NOT READY
- GO / NO-GO
- WARNING

---

## SUPPORT & KONTAK

### Pertanyaan Template
**QA Lead:** [Nama] - [Email]

### QATM Technical Issues
**QATM Admin:** [Nama] - [Email]

### Process Improvements
**Process Owner:** [Nama] - [Email]

### General QA Team
**Email:** qa-team@example.com

---

## DAFTAR FILE

```
qa-document-templates/
├── README.md                          (File ini)
├── 01_TEST_PLAN.md                    (~10 pages) - Planning
├── 02_SIT_REPORT.md                   (~6 pages) - Integration + System
├── 03_UAT_REPORT.md                   (~8 pages) - UAT Approval
├── 04_PERFORMANCE_TEST_REPORT.md      (~10 pages) - Performance
├── 05_TEST_EXECUTION_SUMMARY.md       (~5 pages) - Pre-UAT Check
├── 06_TEST_CLOSURE_REPORT.md          (~12 pages) - Final Wrap-Up
├── 07_SECURITY_TEST_REPORT.md         (~15 pages) - VAPT
├── 08_REGRESSION_TEST_REPORT.md       (~10 pages) - Regression
└── 09_QATM.md                         (~20 pages) - QATM Standard & Guidelines
```

**Total:** 9 templates covering full testing lifecycle + semua test types + QATM standard

---

## CHANGELOG

### Belum Dirilis (2026-12-23) - PENGUATAN TEMPLATE 03 UAT REPORT

**Perubahan hanya pada 03_UAT_REPORT.md (dan catatan ini):**

- Struktur heading diselaraskan persis dengan template UAT asal, termasuk DAFTAR GAMBAR, DAFTAR TABEL, "5. UAT Criteria", dan "7. Keputusan Penerimaan Bug"; INFORMASI DOKUMEN dan 6.5 Log Sesi UAT dinyatakan eksplisit sebagai penguatan.
- Tiga mode dokumen (A Pra-UAT, B Hasil UAT, C Final); status Draft/Final dipisahkan dari keputusan APPROVED/CONDITIONAL/REJECTED; agent hanya memberi rekomendasi, keputusan adalah tepat satu keputusan bersama Business Owner, Product Manager, dan QA Lead yang terikat nomor, versi, dan tanggal dokumen.
- Rumus metric baku: pass rate utama Passed/Total In-Scope (Blocked dan Not Executed masuk denominator), descope hanya dengan persetujuan dan riwayat, pass-of-executed sebagai metric sekunder, pass rate Critical wajib 100%, 0/0 ditulis N/A, satu angka desimal, dan rekonsiliasi antar tabel.
- Kolom kata sandi dihapus; test accounts memakai Account ID dummy, environment, purpose, dan referensi kredensial tanpa nilai secret atau PII.
- Traceability REQ/AC/scenario many-to-many dengan register sumber (versi, locator, kutipan internal; versi shared memakai locator, ringkasan teredaksi, dan hash bila ada), provenance dan larangan fabrikasi, register evidence, entry/exit criteria dengan evidence/owner/status/waiver, serta lifecycle dan penghitungan defect termasuk reopened, duplicate, rejected, dan kedaluwarsa workaround.

Catatan ini tidak menaikkan versi suite; penomoran rilis berikutnya menunggu keputusan pemilik template.

### v2.1 (2026-12-02) - CURRENT
**Major Changes:**
- **NEW TEMPLATE 09 - QATM STANDARD:**
  - Ditambahkan template 09_QATM.md (~20 pages)
  - Comprehensive QA Test Management guidelines
  - Mencakup: test case structure, execution status standard, bug lifecycle, priority & severity, testing matrix (API/UI/Mobile/Performance/Security/Accessibility), automation standard, evidence standard
  - Diadaptasi dari "Complete Testing Matrix & Guidelines V2 - QATM Standard"
  - Bahasa Indonesia primary, technical terms English
  - Integrasi dengan QA Dashboard dan automation contract
  - Placeholder format konsisten dengan template lain

**Benefits:**
- Complete QATM standardization dalam format template
- Single source of truth untuk test case management
- Clear guidelines untuk automation integration
- Comprehensive testing matrix untuk semua test types
- Evidence standard untuk audit dan compliance

---

### v2.0 (2026-05-19)
**Major Changes:**
- **ZERO EMOJIS:** Removed ALL emojis dan emoticons (termasuk ✓ ✗) dari semua template
- **100% STANDARDIZED:** Format seragam di semua 8 templates
  - Header sections konsisten
  - Approval pattern standardized
  - Table format uniform
  - Placeholder naming konsisten (`[Nama]`, `[KodeProyek]`, dll)
- **COMPLETE COVERAGE:** Added 2 new templates untuk full coverage
  - Security Test Report (07) - VAPT coverage
  - Regression Test Report (08) - regression tracking
- **ZERO REDUNDANCY:** Setiap template punya purpose unik, clear mapping di Test Plan
- **CLEAR MAPPING:** Test Plan sekarang include mapping table ke semua output documents
- **BAHASA INDONESIA PRIMARY:** Semua headers dan content Indonesia, technical terms English
- **AUTOMATION OPTIONAL:** Marked jelas sebagai opsional dengan pertimbangan

**Benefits:**
- Tampilan jauh lebih professional (no emojis/emoticons)
- Complete testing lifecycle coverage (8 templates)
- Clear mapping: setiap testing activity ada output documentnya
- Zero redundancy = jelas kapan pakai template mana
- Pattern seragam = easy to learn
- Better for formal corporate documentation

### v1.0 (Previous)
- Initial templates dengan emojis & emoticons
- Format kurang terstandarisasi
- 4-6 templates (incomplete coverage)
- Some redundancy
- Mostly English language
- Automation implied as mandatory
- No clear mapping between test activities dan reports

---

## FEEDBACK

Jika ada saran atau feedback untuk improvement:
1. Kumpulkan feedback dari team
2. Submit ke QA Lead
3. Review quarterly untuk template updates

**Prinsip v2.0:**
- Professional (no emojis)
- Standardized (uniform pattern)
- Complete (full coverage)
- Clear (explicit mapping)
- Focused (zero redundancy)

---

**END OF README**

_Version: 2.0 - Clean Edition_
_Last Updated: 19 Mei 2026_
_Maintained by: QA INA Digital Team_
_© QA INA Digital_
