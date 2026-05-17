# Personal Automation: BMW Bluetooth → Play BMW

iPhone BMW'ye Bluetooth ile bağlandığında **Play BMW** Shortcut'ını
otomatik çalıştırır. Data Jar kilidi ile 30 saniyelik cooldown vardır
(tekrar tetiklenmeyi engeller).

## Önkoşullar

- [`shortcuts/Play-BMW.md`](../shortcuts/Play-BMW.md) Shortcut'ı kurulmuş olmalı.
- [`data-jar/Setup.md`](../data-jar/Setup.md) → `bmwSpotifyRunning` key'i oluşturulmuş olmalı.
- iPhone'un BMW'ye en az 1 kez bağlanmış olması gerekir
  (cihaz adı Bluetooth listesinde görünmeli).

## Trigger

```
When iPhone connects to BMW Bluetooth
```

## Kurulum

1. Shortcuts uygulaması → alt **Automation** tab.
2. Sağ üst **+** → **Create Personal Automation**.
3. **Bluetooth** seç.
4. **Device** → **Choose** → BMW'yi listeden seç.
5. **Run Immediately** seç (iOS 14+ için bu seçenek var).
6. **Notify When Run** kapatabilirsin (gürültü çıkarmasın).
7. **Next**.

## Aksiyon Listesi

Sırayla bu aksiyonları ekle:

```
1. Get Value for Key Path from Data Jar
     Key Path: bmwSpotifyRunning
     Type: Boolean

2. If
     Input: (önceki aksiyonun çıktısı — Data Jar Value)
     Condition: is
     Value: true

   ┌─ (If true bloğunun içinde:)
   │  3. Stop This Shortcut
   └─ End If

4. Text
     Content: true

5. Set Value for Key Path in Data Jar
     Key Path: bmwSpotifyRunning
     Value: Text   (4. adımın çıktısı)

6. Run Shortcut
     Shortcut: Play BMW

7. Wait
     Wait: 30 Seconds

8. Text
     Content: false

9. Set Value for Key Path in Data Jar
     Key Path: bmwSpotifyRunning
     Value: Text   (8. adımın çıktısı)
```

## Aksiyon Akışı (Görsel)

```
Bluetooth bağlandı
        │
        ▼
  Data Jar oku
        │
   ┌────┴────┐
   │ true?   │── evet ──► STOP (zaten çalışıyor)
   └────┬────┘
        │ hayır
        ▼
  Kilidi true yap
        ▼
  Play BMW çalıştır
        ▼
  30 saniye bekle
        ▼
  Kilidi false yap (cooldown bitti)
```

## Save

1. **Next**.
2. **Ask Before Running** → **kapat** (otomatik çalışsın).
3. iOS uyarısı çıkar: "Are you sure?" → **Don't Ask**.
4. **Done**.

## Test

1. iPhone'u BMW'den disconnect et (Bluetooth ayarlarından).
2. Tekrar bağla → BMW playlist 2 saniye içinde çalmalı.
3. Hemen disconnect & reconnect → 30 saniye içinde **2. tetikleme olmamalı**
   (kilit aktif).
4. 30 saniye sonra tekrar disconnect & reconnect → çalmalı (kilit reset).

## Sorun Giderme

### Otomasyon hiç tetiklenmiyor
- Settings → Shortcuts → Advanced → "Allow Running Scripts" açık olmalı.
- Bluetooth device olarak BMW seçildi mi kontrol et.
- iPhone Bluetooth'a yeni başlattıysa ilk bağlantıda gecikme olabilir.

### Otomasyon her tetiklemede 2 kez çalışıyor
- Aksiyon 1 (Get Value) ve Aksiyon 2 (If) doğru kurulmuş mu?
- `bmwSpotifyRunning` key Boolean olarak kuruldu mu, Text değil?

### Kilit takılı kaldı (BMW playlist hiç çalmıyor)
- Data Jar uygulamasından `bmwSpotifyRunning` → manuel olarak `false` yap.
- Veya `data-jar/Setup.md` → "Manuel Reset" Shortcut'ını kur ve çağır.
