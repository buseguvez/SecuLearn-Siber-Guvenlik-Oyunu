# 🛡️ SecuLearn - Siber Güvenlik Eğitim Oyunu

SecuLearn, "Siber Güvenliğe Giriş" dersi kapsamında ortaokul ve lise düzeyindeki öğrencilere temel güvenlik kavramlarını öğretmek amacıyla geliştirilmiş interaktif ve eğitici bir mobil oyundur. Bu proje, teorik bilgileri **oyunlaştırma (gamification)** teknikleriyle birleştirerek kalıcı öğrenmeyi hedefler.

🎮 Oyun Modülleri ve İçerik
Proje içerisinde siber güvenlik temellerini anlatan iki farklı eğitim modülü bulunmaktadır:

1. Siber Kelime Avı (Siber Sözlük): 
   * Phishing, Trojan, Firewall, Bütünlük, Gizlilik, Keylogger gibi temel siber güvenlik terimlerini "Adam Asmaca" mantığıyla öğretir.
   * Derse Uyumu: Gizlilik, Bütünlük ve Erişilebilirlik (CIA Triad) kavramlarının pekiştirilmesi.

2. Veri Yılanı (Data Snake): 
   * Oyuncunun bir "Veri Paketi"ni yöneterek zararlı yazılımlardan (duvarlar ve virüslü yemler) kaçtığı refleks tabanlı oyun.
   * *Derse Uyumu:* Ağ üzerindeki veri paketlerinin güvenli iletimi ve zararlı yazılımlardan (Malware) kaçınma mantığı.

🛠️ Kullanılan Teknolojiler
* Oyun Motoru: Unity 6 (2D)
* Programlama Dili: C#
* Arayüz (UI): TextMeshPro (TMP)
* Veri Tabanı & Kimlik Doğrulama: Google Firebase Authentication

🔐 Güvenlik ve Mimari Detayları
Bu proje sadece siber güvenliği öğretmekle kalmaz, aynı zamanda arka planda güvenli yazılım geliştirme prensiplerini de uygular:

* Şifreleme: Kullanıcı verileri yerel veritabanı yerine Firebase Authentication ile şifrelenerek (hash) bulut ortamında güvenle saklanmaktadır.
* Güçlü Parola Algoritması: Kayıt aşamasında özel olarak yazılan algoritma ile kullanıcıların en az 8 karakter, büyük/küçük harf ve rakam içeren şifreler oluşturması zorunlu tutulmuştur.
* Thread (İş Parçacığı) Yönetimi: Veritabanı sorguları sırasında oyunun donmasını engellemek için `Async/Task` yapısı kullanılarak asenkron veri çekme işlemi yapılmıştır.
* Optimizasyon: Oyun içi zaman kontrolü (`Time.timeScale`) ve etkili bellek yönetimi uygulanmıştır.

## 🚀 Kurulum ve Çalıştırma

Proje **Unity 6 (6000.3.0f1)** ile geliştirilmiştir. Oyunu kendi ortamınızda çalıştırmak için:

1. Unity Hub üzerinden `SiberGuvenlikOyunu` klasörünü Unity 6000.3.0f1 ile açın.
2. Firebase Console'da yeni bir proje oluşturup Android uygulaması ekleyin (paket adı: `com.BuseGuvez.SecuLearn`).
3. İndirdiğiniz `google-services.json` dosyasını `SiberGuvenlikOyunu/Assets/` altına kopyalayın (güvenlik nedeniyle depoda tutulmaz).
4. Firebase Authentication bölümünde **E-posta/Şifre** sağlayıcısını etkinleştirin.
5. Unity'de `Assets > External Dependency Manager > Android Resolver > Force Resolve` adımını çalıştırın.
6. `File > Build Profiles` üzerinden Android (veya WebGL) platformunu seçip cihaza/emülatöre derleyin.

> `Assets/GeneratedLocalRepo/` klasörü External Dependency Manager tarafından otomatik üretilir ve depoda tutulmaz (`Assets > External Dependency Manager > Android Resolver > Force Resolve` ile yeniden oluşturulur).

## 📸 Ekran Görüntüleri
<table align="center">
  <tr>
    <td><img src="screenshots/01.jpeg" width="220"></td>
    <td><img src="screenshots/02.jpeg" width="220"></td>
    <td><img src="screenshots/03.jpeg" width="220"></td>
   <td><img src="screenshots/04.jpeg" width="220"></td>
  </tr>
  <tr>
   <td><img src="screenshots/05.jpeg" width="220"></td>
    <td><img src="screenshots/06.jpeg" width="220"></td>
    <td><img src="screenshots/07.jpeg" width="220"></td>
    <td><img src="screenshots/08.jpeg" width="220"></td>
  </tr>
 <tr>
   <td><img src="screenshots/09.jpeg" width="220"></td>
    <td><img src="screenshots/10.jpeg" width="220"></td>
    <td><img src="screenshots/11.jpeg" width="220"></td>
    <td><img src="screenshots/12.jpeg" width="220"></td>
  </tr>
  <tr>
    <td><img src="screenshots/13.jpeg" width="220"></td>
    <td><img src="screenshots/14.jpeg" width="220"></td>
    <td><img src="screenshots/15.jpeg" width="220"></td>
    <td><img src="screenshots/16.jpeg" width="220"></td>
  </tr>
  <tr>
    <td><img src="screenshots/17.jpeg" width="220"></td>
  </tr>
</table>
