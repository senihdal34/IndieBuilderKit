# Data Jar Setup — `bmwSpotifyRunning` Key

## Neden Data Jar?

iOS Personal Automation'lar Bluetooth bağlantısı kurulduğunda tetiklenir.
Bazı durumlarda (kontak kapatıp açma, Bluetooth glitch, BMW'nin kısa
bağlantı kesintileri) **aynı bağlantı bir dakika içinde birden fazla
sefer tetiklenebilir**. Bu da Spotify'ı baştan başlatıp loop yaratır.

Çözüm: bir "kilit" değişkeni tut. Otomasyon çalışırken `true` set et,
30 saniye bekle, sonra `false` yap. Bu süre içinde tekrar tetiklenirse
Shortcut hiçbir şey yapmadan exit eder.

## Key Oluşturma

1. Data Jar uygulamasını aç.
2. Sağ üst **+** → **Boolean**.
3. **Key Path** alanına:
   ```
   bmwSpotifyRunning
   ```
4. **Value**: `false`
5. **Save**.

Test: Data Jar ana ekranında `bmwSpotifyRunning: false` görmelisin.

## Key Detayları

| Field      | Value                |
|------------|----------------------|
| Type       | Boolean              |
| Key Path   | `bmwSpotifyRunning`  |
| Init Value | `false`              |
| Set when   | Otomasyon başlar     |
| Reset when | 30 saniye sonra      |

## Shortcuts İçinde Kullanım

### Okuma (Get Value)
```
Action: Get Value for Key Path from Data Jar
   Key Path: bmwSpotifyRunning
   Type: Boolean
```

### Yazma (Set Value)
```
Action: Text
   Content: true       (veya false)
Action: Set Value for Key Path in Data Jar
   Key Path: bmwSpotifyRunning
   Value: Text         (önceki aksiyonun çıktısı)
```

Data Jar'da Boolean yazarken `"true"` / `"false"` string'i Text aksiyonundan gelir; Data Jar otomatik Boolean'a parse eder.

## Manuel Reset

Otomasyon sırasında bir hata olursa `bmwSpotifyRunning` `true` kalabilir
ve sonraki bağlantılarda otomasyon hiç çalışmaz. Bu durumda:

1. Data Jar uygulamasını aç.
2. `bmwSpotifyRunning` key'ine bas.
3. Değeri `false` yap.
4. Save.

Veya manuel reset için ayrı bir Shortcut da kurabilirsin:

**Shortcut Name:** `Reset BMW Lock`
```
1. Text → false
2. Set Value for Key Path in Data Jar
     Key Path: bmwSpotifyRunning
     Value: Text
3. Show Notification → "BMW kilidi resetlendi."
```

Siri komutu: "Hey Siri, Reset BMW Lock".
