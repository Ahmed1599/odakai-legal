# Odak AI — Gizlilik Politikası

**Son Güncelleme:** 27 Aralık 2026  
**Geliştirici:** Odak AI Geliştirici Ekibi  
**İletişim:** ahmedtrt1599@gmail.com  

Odak AI ("Uygulama"), öğrencilerin ders çalışma sürelerini takip etmeleri, görevlerini planlamaları ve odaklanma alışkanlıkları geliştirmeleri amacıyla tasarlanmıştır. Gizliliğinize önem veriyoruz ve verilerinizi yalnızca aşağıdaki şeffaf kurallar çerçevesinde işliyoruz.

## 1. Toplanan ve İşlenen Veriler
* **Cihaz İçi Çalışma Verileri:** Öğrenci profili (ad, eğitim düzeyi, sınıf/bölüm), eklediğiniz dersler, konular, soru sayıları, odak/mola zamanlayıcı oturumları, görevler, puanlar, rozetler ve yerel yapay zeka sohbet/hafıza notları varsayılan olarak **yalnızca kendi cihazınızda** saklanır.
* **Hesap ve Bulut Yedekleme Verileri (İsteğe Bağlı):** Google hesabınızla giriş yapmayı ve bulut yedeklemeyi seçerseniz, kimlik doğrulama bilgileriniz (ad, e-posta adresi, kullanıcı kimliği) ve yedeklediğiniz çalışma verileri güvenli şekilde **Google Firebase (Authentication ve Cloud Firestore)** sunucularında saklanır.
* **Yerel Yapay Zeka Asistanı:** Uygulama içindeki yapay zeka asistanı tamamen cihazınızda yerel kurallarla çalışır; sohbet mesajlarınız harici bir üretken yapay zeka sunucusuna gönderilmez.

## 2. Android Erişilebilirlik Servisi (AccessibilityService) Kullanımı
Odak AI, yalnızca kullanıcının açık onayıyla etkinleştirdiği isteğe bağlı **Dikkat Dağıtma Koruması (Odak Kilidi)** özelliğini sunmak için Android `AccessibilityService` API'sini kullanır.
* **Nasıl Çalışır?** Yalnızca odak zamanlayıcısı aktifken, kullanıcının kendi seçtiği dikkat dağıtıcı uygulamaların açılıp açılmadığını tespit etmek için ön plandaki uygulama pencere geçişlerini kontrol eder.
* **Gizlilik Güvencesi:** Bu servis **ekran içeriğini, mesajlarınızı, şifrelerinizi veya kişisel yazışmalarınızı kesinlikle okumaz, kaydetmez ve hiçbir sunucuya göndermez.** Tüm kontrol anlık olarak cihaz içinde gerçekleşir. Kullanıcı bu izni dilediği zaman telefon ayarlarından kapatabilir.

## 3. Üçüncü Taraf Hizmetler ve Erken Erişim
* Uygulama altyapısında kimlik doğrulama ve bulut senkronizasyonu için **Google Firebase** hizmetleri kullanılmaktadır.
* Mevcut erken erişim (Beta) sürümünde uygulama içi satın alma veya reklam ağı bulunmamaktadır; verileriniz reklam amacıyla üçüncü taraflarla paylaşılmaz veya satılmaz.

## 4. Veri Saklama ve Silme Hakkı
* Cihazdaki verilerinizi uygulama ayarlarından sıfırlayabilir veya uygulamayı cihazınızdan kaldırarak tamamen silebilirsiniz.
* Google hesabınızla oluşturduğunuz bulut yedeklerinin ve hesap kayıtlarınızın tamamen silinmesini talep etmek için **ahmedtrt1599@gmail.com** adresine e-posta gönderebilirsiniz; talebiniz en geç 7 iş günü içinde işleme alınır.
