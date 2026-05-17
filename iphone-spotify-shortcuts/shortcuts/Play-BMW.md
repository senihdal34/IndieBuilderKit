# Shortcut: Play BMW

**Siri komutu:** `Hey Siri, Play BMW`
**Ekstra rol:** BMW Bluetooth Automation'ı tarafından da çağrılır
(bkz. `automations/BMW-Bluetooth-Automation.md`).

## Shortcut Adı

```
Play BMW
```

## Aksiyon Listesi (Plan A)

```
1. Set Volume
     Volume: 45%

2. Open URL
     URL: SPOTIFY_BMW_PLAYLIST_URL

3. Wait
     Wait: 2 Seconds

4. Play/Pause
     Action: Play
```

## Aksiyon Listesi (Plan B — fallback)

Araba senaryosunda Spotify arka planda kapalı olabilir; Plan B daha güvenli:

```
1. Set Volume
     Volume: 45%

2. Open App
     App: Spotify

3. Wait
     Wait: 2 Seconds

4. Open URL
     URL: SPOTIFY_BMW_PLAYLIST_URL

5. Wait
     Wait: 2 Seconds

6. Play/Pause
     Action: Play
```

## Aksiyon Listesi (Plan C — Shortcutify)

```
1. Set Volume
     Volume: 45%

2. Shortcutify → Play Spotify URL
     URL: SPOTIFY_BMW_PLAYLIST_URL
```

## Kurulum

1. Shortcuts → **+**.
2. Başlık: `Play BMW`.
3. **Plan B aksiyonlarını ekle** (araba senaryosu için en stabil).
4. URL'ye `playlists.example.json` → `bmw` değerini yapıştır.
5. Done → uzun bas → **Add to Siri** → "Play BMW".

## Test

- Manuel: "Hey Siri, Play BMW" → BMW playlist çalmalı.
- Otomatik: BMW'ye binince Bluetooth bağlantısı kurulur → Automation
  bu Shortcut'ı çağırır → BMW playlist çalar.

## Not

Bu Shortcut Data Jar kilidi içermez. Kilit mantığı **Automation
tarafında** çalışır (bkz. `automations/BMW-Bluetooth-Automation.md`).
Böylece Siri'den manuel çağırınca cooldown'a takılmazsın.
