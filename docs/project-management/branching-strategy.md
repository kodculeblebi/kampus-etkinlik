# Git Branch ve Pull Request Stratejisi

Bu belge, ekip çalışmasında kullanılan dal düzenini ve PR akışını tanımlar. `develop` ve `feature/*` dalları 30.12.2026'da kullanılmaya başlandı. `hotfix/KET-31-kontenjan` dalında BUG-01 düzeltildi ve PR #18 ile `main` dalına alındı. Daha önceki PR'lar üyelerin kendi kopyalarından doğrudan `main` dalına geldi.

## Branch yapısı

| Branch | Amaç | Kural |
|---|---|---|
| `main` | Teslim edilebilir/stabil sürüm | Doğrudan geliştirme yapılmaz; PR ile güncellenir |
| `develop` | Bir sonraki bütünleşik geliştirme alanı | Feature PR'larının hedef branch'i |
| `feature/KET-123-short-description` | Yeni özellik veya dokümantasyon işi | `develop` üzerinden açılır; tamamlanınca PR ile `develop`'a alınır |
| `hotfix/KET-123-short-description` | Acil hata düzeltmesi | `main` üzerinden açılır; PR ile `main`'e alınır ve sonra `develop`'a aktarılır |

Branch adı örnekleri yalnızca biçimi gösterir; `KET-123` yerine gerçek Jira kaydı kullanılmalıdır.

## Önerilen iş akışı

1. `main` güncel tutulur.
2. `develop`, `main` üzerinden oluşturulur ve entegrasyon dalı olarak kullanılır.
3. Yeni iş için `develop` üzerinden `feature/<jira-key>-<short-name>` dalı açılır.
4. Her anlamlı değişiklik ayrı ve açıklayıcı bir commit olarak kaydedilir.
5. Feature tamamlandığında PR hedefi `develop` seçilir.
6. PR açıklamasına Jira anahtarı, değişiklik özeti ve test adımları eklenir.
7. En az bir başka ekip üyesi kodu/dokümanı gerçekten inceler. PR sahibi kendi PR'ını inceleyen kişi olarak gösterilmez.
8. Geri bildirimler ele alınır, gerekli düzeltmeler commit edilir ve PR birleştirilir.
9. Teslim edilecek sürüm hazır olduğunda `develop` → `main` entegrasyon PR'ı açılır.

## Commit mesajı örnekleri

```text
docs: update repository setup instructions
feat: add event category management
fix: prevent duplicate event registration
test: add registration validation scenarios
```

Commit mesajı yapılan değişikliği doğru anlatmalıdır. Gerçekte yapılmamış kod, test veya inceleme commit mesajında iddia edilmemelidir.

## PR kontrol listesi

- Jira kaydı ile ilişki kuruldu.
- Değişiklik kapsamı ve gerekçesi açıklandı.
- Test/inceleme adımları yazıldı.
- İlgili ekran görüntüsü veya kanıt gerekiyorsa eklendi.
- En az bir ekip incelemesi alındı.
- İnceleme yorumları çözümlendi.
- Birleştirme hedefi doğru seçildi.

## Yetki notu

Branch oluşturmak, uzak depoya push yapmak ve PR açmak için depoda yazma yetkisi gerekir. Yetki yoksa repo yöneticisi collaborator daveti göndermelidir. Salt okunur erişim bu işlemler için yeterli değildir.
