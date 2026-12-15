# NYP Proje - Akıllı Ev Simülatörü

Nesneye Yönelik Programlama dersi için 4 hafta boyunca geliştirdiğim konsol uygulamasının final hali. Evdeki lamba, klima ve güvenlik sistemi gibi cihazları konsoldan yönetmeye yarıyor. Haftalık hallerine NYP-proje-odev reposundan bakılabilir.

## Haftalar

**Hafta 1:** Tek bir Cihaz sınıfıyla başladım. Cihazın türünü bir enum tutuyordu. Cihaz ekleme, listeleme, açma ve kapatma vardı, her şey Program içindeydi.

**Hafta 2:** Cihaz'ı abstract yaptım, Lamba, Klima ve GuvenlikSistemi ondan türedi. Lambaya parlaklık (1-100), klimaya hedef sıcaklık (16-30) ekledim. Ayarı olan cihazlar için IAyarlanabilir interface'ini yazdım, enum'a gerek kalmadı.

**Hafta 3:** Cihaz işlerini Program'dan alıp CihazYoneticisi sınıfına taşıdım. Bildirimler için IBildirimServisi yazdım ve bunu yöneticiye constructor'dan verdim. Böylece Program sadece menüyle uğraşıyor.

**Hafta 4:** ISenaryo interface'i ile Evden Çıkış ve Gece senaryolarını ekledim. Evden Çıkış lambaları ve klimayı kapatıp alarmı açıyor. Gece ise lambaları kapatıyor, klimayı 24 dereceye ayarlıyor ve alarmı açıyor. Yapılan işlemler DosyaKayitServisi ile islem_gecmisi.txt dosyasına kaydediliyor ve menüden geçmiş görüntülenebiliyor.

## Kullanılan OOP kavramları

- Encapsulation: Cihaz özelliklerinin setter'ları private, değerler sadece metotlarla değişiyor.
- Inheritance: Lamba, Klima ve GuvenlikSistemi, Cihaz'dan türüyor.
- Abstraction: Cihaz abstract, servisler ve senaryolar interface üzerinden kullanılıyor.
- Polymorphism: Her cihaz kendi Tur ve EkBilgi'sini override ediyor, senaryolar ISenaryo üzerinden çalışıyor.

## Kullanılan SOLID prensipleri

- Single Responsibility: Program menüyü, CihazYoneticisi cihazları, bildirim ve kayıt servisleri de kendi işlerini yapıyor.
- Open/Closed: Yeni bir senaryo ya da cihaz, eski kodu değiştirmeden yeni bir sınıfla eklenebiliyor.
- Liskov Substitution: Her cihaz, Cihaz beklenen yerde sorunsuz çalışıyor.
- Interface Segregation: IAyarlanabilir'i sadece lamba ve klima kullanıyor.
- Dependency Inversion: CihazYoneticisi somut sınıflara değil, interface'lere bağlı.

## Çalıştırma

.NET SDK kuruluyken `dotnet new console -n AkilliEv` ile bir proje açıp Program.cs'i bu repodakiyle değiştirmek ve `dotnet run` demek yeterli. Visual Studio'da da konsol projesine yapıştırıp çalıştırılabilir.
