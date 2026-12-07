<div align="center">

# 🎮 PlayDeck

**Tarayıcı oyunlarını telefonda rahatça oyna · Play browser games comfortably on your phone**

[![İndir / Download](https://img.shields.io/badge/⬇_İndir_/_Download-PlayDeck.apk-6E8BFF?style=for-the-badge)](https://github.com/aykutsen1987/PlayDeck/releases/latest/download/PlayDeck.apk)

[![Sürüm](https://img.shields.io/github/v/release/aykutsen1987/PlayDeck?label=s%C3%BCr%C3%BCm%20%2F%20version&color=6E8BFF)](https://github.com/aykutsen1987/PlayDeck/releases/latest)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84)
![Dil](https://img.shields.io/badge/TR%20%7C%20EN-lightgrey)

[🇹🇷 Türkçe](#-türkçe) · [🇬🇧 English](#-english) · [🛠 Geliştirici / Developer](#-geliştirici--developer)

</div>

---

## 🇹🇷 Türkçe

PlayDeck, web oyun sitelerini ve doğrudan tarayıcı oyunlarını tek yerde toplayan, **gamepad, sanal tuş ve dokunmatik** kontrollerle telefonda rahat oynatan bir oyun merkezidir.

### ⬇️ İndir
1. **[PlayDeck.apk dosyasını indir](https://github.com/aykutsen1987/PlayDeck/releases/latest/download/PlayDeck.apk)**
2. Dosyayı aç. Telefon izin isterse **"Bu kaynaktan yüklemeye izin ver"** seçeneğini aç.
3. **Yükle**'ye bas. Play Protect uyarı gösterirse **Yine de yükle**'yi seç (uygulama Play Store dışından geldiği için çıkar).
4. Güncellemeler uygulama içinden gelir: yeni sürüm çıkınca "Yeni sürüm var" diyaloğu açılır, **İndir**'e basman yeterli. Ayarların ve verilerin korunur.

### ✨ Özellikler
- 🌐 **25 web platformu** (CrazyGames, Quenq, itch.io, Poki, Y8, Newgrounds…) ve **18 doğrudan oyun** (Krunker, Shell Shockers, Smash Karts, NFS projeleri…)
- 🕹️ **Kontrol sana göre:** gamepad, ekranda sanal tuşlar veya dokunmatik. Tuşları ata, taşı, boyutlandır; 3 kontrol şablonu kaydet. Güncellemeler kontrollerini değiştirmez.
- 🚗 **Oyuna özel ek tuşlar** (örn. GTA III sürüş ve harita düğmeleri)
- 🕘 **Son oynananlar** (en yeni solda), ⭐ **favoriler** (karta uzun bas) ve 🔎 arama
- 🧹 Günde en fazla bir kez **bellek temizleme önerisi** (profillerine, ayarlarına ve oyun kayıtlarına dokunmaz)
- 💾 Ayarları dosyaya **yedekle / geri yükle**
- 🌍 Türkçe ve İngilizce

### ⚠️ Bilmen gerekenler
- Oyunlar ilgili sitelere aittir; PlayDeck yalnızca erişimi kolaylaştırır. Bazı oyunlarda reklam veya hesap gerekebilir.
- NFS gibi topluluk projeleri resmî EA hizmeti değildir. WebGPU gerektirenler Chrome'da açılır.
- Her oyunun her cihazda sorunsuz çalışacağı garanti edilemez.

---

## 🇬🇧 English

PlayDeck is a game hub that gathers web game portals and direct browser games in one place, with **gamepad, on-screen keys and touch** controls so they feel right on a phone.

### ⬇️ Download
1. **[Download PlayDeck.apk](https://github.com/aykutsen1987/PlayDeck/releases/latest/download/PlayDeck.apk)**
2. Open the file. If asked, enable **"Allow from this source"**.
3. Tap **Install**. If Play Protect warns you, choose **Install anyway** (it appears because the app comes from outside the Play Store).
4. Updates arrive inside the app: when a new version is out, a "New version available" dialog appears, just tap **Download**. Your settings and data are kept.

### ✨ Features
- 🌐 **25 web platforms** (CrazyGames, Quenq, itch.io, Poki, Y8, Newgrounds…) and **18 direct games** (Krunker, Shell Shockers, Smash Karts, NFS projects…)
- 🕹️ **Controls your way:** gamepad, on-screen keys or touch. Assign, move and resize keys; save 3 control presets. Updates never change your controls.
- 🚗 **Game-specific extra keys** (e.g. GTA III steering and map buttons)
- 🕘 **Recently played** (newest on the left), ⭐ **favorites** (long-press a card) and 🔎 search
- 🧹 A **memory cleanup prompt** at most once a day (never touches your profiles, settings or game saves)
- 💾 **Backup / restore** settings to a file
- 🌍 Turkish and English

### ⚠️ Good to know
- Games belong to their respective sites; PlayDeck only makes them easier to reach. Some games may show ads or require an account.
- Community projects such as the NFS ones are not official EA services. Those needing WebGPU open in Chrome.
- We can't guarantee every game works on every device.

---

## 🛠 Geliştirici / Developer

<details>
<summary><b>Derleme, katalog, reklam ve sürüm yayınlama (TR)</b></summary>

Kotlin · Compose M3 · MVVM · DataStore · Coil. Paket: `com.playdeck.app`

**Derleme**
1. Android Studio ile aç, Gradle sync.
2. `app/build.gradle.kts` içinde `CATALOG_URL` (uzak katalog; internet yoksa APK içindeki `catalog_fallback.json` kullanılır) ve `GITHUB_REPO` (`"aykutsen1987/PlayDeck"`) değerlerini ayarla.
3. İmza: kök dizine `keystore.properties` (storeFile, storePassword, keyAlias, keyPassword) → `./gradlew assembleRelease`.
4. Repo: `aykutsen1987/PlayDeck`.

**Sürüm yayınlama (uygulama içi güncelleme)**
1. `versionCode` +1 (Android buna bakar), `versionName` yükselt (örn. 1.1.0). Aynı keystore ile imzala, paket adı değişmesin.
2. GitHub > Releases > yeni sürüm: etiket `v1.1.0` (versionName ile aynı), APK'yı **`PlayDeck.apk`** adıyla ekle. Açıklama kutusu diyalogda "yenilikler" olarak görünür.
3. Uygulama açılışta son release'e bakar; etiket kurulu sürümden büyükse güncelleme diyaloğu çıkar. Play Store ve GitHub APK'sı farklı imzalıdır, birbirini güncelleyemez.

**Oyun / platform ekleme** — `app/src/main/assets/catalog_fallback.json` (ve uzak `catalog.json`) > `items`
- `"type":"platform"`: portal sitesi. `id, name, tagline, allowedHosts, settings, games[{url, portal:true}]`. `"featured": true` = ana ekranda büyük kart.
- `"type":"direct_game"`: tek oyun. `id, name, category (fps_action | racing_arcade | retro_sim), url, allowedHosts, keyMap, settings`.
- `"openMode":"browser"`: Chrome Custom Tab'da açar (WebGPU gerektirenler).
- `keyMap` örnek: `{"A":"Space","B":"Shift","X":"MouseLeft","START":"Escape"}`. Kapak: `coverAsset` / `coverUrl`; boşsa siteden otomatik bulunur.

**Reklam ekleme** — tek kaynak `tools/uygulama_takip.csv` (`;` ayraçlı). Yeni uygulama = yeni satır, eksikleri sonradan aynı satıra yaz.
Sütunlar: `Uygulama Adı`, `Uygulama Tanımı`, `Play Store`, `İmage URL`, `YoutubeURL` (opsiyonel). Sonra: `python3 tools/build_ads.py`
(1 banner + 1 geçiş reklamı üretir; uzak `catalog.json` kullanıyorsan `ads` listesini oraya da yükle).
`catalog.json` > `config`: `bannerRotateSec` (45), `interstitialDurationSec` (5, alt çubuk dolana kadar kapatılamaz), `interstitialMode` (`alternate|enter|exit|both|off`), `interstitialCooldownSec`.
Geçiş reklamı oyun ortasında çıkmaz. Tek reklamı kapatmak için `"active": false`, sıklık için `"priority"`.

**Kontroller** — Hızlı Ayarlar (oyunda sağ üst / kolun Guide tuşu): profil (Gamepad, Sanal tuşlar, Dokunmatik), tuş atama, yerleşim, 3 şablon (Gelişmiş). Ayarlar sayfa bazlıdır; bir tuş değiştirilince tüm atamalar kullanıcıya kilitlenir. Oyuna özel: `game/GameAssist.kt`. Sayfa kendi dokunmatik arayüzünü sunuyorsa profili "Dokunmatik" bırak.

**Yayın öncesi:** Üçüncü taraf sitelerin (özellikle telifli oyunların web sürümleri) kullanım şartlarını ve Google Play politikalarını kontrol et.

</details>

<details>
<summary><b>Build, catalog, ads and releases (EN)</b></summary>

Kotlin · Compose M3 · MVVM · DataStore · Coil. Package: `com.playdeck.app`

- **Build:** open in Android Studio, set `CATALOG_URL` and `GITHUB_REPO` (`"aykutsen1987/PlayDeck"`) in `app/build.gradle.kts`, add `keystore.properties`, run `./gradlew assembleRelease`.
- **Release:** bump `versionCode` (+1) and `versionName`, sign with the same keystore, create a GitHub release tagged `v<versionName>` with the APK named `PlayDeck.apk`. The app checks the latest release on launch and offers the update.
- **Games:** edit `items` in `catalog_fallback.json` (`platform` or `direct_game`, see the Turkish section for fields).
- **Ads:** edit `tools/uygulama_takip.csv`, then run `python3 tools/build_ads.py`.

</details>

---

<div align="center">

Made with ❤️ · PlayDeck v1.0.0

</div>
