<p align="center">
  <img src="icon.png" width="96" alt="WinDrop Logo">
</p>

<h1 align="center">WinDrop</h1>

<p align="center">
  <b>iPhone / Android ↔ Windows PC arasında yerel Wi-Fi üzerinden anında fotoğraf, video, dosya ve metin/pano aktarımı.</b>
</p>

<p align="center">
  <a href="https://github.com/Yusufkckk/WinDrop/releases/latest/download/WinDrop.exe">
    <img src="https://img.shields.io/badge/İndir-WinDrop.exe%20(v2.3.0)-2563eb?style=for-the-badge&logo=windows" alt="WinDrop İndir">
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
Windows'ta herhangi bir fotoğrafı, videoyu veya belgeyi WinDrop penceresine sürükleyip bırakman yeterli. Koyu ve açık tema desteğiyle göz yormayan modern masaüstü deneyimi.

<p align="center">
  <img src="assets/02-masaustu.jpg" alt="WinDrop Masaüstü Arayüzü ve Sürükle Bırak" width="100%">
</p>

### 2. Çift Yönlü Metin & Pano + Çoklu ZIP İndirme
Telefondan gönderilen metin ve linkler anında Windows panosuna kopyalanır; PC panosundaki metin tek tıkla telefona gider. Birden fazla fotoğraf veya dosyayı tek seferde **ZIP** olarak indirebilirsin.

<p align="center">
  <img src="assets/03-pano-zip.jpg" alt="WinDrop Anlık Pano ve Çoklu ZIP İndirme" width="100%">
</p>

### 3. 30 Saniyede QR Kurulum & Hazır iPhone Kestirmeleri
İlk açılışta rehberli kurulum sihirbazı Güvenlik Duvarı izinlerini tek tıkla ekler, QR ile telefonu bağlar ve iPhone Paylaş Menüsü (*PC'ye Gönder / Fotoğraflara Kaydet*) için hazır kestirme rehberini sunar.

<p align="center">
  <img src="assets/04-qr-kurulum.jpg" alt="WinDrop 30 Saniyede QR Kurulum" width="100%">
</p>

---

## Hızlı Kurulum (~30 saniye)

### 1. Bilgisayarda
1. [**WinDrop.exe (Son Sürüm İndir)**](https://github.com/Yusufkckk/WinDrop/releases/latest/download/WinDrop.exe) dosyasını indir ve çift tıkla.
   *(Windows SmartScreen uyarısı çıkarsa: **Daha fazla bilgi → Yine de çalıştır**.)*
2. Uygulama kendini otomatik kurar, masaüstü simgesi ve açılışta başlatma ekler, ardından **3 Adımlı Hızlı Kurulum Sihirbazı** açılır.
3. Gerekirse tek tıkla **Güvenlik Duvarı İzni Ver** butonuna bas.

### 2. Telefonda (iPhone veya Android)
1. PC panelindeki **QR ile Bağlan** kodunu telefon kamerasıyla okut.
2. Açılan kurulum sayfası cihazını (iOS / Android) otomatik tanır:
   - **En kolay yol:** **WinDrop'u Aç** → **Paylaş → Ana Ekrana Ekle**.
   - **iPhone Paylaş Menüsü (İsteğe Bağlı):** Kurulum sayfasındaki hazır kestirmeleri indir veya 3 adımlı görsel rehberi uygula.

---

## Özellik Özeti

| Özellik | Açıklama |
|---|---|
| **Fotoğraf, Video & Dosya Aktarımı** | 2 MB'lik parçalı (resumable) yükleme; Wi-Fi koparsa kaldığı yerden devam eder. |
| **Çoklu Seçim & Tek Tıkla ZIP İndirme** | PC'deki birden fazla fotoğrafı veya dosyayı telefona tek ZIP olarak indir. |
| **Çift Yönlü Metin & Pano** | Telefondan PC'ye metin/link gönder (otomatik panoya kopyalanır) veya PC panosunu tek tıkla telefona yolla. |
| **Sürükle & Bırak** | Windows'tan dosyayı WinDrop penceresine sürükle → anında telefona indirmeye hazır. |
| **Uyku/Uyanma & Wi-Fi Dayanıklılığı** | PC uykudan uyandığında veya Wi-Fi değiştiğinde mDNS bağlantısı otomatik tazelenir. |
| **Otomatik Güncelleme** | Yeni sürüm yayınlandığında panelden tek tıkla kendini günceller; dosyaların ve ayarların korunur. |

---

## Sorun Giderme

- **Telefon PC'yi bulamıyor:**
  1. İki cihazın da aynı Wi-Fi ağında olduğundan emin ol (misafir ağı cihazları birbirinden ayırabilir).
  2. Panelde **⚙ Tanı → 🛡 Güvenlik Duvarı İzni** butonuna bas.
  3. Panelde **↻ Ağ** butonuna basarak mDNS yayınını tazele.
  4. Kurumsal/misafir ağda `.local` engelliyse **QR → IP ile QR göster** seçeneğini kullan.
- **iOS kestirme kurulumunda "Güvenilmeyen Kısayol" uyarısı:**
  `Ayarlar → Uygulamalar → Kısayollar → Güvenilmeyen Kısayollara İzin Ver` seçeneğini açıp dosyaya tekrar dokun.

---

<p align="center">Developed by <b>Yusuf Koçak</b></p>
