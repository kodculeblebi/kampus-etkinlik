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

**Mevcut durum:** PHP dosyalarının başındaki boş satırlar söz dizimi hatası veriyordu. Düzeltme PR #4 ile 30.12.2026'da ana dala alındı. GitHub Actions her değişiklikte PHP ve JavaScript söz dizimini kontrol ediyor.

## 3. Veritabanı Şeması ve PHP Sorguları

Başlangıç veritabanı şeması `src/veritabani.sql` dosyasında bulunmaktadır.

MySQL istemcisi PATH üzerinde ise veritabanını oluşturmak için aşağıdaki komut kullanılabilir:

```bash
mysql -u root -p < src/veritabani.sql
```

**Mevcut durum:** `users` tablosunun sütunları PHP koduyla uyuşmuyordu. PR #4 ile tablo `full_name` ve `password_hash` sütunlarına göre düzeltildi. Kayıt, giriş, panel ve çıkış 30.12.2026'da yapay zekâ yardımıyla yerel bir MariaDB veritabanında denendi ve çalıştı. Parolalar karma (hash) olarak saklanıyor.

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

## 6. Mevcut Prototipin Bilinen Kapsamı

Mevcut depo incelemesine göre uygulamanın bazı işlevleri prototip veya demo düzeyindedir:

- `src/app.js`, etkinlik kartlarını JavaScript içerisinde tanımlanmış örnek verilerden üretmektedir.
- Ana sayfadaki kayıt düğmesi mevcut sürümde demo amaçlı bir uyarı göstermektedir. Gerçek etkinlik kayıt işlemi gerçekleştirdiği doğrulanmamıştır.
- Veritabanında etkinlik ve kayıt tabloları tanımlanmış olsa da ana sayfadaki etkinliklerin bu tablolardan çekildiği mevcut `app.js` içerisinde doğrulanmamıştır.
- QR bilet ve yoklama, etkinlik onay süreci, kontenjanlı kayıt, raporlama ve PDF belge akışlarının tamamı için uçtan uca test kanıtı bulunmamaktadır.

Bu özelliklerin geliştirme veya test durumları doğrulanmadan tamamlanmış olarak değerlendirilmemelidir.

## 7. Test Kontrol Listesi

Aşağıdaki kontroller ilgili kod değişiklikleri ana dala alındıktan sonra gerçek yerel ortamda yürütülmeli ve sonuçları kaydedilmelidir.

- [x] Tüm PHP dosyaları `php -l` kontrolünden geçiyor.
- [x] Veritabanı şeması ile PHP sorgularının kullandığı alan adları eşleşiyor.
- [x] Veritabanı bağlantısı geçerli yapılandırma ile kuruluyor.
- [x] Geçerli kullanıcı kaydı oluşturulabiliyor.
- [x] Aynı e-posta ile ikinci kayıt engelleniyor.
- [x] Parolalar güvenli biçimde hash'lenerek saklanıyor.
- [x] Geçersiz parola ile giriş reddediliyor.
- [x] Oturum açma, panel erişimi ve çıkış akışı beklenen şekilde çalışıyor.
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
