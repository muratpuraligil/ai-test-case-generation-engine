[🇬🇧 English](#-ai-powered-test-case-generation-engine) | [🇹🇷 Türkçe](#-yapay-zeka-destekli-test-senaryosu-üretim-motoru)

---

# 🧪 AI-Powered Test Case Generation Engine
> **Enterprise QA Case Study & Workflow Overview**

[![Status: Production Ready](https://img.shields.io/badge/Status-Production%20Ready-success.svg)](#)
[![Codebase: Private IP](https://img.shields.io/badge/Codebase-Private%20IP%20(On%20Demand)-blue.svg)](#)
[![Tech: Dify / LLM / Python / Jira API](https://img.shields.io/badge/Tech-Dify%20Workflow%20%7C%20LLM%20%7C%20Python%20%7C%20Jira%20API-orange.svg)](#)

An AI-powered test design workflow that turns business requirements into structured, ready-to-execute test cases. QA teams can provide **Jira analysis issues**, **uploaded requirement documents**, or **plain analysis text**, and the engine automatically generates standardized **BDD (Gherkin)** test suites tailored to the target platform (`Web UI`, `Mobile UI`, or `API`).

---

## 🎯 The Problem
- **Manual Effort:** QA teams spend significant sprint time writing repetitive positive, negative, and boundary test cases from long analysis documents.
- **Coverage Gaps:** Unconstrained AI prompts tend to summarize requirements and skip critical edge cases (e.g., blocked accounts, audit logs, idempotency, security checks).
- **Inconsistent Format:** Manually authored scenarios often vary in structure, priority tagging, and requirement traceability.

---

## ⚙️ Flexible Input & Coverage
- **3 Input Modes (Priority-Based):**
  1. **Uploaded Documents:** `.docx` / `.doc` business analysis files.
  2. **Direct Text:** Pasted requirements or acceptance criteria.
  3. **Jira Integration:** Automatic issue description fetch via Jira REST API using one or more Task Keys.
- **Platform-Aware Generation:** Adapts test steps to `Web UI`, `Mobile UI`, or `API`.
- **Standardized Schema:** Produces `Test ID`, `Test Title`, `References`, `Priority`, `Type (Positive/Negative)`, `Regression`, and numbered Gherkin steps (`Given / When / Then / And`).

---

## 🏗️ System Architecture & Workflow

```mermaid
flowchart LR
    A["📄 Docx / Text / Jira Task Key"] --> B["📥 Input Router & Content Extractor"]
    B --> C["🌐 Automatic Language Detector"]
    C --> D["🤖 LLM Test Case Generator (100% AC Traceability)"]
    D --> E["🛡️ Structured JSON Parser & Formatter"]
    E --> F["📋 Readable BDD Cards & Summary Table"]
    E --> G["📥 One-Click Excel / CSV Download (TMS Ready)"]
```

### Sample Output Screenshots
<img width="1832" height="800" alt="image" src="https://github.com/user-attachments/assets/87d86b25-2ec0-4eac-bf96-8a0440e4d562" />
<img width="1827" height="816" alt="image" src="https://github.com/user-attachments/assets/cacb3283-a52f-4cb8-a4f9-dd5a1d0ae6e3" />

### 💡 Key Architectural Highlights
- **100% Acceptance Criteria Traceability:** Maps every Acceptance Criterion (`AC`), Business Requirement (`BR`), and Non-Functional Requirement (`NFR`) to at least one dedicated test case—eliminating summarization blind spots.
- **Strict Schema Enforcement:** Enforces a deterministic JSON output structure to avoid broken formatting or unparseable steps.
- **Client-Side Export & Enterprise TMS Readiness:** Generates UTF-8 BOM encoded CSV files directly via Base64 Data URI with zero external plugin or storage dependency. The tabular schema is ready for Excel viewing and bulk import into enterprise Test Management Systems (Jira Xray, Zephyr, TestRail).
- **Localization-Aware BDD:** Automatically detects the source analysis language (e.g., Turkish or English) and writes scenario descriptions in that language while keeping Gherkin keywords standardized.

---

# 🧪 Yapay Zeka Destekli Test Senaryosu Üretim Motoru
> **Kurumsal QA Vaka Analizi ve İş Akışı Mimarisi**

[![Durum: Kullanıma Hazır](https://img.shields.io/badge/Durum-Kullan%C4%B1ma%20Haz%C4%B1r-success.svg)](#)
[![Kod Tabanı: Özel Mülkiyet](https://img.shields.io/badge/Kod%20Taban%C4%B1-%C3%96zel%20M%C3%BClkiyet%20(Talep%20%C3%9Czerine)-blue.svg)](#)
[![Teknoloji: Dify / LLM / Python / Jira API](https://img.shields.io/badge/Teknoloji-Dify%20Workflow%20%7C%20LLM%20%7C%20Python%20%7C%20Jira%20API-orange.svg)](#)

İş analizlerini ve gereksinim dokümanlarını otomatik olarak standart test senaryolarına dönüştüren yapay zeka destekli bir QA iş akışıdır. Test ekipleri **Jira analiz kayıtlarını**, **yükledikleri iş analizi dokümanlarını** veya **doğrudan gereksinim metinlerini** sisteme vererek; hedef platforma (`Web UI`, `Mobile UI`, `API`) uygun, çalıştırılmaya hazır **BDD (Gherkin)** test setleri üretebilir.

---

## 🎯 Çözülen Problemler
- **Manuel İş Yükü:** Uzun analiz dokümanlarından pozitif, negatif ve sınır değer senaryolarını tek tek yazmak her sprintte ciddi zaman alır.
- **Kapsama Kör Noktaları:** Kontrolsüz yapay zeka promptları analizleri özetleme eğiliminde olduğu için kritik kabul kriterlerini ve uç durumları (bloke hesap, denetim logları, idempotency, güvenlik kontrolleri) atlayabilir.
- **Format Tutarsızlığı:** Manuel hazırlanan test senaryolarında şablon, önceliklendirme ve gereksinim izlenebilirliği ekip içinde farklılık gösterebilir.

---

## ⚙️ Esnek Girdi ve Kapsama Özellikleri
- **Öncelik Sıralı 3 Girdi Kaynağı:**
  1. **Doküman Yükleme:** `.docx` / `.doc` iş analizi dosyaları.
  2. **Doğrudan Metin:** Yapıştırılan analiz metni veya kabul kriterleri.
  3. **Jira Entegrasyonu:** Bir veya birden fazla Task Key üzerinden Jira REST API ile analiz içeriğinin otomatik çekilmesi.
- **Ortama Duyarlı Üretim:** Test adımlarını seçilen ortama (`Web UI`, `Mobile UI`, `API`) göre şekillendirir.
- **Standart Çıktı Şeması:** `Test ID`, `Test Title`, `References`, `Priority`, `Type (Positive/Negative)`, `Regression` ve numaralı Gherkin adımlarını (`Given / When / Then / And`) eksiksiz üretir.

---

## 🏗️ Sistem Mimarisi ve İş Akışı

```mermaid
flowchart LR
    A["📄 Docx / Metin / Jira Task Key"] --> B["📥 Girdi Yönlendirici ve İçerik Çıkarıcı"]
    B --> C["🌐 Otomatik Dil Algılama"]
    C --> D["🤖 LLM Test Case Üretici (%100 AC İzlenebilirliği)"]
    D --> E["🛡️ Yapılandırılmış JSON Ayrıştırıcı ve Biçimlendirici"]
    E --> F["📋 Okunabilir BDD Kartları ve Özet Tablo"]
    E --> G["📥 Tek Tıkla Excel / CSV İndirme (TMS Uyumlu)"]
```

### Çıktıdan Örnek Ekran Görüntüleri
<img width="1832" height="800" alt="image" src="https://github.com/user-attachments/assets/87d86b25-2ec0-4eac-bf96-8a0440e4d562" />
<img width="1827" height="816" alt="image" src="https://github.com/user-attachments/assets/cacb3283-a52f-4cb8-a4f9-dd5a1d0ae6e3" />

### 💡 Öne Çıkan Mimari Özellikler
- **%100 Kabul Kriteri İzlenebilirliği:** Analizdeki her Kabul Kriteri (`AC`), İş Gereksinimi (`BR`) ve Fonksiyonel Olmayan Gereksinim (`NFR`) için referans etiketli, müstakil test senaryoları üreterek özetleme kaynaklı kör noktaları ortadan kaldırır.
- **Katı Şema Güvencesi:** Deterministik JSON çıktı yapısıyla format bozulmalarını ve ayrıştırılamayan adım üretimini engeller.
- **İstemci Taraflı Dışa Aktarım ve TMS Uyumluluğu:** Harici eklenti veya bulut depolama bağımlılığı olmadan, doğrudan tarayıcı üzerinden (Base64 Data URI) UTF-8 BOM destekli CSV çıktısı üretir. Oluşan tablo Excel'de sorunsuz açıldığı gibi Jira Xray, Zephyr ve TestRail gibi test yönetim araçlarına toplu içe aktarıma (Bulk Import) da hazırdır.
- **Yerelleştirme Uyumlu BDD:** Analizin yazıldığı dili (Türkçe, İngilizce vb.) otomatik algılar; senaryo açıklamalarını alan terminolojisine uygun doğal dilde yazarken uluslararası Gherkin anahtar kelimelerini (`Given / When / Then / And`) standart biçimde korur.
