[🇬🇧 English](README.md) | [🇹🇷 Türkçe](README.tr.md)

---

# 🧪 Yapay Zeka Destekli Test Senaryosu Üretim Motoru
> **Kurumsal QA Vaka Analizi ve Ajan İş Akışı Mimarisi**

[![Durum: Kullanıma Hazır](https://img.shields.io/badge/Durum-Kullan%C4%B1ma%20Haz%C4%B1r-success.svg)](#)
[![Kod Tabanı: Özel Mülkiyet](https://img.shields.io/badge/Kod%20Taban%C4%B1-%C3%96zel%20M%C3%BClkiyet%20(Talep%20%C3%9Czerine%20Demo)-blue.svg)](#)
[![Teknoloji: Dify / LLM / Python / Jira API](https://img.shields.io/badge/Teknoloji-Dify%20Workflow%20%7C%20LLM%20%7C%20Python%20%7C%20Jira%20API-orange.svg)](#)
[![Standart: ISTQB CTFL | BDD Gherkin](https://img.shields.io/badge/Standart-ISTQB%C2%AE%20CTFL%20%7C%20BDD%20Gherkin-6f42c1.svg)](#)

İş analizlerini ve gereksinim dokümanlarını otomatik olarak yapılandırılmış, koşuma hazır test setlerine dönüştüren yapay zeka destekli kurumsal QA iş akışıdır. Test ekipleri **Jira analiz kayıtlarını**, **yükledikleri analiz dokümanlarını** veya **doğrudan gereksinim metinlerini** sisteme vererek; hedef platforma (`Web UI`, `Mobile UI`, `API`) uygun, standart **BDD (Gherkin)** test senaryoları üretebilir.

---

## 🎯 Çözülen Problemler
- **Manuel Yazım Darboğazı:** Uzun analiz dokümanlarından pozitif, negatif, sınır değer ve fonksiyonel olmayan senaryoları tek tek yazmak her sprintte ciddi efor gerektirir.
- **Yapay Zeka Özetleme Kör Noktaları:** Kontrolsüz promptlar gereksinimleri özetleme eğiliminde olduğundan kritik uç durumları (bloke hesap, oturum zaman aşımı, denetim logları, idempotency, bakiye bütünlüğü) atlayabilir.
- **Format ve İzlenebilirlik Tutarsızlığı:** Manuel hazırlanan senaryolarda şablon, önceliklendirme ve gereksinim izlenebilirliği ekip içinde farklılık gösterebilir.

---

## ⚙️ Esnek Girdiler ve ISTQB Uyumlu Kapsam
- **Öncelik Sıralı 3 Girdi Kaynağı:**
  1. **Doküman Yükleme:** `.docx` / `.doc` iş analizi dosyaları.
  2. **Doğrudan Metin:** Yapıştırılan analiz metni veya kabul kriterleri.
  3. **Jira Entegrasyonu:** Tek veya birden fazla Task Key üzerinden Jira REST API ile analiz içeriğinin otomatik çekilmesi.
- **Platforma Duyarlı Üretim:** Test adımlarını ve doğrulamalarını `Web UI`, `Mobile UI` veya `API` profiline göre şekillendirir.
- **ISTQB® CTFL Test Tasarım Teknikleri:** Mutlu yol (Pozitif) ve Negatif/Hata Yönetimi yanında **Denklik Sınıfları (EP)**, **Sınır Değer Analizi (BVA)**, **Durum Geçişi / Hesap Durumu**, **Güvenlik ve Kimlik Doğrulama** ile **Fonksiyonel Olmayan Gereksinimleri (NFR)** (yanıt süresi, audit log, idempotency, yerelleştirme) sistematik biçimde kapsar.
- **%100 Gereksinim İzlenebilirliği (`AC / BR / NFR`):** Analizdeki her **Kabul Kriteri (`AC`)**, **İş Gereksinimi (`BR`)** ve **Fonksiyonel Olmayan Gereksinim (`NFR`)** kimliğini en az bir müstakil test senaryosuna referans etiketiyle bağlar.
- **Standart TMS Şeması:** `Test ID`, `Test Title`, `References`, `Priority`, `Type (Positive/Negative)`, `Regression`, `Step No` ve numaralı Gherkin adımlarını (`Given / When / Then / And`) eksiksiz üretir.

---

## 🏗️ Sistem Mimarisi ve İş Akışı

```mermaid
flowchart TB
    subgraph Inputs["1. Öncelik Sıralı Girdiler ve Bağlam"]
        I1["📄 Analiz Dokümanı (.docx / .doc)"]
        I2["📝 Doğrudan Gereksinim / AC Metni"]
        I3["🔗 Jira REST API (Tekli / Çoklu Task Key)"]
        P["🎯 Hedef Platform Profili (Web UI / Mobile UI / API)"]
    end

    I1 & I2 & I3 --> R["📥 Girdi Yönlendirici ve İçerik Çıkarıcı"]
    P --> G

    subgraph Iterator["2. Görev Bazlı Yapay Zeka İşleme Döngüsü (Dify LLM Iterator)"]
        R --> IDX["🗂️ Task Key İndeksleyici"]
        IDX --> LANG["🧠 AI / LLM: Otomatik Dil Algılama"]
        LANG --> G["🤖 AI / LLM: Test Senaryosu Üretici (ISTQB Teknikleri + %100 AC/BR/NFR İzlenebilirliği)"]
        G --> VAL{"🛡️ Katı JSON Şema Doğrulayıcı"}
        VAL -- "Geçerli JSON" --> FMT["⚙️ Yapılandırılmış Python Ayrıştırıcı ve BDD Biçimlendirici"]
        VAL -- "Şema Uyumsuzluğu" --> FB["🔁 Hata / Yedek Dalı (Fallback)"]
        FB --> FMT
    end

    subgraph Outputs["3. Kurumsal QA Çıktıları"]
        FMT --> CARD["📋 Okunabilir BDD Senaryo Kartları"]
        FMT --> TBL["📊 Adım Bazlı İzlenebilirlik Tablosu"]
        FMT --> CSV["📥 İstemci Taraflı UTF-8 BOM CSV (Excel / Jira Xray / TestRail)"]
    end

    classDef aiNode fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0f172a
    class LANG,G aiNode
```

*Not: Mavi ile vurgulanan düğümler (`AI / LLM: Otomatik Dil Algılama` ve `AI / LLM: Test Senaryosu Üretici`) Dify üzerinde çalışan **yapay zeka (LLM) destekli aşamaları**; diğer düğümler ise deterministik yönlendirme, katı JSON şema doğrulama, hata kurtarma ve Test Yönetim Sistemi (TMS) dışa aktarım katmanlarını temsil eder.*

---

## 📸 Çıktıdan Örnek Ekran Görüntüleri ve Tablo
<img width="1552" height="867" alt="image" src="https://github.com/user-attachments/assets/a8df5636-04eb-478b-bfd7-e1ae256d7bce" />
<img width="1832" height="800" alt="Dify Studio iş akışı önizlemesi ve AC, BR, NFR referanslarıyla üretilmiş TC-TEST-123-15 negatif BDD test senaryosu kartı" src="https://github.com/user-attachments/assets/87d86b25-2ec0-4eac-bf96-8a0440e4d562" />

*Şekil 1: Dify Studio akış önizlemesi (Task Key İndeksleyici, AI/LLM Otomatik Dil Algılama, hata/yedek dallı AI/LLM Üretici) ve `AC-09`, `BR-10`, `NFR-03` referanslarıyla eşleştirilmiş negatif BDD senaryo kartı.*

<img width="1827" height="816" alt="Excel incelemesi ve Jira Xray, Zephyr veya TestRail toplu içe aktarımı için hazırlanmış adım bazlı BDD test senaryosu tablosu" src="https://github.com/user-attachments/assets/cacb3283-a52f-4cb8-a4f9-dd5a1d0ae6e3" />

*Şekil 2: Doğrudan Excel incelemesi ve kurumsal Test Yönetim Araçlarına (Jira Xray, Zephyr, TestRail) toplu içe aktarım için yapılandırılmış adım bazlı tablo görünümü.*

<details>
<summary><strong>📋 Üretilen Örnek Test Setinin Tamamı (19 Test Senaryosu / 76 Adım — Mobil Bankacılık Para Transferi)</strong></summary>

*Anonimleştirilmiş bir mobil bankacılık para transferi analiz setinden (`AC-01`–`AC-10`, `BR-01`–`BR-10`, `NFR-01`–`NFR-05`) üretilen çıktı örneği; alan terminolojisine uygun doğal Türkçe ifadelerle standart Gherkin anahtar kelimelerini birleştirir.*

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

## 🧠 Mimari Kararlar ve Dengeler (Design Decisions & Trade-offs)

| Mimari Karar | Gerekçe | Denge ve Önlem |
| --- | --- | --- |
| **Tek Prompt Yerine Çok Aşamalı AI Iterator Akışı** | Task indeksleme, AI dil algılama, LLM senaryo üretimi ve Python ayrıştırma adımlarını ayırmak çoklu Jira kaydında bağlam kaymasını önler. | Çalıştırma başına gecikme bir miktar artar; görev bazlı döngü ve deterministik çıktı biçimlendirme ile dengelenir. |
| **Katı JSON Şema Zorunluluğu + Fallback Dalı** | Serbest metin LLM çıktıları CSV üretimini ve TMS aktarımını bozar; katı JSON tek tip sütun ve ayrıştırılabilir adım sağlar. | Hatalı model çıktısında şema kırılabilir; özel hata/yedek (fallback) dalı ile güvenli işlenir. |
| **Zorunlu AC / BR / NFR Referans Eşleştirmesi** | Her gereksinim kimliğinin en az bir senaryoya bağlanmasını zorunlu kılar; güvenlik, BVA ve idempotency kör noktalarını kapatır. | Geniş analizlerde senaryo sayısı artar; koşum filtrelemesi için `Priority` ve `Regression` alanlarıyla yönetilir. |
| **İstemci Taraflı UTF-8 BOM CSV (Base64 Data URI)** | Harici depolama veya eklenti bağımlılığı olmadan hassas kurumsal analizler kontrollü akışta kalır; Türkçe karakterler Excel'de sorunsuz açılır. | Çok büyük setlerde tarayıcı indirme sınırı oluşabilir; Task Key bazlı bölme ile önlenir. |

---

## 📊 İş Akışı Etkisi (Öncesi / Sonrası)

| QA Boyutu | Geleneksel Manuel Yazım | Yapay Zeka Destekli Üretim Motoru |
| --- | --- | --- |
| **İlk Taslak Süresi** | Her sprintte sıfırdan tekrarlı manuel yazım | QA mühendisi incelemesine hazır, hızlı ve yapılandırılmış ilk test seti |
| **Gereksinim İzlenebilirliği** | Uç durumların veya örtük kabul kriterlerinin atlanma riski | Her senaryoda açık `AC` / `BR` / `NFR` referans etiketi |
| **ISTQB Uç Durum Derinliği** | İnceleyen kişinin zamanına ve alışkanlıklarına bağlı | BVA, negatif, blokeli hesap, OTP, audit log ve idempotency senaryolarında tutarlı üretim |
| **TMS Uyumluluğu** | Excel / Jira Xray / TestRail için manuel formatlama | Toplu içe aktarım şemasına uyumlu tek tıkla UTF-8 BOM CSV |
| **Çok Dilli Tutarlılık** | Karışık ifade ve tutarsız Gherkin yapısı | Otomatik AI dil algılama (TR/EN) + standart `Given / When / Then / And` anahtar kelimeleri |

---

## 👤 Yazar ve Canlı Demo Talebi

**Murat Puralıgil** — Staff Software QA Engineer | ISTQB® CTFL | Test & Business Analysis | AI Agents & Automation

- **E-posta:** [muratpuraligil@gmail.com](mailto:muratpuraligil@gmail.com)
- **LinkedIn:** [linkedin.com/in/murat-puralıgil-720aa132](https://www.linkedin.com/in/murat-pural%C4%B1gil-720aa132)
- **GitHub:** [github.com/muratpuraligil](https://github.com/muratpuraligil)

> **Fikri Mülkiyet Bildirimi:** © 2026 Murat Puralıgil. Tüm Hakları Saklıdır. Bu depo yalnızca portföy ve teknik mülakat incelemesi amacıyla mimari dokümantasyon ve anonimleştirilmiş örnek çıktılar içerir. İş akışı tanımları, promptlar ve ayrıştırıcı kodlar özel mülkiyettir; talep üzerine canlı inceleme (walkthrough) yapılabilir.
