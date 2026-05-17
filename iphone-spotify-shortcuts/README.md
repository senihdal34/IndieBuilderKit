# iPhone Spotify Shortcuts + BMW Bluetooth Automation

iPhone 13 Pro Max için hazır Siri Shortcut + Otomasyon paketi.
Hedef: Siri ile playlist açma + BMW Bluetooth'a bağlanınca otomatik müzik
+ Data Jar ile anti-repeat (loop) koruması.

## İçindekiler

```
iphone-spotify-shortcuts/
├── README.md                          ← bu dosya
├── SETUP.md                           ← adım adım iPhone kurulumu
├── playlists.example.json             ← Spotify URL'lerini buraya yaz
├── shortcuts/
│   ├── Play-Italian.md                ← Shortcut #1
│   ├── Play-Cuban.md                  ← Shortcut #2
│   ├── Play-Depressive.md             ← Shortcut #3
│   └── Play-BMW.md                    ← Shortcut #4 (BMW playlisti)
├── automations/
│   └── BMW-Bluetooth-Automation.md    ← Personal Automation
├── data-jar/
│   └── Setup.md                       ← Data Jar key + anti-repeat mantığı
└── assets/
    └── action-cheatsheet.md           ← Shortcuts içinde kullanılan aksiyonlar
```

## Sistem Mimarisi

```
┌─────────────────────┐     ┌───────────────────────┐
│ "Hey Siri, Play X"  │ ──► │ Shortcut: Play X      │ ──► Spotify çalar
└─────────────────────┘     └───────────────────────┘

┌─────────────────────┐     ┌───────────────────────┐     ┌────────────────┐
│ BMW Bluetooth bağ.  │ ──► │ Automation:           │ ──► │ Shortcut:      │
│ (Personal Auto.)    │     │ Data Jar lock kontrol │     │ Play BMW       │
└─────────────────────┘     └───────────────────────┘     └────────────────┘
                                       │
                                       ▼
                            Data Jar key: bmwSpotifyRunning
                            (true → 30 sn sonra false)
```

## Hızlı Kurulum (3 dakika)

1. App Store'dan **Shortcuts**, **Data Jar**, **Spotify** indir
   (Shortcutify opsiyonel — ileride lazım olursa indir).
2. `playlists.example.json` dosyasını aç ve `SPOTIFY_*_PLAYLIST_URL`
   yerine kendi Spotify playlist linklerini yapıştır.
3. `data-jar/Setup.md` → Data Jar'da `bmwSpotifyRunning` key'ini oluştur.
4. `shortcuts/*.md` → 4 Shortcut'ı sırayla iPhone'da kur.
5. `automations/BMW-Bluetooth-Automation.md` → Personal Automation'ı kur.
6. Test: "Hey Siri, Play Italian" → çalmalı.

Detaylı versiyon → `SETUP.md`.

## Beklenen Davranış

| Söylediğin                       | Olan                                          |
|----------------------------------|-----------------------------------------------|
| Hey Siri, Play Italian           | Italian playlist açılır + çalar               |
| Hey Siri, Play Cuban             | Cuban playlist açılır + çalar                 |
| Hey Siri, Play Depressive        | Depressive playlist açılır + çalar            |
| Hey Siri, Play BMW               | BMW playlist açılır + çalar                   |
| iPhone BMW Bluetooth'a bağlanır  | BMW playlist otomatik başlar (1 kez, 30 sn cooldown) |

## Önemli Kurallar

- **App Opened trigger KULLANMA** ("When Spotify is opened" → loop yaratır).
- Her Siri komutu **kendi Shortcut'ı** olmalı (tek mega-shortcut değil).
- BMW otomasyonu **Data Jar kilidi** olmadan çalıştırılmamalı (tekrar tetiklenir).
- iOS 17+ için Personal Automation otomatik çalışır. Eski iOS'larda
  "Ask Before Running" kapalı olmalı.

## Notlar

- `.shortcut` dosyaları iOS'a özel binary plist'tir; Mac/Linux'tan
  generate edilemez. Bu paket adım adım manuel kurulum içindir — 5 dakika sürer.
- Playlist URL'leri repo'ya commit edilmez (örnek dosya `.example.json`).
