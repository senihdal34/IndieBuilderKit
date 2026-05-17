# Adım Adım iPhone Kurulumu (iPhone 13 Pro Max)

Tahmini süre: **5–7 dakika**.

## Önkoşullar

App Store'dan indir:
- [x] Shortcuts (Apple — iPhone'da yüklü gelir)
- [x] Spotify
- [x] Data Jar
- [ ] Shortcutify (opsiyonel — sadece Open URL stabil çalışmazsa)

Spotify'da en az 1 kez giriş yapmış ol. Bluetooth ayarlarından
BMW'ye en az 1 kez bağlanmış ol (cihaz adı listede görünmeli).

---

## Adım 1 — Playlist URL'lerini Hazırla

Spotify uygulamasında her playlist için:
1. Playlist'i aç → `...` → **Share** → **Copy Link**.
2. Linki `playlists.example.json` dosyasında ilgili alana yapıştır.

Link formatı:
```
https://open.spotify.com/playlist/PLAYLIST_ID
```

Bu 4 link'i bir yere not et — birazdan Shortcut'lara yapıştıracaksın.

---

## Adım 2 — Data Jar'da Key Oluştur

Detaylar: [`data-jar/Setup.md`](./data-jar/Setup.md)

Özet:
1. Data Jar uygulamasını aç.
2. `+` → **Boolean** seç.
3. **Key Path**: `bmwSpotifyRunning`
4. **Value**: `false`
5. Save.

---

## Adım 3 — 4 Shortcut'ı Kur

Sırayla bu 4 dosyadaki aksiyon listesini Shortcuts uygulamasında kur:

1. [`shortcuts/Play-Italian.md`](./shortcuts/Play-Italian.md)
2. [`shortcuts/Play-Cuban.md`](./shortcuts/Play-Cuban.md)
3. [`shortcuts/Play-Depressive.md`](./shortcuts/Play-Depressive.md)
4. [`shortcuts/Play-BMW.md`](./shortcuts/Play-BMW.md)

Her Shortcut için:
- Shortcuts uygulamasını aç → sağ üstte **+**.
- Üst kısımdaki başlığa Shortcut adını yaz (örn. `Play Italian`).
- Dosyadaki aksiyon listesini sırayla ekle.
- Sağ üst **Done** ile kaydet.
- Shortcut kartına uzun bas → **Details** → **Add to Siri** → komutu söyle.

**Önemli:** Siri komutu tam olarak Shortcut adı olmalı. Yani Shortcut adı
`Play Italian` ise Siri'ye `Hey Siri, Play Italian` diyeceksin.

---

## Adım 4 — BMW Bluetooth Otomasyonunu Kur

Detaylar: [`automations/BMW-Bluetooth-Automation.md`](./automations/BMW-Bluetooth-Automation.md)

Özet:
1. Shortcuts → **Automation** tab → **+** → **Create Personal Automation**.
2. **Bluetooth** seç.
3. **Device** → BMW'yi seç (Bluetooth listesinde görünmeli).
4. **Run Immediately** aç (iOS 14+ için).
5. **Ask Before Running** kapat.
6. Aksiyon listesini ekle (dosyaya bak).
7. Save.

---

## Adım 5 — Test

### Siri testi
- "Hey Siri, Play Italian" → Italian playlist çalmalı.
- "Hey Siri, Play Cuban" → Cuban playlist çalmalı.
- "Hey Siri, Play Depressive" → Depressive playlist çalmalı.
- "Hey Siri, Play BMW" → BMW playlist çalmalı.

### BMW Bluetooth testi
1. iPhone'u kapat & aç (Bluetooth'u kapat & aç da olur).
2. BMW'ye bin, kontağı çevir.
3. Bağlantı kurulunca BMW playlist otomatik başlamalı.
4. Hemen kontağı kapat & aç → 30 saniye içinde 2. tetikleme **olmamalı**
   (Data Jar kilidi çalışıyor demektir).

---

## Sorun Giderme

### "Playlist açılıyor ama çalmıyor"
Spotify bazen pause modda açar. `shortcuts/Play-*.md` dosyalarındaki
**Fallback Plan B** aksiyonlarını uygula (Open App → Wait → Open URL → Wait → Play/Pause).

### "BMW bağlandığında otomatik başlamıyor"
- iOS 17+ otomatik çalışır. iOS 16'da bildirim gelir, "Run" demen gerekir.
- Settings → Shortcuts → Advanced → "Allow Running Scripts" açık olmalı.
- Bluetooth ayarlarında BMW cihaz adı doğru seçilmiş mi kontrol et.

### "BMW otomasyonu sürekli tetikleniyor"
- Data Jar key'i `bmwSpotifyRunning` doğru oluşturulmuş mu?
- Automation'daki **If** bloğu doğru kurulmuş mu (`true` ise stop)?
- `Wait 30 seconds` aksiyonu var mı?

### "Siri yanlış Shortcut'ı çağırıyor"
Shortcut isimlerini benzersiz tut: `Play Italian` (boşluklu), `Play Italian Spotify` değil. Siri kısa, ayırt edici isimleri daha iyi tanır.
