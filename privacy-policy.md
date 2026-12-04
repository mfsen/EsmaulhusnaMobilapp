# Gizlilik Politikası (Privacy Policy)

**Son Güncelleme:** 5 Aralık 2026

**Esma-ül Hüsna** ("Uygulama") mobil uygulaması olarak, kullanıcılarımızın gizliliğine ve kişisel verilerinin güvenliğine önem veriyoruz. Bu Gizlilik Politikası, uygulamamızı kullandığınızda hangi verilerin işlendiğini, bu verilerin nasıl kullanıldığını ve haklarınızı açıklamaktadır.

*English summary is available at the end of this page.*

---

### 1. Cihazınızda Saklanan Veriler

Uygulamanın temel özellikleri **yerel öncelikli (local-first)** çalışır. Aşağıdaki veriler **yalnızca cihazınızda** saklanır; tarafımızca herhangi bir sunucuya gönderilmez, satılmaz veya üçüncü kişilerle paylaşılmaz:

* **Tefekkür notları ve favoriler** (Room / SQLite yerel veritabanı)
* **Zikir sayaçları, ezber ilerlemesi, test skorları**
* **Uygulama ayarları** (tema, dil, bildirim sıklığı, sessiz saatler vb.)

Uygulamayı kaldırdığınızda bu veriler cihazınızdan kalıcı olarak silinir.

---

### 2. Bildirimler ve Widget

Günlük hatırlatıcı bildirimleri, dönüş hatırlatıcısı ve ana ekran widget'ı, cihaz içindeki Android servisleri (WorkManager, BroadcastReceiver) ile çalışır. Bu özellikler için harici bir sunucuya bağlantı kurulmaz.

Yenilik duyuruları **Firebase Cloud Messaging** (Google) ile gönderilir; bunun için cihazınıza ait rastgele bir bildirim kimliği Google tarafından işlenir. **Ayarlar → Duyurular** kapatılınca bu kimlik silinir.

---

### 3. Kıble Pusulası (Konum)

Kıble pusulası, Kâbe'nin yönünü hesaplamak için cihazınızın **yaklaşık konumunu** kullanır (yalnızca siz izin verirseniz).

* Konumunuz **yalnızca cihazınızda** kıble açısı ve Mekke'ye uzaklık hesabı için kullanılır; **hiçbir sunucuya gönderilmez**, tarafımızca toplanmaz ve üçüncü kişilerle (reklam ağları dahil) paylaşılmaz.
* Pusulanın bir sonraki açılışta beklemeden çalışması için son yaklaşık konum yalnızca cihazınızda saklanır; uygulamayı kaldırdığınızda silinir.
* Konum izni isteğe bağlıdır; vermezseniz uygulamanın diğer tüm özellikleri çalışmaya devam eder. İzni istediğiniz zaman cihaz ayarlarından geri alabilirsiniz.
* Pusula yönü için cihazınızın manyetik alan / hareket sensörleri kullanılır; bu veriler de cihazdan çıkmaz.

---

### 4. Reklamlar (Google AdMob)

Uygulama ücretsizdir ve geliştirilmesine destek olmak amacıyla **Google AdMob** tarafından sağlanan reklamlar gösterir: ekranın altında banner, esma listesinin arasında ve esma detayının sonunda "Reklam" etiketli kartlar.

Reklamların gösterilmesi, ölçülmesi ve sahtekârlığın önlenmesi amacıyla Google AdMob cihazınızdan aşağıdaki verileri toplayabilir ve işleyebilir:

* **Reklam kimliği** (Android Advertising ID) ve diğer cihaz tanımlayıcıları
* **IP adresi** ve buna dayalı **yaklaşık konum**
* **Cihaz bilgileri** (model, işletim sistemi sürümü, dil vb.)
* **Reklam etkileşimleri** (reklamın gösterilmesi, tıklanması) ve tanılama/performans verileri

Bu veriler doğrudan Google tarafından toplanır ve işlenir; tarafımızca saklanmaz. Ayrıntılı bilgi için:

* [Google, iş ortaklarının site veya uygulamalarındaki verileri nasıl kullanır?](https://policies.google.com/technologies/partner-sites)
* [Google Gizlilik Politikası](https://policies.google.com/privacy)

**Reklam içerik sınırı:** Uygulama, dini ve manevi içeriğine uygun olarak yalnızca genel izleyiciye uygun (G derecesi) reklamlar talep eder.

**Rıza ve tercihleriniz:**

* Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre'deki kullanıcılardan, kişiselleştirilmiş reklamlar için Google'ın Kullanıcı Mesajlaşma Platformu (UMP) aracılığıyla **onay istenir**. Onay vermezseniz yalnızca kişiselleştirilmemiş reklamlar gösterilebilir.
* Verdiğiniz tercihi istediğiniz zaman uygulama menüsündeki **"Reklam Gizlilik Ayarları"** bölümünden değiştirebilirsiniz.
* Reklam kimliğinizi cihazınızın **Ayarlar → Google → Reklamlar** (veya **Ayarlar → Gizlilik → Reklamlar**) bölümünden sıfırlayabilir veya silebilirsiniz.

---

### 5. Kullanım İstatistikleri (Firebase Analytics)

Uygulamayı geliştirmek için **Google Firebase Analytics** kullanılır. Uygulamanın hangi ekranlarının açıldığı, reklam gösterimleri, cihaz / uygulama bilgileri, rastgele bir uygulama kimliği ve IP adresinden türetilen yaklaşık konum (ülke / şehir) Google tarafından işlenir.

* **Notlarınız, favorileriniz, zikirleriniz ve hangi esmayı okuduğunuz gönderilmez.**
* Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre'de istatistik kimliği kullanılmaz.
* İstediğiniz zaman **Ayarlar → Kullanım istatistikleri** bölümünden kapatabilirsiniz.

---

### 6. İzinler ve Amaçları

* **Bildirim İzni (POST_NOTIFICATIONS):** Günlük tefekkür hatırlatmalarını göndermek için. Cihaz ayarlarından istediğiniz zaman kapatabilirsiniz.
* **Başlangıçta Çalışma (RECEIVE_BOOT_COMPLETED):** Cihaz yeniden başladığında hatırlatıcıların kesintisiz devam etmesi için.
* **İnternet ve Ağ Durumu (INTERNET, ACCESS_NETWORK_STATE):** Reklamların, istatistiklerin ve duyuruların çalışabilmesi için.
* **Reklam Kimliği (AD_ID):** Google AdMob'un reklam gösterimi ve ölçümü için.
* **Yaklaşık Konum (ACCESS_COARSE_LOCATION, isteğe bağlı):** Yalnızca kıble pusulası için; konum cihazdan çıkmaz.

---

### 7. Play Store Bağlantıları

Uygulamadaki "Uygulamayı Puanla" ve "Uygulamayı Paylaş" seçenekleri yalnızca Google Play Store sayfasını açar veya paylaşım menüsünü gösterir. Bu işlemler sırasında tarafımızca herhangi bir veri toplanmaz.

---

### 8. Çocukların Gizliliği

Uygulama 13 yaşından küçük çocuklara yönelik olarak tasarlanmamıştır ve bilerek 13 yaşından küçük çocuklardan kişisel veri toplamayız. 13 yaşından küçük bir çocuğun veri paylaştığını fark etmeniz durumunda aşağıdaki iletişim adresinden bize ulaşabilirsiniz.

---

### 9. Veri Güvenliği

Cihazınızda saklanan veriler Android işletim sisteminin uygulama korumalı alanı (sandbox) içinde tutulur. Uygulama kodu, yetkisiz incelemeye karşı R8/ProGuard ile karartılır.

---

### 10. Haklarınız (KVKK / GDPR)

6698 sayılı Kişisel Verilerin Korunması Kanunu ve (geçerli olduğu durumlarda) Avrupa Birliği Genel Veri Koruma Tüzüğü kapsamında; verilerinizin işlenip işlenmediğini öğrenme, bilgi talep etme, düzeltme, silme ve işlemeye itiraz etme haklarına sahipsiniz. Cihazınızda saklanan verileri uygulamayı kaldırarak silebilirsiniz. Reklamlarla ilgili veriler Google tarafından işlendiğinden, bu konudaki talepler için Google'ın gizlilik araçlarını da kullanabilirsiniz.

---

### 11. Gizlilik Politikası Değişiklikleri

Bu politikayı zaman zaman güncelleyebiliriz. Güncel politika her zaman bu sayfada yayınlanır ve "Son Güncelleme" tarihi değiştirilir.

---

### 12. İletişim

* **Geliştirici:** Mustafa Fatih Şen
* **E-posta:** mfatihsen33@gmail.com

---

## English Summary

**Last updated:** December 5, 2026

* **On-device data:** Your notes, favorites, dhikr counters, memorization progress, quiz scores and settings are stored **only on your device**. We do not collect, sell or share them. Uninstalling the app deletes them.
* **Qibla compass (optional):** Uses your approximate location only on your device to calculate the Qibla direction; it is never sent to us or anyone else, including ad networks.
* **Reminders & widgets:** Run locally on your device (WorkManager); no external server is contacted. Announcements are sent with Firebase Cloud Messaging (Google), which uses a random notification ID; turning off **Settings → Announcements** deletes it.
* **Usage statistics:** Google Firebase Analytics processes which screens are opened, ad impressions, device/app information, a random app ID and approximate location derived from your IP address. Your notes, favorites, dhikr and the names you read are **not** sent. No analytics ID is used in the EEA, UK and Switzerland. You can turn it off in **Settings → Usage statistics**.
* **Advertising:** The app shows ads provided by **Google AdMob** (a banner, and cards labelled "Ad" in the names list and at the end of a name's page). AdMob may collect your **advertising ID**, **IP address / approximate location**, **device information** and **ad interaction / diagnostic data** to serve and measure ads and to prevent fraud. This data is processed by Google, not stored by us. See [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites). Only ads rated for general audiences (G) are requested.
* **Consent:** Users in the EEA, UK and Switzerland are asked for consent via Google's User Messaging Platform. You can change your choice anytime from **"Ad Privacy Settings"** in the app menu, and reset or delete your advertising ID in your device settings.
* **Children:** The app is not directed at children under 13 and we do not knowingly collect personal data from them.
* **Contact:** Mustafa Fatih Şen — mfatihsen33@gmail.com
