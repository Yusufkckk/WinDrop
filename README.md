<p align="center">
  <img src="icon.png" width="110" alt="WinDrop Logo">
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

---

- **İnternet ve bulut gerekmez:** Tüm aktarımlar doğrudan kendi yerel Wi-Fi ağında, telefonun ile bilgisayarın arasında gerçekleşir.
- **Hesap, kayıt, abonelik yok.**
- **Telefona uygulama kurmak zorunda değilsin:** QR okut → Ana Ekrana Ekle (PWA) veya isteğe bağlı iPhone Kestirmeleri.
- **Kesintisiz yeniden bağlantı:** PC uykuya geçip ertesi gün uyandığında veya Wi-Fi koptuğunda bağlantı kendini otomatik yeniler.
- **Çift yönlü Metin & Pano:** Telefondan gönderilen metin/link anında Windows panosuna kopyalanır; PC panosundaki metin tek tıkla telefona gider.
- **Kişisel güvenlik anahtarı:** Aynı Wi-Fi ağında birden fazla bilgisayar olsa bile her PC kendi rastgele `/k/<anahtar>` adresini kullanır; yanlış PC'ye dosya düşmez.

---

## Hızlı Kurulum (~30 saniye)

### 1. Bilgisayarda
1. [**WinDrop.exe (Son Sürüm İndir)**](https://github.com/Yusufkckk/WinDrop/releases/latest/download/WinDrop.exe) dosyasını indir ve çift tıkla.
   *(Windows SmartScreen uyarısı çıkarsa: **Daha fazla bilgi → Yine de çalıştır**.)*
2. Uygulama kendini otomatik kurar:
   - Masaüstüne **WinDrop** simgesi ekler,
   - Windows açılışında sessizce saat yanında (tray) başlayacak şekilde ayarlanır,
   - **3 Adımlı Hızlı Kurulum Sihirbazı** açılır.
3. Gerekirse tek tıkla **Güvenlik Duvarı İzni Ver** butonuna bas.

### 2. Telefonda (iPhone veya Android)
1. PC panelindeki **QR ile Bağlan** kodunu telefon kamerasıyla okut.
2. Açılan kurulum sayfası cihazını (iOS / Android) otomatik tanır:
   - **En kolay yol:** **WinDrop'u Aç** → **Paylaş → Ana Ekrana Ekle**.
   - **iPhone Paylaş Menüsü (İsteğe Bağlı):** Fotoğraflar uygulamasından doğrudan *Paylaş → PC'ye Gönder* demek için kurulum sayfasındaki hazır kestirmeleri indir veya 3 adımlı görsel rehberi uygula.

---

## Özellikler

| Özellik | Açıklama |
|---|---|
| **Fotoğraf, Video & Dosya Aktarımı** | 2 MB'lik parçalı yükleme; Wi-Fi koparsa kaldığı yerden devam eder. |
| **Çoklu Seçim & Tek Tıkla ZIP İndirme** | PC'deki birden fazla fotoğrafı veya dosyayı telefona tek ZIP olarak indir. |
| **Çift Yönlü Metin & Pano** | Telefondan PC'ye metin/link gönder (otomatik Windows panosuna kopyalanır) veya PC panosunu tek tıkla telefona yolla. |
| **Sürükle & Bırak** | Windows'ta herhangi bir dosyayı WinDrop penceresine sürükleyip bırak → anında telefona indirmeye hazır. |
| **Uyku/Uyanma & Wi-Fi Dayanıklılığı** | PC uykudan uyandığında veya Wi-Fi değiştiğinde mDNS bağlantısı otomatik tazelenir. |
| **Koyu / Açık Tema & Bildirimler** | Modern sol menülü arayüz, koyu mod ve arka planda dosya/metin bildirimleri. |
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

