# Definition of Done (DoD)

Bu belge, bir User Story veya teknik görevin tamamlandı sayılması için önerilen ortak kalite ölçütlerini tanımlar. Ekip ve Product Owner tarafından onaylanmadan kabul edilmiş resmi kural olarak değerlendirilmemelidir.

## User Story için tamamlanma ölçütleri

Bir User Story aşağıdaki koşullar karşılandığında tamamlandı olarak değerlendirilebilir:

- [ ] Story'nin amacı ve kabul kriterleri Jira'da açıkça tanımlanmış.
- [ ] Kabul kriterlerinin her biri uygulanmış ve test edilmiş.
- [ ] İlgili kod değişiklikleri doğru feature branch üzerinde yapılmış.
- [ ] Kod değişikliği en az bir ekip üyesi tarafından PR üzerinden incelenmiş.
- [ ] İnceleme yorumları çözümlenmiş veya gerekçeli olarak karara bağlanmış.
- [ ] İlgili PHP dosyaları sözdizimi kontrolünden geçmiş (PHP değişikliği varsa).
- [ ] İlgili veritabanı değişiklikleri ve sorgular test edilmiş (veritabanı etkisi varsa).
- [ ] Hata/kenar durumları kabul kriterine göre kontrol edilmiş.
- [ ] Bilinen sınırlamalar Jira kaydında veya ilgili dokümanda belirtilmiş.
- [ ] Jira kaydı doğru duruma alınmış ve PR/commit bağlantısı eklenmiş.

## Bug için tamamlanma ölçütleri

- [ ] Hata tekrar üretilebilir adımlarla tanımlanmış.
- [ ] Düzeltmenin hatayı giderdiği test edilmiş.
- [ ] İlgili regresyon senaryosu kontrol edilmiş.
- [ ] PR incelemesi tamamlanmış.
- [ ] Jira Bug kaydı çözüm ve kanıtla güncellenmiş.

## Dokümantasyon işi için tamamlanma ölçütleri

- [ ] Belge mevcut repo yapısıyla tutarlı.
- [ ] Gerçekleşmemiş toplantı, test, onay veya metrikler olmuş gibi yazılmamış.
- [ ] Gerekli bağlantılar ve göreli dosya yolları kontrol edilmiş.
- [ ] Belge değişikliği PR üzerinden incelenmiş.

## Ölçütün uygulanması

Story Point, saat veya kişi başı kapasite birbirinin yerine kullanılmamalıdır. Bir iş yalnızca kod yazıldığı için tamamlanmış sayılmaz; kabul kriterleri ve ilgili doğrulama kanıtı da gereklidir.

**Onay durumu:** Bu metin öneridir. Product Owner ve ekip, maddeleri gözden geçirip Jira/README üzerinde kabul ettikten sonra yürürlüğe almalıdır.
