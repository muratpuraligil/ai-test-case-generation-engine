[EN]

# 🧪 Autonomous AI Test Case & Scenario Generation Engine
> **Enterprise QA Case Study & Architecture Overview**

[![Status: Enterprise Ready](https://img.shields.io/badge/Status-Enterprise%20Ready-success.svg)](#)
[![Access: On Demand](https://img.shields.io/badge/Codebase-Private%20IP%20(On%20Demand)-blue.svg)](#)
[![Stack: Python / MCP / Pydantic](https://img.shields.io/badge/Tech-Python%20%7C%20MCP%20%7C%20Pydantic%20%7C%20Xray-orange.svg)](#)

An end-to-end, LLM-powered test design automation framework built to eliminate manual test creation bottlenecks. The system parses PRDs, OpenAPI/Swagger specifications, and Figma user flows to generate production-ready **Gherkin (BDD)** test suites, integration test matrices, and direct sync payloads for enterprise test management platforms.

---

## 🎯 The Business & Technical Problem
- **Manual Overhead:** QA teams spend 30-40% of sprint time manually writing boilerplate Given-When-Then scenarios and boundary checks.
- **Contract Drift:** Frequent API schema updates lead to outdated regression test sets.
- **Hallucination Risk:** Standard LLMs produce unparseable test steps with invalid parameters if unconstrained.

---

## 🏗️ System Architecture & Workflow

```mermaid
flowchart LR
    A["📄 PRD / Docx / Jira User Story"] --> B["📥 Document Extractor & Normalizer"]
    B --> C["🌐 Language & Context Detector"]
    C --> D["🤖 Test Case Generator (100% AC Traceability)"]
    D --> E{"🛡️ Output Parser & Validator"}
    E -- "Retry / Fix" --> D
    E -- "Passed" --> F["📊 Multi-Format Exporter"]
    F --> G["📥 Excel / CSV Instant Download"]
    F --> H["☁️ Xray / Jira API Sync"]
```

a sample screenshot from the output:
<img width="1832" height="800" alt="image" src="https://github.com/user-attachments/assets/87d86b25-2ec0-4eac-bf96-8a0440e4d562" />
<img width="1827" height="816" alt="image" src="https://github.com/user-attachments/assets/cacb3283-a52f-4cb8-a4f9-dd5a1d0ae6e3" />

### 💡 Key Architectural Highlights

* **100% Acceptance Criteria Traceability:** Eliminates LLM summarization bias by enforcing strict 1:1 test case mapping against every defined Acceptance Criteria (AC-01 through AC-10+) with zero blindspots.
* **Deterministic Contract Enforcement:** Guarantees strict JSON schema outputs, eliminating markdown fence formatting hallucinations.
* **Client-Side Export & Enterprise TMS Readiness:** Generates instant UTF-8 BOM encoded CSV files directly in browser memory (Base64 Data URI), bypassing cloud storage permissions. Beyond standard spreadsheet viewing, the data schema is pre-normalized for direct bulk import into enterprise Test Management Systems (TMS) such as Jira Xray, Zephyr, and TestRail.
* **Localization-Aware BDD:** Preserves native domain language (e.g., Turkish financial terminology) while maintaining standardized international Gherkin syntax.

[TR]

# 🧪 Otonom Yapay Zeka Test Senaryosu ve Tasarım Motoru
> **Kurumsal QA Vaka Analizi ve Sistem Mimarisi**

[![Durum: Kurumsal Kullanıma Hazır](https://img.shields.io/badge/Durum-Kurumsal%20Haz%C4%B1r-success.svg)](#)
[![Erişim: Talep Doğrultusunda](https://img.shields.io/badge/Kod%20Taban%C4%B1-Özel%20Mülkiyet%20(Talep%20Üzerine)-blue.svg)](#)
[![Teknoloji: Python / MCP / Pydantic](https://img.shields.io/badge/Teknoloji-Python%20%7C%20MCP%20%7C%20Pydantic%20%7C%20Xray-orange.svg)](#)

Manuel test senaryosu hazırlığındaki iş yükünü ve süreç tıkanıklıklarını ortadan kaldırmak amacıyla geliştirilmiş, LLM destekli uçtan uca bir test otomasyon çerçevesidir. Sistem; analiz dokümanlarını (PRD), OpenAPI/Swagger tanımlarını ve kullanıcı akışlarını çözümleyerek prodüksiyona hazır **Gherkin (BDD)** test paketleri, entegrasyon matrisleri ve kurumsal test yönetim araçlarıyla doğrudan senkronize olabilen veri paketleri üretir.

---

## 🎯 Çözülen İş ve Mühendislik Problemleri
- **Manuel İş Yükü:** QA ekipleri sprint sürelerinin %30-40'ını şablon Given-When-Then senaryoları ve sınır değer kontrolleri yazmakla geçirir.
- **İzlenebilirlik ve Kapsama Boşlukları:** Standart yapay zeka modelleri, serbest özetleme eğilimleri nedeniyle kritik kabul kriterlerini ve uç durumları (bloke hesap, denetim logları, idempotency) atlayarak riskli test kör noktaları oluşturur.
- **Sözleşme Uyuşmazlığı (Contract Drift):** Sık değişen API şemaları ve iş kuralları, regresyon test setlerinin hızla güncelliğini yitirmesine yol açar.
- **Halüsinasyon Riski:** Kısıtlanmamış LLM'ler, ayrıştırılamayan test adımları ve geçersiz parametreler üreterek otomasyonu kırabilir.

---

## 🏗️ Sistem Mimarisi ve İş Akışı

```mermaid
flowchart LR
    A["📄 PRD / Docx / Jira User Story"] --> B["📥 Doküman Çözümleme ve Normalizasyon"]
    B --> C["🌐 Dil ve Bağlam Algılama"]
    C --> D["🤖 Test Case Üretici (%100 AC İzlenebilirliği)"]
    D --> E{"🛡️ Çıktı Ayrıştırıcı ve Doğrulayıcı"}
    E -- "Yeniden Dene / Düzelt" --> D
    E -- "Başarılı" --> F["📊 Çoklu Format Dışa Aktarıcı"]
    F --> G["📥 Tek Tıkla Excel / CSV İndirme"]
    F --> H["☁️ Xray / Jira API Senkronizasyonu"]
```

Çıktıdan örnek bir ekran görüntüsü:
<img width="1832" height="800" alt="image" src="https://github.com/user-attachments/assets/87d86b25-2ec0-4eac-bf96-8a0440e4d562" />
<img width="1827" height="816" alt="image" src="https://github.com/user-attachments/assets/cacb3283-a52f-4cb8-a4f9-dd5a1d0ae6e3" />

### 💡 Öne Çıkan Mimari Özellikler

* **%100 Kabul Kriteri İzlenebilirliği:** Tanımlanan her bir Kabul Kriterine (AC-01'den AC-10+'a kadar) birebir karşılık gelen müstakil bir test senaryosu üreterek LLM'lerin özetleme zaafını ve test kör noktalarını tamamen ortadan kaldırır.
* **Deterministik Şema Güvencesi:** Katı JSON şeması kurallarıyla Markdown blok kirliliğini ve format halüsinasyonlarını engeller.
* **İstemci Taraflı Dışa Aktarım & Kurumsal TMS Uyumluluğu:** Bulut depolama izinlerine ve yetki kısıtlarına takılmadan, doğrudan tarayıcı belleği (Base64 Data URI) üzerinden UTF-8 BOM destekli CSV üretir. Üretilen veri şeması; salt bir Excel tablosu olmanın ötesinde, Jira Xray, Zephyr, TestRail gibi kurumsal test yönetim araçlarına (TMS) doğrudan toplu içe aktarım (Bulk Import) yapmaya hazır normalize formatta sunulur.
* **Yerelleştirme Uyumlu BDD:** Türkçe iş ve bankacılık terminolojisini korurken, uluslararası standart Given-When-Then Gherkin sentaksını eksiksiz muhafaza eder.
