[🇬🇧 English](README.md) | [🇹🇷 Türkçe](README.tr.md)

---

# 🧪 AI-Powered Test Case Generation Engine
> **Enterprise QA Case Study & Agentic Workflow Architecture**

[![Status: Production Ready](https://img.shields.io/badge/Status-Production%20Ready-success.svg)](#)
[![Codebase: Proprietary IP](https://img.shields.io/badge/Codebase-Proprietary%20IP%20(Walkthrough%20On%20Request)-blue.svg)](#)
[![Tech: Dify / LLM / Python / Jira API](https://img.shields.io/badge/Tech-Dify%20Workflow%20%7C%20LLM%20%7C%20Python%20%7C%20Jira%20API-orange.svg)](#)
[![Standard: ISTQB CTFL | BDD Gherkin](https://img.shields.io/badge/Standard-ISTQB%C2%AE%20CTFL%20%7C%20BDD%20Gherkin-6f42c1.svg)](#)

An AI-powered test design workflow that converts business requirements into structured, execution-ready test suites. QA teams can feed **Jira analysis issues**, **uploaded requirement documents**, or **plain requirement text**, and the engine produces standardized **BDD (Gherkin)** test cases tailored to the target platform (`Web UI`, `Mobile UI`, or `API`).

---

## 🎯 The Problem
- **Manual Authoring Bottleneck:** QA teams spend substantial sprint capacity drafting repetitive positive, negative, boundary, and non-functional scenarios from dense analysis documents.
- **AI Summarization Blind Spots:** Unconstrained prompts tend to summarize requirements and silently drop critical edge cases (blocked accounts, session timeouts, audit logging, idempotency, rollback integrity).
- **Inconsistent Format & Traceability:** Manually authored cases vary across team members in structure, priority classification, and requirement-to-test mapping.

---

## ⚙️ Flexible Inputs & ISTQB-Aligned Coverage
- **Priority-Ordered 3-Mode Input:**
  1. **Uploaded Documents:** `.docx` / `.doc` business analysis files.
  2. **Direct Text:** Pasted requirements or acceptance criteria.
  3. **Jira Integration:** Automated description retrieval via Jira REST API using single or multiple Task Keys.
- **Platform-Aware Generation:** Tailors test steps and validations to `Web UI`, `Mobile UI`, or `API`.
- **ISTQB® CTFL Test Design Techniques:** Systematically covers Happy Path (Positive), Negative & Error Handling, **Equivalence Partitioning (EP)**, **Boundary Value Analysis (BVA)**, **State Transition / Account Status**, **Security & Authentication**, and **Non-Functional Requirements (NFR)** (response latency, audit logs, idempotency, localization).
- **100% Requirement Traceability (`AC / BR / NFR`):** Maps every **Acceptance Criteria (`AC`)**, **Business Requirements (`BR`)**, and **Non-Functional Requirements (`NFR`)** ID in the specification to at least one dedicated test scenario.
- **Standardized TMS Schema:** Outputs `Test ID`, `Test Title`, `References`, `Priority`, `Type (Positive/Negative)`, `Regression`, `Step No`, and numbered Gherkin steps (`Given / When / Then / And`).

---

## 🏗️ System Architecture & Workflow

```mermaid
flowchart TB
    subgraph Inputs["1. Priority-Ordered Inputs & Context"]
        I1["📄 Uploaded Analysis (.docx / .doc)"]
        I2["📝 Direct Requirements / AC Text"]
        I3["🔗 Jira REST API (Single / Multi Task Keys)"]
        P["🎯 Target Platform Profile (Web UI / Mobile UI / API)"]
    end

    I1 & I2 & I3 --> R["📥 Input Router & Content Extractor"]
    P --> G

    subgraph Iterator["2. Per-Task AI Processing Loop (Dify LLM Iterator)"]
        R --> IDX["🗂️ Task Key Indexer"]
        IDX --> LANG["🧠 AI / LLM: Automatic Language Detector"]
        LANG --> G["🤖 AI / LLM: Test Case Generator (ISTQB Techniques + 100% AC/BR/NFR Traceability)"]
        G --> VAL{"🛡️ Strict JSON Schema Validator"}
        VAL -- "Valid JSON" --> FMT["⚙️ Structured Python Parser & BDD Formatter"]
        VAL -- "Schema Mismatch" --> FB["🔁 Failure / Fallback Recovery Branch"]
        FB --> FMT
    end

    subgraph Outputs["3. Enterprise QA Deliverables"]
        FMT --> CARD["📋 Readable BDD Scenario Cards"]
        FMT --> TBL["📊 Step-Level Traceability Table"]
        FMT --> CSV["📥 Client-Side UTF-8 BOM CSV (Excel / Jira Xray / TestRail)"]
    end

    classDef aiNode fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0f172a
    class LANG,G aiNode
```

*Note: Highlighted nodes (`AI / LLM: Automatic Language Detector` and `AI / LLM: Test Case Generator`) represent the **AI / LLM-powered stages** orchestrated inside Dify, while the remaining nodes handle deterministic routing, strict JSON schema validation, fallback recovery, and Test Management System (TMS) export.*

---

## 📸 Sample Outputs
<img width="1552" height="867" alt="image" src="https://github.com/user-attachments/assets/4fb185cc-f465-497d-8fd1-f3901ada613c" />
<img width="1832" height="800" alt="Dify Studio workflow preview showing LLM Iterator pipeline and generated negative BDD test case card TC-TEST-123-15 with AC, BR, and NFR references" src="https://github.com/user-attachments/assets/87d86b25-2ec0-4eac-bf96-8a0440e4d562" />

*Figure 1: Dify Studio workflow preview (Task Key Indexer, AI/LLM Automatic Language Detector, AI/LLM Test Case Generator with fallback branch) alongside a generated negative BDD scenario card mapped to `AC-09`, `BR-10`, and `NFR-03`.*

<img width="1827" height="816" alt="Step-level tabular BDD test case output structured for Excel review and bulk import into Jira Xray, Zephyr, or TestRail" src="https://github.com/user-attachments/assets/cacb3283-a52f-4cb8-a4f9-dd5a1d0ae6e3" />

*Figure 2: Step-level tabular output structured for direct Excel review and bulk import into enterprise Test Management Systems (Jira Xray, Zephyr, TestRail).*

<details>
<summary><strong>📋 Full Sample Generated Test Suite (19 Test Cases / 76 Steps — Mobile Banking Money Transfer)</strong></summary>

*Anonymized sample output generated from a Turkish mobile banking transfer requirement set (`AC-01`–`AC-10`, `BR-01`–`BR-10`, `NFR-01`–`NFR-05`), demonstrating localization-aware BDD prose with standardized English Gherkin keywords.*

| Test ID | Test Title | References | Priority | Type | Regression | Step No | Step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-test123-01 | Kimliği Doğrulanmış Aktif Müşterinin Para Transferi Ekranına Erişimi | test123, AC-01, BR-01 | Very High | Positive | Yes | 1 | Given kullanıcının mobil bankacılık uygulamasına aktif ve kimliği doğrulanmış (authenticated) bir müşteri olarak giriş yaptığı doğrulanır |
| TC-test123-01 | Kimliği Doğrulanmış Aktif Müşterinin Para Transferi Ekranına Erişimi | test123, AC-01, BR-01 | Very High | Positive | Yes | 2 | When kullanıcı ana menüden 'Para Transferi' seçeneğini seçer |
| TC-test123-01 | Kimliği Doğrulanmış Aktif Müşterinin Para Transferi Ekranına Erişimi | test123, AC-01, BR-01 | Very High | Positive | Yes | 3 | Then para transferi giriş ekranının (IBAN, tutar, gönderen hesap seçim alanları) başarıyla yüklendiği görülmelidir |
| TC-test123-02 | Oturumu Doğrulanmamış veya Pasif Müşteri ile Para Transferi Başlatma Engeli | test123, AC-01, BR-01, NFR-02 | Very High | Negative | Yes | 1 | Given kullanıcının oturum süresinin dolduğu veya müşteri durumunun pasif/askıda olduğu varsayılır |
| TC-test123-02 | Oturumu Doğrulanmamış veya Pasif Müşteri ile Para Transferi Başlatma Engeli | test123, AC-01, BR-01, NFR-02 | Very High | Negative | Yes | 2 | When kullanıcı doğrudan link veya arka plan oturumu üzerinden para transferi adımını tetiklemeye çalışır |
| TC-test123-02 | Oturumu Doğrulanmamış veya Pasif Müşteri ile Para Transferi Başlatma Engeli | test123, AC-01, BR-01, NFR-02 | Very High | Negative | Yes | 3 | Then sistem transfer işleminin başlatılmasına izin vermemelidir |
| TC-test123-02 | Oturumu Doğrulanmamış veya Pasif Müşteri ile Para Transferi Başlatma Engeli | test123, AC-01, BR-01, NFR-02 | Very High | Negative | Yes | 4 | And kullanıcı güvenli giriş ekranına yönlendirilmeli ve oturum/yetki hatası mesajı gösterilmelidir |
| TC-test123-03 | Geçerli Alıcı IBAN Formatı ile Transfer Başlatma | test123, AC-02, BR-03 | High | Positive | Yes | 1 | Given kullanıcı para transferi giriş ekranındadır |
| TC-test123-03 | Geçerli Alıcı IBAN Formatı ile Transfer Başlatma | test123, AC-02, BR-03 | High | Positive | Yes | 2 | When kullanıcı 'Alıcı IBAN' alanına 26 haneli geçerli ve doğrulanabilir bir Türkiye IBAN'ı (TR ile başlayan) girer |
| TC-test123-03 | Geçerli Alıcı IBAN Formatı ile Transfer Başlatma | test123, AC-02, BR-03 | High | Positive | Yes | 3 | Then IBAN alanı geçerli olarak işaretlenmeli ve herhangi bir format hata uyarısı görüntülenmemelidir |
| TC-test123-03 | Geçerli Alıcı IBAN Formatı ile Transfer Başlatma | test123, AC-02, BR-03 | High | Positive | Yes | 4 | And sonraki adıma geçiş butonu aktif hale gelmelidir |
| TC-test123-04 | Geçersiz veya Hatalı IBAN Formatı Girişinde Hata Yönetimi | test123, AC-02, BR-03 | High | Negative | No | 1 | Given kullanıcı para transferi giriş ekranındadır |
| TC-test123-04 | Geçersiz veya Hatalı IBAN Formatı Girişinde Hata Yönetimi | test123, AC-02, BR-03 | High | Negative | No | 2 | When kullanıcı alıcı IBAN alanına eksik haneli, geçersiz karakter içeren veya checksum kontrolünden geçmeyen bir IBAN girer |
| TC-test123-04 | Geçersiz veya Hatalı IBAN Formatı Girişinde Hata Yönetimi | test123, AC-02, BR-03 | High | Negative | No | 3 | Then sistem 'Geçersiz IBAN formatı' uyarı mesajını dinamik olarak göstermelidir |
| TC-test123-04 | Geçersiz veya Hatalı IBAN Formatı Girişinde Hata Yönetimi | test123, AC-02, BR-03 | High | Negative | No | 4 | And devam et butonunun tıklanması engellenmelidir |
| TC-test123-05 | Geçerli Pozitif TL Tutarı Girişi ile İşlem | test123, AC-03, BR-04 | High | Positive | Yes | 1 | Given kullanıcı para transferi bilgi giriş ekranındadır |
| TC-test123-05 | Geçerli Pozitif TL Tutarı Girişi ile İşlem | test123, AC-03, BR-04 | High | Positive | Yes | 2 | When kullanıcı transfer tutarı alanına sıfırdan büyük geçerli bir TL tutarı (ör. 250,50 TL) girer |
| TC-test123-05 | Geçerli Pozitif TL Tutarı Girişi ile İşlem | test123, AC-03, BR-04 | High | Positive | Yes | 3 | Then tutarın TL para birimi simgesiyle doğru biçimlendirildiği ve kabul edildiği doğrulanmalıdır |
| TC-test123-05 | Geçerli Pozitif TL Tutarı Girişi ile İşlem | test123, AC-03, BR-04 | High | Positive | Yes | 4 | And kullanıcı işlem detay onay ekranına ilerleyebilmelidir |
| TC-test123-06 | Sıfır veya Negatif Transfer Tutarı Giriş Kontrolü | test123, AC-03, BR-04 | Medium | Negative | No | 1 | Given kullanıcı para transferi bilgi giriş ekranındadır |
| TC-test123-06 | Sıfır veya Negatif Transfer Tutarı Giriş Kontrolü | test123, AC-03, BR-04 | Medium | Negative | No | 2 | When kullanıcı transfer tutarı alanına 0 TL veya negatif bir değer girmeyi dener |
| TC-test123-06 | Sıfır veya Negatif Transfer Tutarı Giriş Kontrolü | test123, AC-03, BR-04 | Medium | Negative | No | 3 | Then sistem 'Transfer tutarı sıfırdan büyük olmalıdır' hata uyarısını göstermelidir |
| TC-test123-06 | Sıfır veya Negatif Transfer Tutarı Giriş Kontrolü | test123, AC-03, BR-04 | Medium | Negative | No | 4 | And kullanıcının bu tutarla işleme devam etmesine izin verilmemelidir |
| TC-test123-07 | Kullanılabilir Bakiye Transfer Tutarı ve İşlem Ücretini Karşıladığında Başarılı İlerleme | test123, AC-04, BR-05 | Very High | Positive | Yes | 1 | Given müşterinin seçtiği hesabın kullanılabilir bakiyesi 1.000 TL ve varsa transfer işlem ücreti 5 TL'dir |
| TC-test123-07 | Kullanılabilir Bakiye Transfer Tutarı ve İşlem Ücretini Karşıladığında Başarılı İlerleme | test123, AC-04, BR-05 | Very High | Positive | Yes | 2 | When kullanıcı 500 TL transfer tutarı girerek işleme devam eder |
| TC-test123-07 | Kullanılabilir Bakiye Transfer Tutarı ve İşlem Ücretini Karşıladığında Başarılı İlerleme | test123, AC-04, BR-05 | Very High | Positive | Yes | 3 | Then bakiye kontrolü başarıyla tamamlanmalı ve işlem onay ekranına geçilmelidir |
| TC-test123-07 | Kullanılabilir Bakiye Transfer Tutarı ve İşlem Ücretini Karşıladığında Başarılı İlerleme | test123, AC-04, BR-05 | Very High | Positive | Yes | 4 | And onay ekranında transfer tutarı, işlem ücreti ve toplam düşecek bakiye doğru şekilde listelenmelidir |
| TC-test123-08 | Yetersiz Kullanılabilir Bakiye Durumunda Transferin Engellenmesi | test123, AC-04, BR-05 | Very High | Negative | Yes | 1 | Given müşterinin hesabında 200 TL kullanılabilir bakiye bulunmaktadır ve işlem ücreti 3 TL'dir |
| TC-test123-08 | Yetersiz Kullanılabilir Bakiye Durumunda Transferin Engellenmesi | test123, AC-04, BR-05 | Very High | Negative | Yes | 2 | When kullanıcı 250 TL tutarında transfer başlatmayı dener |
| TC-test123-08 | Yetersiz Kullanılabilir Bakiye Durumunda Transferin Engellenmesi | test123, AC-04, BR-05 | Very High | Negative | Yes | 3 | Then sistem 'Kullanılabilir bakiyeniz bu işlem için yetersizdir' uyarısı göstermelidir |
| TC-test123-08 | Yetersiz Kullanılabilir Bakiye Durumunda Transferin Engellenmesi | test123, AC-04, BR-05 | Very High | Negative | Yes | 4 | And işlemin güvenlik ve onay adımlarına geçmesi engellenmelidir |
| TC-test123-09 | Günlük Transfer Limiti Sınırında (Boundary) Başarılı Transfer | test123, AC-05, BR-06, BR-07 | High | Positive | No | 1 | Given müşterinin günlük transfer limiti 50.000 TL'dir ve gün içinde 30.000 TL tutarında transfer yapmıştır |
| TC-test123-09 | Günlük Transfer Limiti Sınırında (Boundary) Başarılı Transfer | test123, AC-05, BR-06, BR-07 | High | Positive | No | 2 | When kullanıcı tam olarak kalan limit tutarı olan 20.000 TL tutarında transfer başlatır |
| TC-test123-09 | Günlük Transfer Limiti Sınırında (Boundary) Başarılı Transfer | test123, AC-05, BR-06, BR-07 | High | Positive | No | 3 | Then sistem kümülatif tutarın günlük limiti aşmadığını doğrulamalıdır |
| TC-test123-09 | Günlük Transfer Limiti Sınırında (Boundary) Başarılı Transfer | test123, AC-05, BR-06, BR-07 | High | Positive | No | 4 | And işlem onay ve güvenlik adımına başarıyla aktarılmalıdır |
| TC-test123-10 | Günlük Transfer Limitinin Aşılması Durumunda İşlemin Engellenmesi | test123, AC-05, BR-06, BR-07 | Very High | Negative | Yes | 1 | Given müşterinin günlük transfer limiti 50.000 TL olup gün içi kalan kullanılabilir limiti 10.000 TL'dir |
| TC-test123-10 | Günlük Transfer Limitinin Aşılması Durumunda İşlemin Engellenmesi | test123, AC-05, BR-06, BR-07 | Very High | Negative | Yes | 2 | When kullanıcı 10.001 TL tutarında para transferi girmeyi dener |
| TC-test123-10 | Günlük Transfer Limitinin Aşılması Durumunda İşlemin Engellenmesi | test123, AC-05, BR-06, BR-07 | Very High | Negative | Yes | 3 | Then sistem 'Tanımlı günlük transfer limitinizi aşıyorsunuz' hata uyarısını göstermelidir |
| TC-test123-10 | Günlük Transfer Limitinin Aşılması Durumunda İşlemin Engellenmesi | test123, AC-05, BR-06, BR-07 | Very High | Negative | Yes | 4 | And transferin onaylanmasına izin verilmemelidir |
| TC-test123-11 | Aktif ve İşlem Yapmaya Uygun Hesaptan Transfer Gerçekleştirilmesi | test123, AC-06, BR-02 | High | Positive | Yes | 1 | Given müşterinin para çıkışı yapacağı hesap 'Aktif' ve herhangi bir işlem kısıtı/blokesi bulunmamaktadır |
| TC-test123-11 | Aktif ve İşlem Yapmaya Uygun Hesaptan Transfer Gerçekleştirilmesi | test123, AC-06, BR-02 | High | Positive | Yes | 2 | When kullanıcı bu hesabı kaynak hesap olarak seçip transfer adımlarını başlatır |
| TC-test123-11 | Aktif ve İşlem Yapmaya Uygun Hesaptan Transfer Gerçekleştirilmesi | test123, AC-06, BR-02 | High | Positive | Yes | 3 | Then hesap durumu kontrolü başarıyla tamamlanmalıdır |
| TC-test123-11 | Aktif ve İşlem Yapmaya Uygun Hesaptan Transfer Gerçekleştirilmesi | test123, AC-06, BR-02 | High | Positive | Yes | 4 | And kullanıcı sonraki transfer adımlarına engelsiz devam edebilmelidir |
| TC-test123-12 | Blokeli veya Pasif Durumdaki Hesaptan Transfer Başlatma Engeli | test123, AC-06, BR-02 | High | Negative | No | 1 | Given müşterinin seçtiği kaynak hesap pasif, kapalı veya borç/adli blokeli durumdadır |
| TC-test123-12 | Blokeli veya Pasif Durumdaki Hesaptan Transfer Başlatma Engeli | test123, AC-06, BR-02 | High | Negative | No | 2 | When kullanıcı bu hesabı seçerek para transferi gerçekleştirmeyi dener |
| TC-test123-12 | Blokeli veya Pasif Durumdaki Hesaptan Transfer Başlatma Engeli | test123, AC-06, BR-02 | High | Negative | No | 3 | Then sistem 'Hesabınız para transferi işlemlerine kapalıdır' uyarısı vermelidir |
| TC-test123-12 | Blokeli veya Pasif Durumdaki Hesaptan Transfer Başlatma Engeli | test123, AC-06, BR-02 | High | Negative | No | 4 | And transfer talebinin işleme alınması engellenmelidir |
| TC-test123-13 | Ek Güvenlik / Doğrulama Adımının Başarıyla Tamamlanması | test123, AC-07, BR-08, NFR-02 | Very High | Positive | Yes | 1 | Given kullanıcı transfer detaylarını onaylayarak ek güvenlik/doğrulama (SMS OTP / Mobil Onay) adımına ulaşmıştır |
| TC-test123-13 | Ek Güvenlik / Doğrulama Adımının Başarıyla Tamamlanması | test123, AC-07, BR-08, NFR-02 | Very High | Positive | Yes | 2 | When kullanıcı geçerli güvenlik kodunu doğru girer ve onaylar |
| TC-test123-13 | Ek Güvenlik / Doğrulama Adımının Başarıyla Tamamlanması | test123, AC-07, BR-08, NFR-02 | Very High | Positive | Yes | 3 | Then güvenlik doğrulaması başarıyla geçilmelidir |
| TC-test123-13 | Ek Güvenlik / Doğrulama Adımının Başarıyla Tamamlanması | test123, AC-07, BR-08, NFR-02 | Very High | Positive | Yes | 4 | And transfer işlemi gerçekleştirilmek üzere banka ana sistemine iletilmelidir |
| TC-test123-14 | Ek Güvenlik Doğrulamasının Başarısız Olması veya İptal Edilmesi | test123, AC-07, BR-08, NFR-02 | Very High | Negative | Yes | 1 | Given kullanıcı güvenlik doğrulama (SMS OTP / Mobil Onay) ekranındadır |
| TC-test123-14 | Ek Güvenlik Doğrulamasının Başarısız Olması veya İptal Edilmesi | test123, AC-07, BR-08, NFR-02 | Very High | Negative | Yes | 2 | When kullanıcı hatalı doğrulama kodu girer veya doğrulama süresi zaman aşımına uğrar |
| TC-test123-14 | Ek Güvenlik Doğrulamasının Başarısız Olması veya İptal Edilmesi | test123, AC-07, BR-08, NFR-02 | Very High | Negative | Yes | 3 | Then sistem 'Doğrulama başarısız' uyarısı göstermelidir |
| TC-test123-14 | Ek Güvenlik Doğrulamasının Başarısız Olması veya İptal Edilmesi | test123, AC-07, BR-08, NFR-02 | Very High | Negative | Yes | 4 | And para transferi işlemi kesinlikle tamamlanmamalı ve işlem durdurulmalıdır |
| TC-test123-15 | Başarılı Transfer Sonrası Benzersiz Referans Numarası ve İşlem Özeti Gösterimi | test123, AC-08, BR-09, NFR-01, NFR-04 | Very High | Positive | Yes | 1 | Given transfer işlemi ve güvenlik adımı eksiksiz tamamlanmıştır |
| TC-test123-15 | Başarılı Transfer Sonrası Benzersiz Referans Numarası ve İşlem Özeti Gösterimi | test123, AC-08, BR-09, NFR-01, NFR-04 | Very High | Positive | Yes | 2 | When sistem işlemi onaylayıp kullanıcıya transfer başarı ekranını sunar |
| TC-test123-15 | Başarılı Transfer Sonrası Benzersiz Referans Numarası ve İşlem Özeti Gösterimi | test123, AC-08, BR-09, NFR-01, NFR-04 | Very High | Positive | Yes | 3 | Then normal sistem koşullarında en geç 5 saniye içinde başarılı sonuç ekranı gösterilmelidir |
| TC-test123-15 | Başarılı Transfer Sonrası Benzersiz Referans Numarası ve İşlem Özeti Gösterimi | test123, AC-08, BR-09, NFR-01, NFR-04 | Very High | Positive | Yes | 4 | And ekranda sistem tarafından üretilmiş benzersiz bir işlem referans numarası (transaction ID) açıkça görüntülenmelidir |
| TC-test123-15 | Başarılı Transfer Sonrası Benzersiz Referans Numarası ve İşlem Özeti Gösterimi | test123, AC-08, BR-09, NFR-01, NFR-04 | Very High | Positive | Yes | 5 | And alıcı IBAN, transfer edilen TL tutarı ve gönderen hesap bilgileri başarıyla listelenmelidir |
| TC-test123-16 | Başarısız Transfer İşleminde Bakiye Düşülmemesi ve Hata Bilgilendirmesi | test123, AC-09, BR-10, NFR-03 | Very High | Negative | Yes | 1 | Given kullanıcının işlem öncesi hesap bakiyesi 5.000 TL'dir |
| TC-test123-16 | Başarısız Transfer İşleminde Bakiye Düşülmemesi ve Hata Bilgilendirmesi | test123, AC-09, BR-10, NFR-03 | Very High | Negative | Yes | 2 | When transfer aşamasında alıcı banka yanıt vermediği veya teknik bir hata oluştuğu için işlem başarısız olur |
| TC-test123-16 | Başarısız Transfer İşleminde Bakiye Düşülmemesi ve Hata Bilgilendirmesi | test123, AC-09, BR-10, NFR-03 | Very High | Negative | Yes | 3 | Then müşteriye 'İşleminiz gerçekleştirilemedi' hata mesajı gösterilmelidir |
| TC-test123-16 | Başarısız Transfer İşleminde Bakiye Düşülmemesi ve Hata Bilgilendirmesi | test123, AC-09, BR-10, NFR-03 | Very High | Negative | Yes | 4 | And müşterinin hesap bakiyesinden transfer tutarı ve masraf ücreti kesinlikle tahsil edilmemeli, bakiye 5.000 TL olarak korunmalıdır |
| TC-test123-17 | Transfer İşleminin Tüm Zorunlu Parametrelerle Sistem Kayıtlarına (Audit Log) Eklenmesi | test123, AC-10, NFR-04 | High | Positive | Yes | 1 | Given kullanıcı tarafından bir para transfer işlemi tetiklenmiştir |
| TC-test123-17 | Transfer İşleminin Tüm Zorunlu Parametrelerle Sistem Kayıtlarına (Audit Log) Eklenmesi | test123, AC-10, NFR-04 | High | Positive | Yes | 2 | When işlem tamamlandığında (başarılı veya başarısız) veritabanı/audit log kayıtları incelenir |
| TC-test123-17 | Transfer İşleminin Tüm Zorunlu Parametrelerle Sistem Kayıtlarına (Audit Log) Eklenmesi | test123, AC-10, NFR-04 | High | Positive | Yes | 3 | Then kaydın müşteri ID, gönderen hesap no, alıcı IBAN, tutar, tarih/saat, işlem referans numarası ve işlem durumunu eksiksiz içerdiği doğrulanmalıdır |
| TC-test123-18 | Mükerrer İstek Gönderiminde Tek Tahsilat Yapılması (Idempotency Kontrolü) | test123, NFR-03, NFR-05 | High | Negative | Yes | 1 | Given kullanıcı onay ekranında transferi tamamlamak üzeredir |
| TC-test123-18 | Mükerrer İstek Gönderiminde Tek Tahsilat Yapılması (Idempotency Kontrolü) | test123, NFR-03, NFR-05 | High | Negative | Yes | 2 | When kullanıcı ağ gecikmesi veya seri tıklama sebebiyle 'Onayla' butonuna ardı ardına birden fazla kez tıklar |
| TC-test123-18 | Mükerrer İstek Gönderiminde Tek Tahsilat Yapılması (Idempotency Kontrolü) | test123, NFR-03, NFR-05 | High | Negative | Yes | 3 | Then sistem idempotency mekanizmasını işleterek yalnızca tek bir transfer emri üretmelidir |
| TC-test123-18 | Mükerrer İstek Gönderiminde Tek Tahsilat Yapılması (Idempotency Kontrolü) | test123, NFR-03, NFR-05 | High | Negative | Yes | 4 | And müşterinin hesabından aynı transfer tutarının mükerrer/çift olarak tahsil edilmesi engellenmelidir |
| TC-test123-19 | Arayüz Lokalizasyon ve Para Birimi Format Doğrulaması (Türkçe/TL) | test123, AC-02, AC-03 | Medium | Positive | No | 1 | Given mobil uygulamanın dili Türkçe olarak ayarlıdır |
| TC-test123-19 | Arayüz Lokalizasyon ve Para Birimi Format Doğrulaması (Türkçe/TL) | test123, AC-02, AC-03 | Medium | Positive | No | 2 | When kullanıcı yeni alıcıya para transferi adımlarını görüntüler |
| TC-test123-19 | Arayüz Lokalizasyon ve Para Birimi Format Doğrulaması (Türkçe/TL) | test123, AC-02, AC-03 | Medium | Positive | No | 3 | Then tüm etiketlerin, butonların ve uyarı metinlerinin doğru Türkçe karakter ve dilbilgisi ile görüntülendiği doğrulanmalıdır |
| TC-test123-19 | Arayüz Lokalizasyon ve Para Birimi Format Doğrulaması (Türkçe/TL) | test123, AC-02, AC-03 | Medium | Positive | No | 4 | And IBAN alanında 'TR' ön eki ve 4'erli blok gruplama maskesi yer almalıdır |
| TC-test123-19 | Arayüz Lokalizasyon ve Para Birimi Format Doğrulaması (Türkçe/TL) | test123, AC-02, AC-03 | Medium | Positive | No | 5 | And tutar formatında binlik ayıracın nokta (.), ondalık ayıracın virgül (,) ve para biriminin 'TL' veya '₺' simgesi olduğu teyit edilmelidir |

</details>

---

## 🧠 Design Decisions & Trade-offs

| Architectural Decision | Rationale | Trade-off & Mitigation |
| --- | --- | --- |
| **Multi-Stage AI Iterator Pipeline vs. Single Prompt** | Isolating task indexing, AI language detection, LLM scenario generation, and Python parsing prevents context drift across multi-ticket batches. | Slightly higher latency per run; mitigated by per-task iteration and deterministic downstream formatting. |
| **Strict JSON Schema + Fallback Branch** | Free-text LLM output breaks CSV generation and TMS imports. Enforcing JSON guarantees uniform columns and parseable steps. | Strict schemas can fail on malformed model output; mitigated via a dedicated failure/fallback recovery branch. |
| **Mandatory AC / BR / NFR Reference Tagging** | Forces every requirement ID into at least one dedicated scenario—eliminating summarization gaps on security, BVA, and idempotency. | Produces larger suites on broad specs; mitigated by explicit `Priority` and `Regression` flags for execution filtering. |
| **Client-Side UTF-8 BOM CSV (Base64 Data URI)** | Zero external file storage or plugin dependency—sensitive enterprise specs stay inside the controlled workflow while Excel renders Turkish characters cleanly. | Browser download size ceiling on massive suites; mitigated by task-key batching. |

---

## 📊 Workflow Impact (Before vs. After)

| QA Dimension | Traditional Manual Authoring | AI-Powered Generation Engine |
| --- | --- | --- |
| **Draft Turnaround** | Repetitive manual authoring from scratch each sprint | Rapid first-pass structured suite ready for QA engineer review |
| **Requirement Traceability** | Prone to missed edge cases or implicit AC coverage | Explicit `AC` / `BR` / `NFR` reference mapping on every test case |
| **ISTQB Edge-Case Depth** | Dependent on reviewer time and individual habits | Consistently generates BVA, negative, blocked-state, OTP, audit-log, and idempotency cases |
| **TMS Readiness** | Manual reformatting for Excel / Jira Xray / TestRail | One-click UTF-8 BOM CSV directly aligned with bulk-import schemas |
| **Multilingual Consistency** | Mixed phrasing and inconsistent Gherkin structure | Automatic AI language detection (TR/EN) with standardized `Given / When / Then / And` keywords |

---

## 👤 Author & Live Walkthrough

**Murat Puralıgil** — Staff Software QA Engineer | ISTQB® CTFL | Test & Business Analysis | AI Agents & Automation

- **Email:** [muratpuraligil@gmail.com](mailto:muratpuraligil@gmail.com)
- **LinkedIn:** [linkedin.com/in/murat-puralıgil-720aa132](https://www.linkedin.com/in/murat-pural%C4%B1gil-720aa132)
- **GitHub:** [github.com/muratpuraligil](https://github.com/muratpuraligil)

> **Intellectual Property Notice:** © 2026 Murat Puralıgil. All Rights Reserved. This repository contains architectural documentation and anonymized sample outputs for portfolio and technical interview review only. Underlying workflow definitions, prompts, and parser code are proprietary and available for live walkthrough upon request.
