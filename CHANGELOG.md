# 📝 Değişiklik günlüğü · Changelog

Biçim [Keep a Changelog](https://keepachangelog.com/tr/1.1.0/) ilkelerine dayanır. Sürüm numaraları `v1.13.0` gibi etiketlerden alınır ve her sürümün otomatik notları [Releases](https://github.com/hasanbkaylan/LiteTube-TV/releases) sayfasındadır.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Version numbers come from tags like `v1.13.0`, and each release's automatic notes are on the [Releases](https://github.com/hasanbkaylan/LiteTube-TV/releases) page.

---

## [Yayınlanmamış · Unreleased]

### ➕ Eklendi · Added

- README: uyumlu cihazlar, karşılaştırma tablosu, QR kod, yol haritası · README: compatible devices, comparison table, QR code, roadmap
- Issue şablonları: hata bildirimi ve özellik isteği · Issue templates: bug report and feature request

---

## [1.13]

### ➕ Eklendi · Added

- Return YouTube Dislike: oynatıcıda tahmini beğenmeme sayısı · Return YouTube Dislike: estimated dislike count in the player
- SponsorBlock modları: otomatik atla, sadece göster, sor · SponsorBlock modes: auto-skip, show only, ask
- SponsorBlock öne çıkan an (highlight) işareti · SponsorBlock highlight marker
- DeArrow kapak görselleri · DeArrow thumbnails
- Güncelleme penceresinde sürüm notları ("Yenilikler") · Release notes ("What's new") in the update dialog
- Kararlı / beta güncelleme kanalı · Stable / beta update channel
- Ayarları JSON olarak dışa ve içe aktarma · Settings export and import as JSON
- "Bağlantı yok" penceresi ve "Tekrar dene" · "Offline" dialog with "Retry"
- WebView çökerse otomatik kurtarma · Automatic recovery when the WebView crashes
- Ses normalleştirme (varsayılan kapalı) · Audio normalization (off by default)
- "Video bitince kapat" uyku seçeneği · "Close after video ends" sleep option
- Canlı yayın ve Mix raflarını gizleme seçenekleri · Options to hide live and Mix shelves

### 🔄 Değişti · Changed

- Ekran artık yalnızca video oynarken açık tutulur · The display is now kept on only while a video is playing
- Sürüm numarası etiketten alınır, yayın yalnızca `v*` etiketlerinde oluşturulur · The version comes from the tag, and releases are created only for `v*` tags
- APK adı `LiteTubeTV-v<sürüm>.apk` biçiminde · APK name is now `LiteTubeTV-v<version>.apk`
- `.md`, `assets/` ve issue şablonu değişiklikleri derlemeyi tetiklemez · Changes to `.md`, `assets/` and issue templates no longer trigger a build

### 🔒 Güvenlik · Security

- WebView yalnızca YouTube ve Google alan adlarına gidebilir · The WebView can only visit YouTube and Google domains
- LiteTube köprüsü yalnızca `youtube.com` sayfalarında çalışır · The LiteTube bridge only works on `youtube.com` pages

---

## [1.12] · Mevcut özellik seti · Current feature set

### ➕ Eklendi · Added

- Reklam engelleme: video, ana sayfa banner'ı ve akış reklamları · Ad blocking: video, home banner and feed ads
- SponsorBlock: 8 kategori ve ilerleme çubuğu işaretleri · SponsorBlock: 8 categories and progress bar markers
- DeArrow ile başlık temizleme · Title cleanup with DeArrow
- Varsayılan kalite, kodek, oynatma hızı, döngü ve altyazı ayarları · Default quality, codec, playback speed, loop and subtitle settings
- HD kapaklar, Shorts gizleme, bitiş kartlarını gizleme · HD thumbnails, Shorts hiding, end card hiding
- Saat göstergesi, ekran karartma, hafif animasyon modu, uyku zamanlayıcısı, başlangıç sayfası · Clock, screen dimmer, light animation mode, sleep timer, start page
- Cihaz kimliği seçimi: Android TV, Tizen, webOS, varsayılan · Device identity choice: Android TV, Tizen, webOS, default
- YouTube TV ayarlarına yerel **LiteTube** kategorisi · Native **LiteTube** category in YouTube TV settings
- Otomatik güncelleyici ve eski APK temizliği · Auto updater with old APK cleanup
- Android TV başlatıcı afişi (Leanback) · Android TV launcher banner (Leanback)
