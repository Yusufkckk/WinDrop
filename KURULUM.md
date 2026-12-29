<p align="center">
  <img src="icon.png" width="76" alt="WinDrop Logo">
</p>

<h1 align="center">WinDrop — Görsel Sistem & Kurulum Kitapçığı</h1>

<p align="center">
  Bilgisayarınızı ve telefonunuzu hiçbir adımı atlamadan <b>2 dakika içinde</b> birbirine bağlayın.
</p>

---

## 1. Bölüm — Bilgisayar (Windows) Kurulumu

<p align="center">
  <img src="assets/guide-01-pc-kurulum.jpg" alt="1. Bilgisayar Kurulumu" width="100%">
</p>

1. **İndir & Çift Tıkla:** [**WinDrop.exe (Son Sürüm)**](https://github.com/Yusufkckk/WinDrop/releases/latest/download/WinDrop.exe) dosyasını indirin ve çalıştırın.
   - Windows SmartScreen *"Windows bilgisayarınızı korudu"* uyarısı gösterirse **Daha fazla bilgi → Yine de çalıştır** deyin.
2. **Otomatik Kurulur:** Ekstra kurulum sihirbazı yoktur; WinDrop 2–3 saniye içinde kendini `%LOCALAPPDATA%\Programs\WinDrop\` konumuna kurar, masaüstüne simge ekler ve Windows açılışında arka planda (saat yanında) başlamayı ayarlar.
3. **Güvenlik Duvarı İzni:** İlk açılış sihirbazında (veya panelin üstündeki uyarıda) **İzin Ver**'e tıklayın → açılan Windows onayında **Evet** deyin (`8081 TCP` ve `mDNS 5353 UDP` otomatik açılır).

---

## 2. Bölüm — QR Okut & Ana Ekrana Ekle (iPhone & Android)

<p align="center">
  <img src="assets/guide-02-qr-pwa.jpg" alt="2. QR Okut ve Ana Ekrana Ekle" width="100%">
</p>

1. **QR Kodu Okut:** PC panelindeki **📱 QR ile Bağlan** butonuna tıklayın ve telefon kameranızla okutun *(aynı Wi-Fi ağında olmalısınız)*.
2. **Paylaş'a Dokun:** Açılan sayfada **WinDrop'u Aç**'a basın; iPhone Safari'de alttaki **Paylaş (⬆️)** simgesine, Android Chrome'da sağ üst **⋮ Menü**'ye dokunun.
3. **Ana Ekrana Ekle:** **Ana Ekrana Ekle → Ekle** deyin. Artık ana ekranınızda gerçek uygulama gibi **WinDrop** ikonu hazır! Fotoğraf, video, çoklu ZIP ve çift yönlü metin/pano hemen çalışır.

---

## 3. Bölüm — iPhone Kestirmelerinin Sırayla Kurulumu (Paylaş Menüsü)

Fotoğraflar, Safari veya Dosyalar içindeyken doğrudan **Paylaş → PC-Gonder** diyebilmek için 2 adet Apple Kestirmesi vardır.

> **Hızlı Seçenek (Hazır Dosya):** QR ile açılan kurulum sayfasından `PC-Gonder.shortcut` ve `Fotograflara-Kaydet.shortcut` dosyalarını indirip **Dosyalar → İndirilenler**'den dokunarak ekleyebilirsiniz *(gerekirse Ayarlar → Uygulamalar → Kısayollar → Güvenilmeyen Kısayollara İzin Ver açık olmalı)*.
>
> **Önerilen Seçenek (Hiç Ek Ayar Gerektirmez):** Aşağıdaki iki görsel şemayı takip ederek Apple **Kestirmeler → `+`** ile 30 saniyede kendiniz oluşturabilirsiniz.

---

### 3.1 — `PC-Gonder` Kestirmesi (iPhone → PC)

<p align="center">
  <img src="assets/guide-03-pc-gonder.jpg" alt="3. iPhone Kestirmesi: PC-Gonder" width="100%">
</p>

Önce bilgisayardaki WinDrop panelinden (veya telefondaki kurulum sayfasından) **Kişisel Kısayol URL**'sini kopyalayın (`http://windrop-....local:8081/k/<anahtar>/upload`).

1. **Blok 1 — Paylaşma Sayfası Girişi:**
   - **Kestirmeler → `+`** → alttaki **`ⓘ`** simgesine dokunun → **Paylaşma Sayfasında Göster** açık → **Bitti**.
   - Üstteki bloğu **Görüntüler, Medya, Dosyalar, Metin** seçili, *Giriş yoksa:* **Sürdür** olarak bırakın.
2. **Blok 2 — `URL'nin İçeriğini Al`:**
   - URL alanına kopyaladığınız kişisel `.../k/<anahtar>/upload` adresini yapıştırın.
   - Bloğun sağındaki küçük **`›`** okuna basıp açın:
     - **Yöntem:** `POST`
     - **İstek Gövdesi:** `Dosya`
     - **Dosya:** `Kestirme Girişi`
3. **Blok 3 — `Bildirim Göster`:**
   - Metin alanına **`URL'nin İçeriği`** seçin.
4. Kestirme adını **`PC-Gonder`** yapıp **Bitti**'ye basın. İlk gönderimde *"Yerel ağdaki cihazlara erişim"* sorarsa **İzin Ver** deyin.

---

### 3.2 — `Fotograflara-Kaydet` Kestirmesi (PC → iPhone Galerisi)

<p align="center">
  <img src="assets/guide-04-galeri-kaydet.jpg" alt="4. iPhone Kestirmesi: Fotograflara-Kaydet" width="100%">
</p>

1. **Blok 1:** **Kestirmeler → `+`** → **`ⓘ`** → **Paylaşma Sayfasında Göster** açık → **URL'ler ve Görüntüler** girişini al *(Giriş yoksa: Sürdür)*.
2. **Blok 2:** **`URL'nin İçeriğini Al`** ekleyin → URL alanına **`Kestirme Girişi`** seçin.
3. **Blok 3:** **`Fotoğraf Albümüne Kaydet`** ekleyin → **`URL'nin İçeriği`** girişini **`Son Kaydedilenler`** grubuna kaydet.
4. Kestirme adını **`Fotograflara-Kaydet`** yapıp **Bitti**'ye basın. *(URL ayarı gerekmez, tüm bilgisayarlarla doğrudan çalışır.)*

---

## 4. Bölüm — Günlük Kullanım & Sorun Giderme

- **PC → Telefon:** Windows'tan herhangi bir dosyayı WinDrop penceresine sürükleyip bırakın. Telefonda **Seç → ZIP İndir** ile birden fazla fotoğrafı tek seferde indirebilirsiniz.
- **Metin & Pano:** Telefondan gönderilen metin/link PC panosuna otomatik kopyalanır (`Ctrl+V`). PC'de **📋 Panoyu Gönder** ile panonuz anında telefona gider.
- **Uyku / Wi-Fi Kopması:** Ertesi gün PC uyandığında veya Wi-Fi değiştiğinde WinDrop bağlantıyı otomatik yeniler; gerekirse panelde **↻ Ağ** butonuna basabilirsiniz.

| Sorun | Hızlı Çözüm |
|---|---|
| Telefon PC'yi bulamıyor | Aynı Wi-Fi'da olduğunuzu doğrulayın; panelde **⚙ Tanı → 🛡 Güvenlik Duvarı İzni** ve **↻ Ağ**'a basın. |
| Misafir / şirket ağında `.local` açılmıyor | Panelde **QR ile Bağlan → IP ile QR göster** seçeneğini kullanın. |
| Kestirme *"ağ hatası"* veriyor | **Ayarlar → Gizlilik ve Güvenlik → Yerel Ağ → Kestirmeler** iznini açın. |
| Dosyalar PC'de nereye gidiyor? | `Belgeler\WinDrop\Gelenler` ve `Belgeler\WinDrop\Paylasilanlar` |

---

<p align="center">
  <a href="README.md">← Ana Sayfaya Dön</a> &nbsp;&middot;&nbsp; <b>WinDrop</b> &middot; Developed by <b>Yusuf Koçak</b>
</p>
