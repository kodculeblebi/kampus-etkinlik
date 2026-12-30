# Kampüs Etkinlik – Üniversite Etkinlik Yönetim Sistemi

Kampüs Etkinlik, Düzce Üniversitesi kampüsündeki etkinliklerin duyurulması, yönetilmesi, onaylanması ve katılımcı kayıtlarının takip edilmesi amacıyla hazırlanan YBS 471 dönem projesidir. Proje çalışması dört Sprint boyunca Scrum yaklaşımıyla yürütülmüştür.

> **Prototip durumu:** Üye kaydı, giriş, kullanıcı paneli ve çıkış gerçek veritabanıyla çalışıyor. Ana sayfadaki etkinlikler örnek veri, "Kayıt Ol" butonu demo mesajı gösteriyor. Onay, QR yoklama, rapor ve PDF belge kodlanmadı. Ayrıntılar için [`setup-and-known-limitations.md`](docs/project-management/setup-and-known-limitations.md) dosyasına bakın.

## Proje bilgileri

| Alan | Bilgi |
|---|---|
| Proje | Kampüs Etkinlik – Üniversite Etkinlik Yönetim Sistemi |
| Ders | YBS 471 – Yazılım Yönetimi |
| Takım | 404 NOT FOUND ERROR |
| Yöntem | Scrum |
| Proje takip aracı | Jira (Proje anahtarı: `KET`) |
| Kod deposu | GitHub |
| Sprint sayısı | 4 |

## Amaç ve kapsam

Sistem için hedeflenen temel süreçler şunlardır:

- Etkinlik oluşturma ve başvuru/onay süreçlerinin yönetilmesi.
- Öğrencilerin onaylı etkinlikleri listeleyip filtreleyebilmesi.
- Etkinlik kayıt ve iptal işlemlerinin yürütülmesi ve kontenjanın takip edilmesi.
- QR kod ile katılım doğrulaması.
- Katılım raporu ve PDF katılım belgesi oluşturulması.

Bu maddeler proje hedeflerini açıklar; her birinin mevcut kodda tamamlandığı anlamına gelmez. Gerçekleşme durumu Jira kayıtları ve uygulama testleriyle doğrulanmalıdır.

## Ekip ve rol dağılımı

| Ekip üyesi | Sprint 1–2 | Sprint 3–4 | Ek sorumluluk |
|---|---|---|---|
| Adem | Geliştirici | Product Owner | GitHub ve proje koordinasyonu |
| Dilşah | Product Owner | Geliştirici | Backlog ve kabul kriterleri |
| Hasan Nail | Scrum Master | Geliştirici | Jira ve toplantı kayıtları |
| Büşra | Geliştirici | Scrum Master | Test/QA ve risk kayıtları |

## Sprint takvimi

| Sprint | Tarih | Ana hedef |
|---|---|---|
| Sprint 1 | 18.11.2026–24.11.2026 | Kullanıcı girişi, roller ve etkinlik oluşturma gereksinimleri |
| Sprint 2 | 25.11.2026–01.12.2026 | Etkinlik onay/ret, listeleme ve kayıt/iptal süreçleri |
| Sprint 3 | 02.12.2026–08.12.2026 | QR bilet, yoklama ve etkinlik düzenleme |
| Sprint 4 | 09.12.2026–15.12.2026 | Raporlama, sertifika ve filtreleme |

Sprint sonuçları, tamamlanan Story Point değerleri ve test sonuçları için ilgili Sprint belgeleri ve Jira kayıtları esas alınmalıdır.

## Depo yapısı

```text
kampus-etkinlik/
├── README.md
├── sprint-1/
│   ├── planning.md
│   ├── standup-log.md
│   ├── review.md
│   └── retrospective.md
├── sprint-2/
│   ├── planning.md
│   ├── standup-log.md
│   ├── review.md
│   └── retrospective.md
├── sprint-3/
│   ├── planning.md
│   ├── standup-log.md
│   ├── review.md
│   └── retrospective.md
├── sprint-4/
│   ├── planning.md
│   ├── standup-log.md
│   ├── review.md
│   └── retrospective.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/ci.yml
├── design/
│   ├── mobil-takvim-ekrani.png
│   └── qr-yoklama-ekrani.png
├── docs/
│   ├── ai-usage.md
│   ├── risk-register.md
│   ├── kriz-yonetimi.md
│   ├── test-senaryolari.md
│   ├── cocomo.md, dora-metrikleri.md, paydas-analizi.md ve diğerleri
│   └── project-management/
└── src/
    ├── index.html
    ├── app.js
    ├── style.css
    ├── giris.html
    ├── giris.php
    ├── kayit.html
    ├── kayit.php
    ├── panel.php
    ├── cikis.php
    ├── config.php
    └── veritabani.sql
```

## Kullanılan teknolojiler

- HTML, CSS ve JavaScript
- PHP
- MySQL
- PDO ile veritabanı erişimi
- Jira ve GitHub
- Markdown ile proje dokümantasyonu

## Yerel kurulum

Kurulum öncesinde PHP ve MySQL gereksinimlerini, veritabanı şeması ile PHP sorgularının uyumunu kontrol edin. Adım adım yönerge ve bilinen teknik sınırlamalar [`docs/project-management/setup-and-known-limitations.md`](docs/project-management/setup-and-known-limitations.md) dosyasındadır.

## Proje dokümantasyonu

- Sprint 1–4 belgeleri ilgili `sprint-*` klasörlerinde bulunur.
- Proje yönetimi belgeleri [`docs/project-management/`](docs/project-management/README.md) altında toplanır.
- AI kullanım açıklaması [`docs/ai-usage.md`](docs/ai-usage.md) dosyasındadır.

## Jira

- Proje anahtarı: `KET`
- Jira çalışma alanı: https://ademdemiroz19.atlassian.net

## Akademik kullanım notu

Bu depo YBS 471 dersi kapsamında yürütülen öğrenci projesine aittir. Sprint belgelerindeki örnek/taslak ifadeler gerçek toplantı kayıtlarıyla; tamamlanma ve metrik alanları Jira/GitHub kanıtlarıyla doğrulanmadan gerçekleşmiş sonuç olarak sunulmamalıdır.
