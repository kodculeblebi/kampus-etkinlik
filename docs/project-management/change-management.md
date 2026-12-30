# Değişiklik Yönetimi Süreci

Bu belge, proje kapsamı, gereksinim, kabul kriteri, tasarım veya teknik uygulama değişikliklerinin izlenebilir biçimde yönetilmesi için önerilen iş akışını tanımlar. Süreç ekip tarafından kabul edilene kadar öneri niteliğindedir.

## 1. Değişiklik talebi oluşturma

Bir ekip üyesi mevcut kapsamı veya kabul kriterini etkileyen bir değişiklik ihtiyacı gördüğünde Jira üzerinde ilgili Story/Task/Bug kaydını açmalı ya da mevcut kaydı güncellemelidir. Talepte en az şu bilgiler bulunmalıdır:

- Değişikliğin kısa başlığı ve gerekçesi.
- Etkilenen User Story, kabul kriteri veya bileşen.
- Beklenen fayda ve kullanıcı etkisi.
- Tahmini iş yükü ve teknik bağımlılıklar.
- Riskler ve test ihtiyacı.

## 2. Değerlendirme ve karar

1. Product Owner, talebin ürün hedefleri ve backlog öncelikleriyle uyumunu değerlendirir.
2. Geliştiriciler teknik etkiyi, bağımlılıkları ve tahmini iş yükünü açıklar.
3. Değişiklik mevcut Sprint kapsamını etkiliyorsa Scrum Master etkisini ve ekip kapasitesini görünür kılar; Sprint kapsamı tek taraflı değiştirilmez.
4. Karar (kabul, erteleme veya ret) Jira kaydına gerekçesiyle yazılır.
5. Kabul edilen değişiklik backlog'a eklenir veya ilgili Story'nin kabul kriteri kontrollü biçimde güncellenir.

## 3. Uygulama ve doğrulama

- Kod değişikliği ayrı bir `feature/*` veya `hotfix/*` dalında yapılır.
- Değişiklikle ilişkili Jira anahtarı commit ve PR açıklamasında belirtilir.
- PR açıklamasında etkilenen davranış, test adımları ve olası riskler yazılır.
- En az bir başka ekip üyesi değişikliği gerçekten inceler; yorumlar çözümlenir.
- Kabul kriterleri ve test sonuçları doğrulanmadan iş tamamlandı olarak kapatılmaz.

## 4. İzlenebilirlik

Her değişiklik için Jira kaydı, ilgili branch, commit(ler), PR ve test kanıtı ilişkilendirilmelidir. Kapsam değişikliği sözlü kararla bırakılmamalı; kararın kaydı tutulmalıdır.

## 5. Acil düzeltmeler

Üretim/teslim engelleyici bir hata için `hotfix/*` dalı kullanılabilir. Düzeltme PR ile incelenmeli ve birleştirildikten sonra değişiklik `develop` dalına da geri aktarılmalıdır.

## 6. Kayıt örneği

| Alan | Doldurulacak bilgi |
|---|---|
| Jira kaydı | KET-XXX |
| Talep sahibi | Ekip üyesi |
| Değişiklik | Kısa açıklama |
| Gerekçe | Neden gerekli? |
| Etki | Kapsam, zaman, teknik, test |
| Karar | Kabul / Ertele / Reddet |
| Karar veren | Product Owner / ekip kararı |
| İlgili PR | PR bağlantısı |

Bu tablo, her değişiklik için Jira kaydında veya ekip dokümanında doldurulmalıdır.
