# Yerel Kurulum ve Bilinen Teknik Sınırlamalar

## 1. Teknoloji ve Gereksinimler

Depodaki uygulama HTML, CSS, JavaScript, PHP ve MySQL teknolojileri kullanılarak geliştirilmek üzere yapılandırılmıştır.

`src/config.php`, PDO üzerinden MySQL bağlantısı kurmak için aşağıdaki ortam değişkenlerini kullanır:

- `DB_HOST`
- `DB_NAME`
- `DB_USER`
- `DB_PASS`

Yerel geliştirme ortamında aşağıdaki bileşenlerin bulunması gerekir:

- PHP CLI
- PHP PDO MySQL sürücüsü
- MySQL sunucusu
- PHP 8 veya üzeri (özellikle `str_ends_with()` fonksiyonu için)

## 2. PHP Kaynak Kodunun Sözdizimi Kontrolü

Depo kök dizininden PHP dosyalarının sözdizimi kontrolü aşağıdaki PowerShell komutuyla yapılabilir:

```powershell
Get-ChildItem .\src\*.php | ForEach-Object { php -l $_.FullName }
```

PHP dosyalarında `declare(strict_types=1);` bildiriminin PHP açılış etiketinden sonraki ilk ifade olması gerekir.

**Mevcut durum:** Ana dalın incelenen sürümünde PHP dosyalarının başındaki boş satırlardan kaynaklanan sözdizimi kontrolü sorunları tespit edilmiştir. Bu sorunları gidermeye yönelik değişiklikler Büşra tarafından PR #4 kapsamında sunulmuştur.

PR #4 henüz ana dala birleştirilmediğinden, düzeltmelerin ana dalda yer aldığı kabul edilmemelidir. Birleştirme sonrasında PHP lint kontrolü yeniden çalıştırılmalı ve sonuçlar doğrulanmalıdır.

## 3. Veritabanı Şeması ve PHP Sorguları

Başlangıç veritabanı şeması `src/veritabani.sql` dosyasında bulunmaktadır.

MySQL istemcisi PATH üzerinde ise veritabanını oluşturmak için aşağıdaki komut kullanılabilir:

```bash
mysql -u root -p < src/veritabani.sql
```

**Mevcut durum:** Ana dalın incelenen sürümünde `users` tablosunun sütunları ile PHP kayıt ve giriş sorguları arasında uyumsuzluk tespit edilmiştir.

SQL dosyasında `name`, `surname` ve `password` alanları tanımlanırken PHP tarafındaki sorgularda `full_name` ve `password_hash` alanları kullanılmaktadır.

Bu uyumsuzluğu gidermek ve SQL şemasını PHP koduyla eşleştirmek amacıyla değişiklikler PR #4 kapsamında sunulmuştur.

PR #4 henüz ana dala birleştirilmemiştir. Bu nedenle:

- Düzeltmeler ana dalda tamamlanmış kabul edilmemelidir.
- Kayıt ve giriş işlemlerinin gerçek MySQL veritabanıyla uçtan uca çalıştığı henüz doğrulanmamıştır.
- Parolaların hash'lenerek saklanması yaklaşımı korunmalıdır.

## 4. Veritabanı Bağlantı Yapılandırması

Uygulamanın çalıştırıldığı yerel ortamda aşağıdaki değişkenler tanımlanmalıdır:

- `DB_HOST`
- `DB_NAME`
- `DB_USER`
- `DB_PASS`

`src/config.php` bu değerleri `getenv()` aracılığıyla okur.

Gerçek veritabanı parolaları ve bağlantı bilgileri kaynak koduna, README dosyasına veya GitHub deposuna eklenmemelidir.

## 5. Yerel Web Sunucusu

PHP dosyalarının çalıştırılabilmesi için proje, PHP destekli bir web sunucusu üzerinden sunulmalıdır.

PHP'nin yerleşik geliştirme sunucusu, proje kök dizininden aşağıdaki komutla başlatılabilir:

```bash
php -S localhost:8000 -t src
```

Bu komut tek başına uygulamanın tamamen çalışır olduğunu göstermez.

Öncelikle PHP sözdizimi kontrolü ve SQL/PHP alan adı uyumluluğu doğrulanmalı; ardından kayıt, giriş, oturum yönetimi ve çıkış işlemleri test edilmelidir.

## 6. Mevcut Prototipin Bilinen Kapsamı

Mevcut depo incelemesine göre uygulamanın bazı işlevleri prototip veya demo düzeyindedir:

- `src/app.js`, etkinlik kartlarını JavaScript içerisinde tanımlanmış örnek verilerden üretmektedir.
- Ana sayfadaki kayıt düğmesi mevcut sürümde demo amaçlı bir uyarı göstermektedir. Gerçek etkinlik kayıt işlemi gerçekleştirdiği doğrulanmamıştır.
- Veritabanında etkinlik ve kayıt tabloları tanımlanmış olsa da ana sayfadaki etkinliklerin bu tablolardan çekildiği mevcut `app.js` içerisinde doğrulanmamıştır.
- QR bilet ve yoklama, etkinlik onay süreci, kontenjanlı kayıt, raporlama ve PDF belge akışlarının tamamı için uçtan uca test kanıtı bulunmamaktadır.

Bu özelliklerin geliştirme veya test durumları doğrulanmadan tamamlanmış olarak değerlendirilmemelidir.

## 7. Test Kontrol Listesi

Aşağıdaki kontroller ilgili kod değişiklikleri ana dala alındıktan sonra gerçek yerel ortamda yürütülmeli ve sonuçları kaydedilmelidir.

- [ ] Tüm PHP dosyaları `php -l` kontrolünden geçiyor.
- [ ] Veritabanı şeması ile PHP sorgularının kullandığı alan adları eşleşiyor.
- [ ] Veritabanı bağlantısı geçerli yapılandırma ile kuruluyor.
- [ ] Geçerli kullanıcı kaydı oluşturulabiliyor.
- [ ] Aynı e-posta ile ikinci kayıt engelleniyor.
- [ ] Parolalar güvenli biçimde hash'lenerek saklanıyor.
- [ ] Geçersiz parola ile giriş reddediliyor.
- [ ] Oturum açma, panel erişimi ve çıkış akışı beklenen şekilde çalışıyor.
- [ ] Yetkisiz kullanıcıların korumalı sayfalara erişimi engelleniyor.
- [ ] Etkinlik listesi veritabanından getiriliyorsa bu akış doğrulanıyor.
- [ ] Kontenjan dolduğunda yeni kayıt engelleniyor.
- [ ] Mükerrer kayıt ve kayıt iptali senaryoları test ediliyor.
- [ ] QR yoklama işlemleri test ediliyor.
- [ ] PDF belge oluşturma akışı doğrulanıyor.

Testler gerçekleştirilmeden ilgili kutular işaretlenmemelidir.

## 8. Belge Güncelleme İlkesi

Bu belgede yer alan teknik sınırlamalar ve test durumları, GitHub deposunun güncel ana dalı ve doğrulanmış uygulama davranışı esas alınarak güncellenmelidir.

Açık Pull Request'lerde sunulan düzeltmeler, ana dala birleştirilip doğrulanana kadar tamamlanmış kabul edilmemelidir.

Test sonuçları yalnızca gerçekten yürütülen kontrollerin sonuçlarına göre raporlanmalıdır.
