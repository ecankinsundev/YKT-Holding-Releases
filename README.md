<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.1</code> (2026-11-30) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.1">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.1)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.1_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.1/YKT-Holding_1.10.1_x64-setup.exe) | `b6ec5803d47a72f7d5d9895d622e35b07a541be4193674af7c0acb3e4ef0bdba` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.1_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.1/YKT-Holding_1.10.1_x64-portatif.zip) | `f3c38dc92e434d36f3ce41399c04791439a9476adc203a0313063c6b5c31a20a` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.1/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.1_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "b6ec5803d47a72f7d5d9895d622e35b07a541be4193674af7c0acb3e4ef0bdba"
> ```
> Çıktı `True` dönmelidir.

---

## Gereksinimler

- **İşletim Sistemi:** Windows 10 / Windows 11 (64-bit) ve Microsoft Edge WebView2 Runtime (gömülü tarayıcı için).
- **Yapay Zeka Motoru (en az biri):**
  - **Claude Code CLI** (`claude`)
  - **Antigravity CLI** (`agy`)
  - *(İsteğe bağlı)* Yerel **Ollama** veya harici API geçidi
- **Git:** İş ağacı yalıtımı ve sürüm kontrolü için yerel Git kurulumu.

---

## Kurulum

### Seçenek 1 — Windows Kurulum Dosyası (Önerilen)
1. Yukarıdaki tablodan **`YKT-Holding_1.10.1_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.1_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
2. Klasör içindeki `ykt-holding.exe` dosyasını çalıştırın.

### Mevcut Sürümden Güncelleme
- Yeni `setup.exe` dosyasını doğrudan mevcut kurulumun üzerine çalıştırabilirsiniz (kullanıcı verileriniz, projeleriniz, kartlarınız ve hafızanız korunur).
- Uygulama ilk açılışta yeni sürümü algılar ve `ykt kur --yenile` ile rol tanımlarını, skill'leri ve K0 güvenlik kapısını otomatik tazeler.

---

## Nasıl Kullanılır?

### 1. Masaüstü Arayüzü (Tam Yerleşik Bölmeli Çalışma Alanı)
- **Ofis (2.5D İzometrik Cam Kule & Kat Kesiti):** Şirket binalarınızı, 4 yönlü döndürülebilir modern 2.5D cam kule görünümünü, çift tıkla açılan cam bölmeli kat kesitini, canlı delegasyon yaylarını ve hızlı ajan kontrol kartını tek ekrandan yönetin (boşta 0 FPS; isterseniz üst şeritten `Sehir gorunumu` kapatıldığında `Tahta | Konuşmalar` yan yana açılır, `Ayarlar > Tema` altından Klasik Piksel görünüme de geçilebilir).
- **Konuşmalar:** Holding Genel Müdürü ve proje liderleriyle doğal Türkçe mesajlaşarak iş kartları planlayın, karar verin veya onay verin.
- **Tahta & Projeler (Tahta · Liste · Plan · Akış · Organizasyon):** Tüm şirket ve projelerinizi, kart durum sütunlarını (`Tahta`), canlı delegasyon grafiğini (`Akış`) ve şirket/ekip yapısını (`Organizasyon`) tek pencerede yönetin.
- **Kullanım:** Claude Code (5s / Haftalık / Fable), Antigravity (Gemini 4 Neon / Carbon / Argon & Claude) ve yerel Ollama limitlerini tek sekmede izleyin.
- **Hafıza:** Obsidian uyumlu kalıcı Markdown bilgi tabanı, dersler ve karar kayıtları.
- **Tarayıcı:** Uygulama içi gömülü WebView2 tarayıcısı; ajanların web araştırması ve önizleme adımlarını aynı pencerede güvenle izleyin (giriş/2FA/ödeme adımlarında ajan otomatik durur ve kontrolü size bırakır).
- **Ayarlar:** Aydınlık/Karanlık Tema (Gece / Gündüz WCAG AA) + Ofis kipi (2.5D / Klasik), **Kota ve bütçe**, **Bağlantılar > Motorlar** (tek tıkla **"Motorları güncelle"**), güvenlik kapısı ve sistem sağlığı.

### 2. Temel CLI Komutları

```powershell
ykt saglik                 # Sistem hazırlık puanı ve sağlık denetimi
ykt durum                  # Aktif kartlar, bütçe ve çalışan ajan özeti
ykt motor kontrol          # Kurulu motorların (claude, agy, ollama) sürüm ve kimlik durumu
ykt motor guncelle         # Claude Code ve Antigravity CLI motorlarını tek komutla güncelle
ykt kur --yenile           # Rol, skill ve K0 güvenlik kancalarını tazele
ykt calisan                # Bu makinedeki otonom kart çalıştırma döngüsünü başlat
ykt gm-yerel               # Holding Genel Müdürü ile terminal oturumu aç
```

### 3. Güvenlik ve Veri Sahipliği
- Tüm ajan oturumları yerel **`ykt-guard`** K0 kanca kapısı üzerinden çalışır: izinsiz kalıcı dosya silme (Geri Dönüşüm Kutusu zorunlu), kapsam dışı yazma, izinsiz `git push` / yayın ve hassas kural değişiklikleri kanca seviyesinde engellenir.
- Tüm verileriniz (kadro, kartlar, kurallar, Obsidian hafızası) tamamen **kendi bilgisayarınızda** kalır; bu depo yalnızca kurulum paketlerini ve sürüm notlarını barındırır.

---

## Mevcut Sürümde Neler Var? (v1.10.1)

1.10.0 YKT'nin Claude oturumlarini kendi yapilandirma klasoruyle (`CLAUDE_CONFIG_DIR=~/.ykt/claude-ev`) baslatiyordu, ama Claude Code calisma klasorunden surucu kokune dogru her UST klasordeki `CLAUDE.md`, `CLAUDE.local.md` ve `.claude/` talimatlarini da "proje talimati" olarak yukler ve bunu `CLAUDE_CONFIG_DIR` engellemez. Ornek ya da kod klasoru ev klasorunun altindaysa (`C:/Users/<ad>/YKT-Holding-App`, `C:/Users/<ad>/YKT_Git/...`) ortak `~/.claude/CLAUDE.md` (baska araclarin talimatlari) bu yolla yine YKT oturumlarina giriyordu (bu makinede denendi: ev altindaki calisma klasorunde yukleniyor, ev disinda yuklenmiyor). Ortak `~/.claude/settings.json` kancalari bu yolla yuklenmiyor (denendi); sizan yalniz talimat dosyalariydi.
### Yukseltmede yapilacak (bir kez)
- **`ykt kur --yenile`**: dislama listesi kurulumda yazilir. Kurulu paket ilk acilista bunu kendisi kosar; kaynaktan kuranlar elle calistirir. Yapilmazsa `ykt saglik` `claude-evi` kaleminde (puansiz) "ust klasordeki talimat dosyalari yuklenebilir: `ykt kur --yenile`" der.
### Degisiklikler
- **Dislama listesi (`ykt-core/src/kosu_ayari.rs` `talimat_dislamalari`):** kokler ornek, kod ve hafiza (vault) klasorleri ile ev klasorudur. Her kokun tum ust klasorleri (surucu kokune kadar) ve ev klasorunun kendisi adaydir; ornek, kod ya da hafiza klasorunun kendisi ya da icindeki aday atlanir (o klasorun talimatlari YKT'nindir; ornek ev klasoruyse ev de atlanir). Her aday `A` icin `A/CLAUDE.md`, `A/CLAUDE.local.md`, `A/.claude/CLAUDE.md`, `A/.claude/CLAUDE.local.md`, `A/.claude/**` yazilir; yollar `/` ile, sirali ve tekil (her kurulumda ayni). `~/.ykt` hicbir zaman aday degildir. Ornek: ev `C:/Users/x`, ornek `C:/Users/x/YKT-Holding-App`, kod `C:/Users/x/YKT_Git` icin `C:/`, `C:/Users` ve `C:/Users/x` altindaki bes girdi (15 girdi).
- **Nereye yazilir (`ykt/src/kur.rs` `kur_claude`):** (1) `~/.ykt/claude/settings.json` (`--settings` ile verilen kosu ayari; kart kosusu, sohbet koprusu, `ykt gm` / `ykt gm-yerel`): dosya YKT'nindir, her kurulumda yeniden uretilir. (2) `<ornek>/.claude/settings.json` (ornek klasorunde acilan oturumlar: yerel planlayici, grup sohbeti cevabi, `ykt kurulus`, Patron'un orada elle actigi `claude`): birlestirilir. (3) `~/.ykt/claude-ev/settings.json` (YKT'nin Claude evinin kullanici ayari; `--settings` vermeyen ama `CLAUDE_CONFIG_DIR` alan cagrilar: kota yoklamasi, ekip siniflandirmasi, Patron PowerShell'indeki `claude` ve "Oturumu Devral"): birlestirilir. Birlestirilen dosyalarda yalniz YKT'nin onceki kurulumda yazdigi girdiler (`~/.ykt/kurulum-manifest.json` `talimat_dislama`) guncellenir; kullanicinin girdileri ve dosyanin diger alanlari kalir, `claudeMdExcludes` dizi degilse dokunulmaz (uyari).
- **Saglik (`ykt/src/saglik.rs` `claude_evi`):** kosu ayarinda beklenen `claudeMdExcludes` girdilerinden biri eksikse puansiz bulgu.
### Dogrulanmayan
- `claudeMdExcludes` canli denemede yalniz `--settings` ile verilen dosyadan denendi (mutlak yol ve `/**` glob birlikte yazildi; hangisinin eslestigi ayri denenmedi). Ornek klasorunun proje ayari ve YKT'nin Claude evindeki kullanici ayari katmanindan okunmasi Claude Code belgelerine dayanir, bu surumde canli denenmedi.
- Surucu harfi buyuk yazilir (`C:/`); Claude Code'un yol eslestirmesi buyuk/kucuk harf duyarliysa ve calisma klasoru kucuk harfli surucuyle verilirse eslesmeyebilir (denenmedi). Parantez gibi glob ozel karakteri iceren ust klasor adlari kacislanmaz.
### Sinir
- Disaridan baglanmis bir kod deposu (`kod_yolu`) ornek/kod/hafiza koklerinin disindaysa onun ust klasorleri listeye girmez (ev ve ev'in ustleri yine dislanir).
- Model havuzunda acik profil klasoru olan hesapla kosan oturumlar o profilin ayarini kullanir; kart kosusu `--settings` ile dislamayi yine alir, ama o profille elle acilan oturumlar almaz.
- YKT'nin Claude evinde giris yapilmamissa (geri dusus) ortak `~/.claude/CLAUDE.md` Claude Code icin kullanici talimatidir; liste onu da kapsar, ama Claude Code'un kullanici talimatina dislama uygulayip uygulamadigi denenmedi. Kesin yalitim icin `ykt claude giris`.

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
