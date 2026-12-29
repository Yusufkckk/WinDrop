<p align="center">
  <img src="icon.png" width="96" alt="WinDrop Logo">
</p>

<h1 align="center">WinDrop</h1>

<p align="center">
  <b>iPhone / Android ↔ Windows PC arasında yerel Wi-Fi üzerinden anında fotoğraf, video, dosya ve metin/pano aktarımı.</b>
</p>

<p align="center">
  <a href="https://github.com/Yusufkckk/WinDrop/releases/latest/download/WinDrop.exe">
    <img src="https://img.shields.io/badge/İndir-WinDrop.exe%20(v2.4.1)-2563eb?style=for-the-badge&logo=windows" alt="WinDrop İndir">
  </a>
  &nbsp;
  <a href="KURULUM.md">
    <img src="https://img.shields.io/badge/📖_Sistem_Kitapçığı-Adım_Adım_Kurulum-0f172a?style=for-the-badge" alt="Kurulum Kitapçığı">
  </a>
</p>

<p align="center">
  <img src="assets/01-hero.jpg" alt="WinDrop — iPhone ↔ Windows Kablosuz Aktarım" width="100%">
</p>

---

## Neden WinDrop?

- **İnternet ve bulut gerekmez:** Tüm aktarımlar doğrudan kendi yerel Wi-Fi ağında, telefonun ile bilgisayarın arasında gerçekleşir.
- **Hesap, kayıt, abonelik yok:** İndir, çift tıkla, QR okut — 30 saniyede hazır.
- **Telefona uygulama kurmak zorunda değilsin:** QR okut → Ana Ekrana Ekle (PWA) veya isteğe bağlı iPhone Paylaş Menüsü Kestirmeleri.
- **Kesintisiz yeniden bağlantı:** PC uykuya geçip ertesi gün uyandığında veya Wi-Fi koptuğunda bağlantı kendini otomatik yeniler.
- **Kişisel güvenlik anahtarı:** Aynı Wi-Fi ağında birden fazla PC olsa bile her bilgisayar kendi rastgele `/k/<anahtar>` adresini kullanır; yanlış PC'ye dosya düşmez.

---

## Görsellerle Özellikler

### 1. Sürükle, Bırak — Anında Telefonda
Windows'ta herhangi bir fotoğrafı, videoyu veya belgeyi WinDrop penceresine sürükleyip bırakman yeterli. Sade, modern, göz yormayan masaüstü deneyimi (açık & koyu tema destekli).

<p align="center">
  <img src="assets/02-masaustu.jpg" alt="WinDrop Masaüstü Arayüzü ve Sürükle Bırak" width="100%">
</p>

### 2. Çift Yönlü Metin & Pano + Çoklu ZIP İndirme
Telefondan gönderilen metin ve linkler anında Windows panosuna kopyalanır; PC panosundaki metin tek tıkla telefona gider. Birden fazla fotoğraf veya dosyayı tek seferde **ZIP** olarak indirebilirsin.

<p align="center">
  <img src="assets/03-pano-zip.jpg" alt="WinDrop Anlık Pano ve Çoklu ZIP İndirme" width="100%">
</p>

### 3. 30 Saniyede QR Kurulum & Hazır iPhone Kestirmeleri
İlk açılışta rehberli kurulum sihirbazı Güvenlik Duvarı izinlerini tek tıkla ekler, QR ile telefonu bağlar ve iPhone Paylaş Menüsü (*PC-Gonder / Fotograflara-Kaydet*) için hazır kestirme rehberini sunar.

<p align="center">
  <img src="assets/04-qr-kurulum.jpg" alt="WinDrop 30 Saniyede QR Kurulum" width="100%">
</p>

---

## Sırayla Kurulum Özeti

> Tüm detaylar, ekran ayarları ve sorun giderme adımları için: [**📖 Sistem Kitapçığı & Kurulum Rehberi (KURULUM.md)**](KURULUM.md)

1. **PC Kurulumu:** [**WinDrop.exe**](https://github.com/Yusufkckk/WinDrop/releases/latest/download/WinDrop.exe) dosyasını indirip çift tıkla → kendini otomatik kurar → ilk ekranda **Güvenlik Duvarı İzni Ver**'e bas.
2. **Telefon Bağlantısı:** Paneldeki **QR ile Bağlan** kodunu telefon kamerasıyla okut → **WinDrop'u Aç** → **Paylaş → Ana Ekrana Ekle**.
3. **iPhone Paylaş Menüsü Kestirmeleri (İsteğe Bağlı):**
   - **Hazır Dosya:** QR sayfasından `PC-Gonder.shortcut` ve `Fotograflara-Kaydet.shortcut` dosyalarını indirip *Dosyalar → İndirilenler*'den ekle.
   - **Veya 3 Blokla Kendin Oluştur (`PC-Gonder`):**
     1. *Paylaşma Sayfası giriş yüzeyinden* **Görüntüler, Medya, Dosyalar, Metin** girişini al *(Giriş yoksa: Sürdür)*
     2. *URL'nin İçeriğini Al* → panelden kopyaladığın kişisel `/upload` adresi · Yöntem: `POST` · Gövde: `Dosya` (`Kestirme Girişi`)
     3. *Bildirim Göster* → `URL'nin İçeriği`
   - *Ayrıntılı adım adım anlatım (`Fotograflara-Kaydet` dahil):* [**KURULUM.md → 3. Bölüm**](KURULUM.md#3-bölüm--iphone-kestirmelerinin-sırayla-kurulumu-paylaş-menüsü)

---

## Özellik Özeti

| Özellik | Açıklama |
|---|---|
| **Fotoğraf, Video & Dosya Aktarımı** | 2 MB'lik parçalı (resumable) yükleme; Wi-Fi koparsa kaldığı yerden devam eder. |
| **Çoklu Seçim & Tek Tıkla ZIP İndirme** | PC'deki birden fazla fotoğrafı veya dosyayı telefona tek ZIP olarak indir. |
| **Çift Yönlü Metin & Pano** | Telefondan PC'ye metin/link gönder (otomatik panoya kopyalanır) veya PC panosunu tek tıkla telefona yolla. |
| **Sürükle & Bırak** | Windows'tan dosyayı WinDrop penceresine sürükle → anında telefona indirmeye hazır. |
| **Uyku/Uyanma & Wi-Fi Dayanıklılığı** | PC uykudan uyandığında veya Wi-Fi değiştiğinde mDNS bağlantısı otomatik tazelenir. |
| **🌐 Her Yerden Bağlan (HTTPS Tünel)** | İsteğe bağlı tek anahtarla ofis/kütüphane Wi-Fi engellerinde veya 4G/5G üzerinden de %100 bağlantı (ücretsiz Cloudflare tüneli). |
| **Otomatik Güncelleme** | Yeni sürüm yayınlandığında panelden tek tıkla kendini günceller; dosyaların ve ayarların korunur. |

---

<details>
<summary>⚙️ Teknik Altyapı (Geliştiriciler İçin)</summary>

<br>

- **Masaüstü & Çekirdek:** Python 3.11, `PyWebView` (Edge WebView2), `pystray`, `Pillow`, Win32 `ctypes` (yerel pano, tek örnek Mutex, UAC güvenlik duvarı)
- **Ağ & Aktarım:** Çok iş parçacıklı `ThreadingHTTPServer`, 2 MB parçalı devam ettirilebilir (resumable) yükleme, akış tabanlı anlık ZIP (`ZIP_STORED`), `Zeroconf` (mDNS) uyku/uyanma & arayüz gözcüsü
- **Mobil Arayüz:** Sıfır bağımlılıklı HTML/CSS/JS PWA (`manifest.json`, akıllı yeniden bağlanma), Apple Shortcuts entegrasyonu
- **Uzaktan Erişim & Güvenlik:** Rastgele `/k/<anahtar>` erişim doğrulaması, isteğe bağlı `cloudflared` HTTPS tüneli, GitHub Releases üzerinden otomatik güncelleyici

</details>

---

<p align="center">Developed by <b>Yusuf Koçak</b></p>
