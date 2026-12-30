# Test senaryoları

| No | Ne test ediliyor | Kayıt | Seviye |
|---|---|---|---|
| TS-01 | Kontenjan dolunca kayıt olunamaması | US-11, BUG-01 | Birim ve entegrasyon |
| TS-02 | Kayıt formunun veritabanına yazılması | US-01, BUG-07 | Entegrasyon |
| TS-03 | Aynı QR'ın ikinci kez okutulması | US-17, BUG-03 | Kabul |

## TS-01: Kontenjan

Buton kuralı için birim testi, sunucunun cevabı için entegrasyon testi seçtik.

1. Kontenjanı 1 olan etkinliğe kayıt ol.
2. Aynı karta tekrar bak.
3. Butonu kullanmadan sunucuya bir kayıt isteği daha gönder.

Beklenen: Kontenjan 0 olur, buton "Kontenjan Dolu" yazar ve basılmaz. Sunucu üçüncü adımdaki isteği reddeder.

## TS-02: Üye kaydı

Form, PHP ve veritabanı birlikte çalıştığı için entegrasyon testi seçtik.

1. Kayıt formunu doldurup gönder.
2. users tablosuna bak.
3. Aynı e-postayla bir daha kayıt olmayı dene.

Beklenen: İlk kayıt tabloya yazılır, şifre açık hâlde görünmez. İkinci kayıt kabul edilmez.

## TS-03: QR ile yoklama

Organizatörün ekranda göreceği sonuca baktığımız için kabul testi seçtik.

1. Bir QR okut.
2. Aynı QR'ı bir daha okut.

Beklenen: İlkinde yoklama alınır. İkincisinde "Bu QR daha önce okutuldu" uyarısı çıkar.

## Durum

TS-02, 30 Aralık'ta yapay zekâ yardımıyla yerel bir veritabanında çalıştırıldı ve geçti. İlk kayıt tabloya yazıldı, şifre karma olarak saklandı, aynı e-postayla ikinci kayıt reddedildi.

TS-01'in buton kısmı tarayıcıda denendi: kontenjan 0 olunca buton "Kontenjan Dolu" yazıyor ve basılmıyor. Sunucu tarafı kodlanmadığı için üçüncü adım denenmedi.

TS-03 çalıştırılmadı, çünkü QR ekranı kodlanmadı. Bunun için ekran tasarımı var.
