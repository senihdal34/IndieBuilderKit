# Shortcut: Play Italian

**Siri komutu:** `Hey Siri, Play Italian`

## Shortcut Adı

```
Play Italian
```

(Bu isim Siri'nin tanıyacağı ifadedir. Aynı yaz.)

## Aksiyon Listesi (Plan A — temel)

```
1. Set Volume
     Volume: 45%

2. Open URL
     URL: SPOTIFY_ITALIAN_PLAYLIST_URL

3. Wait
     Wait: 2 Seconds

4. Play/Pause
     Action: Play
     App: Spotify   (eğer "Show More" altında app seçimi varsa)
```

## Aksiyon Listesi (Plan B — fallback, Plan A çalmazsa)

Bazı iOS/Spotify kombinasyonlarında Open URL playlist'i açar ama pause'da
bırakır. Bu durumda:

```
1. Set Volume
     Volume: 45%

2. Open App
     App: Spotify

3. Wait
     Wait: 2 Seconds

4. Open URL
     URL: SPOTIFY_ITALIAN_PLAYLIST_URL

5. Wait
     Wait: 2 Seconds

6. Play/Pause
     Action: Play
```

## Aksiyon Listesi (Plan C — Shortcutify ile, en stabil)

Sadece Plan A & B çalmazsa Shortcutify indir.

```
1. Set Volume
     Volume: 45%

2. Shortcutify → Play Spotify URL
     URL: SPOTIFY_ITALIAN_PLAYLIST_URL
```

## Kurulum

1. Shortcuts uygulamasını aç.
2. Sağ üst **+** ile yeni Shortcut.
3. Başlığa `Play Italian` yaz.
4. Yukarıdaki Plan A aksiyonlarını sırayla ekle.
5. `URL` aksiyonuna `playlists.example.json` → `italian` değerini yapıştır.
6. Sağ üst **Done**.
7. Shortcut kartına uzun bas → **Details** → **Add to Siri**.
8. Mikrofona "Play Italian" söyle → kaydet.

## Test

"Hey Siri, Play Italian" → Italian playlist 2 saniye içinde çalmalı.
