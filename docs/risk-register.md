# Risk Kayıt Defteri

**Proje:** Kampüs Etkinlik Yönetim Sistemi | **Takım:** 404 NOT FOUND ERROR
**Risk kaydı sorumlusu:** Büşra | **Son güncelleme:** 30.12.2026

Skor = Olasılık (1-5) × Etki (1-5). 1-6 düşük, 8-12 orta, 15-25 yüksek.

| ID | Risk | O | E | Skor | Strateji | Yanıt | Tetikleyici | Sorumlu | Durum |
|---|---|---:|---:|---:|---|---|---|---|---|
| R1 | Ekip üyesinin ayrılması | 4 | 4 | 16 | Azalt | Görevleri kalan üyelere dağıtmak, dersin sorumlusunu bilgilendirmek | Üyenin toplantılara ve mesajlara dönmemesi | Scrum Master | Gerçekleşti: 2 üye ayrıldı, proje 4 kişiyle sürüyor |
| R2 | Sprint ortasında kapsam değişikliği | 3 | 3 | 9 | Azalt | Değişikliği Change Request ile almak, PO onayı olmadan sprinte eklememek | Sprint başladıktan sonra yeni istek | Product Owner | Sınıftaki simülasyonda ele alındı |
| R3 | Teslim öncesi kritik hata çıkması | 4 | 4 | 16 | Azalt | Hatayı önceliğine göre ele almak, düzeltmeyi PR ile inceletmek | Highest/High öncelikli açık bug | Büşra | Gerçekleşti: PHP ve veritabanı hataları bulundu, düzeltme PR #4 ile ana dala alındı |
| R4 | Story Point tahminlerinin düşük kalması | 3 | 3 | 9 | Azalt | Önceki sprintin gerçek velocity değerine göre planlamak | Planlanan ve tamamlanan SP farkı | Product Owner | Sprint 1'de görüldü: 18 SP planlandı, 10 SP tamamlandı |
| R5 | Sınav haftasında kapasite kaybı | 4 | 3 | 12 | Kabul et | Sprint yükünü düşürmek, kritik işleri öne almak | Sınav takviminin açıklanması | Scrum Master | İzleniyor |
| R6 | Jira/GitHub kullanımının eşit dağılmaması | 5 | 4 | 20 | Azalt | Herkesin kendi hesabından PR göndermesi | Bir üyenin hiç commit'inin olmaması | Adem | Gerçekleşti, azaltıldı: 29.12.2026'da tüm commitler tek hesaptandı, 30.12.2026'da dört üyenin katkısı ana dala girdi |
| R7 | Ekip içi iletişim kopukluğu | 3 | 4 | 12 | Azalt | Düzenli kısa toplantı, kararları yazılı tutmak | Cevapsız kalan görev veya mesaj | Scrum Master | Gerçekleşti: ekip içinde iletişim kopukluğu yaşandı |
| R8 | KVKK gereksinimlerinin karşılanmaması | 2 | 5 | 10 | Kaçın | Kayıtta açık onay almak, şifreyi hash'li saklamak, gerçek kişisel veri kullanmamak | Onaysız kişisel veri tutulması | Dilşah | İzleniyor: kayıt formunda KVKK onayı var |
| R9 | QR veya e-posta servisinde üçüncü taraf sorunu | 2 | 3 | 6 | Aktar | Hazır servis kullanmak, yedek olarak elle yoklama | Servis kesintisi veya kota dolması | Hasan Nail | İzleniyor |

> Riskler ekip olarak sınıfta tartışıldı.

## Değişiklik talebi (Change Request) süreci

1. Talep Jira'da kayıt olarak açılır: ne, neden, kim istiyor.
2. Etkisi yazılır: kapsam, süre, Story Point, risk.
3. Product Owner onaylar, reddeder veya backlog'a alır.
4. Onaylanırsa ilgili story ve risk kaydı güncellenir.

> Bu belge yapay zekâ desteğiyle yazıya döküldü.
