# SOLID Prensipleri

Nesne yönelimli tasarımın beş SOLID prensibini, her biri için "yanlış" ve "doğru" yazılmış küçük Java
örnekleriyle anlatan eğitim deposu. Prensiplerin Türkçe açıklamaları `io/` klasöründeki tanıtım sayfasındadır:
https://mustafaergan.github.io/SOLID/io/

> **Not:** Bu depo 2017 yılında eğitim amaçlı yazıldı ve artık güncellenmiyor.

## İçerik

Her prensip klasöründe `src/wrong` prensibe uymayan, `src/correct` düzeltilmiş hâli içerir.

| Klasör | Prensip | Örnek |
|---|---|---|
| `1.SingleResponsibility` | Tek sorumluluk | Giriş, şifre maili ve veri erişimini üstlenen `User` sınıfının DAO ve servis katmanlarına ayrılması |
| `2.OpenClosed` | Açık/kapalı | Bütün ulaşım türlerini tek metotta yazan `Transportation` yerine her türün (otobüs, metro) `ITransportation` ile eklenmesi |
| `3.LiskovSubstitution` | Liskov yerine geçme | Standart ve premium müşteri sınıflarının üst türle güvenle yer değiştirmesi (`Main` ile çalışır) |
| `4.InterfaceSegregation` | Arayüz ayrımı | ABS gibi lüks özelliklerin `ICar`'dan ayrılıp `ILuxuryCar` arayüzüne taşınması (Tofaş, Volvo) |
| `5.DependencyInversion` | Bağımlılığın tersine çevrilmesi | `ProjectManager`'ın somut geliştirici sınıfı yerine `IDeveloper` arayüzüne bağlanması |
| `io/` | — | GitHub Pages tanıtım sayfası (Bootstrap "Grayscale" şablonu üzerine) |

## Teknolojiler

- Java 8 (dış bağımlılık yok)
- Tanıtım sayfası: HTML, Bootstrap 4, jQuery (kütüphaneler `io/vendor` içinde)

## Çalıştırma

Her prensip klasörü ayrı bir Eclipse projesidir; *File > New > Java Project* ile klasörü konum olarak gösterip
açın. Yalnızca Liskov örneğinde çalıştırılabilir sınıf vardır:

```bash
cd 3.LiskovSubstitution
javac -d out $(find src -name "*.java")
java -cp out correct.Main
```

Diğer örnekler kod okuma amaçlıdır. Tanıtım sayfasını yerelde görmek için `io/index.html` dosyasını tarayıcıda
açmanız yeterlidir.
