# Kriz Yönetimi

## Kriz 1: İki ekip üyesinin ayrılması

**Durum:** Projeye altı kişi başladık. İki üye haber vermeden ayrıldı, dört kişi kaldık.

**Ne yaptık:** Önce ayrılan üyelere ulaşmaya çalıştık. Dönüş olmayınca işleri dört kişiye dağıttık.

**İlgili kayıtlar:** Risk listesi R1, `docs/ekip-retrospektifi.md`

## Kriz 2: Acil sosyal medya entegrasyonu isteği (simülasyon)

**Durum:** Müşteri, teslime üç hafta kala sosyal medya entegrasyonu istiyor.

**Risk:** Kapsam değişikliği. Olasılık 4, etki 5, skor 20. Risk listesindeki genel kapsam riski (R2) 9 puan, bu senaryoda teslim yakın olduğu için skor daha yüksek.

**Cevabımız:**

- İlk sürüme yalnızca "Paylaş" butonu alınır, tam entegrasyon sonraki sürüme bırakılır.
- İstek backlog'a hikâye olarak eklenir. Sprinte alınırsa aynı puanda başka bir iş çıkarılır.
- Product Owner ile aynı gün konuşulur, yeni kapsam müşteriye yazılı bildirilir.

**İlgili kayıt:** Risk listesi R2

## Kriz 3: Teslim öncesi kritik hata (BUG-07)

**Durum:** 29.12.2026'da PHP dosyalarının çalışmadığını ve veritabanı sütun adlarının kodla uyuşmadığını fark ettik.

**Ne yaptık:** Hatayı Jira'ya KET-37 olarak kaydettik, düzeltmeyi PR #4 ile gönderdik.

**Sonuç:** Düzeltme ana dala alındı. Kayıt ve giriş 30.12.2026'da gerçek veritabanıyla denendi ve çalıştı.

**Çıkardığımız ders:** Kod her PR'da otomatik kontrol edilmeli.
