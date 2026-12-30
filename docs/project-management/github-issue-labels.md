# GitHub Issue Etiketleri

Bu belge, Issue kayıtlarını tür ve önceliğe göre sınıflandırmak için önerilen etiket sözlüğüdür. Depo bundle'ı Issue etiketlerinin mevcut listesini içermediği için aşağıdaki etiketler mevcut depoda varmış gibi kabul edilmemelidir. GitHub üzerinde **Issues → Labels** bölümünden mevcut liste kontrol edilmeli; eksikler oluşturulmalı ve tekrar eden adlar temizlenmelidir.

## Önerilen etiketler

| Etiket | Renk önerisi | Kullanım |
|---|---|---|
| `bug` | Kırmızı | Hatalı davranış veya teknik arıza |
| `enhancement` | Mavi | Yeni özellik veya iyileştirme |
| `documentation` | Gri | README ve diğer doküman çalışmaları |
| `question` | Mor | Açıklama veya karar gerektiren konu |
| `status: needs-triage` | Sarı | Henüz sınıflandırılmamış yeni kayıt |
| `priority: high` | Kırmızı | Öncelikli çözüm gerektiren iş |
| `priority: medium` | Turuncu | Orta öncelikli iş |
| `priority: low` | Yeşil | Düşük öncelikli iş |

## Uygulama adımları

1. GitHub deposunda **Issues → Labels** bölümünü açın.
2. Mevcut etiketleri kontrol edin; aynı isimde etiket varsa tekrar oluşturmayın.
3. Eksik etiketleri yukarıdaki isimlerle ekleyin.
4. Issue şablonlarının `labels` alanındaki etiketlerin depoda bulunduğunu doğrulayın.
5. Bir test Issue açıp etiketlerin otomatik uygulanıp uygulanmadığını kontrol edin.
6. Etiket adını değiştirdiğinizde `.github/ISSUE_TEMPLATE/` altındaki YAML şablonlarını da güncelleyin.

## Sorumluluk ve doğrulama

Etiketleri oluşturma ve mevcut kayıtları etiketleme işlemi GitHub arayüzünde repo yazma yetkisi olan ekip üyesi tarafından yapılmalıdır. Etiketler eklenmeden bu belge yalnızca önerilen etiket sözlüğüdür; kontrol listesindeki "Issue etiketleri" maddesi tamamlanmış sayılmamalıdır.
