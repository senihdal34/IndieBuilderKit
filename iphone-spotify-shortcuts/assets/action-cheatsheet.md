# Shortcuts Aksiyon Cheatsheet

Bu paketteki Shortcut'larda kullanılan iOS Shortcuts aksiyonlarının
nerede bulunacağı ve nasıl konfigüre edileceği.

## Aksiyon Arama

Shortcut editöründe alt çubukta **arama** kutusu var. Aksiyon adını
yaz, üstteki listeden seç.

## Bu Pakette Kullanılan Aksiyonlar

### `Set Volume`
- **Arama:** "set volume"
- **Kategori:** Scripting / Device
- **Config:** Volume slider'ı %45'e çek.

### `Open URL`
- **Arama:** "open url"
- **Kategori:** Web
- **Config:** URL kutusuna Spotify playlist linkini yapıştır.

### `Open App`
- **Arama:** "open app"
- **Kategori:** Scripting
- **Config:** App olarak **Spotify**'ı seç.

### `Wait`
- **Arama:** "wait"
- **Kategori:** Scripting
- **Config:** Süre 2 veya 30 saniye.

### `Play/Pause`
- **Arama:** "play/pause" veya "play pause"
- **Kategori:** Media / Music
- **Config:** Action: **Play** (Toggle değil).
- Eğer "App" alt-seçimi varsa **Spotify** seç.

### `Text`
- **Arama:** "text"
- **Kategori:** Documents
- **Config:** İçeriğe `true` veya `false` yaz.

### `If`
- **Arama:** "if"
- **Kategori:** Scripting → Control Flow
- **Config:** Input = önceki aksiyonun çıktısı (Magic Variable),
  Condition = `is`, Value = `true`.

### `Stop This Shortcut`
- **Arama:** "stop"
- **Kategori:** Scripting → Control Flow
- **Config:** Yok.

### `Run Shortcut`
- **Arama:** "run shortcut"
- **Kategori:** Scripting
- **Config:** Shortcut listesinden **Play BMW**'yi seç.

### `Show Notification` (opsiyonel)
- **Arama:** "show notification"
- **Kategori:** Notification
- **Config:** Başlık + mesaj.

## Data Jar Aksiyonları

Data Jar uygulaması yüklüyse Shortcuts içinde Data Jar aksiyonları
görünür hale gelir.

### `Get Value for Key Path from Data Jar`
- **Arama:** "data jar" → "Get Value"
- **Config:**
  - Key Path: `bmwSpotifyRunning`
  - Type: **Boolean**

### `Set Value for Key Path in Data Jar`
- **Arama:** "data jar" → "Set Value"
- **Config:**
  - Key Path: `bmwSpotifyRunning`
  - Value: Magic Variable → önceki Text aksiyonunun çıktısı.

## Shortcutify Aksiyonları (opsiyonel)

Shortcutify yüklüyse:

### `Play Spotify URL`
- **Arama:** "shortcutify" → "Play Spotify URL"
- **Config:** URL = Spotify playlist linki.

## Magic Variables Nasıl Kullanılır?

Bir aksiyonun çıktısını sonraki aksiyona vermek için:
1. Sonraki aksiyonun input alanına dokun.
2. Üstte çıkan **Magic Variable** chooser'dan önceki aksiyonun çıktısını seç.

Örnek: `Text → "true"` aksiyonunun çıktısını `Set Value` aksiyonunun
**Value** alanına Magic Variable olarak bağlarsın.

## Sık Kullanılan Klavye Kısayolu

Shortcuts editöründe aksiyonu **uzun bas + sürükle** ile sıralayabilirsin.
Sağdaki `≡` ikonuna basıp da sıralayabilirsin.

## Aksiyonlar Görünmüyorsa

- **Spotify aksiyonu yok:** Spotify uygulaması yüklü olduğundan emin ol.
- **Data Jar aksiyonu yok:** Data Jar uygulamasını yükle, en az 1 kez aç.
- **Shortcutify aksiyonu yok:** Shortcutify yükle, en az 1 kez aç,
  iCloud sync için 1 dakika bekle.
