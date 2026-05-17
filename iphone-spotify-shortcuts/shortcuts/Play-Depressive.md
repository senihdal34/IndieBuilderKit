# Shortcut: Play Depressive

**Siri komutu:** `Hey Siri, Play Depressive`

## Shortcut Adı

```
Play Depressive
```

## Aksiyon Listesi (Plan A)

```
1. Set Volume
     Volume: 45%

2. Open URL
     URL: SPOTIFY_DEPRESSIVE_PLAYLIST_URL

3. Wait
     Wait: 2 Seconds

4. Play/Pause
     Action: Play
```

## Aksiyon Listesi (Plan B — fallback)

```
1. Set Volume
     Volume: 45%

2. Open App
     App: Spotify

3. Wait
     Wait: 2 Seconds

4. Open URL
     URL: SPOTIFY_DEPRESSIVE_PLAYLIST_URL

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
     URL: SPOTIFY_DEPRESSIVE_PLAYLIST_URL
```

## Kurulum

1. Shortcuts → **+**.
2. Başlık: `Play Depressive`.
3. Plan A aksiyonlarını ekle.
4. URL'ye `playlists.example.json` → `depressive` değerini yapıştır.
5. Done → uzun bas → **Add to Siri** → "Play Depressive".

## Test

"Hey Siri, Play Depressive" → Depressive playlist çalmalı.
