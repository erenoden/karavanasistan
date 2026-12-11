# 🚐 Kamp & Yol Asistanı (Karavan Kontrol Listesi)

Karavan yolculukları öncesinde ve kamp alanında hiçbir detayı unutmamak için geliştirilmiş; **kurulum gerektirmeyen, tamamen tarayıcı tabanlı ve çevrimdışı (offline) çalışabilen** hafif bir kontrol listesi (PWA) uygulamasıdır.

## ✨ Öne Çıkan Özellikler

- **Karavan Odaklı Hazır Şablon:** Yola çıkış öncesi kritik güvenlik kontrolleri (tüp vanaları, tavan hekisi, basamak, uydu anteni, çekmece kilitleri), yaşam aküsü, su depoları, Webasto, mutfak ve kamp ekipmanları hazır gelir.
- **İnternetsiz (Offline) Kullanım & Yerel Hafıza:** İşaretlediğiniz maddeler ve eklediğiniz özel kategoriler tarayıcınızın yerel hafızasında (`localStorage`) saklanır. Service Worker desteği sayesinde dağ başında internet olmasa bile sorunsuz çalışır.
- **Telefon Ana Ekranına Ekleme (PWA):** `manifest.json` ve `sw.js` desteğiyle iPhone (Safari -> Paylaş -> Ana Ekrana Ekle) veya Android cihazlarda tam ekran mobil uygulama gibi kullanılabilir.
- **Gece Modu:** Akşam kamp alanında göz yormayan karanlık tema desteği.
- **Yedekleme ve Cihazlar Arası Aktarım:** Tek tıkla listenizi JSON metni olarak kopyalayıp farklı bir cihaza aktarabilirsiniz.
- **Yeni Yolculuk Sıfırlaması:** Eklediğiniz özel maddeleri koruyarak sadece tik işaretlerini tek tuşla sıfırlayabilirsiniz.

## 📂 Paket İçeriği

- `index.html` — Uygulamanın tüm arayüzü, stilleri ve işlevsel kodları (tek dosya).
- `manifest.json` — Mobil cihazlarda ana ekrana uygulama olarak eklenebilmesi için PWA yapılandırması.
- `sw.js` — İnternet bağlantısı olmadığında bile uygulamanın açılmasını sağlayan Service Worker dosyası.
- `icon.svg` — Uygulama simgesi.
- `LICENSE` — MIT Açık Kaynak Lisansı.

## 🚀 GitHub Pages ile Nasıl Yayınlanır?

1. GitHub hesabınızda yeni bir depo (**New Repository**) oluşturun (örneğin: `kamp-yol-asistani`).
2. Bu ZIP paketinin içindeki tüm dosyaları (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`, `LICENSE`) deponun ana dizinine yükleyin (**Add file -> Upload files**).
3. Depo sayfasında **Settings -> Pages** sekmesine girin.
4. **Branch** kısmından `main` dalını ve `/ (root)` klasörünü seçip **Save** butonuna tıklayın.
5. 1-2 dakika içinde oluşturulan bağlantıdan uygulamanızı hem bilgisayardan hem de telefondan kullanmaya başlayabilirsiniz.
