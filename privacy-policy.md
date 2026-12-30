# Gizlilik Politikası (Privacy Policy)

**Son Güncelleme:** 30 Aralık 2026

**Esma-ül Hüsna** ("Uygulama") mobil uygulaması olarak, kullanıcılarımızın gizliliğine ve kişisel verilerinin güvenliğine önem veriyoruz. Bu Gizlilik Politikası, uygulamamızı kullandığınızda hangi verilerin işlendiğini, bu verilerin nasıl kullanıldığını ve haklarınızı açıklamaktadır.

*English summary is available at the end of this page.*

---

### 1. Cihazınızda Saklanan Veriler

Uygulamanın temel özellikleri **yerel öncelikli (local-first)** çalışır. Aşağıdaki veriler **yalnızca cihazınızda** saklanır; tarafımızca herhangi bir sunucuya gönderilmez, satılmaz veya üçüncü kişilerle paylaşılmaz:

* **Tefekkür notları ve favoriler** (Room / SQLite yerel veritabanı)
* **Zikir sayaçları, ezber ilerlemesi, test skorları**
* **Kaza namazı, hatim ve sure ezberi takibi, günlük gelişim kayıtları**
* **Namaz takibi** ("Kıldım" işaretleri, seri) ve kılınmayan vakitleri kaza borcuna ekleme kayıtları
* **Oruç takibi ve Kadın Özel kayıtları** (özel gün kayıtları buluta da yedeklenmez)
* **Uygulama ayarları** (tema, dil, Arapça hat, bildirim sıklığı, sessiz saatler, namaz vakti / kerahat / sahur bildirim tercihleri, hesaplama yöntemi vb.)

Uygulamayı kaldırdığınızda bu veriler cihazınızdan kalıcı olarak silinir.

---

### 2. Bildirimler ve Widget

Günlük hatırlatıcı bildirimleri, dönüş hatırlatıcısı, namaz vakti bildirimleri (vakit girişi, vakitten önce hatırlatma, kerahat başlangıcı / bitişi, "kılmadıysan hatırlat", Ramazan'da sahur hatırlatması, isteğe bağlı kalıcı "sıradaki vakit" geri sayımı) ve ana ekran widget'ları, cihaz içindeki Android servisleri (WorkManager, AlarmManager, BroadcastReceiver) ile çalışır. Vakitler cihazınızda hesaplanır; bu özellikler için harici bir sunucuya bağlantı kurulmaz. Bildirimdeki "Kıldım" butonu yalnızca cihazınızdaki namaz takibine işaret koyar.

Yenilik duyuruları **Firebase Cloud Messaging** (Google) ile gönderilir; bunun için cihazınıza ait rastgele bir bildirim kimliği Google tarafından işlenir. **Ayarlar → Duyurular** kapatılınca bu kimlik silinir.

---

### 3. Kıble Pusulası ve Namaz Vakitleri (Konum)

Kıble pusulası ve namaz vakitleri, Kâbe'nin yönünü ve bulunduğunuz yerin vakitlerini hesaplamak için cihazınızın **yaklaşık konumunu** kullanır (yalnızca siz izin verirseniz).

* Konumunuz **yalnızca cihazınızda** kıble açısı, Mekke'ye uzaklık ve namaz vakitleri hesabı için kullanılır; **hiçbir sunucuya gönderilmez**, tarafımızca toplanmaz ve üçüncü kişilerle (reklam ağları dahil) paylaşılmaz.
* Namaz vakitleri internet olmadan, tamamen cihazınızda hesaplanır. Türkiye'de vakitlerin Diyanet takvimiyle aynı olması için konumunuz cihazda en yakın ilçe merkezine eşlenir; bu eşleme de cihazdan çıkmaz.
* Konum izni vermek istemezseniz namaz vakitleri için il ve ilçenizi kendiniz seçebilirsiniz; seçiminiz yalnızca cihazınızda saklanır.
* Bir sonraki açılışta beklemeden çalışması için son yaklaşık konum yalnızca cihazınızda saklanır; uygulamayı kaldırdığınızda silinir.
* Konum izni isteğe bağlıdır; vermezseniz uygulamanın diğer tüm özellikleri çalışmaya devam eder. İzni istediğiniz zaman cihaz ayarlarından geri alabilirsiniz.
* Pusula yönü için cihazınızın manyetik alan / hareket sensörleri kullanılır; bu veriler de cihazdan çıkmaz.

---

### 4. Kur'an-ı Kerim, Canlı Yayın ve Paylaşım

* **Kur'an-ı Kerim:** Uygulama Kur'an metnini veya mealini kendi içinde barındırmaz. Kur'an bölümü, Diyanet İşleri Başkanlığı'nın **Kur'an-ı Kerim Portalı'nı (kuran.diyanet.gov.tr)** cihazınızın tarayıcısıyla uygulama içi bir sekmede (Chrome Custom Tabs) açar. Bu sayfa Diyanet'e aittir ve kendi gizlilik politikası geçerlidir; uygulama bu sayfadaki etkinliğiniz hakkında veri toplamaz. Uygulama yalnızca seçtiğiniz sure / sayfa numarasını bağlantıya ekler.
* **Canlı yayın:** Mescid-i Haram canlı yayını YouTube uygulamasında veya tarayıcıda açılır; bu hizmetlerde Google'ın gizlilik politikası geçerlidir.
* **Paylaşım:** Esma kartı, Ramazan imsakiyesi ve "bugünün sahur / iftar" görselleri cihazınızda oluşturulur ve yalnızca sizin seçtiğiniz uygulama (WhatsApp vb.) ile paylaşılır; tarafımıza gönderilmez.

---

### 5. Reklamlar (Google AdMob)

Uygulama ücretsizdir ve geliştirilmesine destek olmak amacıyla **Google AdMob** tarafından sağlanan reklamlar gösterir: ekranın altında banner, esma listesinin arasında, esma detayının sonunda ve Namaz sekmesinde "Reklam" etiketli kartlar. Ayrıca yalnızca **siz isterseniz** izlenen ödüllü reklamlar vardır ("Geliştiriciye destek ol" ve Günün Sorusu'nda "Bir hak daha"); bunlar kendiliğinden açılmaz, karşılığında yalnızca uygulama içi bir ödül (Destekçi rozeti, ikinci cevap hakkı) verilir.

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

### 6. Kullanım İstatistikleri (Firebase Analytics)

Uygulamayı geliştirmek için **Google Firebase Analytics** kullanılır. Uygulamanın hangi ekranlarının açıldığı, reklam gösterimleri, cihaz / uygulama bilgileri, rastgele bir uygulama kimliği ve IP adresinden türetilen yaklaşık konum (ülke / şehir) Google tarafından işlenir.

* **Notlarınız, favorileriniz, zikirleriniz, hangi esmayı okuduğunuz, konumunuz ve namaz takibiniz gönderilmez.**
* Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre'de istatistik kimliği kullanılmaz.
* İstediğiniz zaman **Ayarlar → Kullanım istatistikleri** bölümünden kapatabilirsiniz.

---

### 7. İzinler ve Amaçları

* **Bildirim İzni (POST_NOTIFICATIONS):** Günlük tefekkür hatırlatmalarını ve (açtığınız takdirde) namaz vakti, kerahat ve sahur bildirimlerini göndermek için. Cihaz ayarlarından istediğiniz zaman kapatabilirsiniz.
* **Alarmlar ve Hatırlatıcılar (SCHEDULE_EXACT_ALARM, isteğe bağlı):** Namaz vakti bildirimlerinin ve vakit widget'larının vakit girdiği dakika gelmesi için. Vermezseniz bildirimler birkaç dakika gecikebilir.
* **Saat Uygulamasına Alarm Kurma (SET_ALARM):** Yalnızca siz "sahur alarmı kur" seçeneğine dokunduğunuzda, telefonunuzun saat uygulamasında sahur alarmı oluşturmak için.
* **Başlangıçta Çalışma (RECEIVE_BOOT_COMPLETED):** Cihaz yeniden başladığında hatırlatıcıların ve namaz vakti bildirimlerinin kesintisiz devam etmesi için.
* **İnternet ve Ağ Durumu (INTERNET, ACCESS_NETWORK_STATE):** Reklamların, istatistiklerin ve duyuruların çalışabilmesi için.
* **Reklam Kimliği (AD_ID):** Google AdMob'un reklam gösterimi ve ölçümü için.
* **Yaklaşık Konum (ACCESS_COARSE_LOCATION, isteğe bağlı):** Yalnızca kıble pusulası ve namaz vakitleri için; konum cihazdan çıkmaz.

---

### 8. Play Store Bağlantıları

Uygulamadaki "Uygulamayı Puanla" ve "Uygulamayı Paylaş" seçenekleri yalnızca Google Play Store sayfasını açar veya paylaşım menüsünü gösterir. Bu işlemler sırasında tarafımızca herhangi bir veri toplanmaz.

---

### 9. Çocukların Gizliliği

Uygulama 13 yaşından küçük çocuklara yönelik olarak tasarlanmamıştır ve bilerek 13 yaşından küçük çocuklardan kişisel veri toplamayız. 13 yaşından küçük bir çocuğun veri paylaştığını fark etmeniz durumunda aşağıdaki iletişim adresinden bize ulaşabilirsiniz.

---

### 10. Veri Güvenliği

Cihazınızda saklanan veriler Android işletim sisteminin uygulama korumalı alanı (sandbox) içinde tutulur. Uygulama kodu, yetkisiz incelemeye karşı R8/ProGuard ile karartılır.

---

### 11. Haklarınız (KVKK / GDPR)

6698 sayılı Kişisel Verilerin Korunması Kanunu ve (geçerli olduğu durumlarda) Avrupa Birliği Genel Veri Koruma Tüzüğü kapsamında; verilerinizin işlenip işlenmediğini öğrenme, bilgi talep etme, düzeltme, silme ve işlemeye itiraz etme haklarına sahipsiniz. Cihazınızda saklanan verileri uygulamayı kaldırarak silebilirsiniz. Reklamlarla ilgili veriler Google tarafından işlendiğinden, bu konudaki talepler için Google'ın gizlilik araçlarını da kullanabilirsiniz.

---

### 12. Gizlilik Politikası Değişiklikleri

Bu politikayı zaman zaman güncelleyebiliriz. Güncel politika her zaman bu sayfada yayınlanır ve "Son Güncelleme" tarihi değiştirilir.

---

### 13. İletişim

* **Geliştirici:** Mustafa Fatih Şen
* **E-posta:** mfatihsen33@gmail.com

---

## English Summary

**Last updated:** December 30, 2026

* **On-device data:** Your notes, favorites, dhikr counters, memorization progress, quiz scores, missed prayer / khatm / surah trackers, prayer tracker ("Prayed" marks), fasting tracker, "For Women" records (special days, also kept out of cloud backup), daily progress records and settings are stored **only on your device**. We do not collect, sell or share them. Uninstalling the app deletes them.
* **Qibla compass and prayer times (optional):** Use your approximate location only on your device to calculate the Qibla direction and prayer times (offline); it is never sent to us or anyone else, including ad networks. Instead of sharing your location you can choose your city in Turkey manually.
* **Reminders, prayer notifications & widgets:** Run locally on your device (WorkManager, AlarmManager); prayer times are calculated on the device and no external server is contacted. Optional permissions: "Alarms & reminders" (exact timing) and setting a suhoor alarm in your clock app (only when you tap it).
* **Quran, live stream & sharing:** The app does not contain the Quran text or translation; the Quran section opens Diyanet's Quran portal (kuran.diyanet.gov.tr) in an in-app browser tab, where Diyanet's own policy applies. The Masjid al-Haram live stream opens on YouTube. Shared images (name cards, Ramadan timetable) are created on your device and shared only with the app you choose. Announcements are sent with Firebase Cloud Messaging (Google), which uses a random notification ID; turning off **Settings → Announcements** deletes it.
* **Usage statistics:** Google Firebase Analytics processes which screens are opened, ad impressions, device/app information, a random app ID and approximate location derived from your IP address. Your notes, favorites, dhikr, the names you read, your location and your prayer tracker are **not** sent. No analytics ID is used in the EEA, UK and Switzerland. You can turn it off in **Settings → Usage statistics**.
* **Advertising:** The app shows ads provided by **Google AdMob** (a banner, and cards labelled "Ad" in the names list, at the end of a name's page and in the Prayer tab). Rewarded ads are shown **only when you choose to watch one** ("Support the developer", or "One more try" in the Question of the Day) and give only an in-app reward (Supporter badge, a second answer). AdMob may collect your **advertising ID**, **IP address / approximate location**, **device information** and **ad interaction / diagnostic data** to serve and measure ads and to prevent fraud. This data is processed by Google, not stored by us. See [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites). Only ads rated for general audiences (G) are requested.
* **Consent:** Users in the EEA, UK and Switzerland are asked for consent via Google's User Messaging Platform. You can change your choice anytime from **"Ad Privacy Settings"** in the app menu, and reset or delete your advertising ID in your device settings.
* **Children:** The app is not directed at children under 13 and we do not knowingly collect personal data from them.
* **Contact:** Mustafa Fatih Şen — mfatihsen33@gmail.com
