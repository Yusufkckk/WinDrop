# 📖 WinDrop Sistem Kitapçığı & Adım Adım Kurulum Rehberi

Bu kitapçık, **WinDrop**'u bilgisayarınıza ve telefonunuza sıfırdan, hiçbir adımı atlamadan **2 dakika içinde** kurmanız için hazırlanmıştır.

---

## 1. Bölüm — Bilgisayar (Windows) Kurulumu

### Adım 1: İndir ve Çalıştır
1. [**WinDrop.exe (Son Sürüm)**](https://github.com/Yusufkckk/WinDrop/releases/latest/download/WinDrop.exe) dosyasını indirin ve çift tıklayın.
2. Windows SmartScreen *"Windows bilgisayarınızı korudu"* uyarısı gösterirse:
   - **Daha fazla bilgi** → **Yine de çalıştır** seçeneğine tıklayın.

### Adım 2: Otomatik Kurulum
Ekstra kurulum sihirbazı yoktur; WinDrop 2–3 saniye içinde kendini sessizce kurar:
- `%LOCALAPPDATA%\Programs\WinDrop\WinDrop.exe` konumuna yerleşir,
- Masaüstüne **WinDrop** kısayolunu ekler,
- Windows açılışında saat yanında (sistem tepsisinde) otomatik başlamayı ayarlar.

### Adım 3: Güvenlik Duvarı İzni (Tek Tık)
İlk açılışta ekrana gelen **Hızlı Kurulum Sihirbazı**'nda (veya panelin üstündeki sarı uyarı çubuğunda):
1. **Güvenlik Duvarı İzni Ver** butonuna tıklayın ve açılan Windows onay penceresinde **Evet** deyin.
2. Bu işlem `8081 (TCP)` ve `mDNS 5353 (UDP)` kurallarını otomatik ekler; telefonunuzun bilgisayarınızı anında bulmasını sağlar.

---

## 2. Bölüm — Telefon Bağlantısı (iPhone & Android)

### Adım 1: QR Kodu Okut
1. Bilgisayardaki WinDrop panelinde sol alttaki **📱 QR ile Bağlan** butonuna tıklayın.
2. iPhone veya Android kameranızı QR koda tutun ve açılan bağlantıya dokunun.
   *(Telefon ile bilgisayar **aynı Wi-Fi** ağında olmalıdır.)*

### Adım 2: Uygulamayı Ana Ekrana Ekle (En Kolay Yol)
Açılan kurulum sayfasında **WinDrop'u Aç (Dosya & Metin)** butonuna dokunun:
- **iPhone (Safari):** Alttaki **Paylaş (⬆️)** simgesine dokunun → **Ana Ekrana Ekle** → **Ekle**.
- **Android (Chrome):** Sağ üst **⋮ Menü** → **Ana ekrana ekle** → **Ekle**.

Artık ana ekranınızda **WinDrop** ikonu gerçek bir uygulama gibi durur. Fotoğraf, video, çoklu ZIP ve çift yönlü metin/pano aktarımı **ekstra hiçbir şey kurmadan** çalışır.

---

## 3. Bölüm — iPhone Kestirmelerinin Sırayla Kurulumu (Paylaş Menüsü)

Fotoğraflar, Safari veya Dosyalar uygulamasındayken doğrudan **Paylaş → PC'ye Gönder** demek için 2 adet Apple Kestirmesi vardır:
1. **`PC-Gonder`** *(iPhone → PC'ye fotoğraf, video, dosya, metin gönderir)*
2. **`Fotograflara-Kaydet`** *(PC'den açılan görselleri tek dokunuşla Fotoğraflar galerisine kaydeder)*

Aşağıdaki **iki yöntemden birini** seçebilirsiniz. **Yöntem B** hiçbir ek güvenlik ayarı gerektirmez ve 30 saniyede kurulur.

---

### Yöntem A — Hazır `.shortcut` Dosyası ile Kurulum
1. QR ile açılan kurulum sayfasında **2. Adım — iPhone Paylaş Menüsü Kestirmeleri** bölümüne inin.
2. **`PC-Gonder`** ve **`Fotograflara-Kaydet`** yanındaki **İndir** butonlarına dokunun.
3. iPhone'da **Dosyalar → İndirilenler** klasörünü açıp indirdiğiniz dosyaya dokunun → **Kestirme Ekle**.
   - *"Güvenilmeyen Kısayollar"* uyarısı çıkarsa: **Ayarlar → Uygulamalar → Kısayollar → Güvenilmeyen Kısayollara İzin Ver** anahtarını açıp dosyaya tekrar dokunun.
4. **URL Kontrolü (Önemli):**
   - Evde/ofiste ağda **tek bilgisayar** WinDrop kullanıyorsa kestirme doğrudan çalışır.
   - Aynı Wi-Fi'da **birden fazla bilgisayar** WinDrop kullanıyorsa, kurulum sayfasındaki kişisel `.../k/<anahtar>/upload` adresini **Kopyala** ile alın → `PC-Gonder` kestirmesini düzenleyip 2. bloktaki URL alanına yapıştırın.

---

### Yöntem B — Apple Kestirmeler'den Sıfırdan 3 Blokla Kurulum (Önerilen — Ayar Gerektirmez)

#### 1. Kestirme: `PC-Gonder` (iPhone → PC)
Önce bilgisayardaki WinDrop panelinden (veya telefondaki kurulum sayfasından) **Kişisel Kısayol URL**'sini kopyalayın (`http://windrop-....local:8081/k/<anahtar>/upload`).

1. iPhone'da **Kestirmeler (Shortcuts)** uygulamasını açın ve sağ üstteki **`+`** butonuna dokunun.
2. Alttaki **`ⓘ` (Bilgi)** simgesine dokunun → **Paylaşma Sayfasında Göster** anahtarını **açın** → **Bitti**.
3. En üstte otomatik oluşan **1. Blok** şöyle görünmelidir:
   - **`Paylaşma Sayfası`** giriş yüzeyinden **`Görüntüler, Medya, Dosyalar, Metin`** girişini al
   - *Giriş yoksa:* **`Sürdür`**
4. Alttaki arama çubuğuna **`URL'nin İçeriğini Al`** yazıp ekleyin (**2. Blok**):
   - URL alanına kopyaladığınız kişisel adresi yapıştırın (`http://windrop-....local:8081/k/<anahtar>/upload`).
   - Bloğun sağındaki küçük **`›` (ok)** simgesine dokunup gelişmiş ayarları açın:
     - **Yöntem:** `POST`
     - **İstek Gövdesi:** `Dosya`
     - **Dosya:** `Kestirme Girişi`
5. Alttaki arama çubuğuna **`Bildirim Göster`** yazıp ekleyin (**3. Blok**):
   - Metin alanına **`URL'nin İçeriği`** değişkenini seçin.
6. Üstteki kestirme adına dokunup **`PC-Gonder`** yazın ve **Bitti**'ye basın.

**Test:** Fotoğraflar → herhangi bir fotoğraf → **Paylaş → PC-Gonder**. İlk seferde *"Yerel ağdaki cihazlara erişim"* izni sorarsa **İzin Ver** deyin. Ekranda `✓ Gönderildi` bildirimi çıkacak ve fotoğraf anında PC'deki `Gelenler` klasörüne düşecektir.

---

#### 2. Kestirme: `Fotograflara-Kaydet` (PC → iPhone Galerisi)
Bu kestirmede hiçbir PC adresi yazmanız gerekmez, tüm bilgisayarlarla doğrudan çalışır:

1. **Kestirmeler → `+`** → **`ⓘ`** → **Paylaşma Sayfasında Göster** açık → **Bitti**.
2. **1. Blok:** **`Paylaşma Sayfası`** giriş yüzeyinden **`URL'ler ve Görüntüler`** girişini al (*Giriş yoksa:* `Sürdür`).
3. **2. Blok:** **`URL'nin İçeriğini Al`** ekleyin → URL alanına **`Kestirme Girişi`** seçin.
4. **3. Blok:** **`Fotoğraf Albümüne Kaydet`** ekleyin → **`URL'nin İçeriği`** girişini **`Son Kaydedilenler`** grubuna kaydet.
5. Kestirme adını **`Fotograflara-Kaydet`** yapıp **Bitti**'ye basın.

---

## 4. Bölüm — Günlük Kullanım İpuçları

- **PC'den Telefona Dosya Gönderme:** Windows'ta dosyaları doğrudan WinDrop penceresinin üzerine sürükleyip bırakın → telefonda **PC'den indir** listesinde anında görünür. Birden fazla dosya varsa **Seç → ZIP İndir** veya **Tümünü ZIP İndir** ile tek seferde indirebilirsiniz.
- **Çift Yönlü Metin & Pano:**
  - Telefondan **Metin & Pano** sekmesine yazıp gönderdiğiniz metin/link, PC'de otomatik olarak Windows panosuna kopyalanır (`Ctrl+V` ile hemen yapıştırabilirsiniz).
  - PC'de **📋 Panoyu Gönder** butonuna (veya sağ alt tray simgesine sağ tık → *Panoyu Telefona Gönder*) bastığınızda Windows panonuz anında telefona gider.
- **Ertesi Gün / Wi-Fi Kopması:** Bilgisayar uykuya geçip ertesi gün uyandığında veya Wi-Fi değiştiğinde WinDrop bağlantıyı otomatik yeniler. Nadir durumlarda paneldeki **↻ Ağ** butonuna basarak anında tazeleyebilirsiniz.
- **Otomatik Güncelleme:** Yeni sürüm yayınlandığında panelin üstünde mavi güncelleme çubuğu çıkar; **Tek Tıkla Güncelle**'ye bastığınızda ayarlarınız ve kişisel anahtarınız korunarak 5 saniyede güncellenir.

---

## 5. Bölüm — Sık Sorulanlar & Sorun Giderme

| Durum | Çözüm |
|---|---|
| Telefon PC'yi bulamıyor | İki cihazın da aynı Wi-Fi'da olduğundan emin olun. Panelde **⚙ Tanı → 🛡 Güvenlik Duvarı İzni** ve ardından **↻ Ağ** butonuna basın. |
| Misafir / şirket Wi-Fi'ında `.local` açılmıyor | Panelde **QR ile Bağlan → IP ile QR göster** seçeneğini kullanın. |
| iPhone kestirmesi *"ağ hatası"* veriyor | **Ayarlar → Gizlilik ve Güvenlik → Yerel Ağ → Kestirmeler** izninin açık olduğunu kontrol edin. |
| Dosyalar PC'de nereye kaydediliyor? | `Belgeler\WinDrop\Gelenler` ve `Belgeler\WinDrop\Paylasilanlar` klasörlerine. |

---

<p align="center"><b>WinDrop</b> &middot; Developed by <b>Yusuf Koçak</b></p>
