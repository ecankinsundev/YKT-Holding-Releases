<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.0</code> (2026-11-29) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.0">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.0)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.0_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.0/YKT-Holding_1.10.0_x64-setup.exe) | `52ae2725f46aa275f22563bc3aaf324ac1fee24f8f7e703fb80fc2f672bb54a9` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.0_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.0/YKT-Holding_1.10.0_x64-portatif.zip) | `3c7ee12991a1309c918c48cb2e171e440ffc199a84626dd946e211195cf30f15` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.0/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.0_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "52ae2725f46aa275f22563bc3aaf324ac1fee24f8f7e703fb80fc2f672bb54a9"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.0_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.0_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.0)

Claude Code her oturumda ortak `~/.claude` klasorunu (kancalar ve ortam, `CLAUDE.md`, `agents/`, `skills/`, eklentiler), Antigravity CLI (`agy`) ortak `~/.gemini` klasorunu (`config/hooks.json`, `AGENTS.md`/`GEMINI.md`, `config/mcp_config.json`, `config/skills`, `config/plugins`, `antigravity-cli/settings.json`) yukler; ayni makinedeki baska bir uygulama oraya kendi kancalarini ya da kurallarini yazinca YKT'nin baslattigi oturumlar da onlari yukluyordu, YKT de kendi Antigravity kapisini ortak `~/.gemini/config/hooks.json` dosyasina yaziyordu. YKT artik ortak klasorlere ne yazar ne de oradan yukler: oturumlari kendi yapilandirma klasorleriyle ("YKT'nin Claude evi" `~/.ykt/claude-ev`, "YKT'nin Antigravity evi" `~/.ykt/gemini-ev`) baslar.
### Yukseltmede yapilacak (bir kez)
- **`ykt claude giris`** (kendi oturumunda, Patron): `claude auth login` YKT'nin Claude eviyle calisir; tarayicida girisi tamamla. Kimlik `~/.ykt/claude-ev/.credentials.json` dosyasinda durur. `ykt claude durum` klasoru, giris durumunu ve etkin klasoru gosterir.
- **Giris yapilana kadar geri dusus:** oturumlar onceki surumdeki gibi ortak `~/.claude` ile baslar, hicbir sey bozulmaz. `ykt saglik` yeni `claude-evi` kaleminde (puansiz) uyarir, `ykt kur` "Kuruldu:" ozeti tek satirla soyler.
- Onceki ortak klasordeki oturum gecmisi YKT'nin Claude evine tasinmaz: giristen once acilmis bir kartin ya da sohbetin `--resume` oturumu (Oturumu Devral, sohbet koprusu) yeni klasorde bulunmaz; sohbet koprusu bu durumda yeni konusma acar.
- **`ykt kur --yenile`** (Antigravity icin): `agy` ayri klasoru destekliyorsa YKT kapisini `~/.ykt/gemini-ev/config/hooks.json` dosyasina yazar, ortak `~/.gemini/config/hooks.json` icinden yalniz kendi `ykt-guard-*` girdisini cikarir ve onceki surumlerin orada biraktigi `hooks.json.ykt-yedek-*` dosyalarini siler. Antigravity icin ayrica giris gerekmez: Windows'ta `agy` kimligi isletim sistemi anahtarliginda durur ve yeni klasorde de gecerlidir (bu makinede denendi). Diger isletim sistemlerinde giris istenirse bir kez `agy --gemini_dir ~/.ykt/gemini-ev` ile giris yapin (denenmedi).
- Ortak `~/.gemini` altindaki onceki `agy` konusmalari YKT'nin Antigravity evinde bulunmaz: once acilmis bir kartin surdurulecek `agy` konusmasi (`--conversation`) yeni klasorde yoktur.
### Degisiklikler
- **Ortam her Claude baslatmasina (`ykt-core/src/kosu_ayari.rs` `claude_ortami`):** kart kosusu (canli ve gercek konsol; claude/ollama/gecit), sohbet koprusu, `ykt gm` / `ykt gm-yerel`, yerel planlayici (`ykt gorev`, `ykt kurulus`), grup sohbeti, ekip siniflandirmasi, kota yoklamasi, giris sorgusu (`claude auth status`) ve Patron PowerShell'i ("Oturumu Devral") `CLAUDE_CONFIG_DIR=~/.ykt/claude-ev` alir. Model havuzunda acik profil klasoru olan hesap secildiyse o hesabin profili kazanir.
- **Okuyanlar etkin klasorden:** Demir koprusu oturum kayitlari ve transcript'ler, hesap izi (`.claude.json`) giris yapildiysa YKT'nin Claude evinden okunur. Hesap geneli kota tahmini (`ykt butce`) hem YKT'nin Claude evinin hem ortak `~/.claude`'un `projects/` kayitlarini tarar (ortak klasor yalniz okunur, ayni mesaj bir kez sayilir).
- **Calisma alani guveni:** `ykt kur` guveni `~/.ykt/claude-ev/.claude.json` dosyasina yazar; ortak `~/.claude.json`'a artik yazmaz. `--kaldir` ortak dosyaya ve YKT'nin Claude evine dokunmaz.
- **Kapi (`ykt-guard`):** `~/.ykt/claude-ev/.credentials.json` ajan oturumunda okunmaz (gomulu kural); `ykt claude giris` ajan oturumunda komut yasagi (`kapi-temel.json`, ornek `kapilar.json`, deterministik `ykt` alt komut denetimi). Hicbir kural gevsetilmedi.
- **YKT'nin Antigravity evi (`ykt-core/src/kosu_ayari.rs` `gemini_evi`, `gemini_bayragi`, `etkin_gemini_klasoru`; `ykt/src/gemini_evi.rs`):** `agy` belgelenmemis ust duzey `--gemini_dir=<yol>` bayragini kabul ediyor (`agy` 1.5.19'da denendi; ortam degiskenleri etkisiz). YKT bu bayragi `agy` baslatan her cagriya ILK arguman olarak verir: kart kosusu, `agy models` kimlik sorgusu (`ykt motor kontrol`, calisan on kontrolu), `agy update` (`ykt motor guncelle`) ve kota yoklamasi (`agy -p /usage`, `ykt butce --canli`). Boylece YKT'nin `agy` oturumlari ortak `~/.gemini` altindaki kanca, `AGENTS.md`/`GEMINI.md`, MCP, skill ve eklentileri yuklemez; kendi kapisi yalniz `~/.ykt/gemini-ev/config/hooks.json` dosyasindadir (`~/.ykt/gemini-ev`'e `AGENTS.md` yazilmaz; holding kurallari istemdeki yonergeyle verilir).
- **Destek yoklamasi ve geri dusus:** bayrak belgelenmemis oldugu icin `agy` kendini guncelleyince kalkabilir. `ykt kur` ve her `agy` cagrisi oncesinde `agy` ikilisinin kimligi (tam yol, boyut, degisme zamani) `~/.ykt/gemini-ev/.ykt-destek` isaretiyle karsilastirilir; farkliysa `agy --gemini_dir=<yol> help` yoklanir (~400 ms, dosya olusturmaz), gecerse isaret yenilenir, gecmezse silinir. Isaret ve kanca dosyasi yoksa YKT onceki davranisa doner (kapi ortak `~/.gemini/config/hooks.json` icinde kendi anahtariyla); `ykt kur` bunu acikca yazar.
- **Kapisiz `agy` kosusu baslamaz:** kosu on kontrolu ve `agy` baslatilmadan hemen onceki son denetim, kosunun GERCEKTEN yukleyecegi `hooks.json` dosyasinda (bayrak varsa `~/.ykt/gemini-ev`, yoksa ortak `~/.gemini`) YKT kapisini arar; yoksa kosu acik mesajla reddedilir (or. "Antigravity bu surumde ayri klasoru kabul etmiyor ... ve ortak klasorde YKT kapisi yok: `ykt kur --yenile`").
- **Durum:** `ykt saglik` yeni puansiz `gemini-evi` kalemi; `ykt motor kontrol` ciktisinin sonunda tek satir (klasor, etkin/degil, etkin klasor); `ykt kur` "Kuruldu:" ozetinde tek satir. `ykt kur --kaldir` YKT'nin Antigravity evindeki kanca dosyasini ve isareti kaldirir, ortak `hooks.json` icinden yalniz kendi girdisini cikarir; `~/.ykt/gemini-ev/antigravity-cli` (konusma gecmisi) silinmez.
- **Kapi (Antigravity evi):** `~/.ykt/gemini-ev/**` gomulu `~/.ykt/**` yazma yasagina ve `**/hooks.json` yasagina girer (ajan kendi kapisini degistiremez); `~/.ykt/gemini-ev/antigravity-cli/**` ajan oturumunda okunmaz (gomulu kural, ortak `~/.gemini/antigravity-cli/**` yasaginin karsiligi).
- **Duzeltme, `ykt proje yeniden-adlandir` (`ykt/src/proje.rs` `yeniden_adlandir_kapsamli`, `klasor_plani`):** kayitlar (sirket `CLAUDE.md` Projeler satiri, kart `cwd`, vault hub notu) kod yolunu yeni ada ceviriyor, kod klasoru ise eski adla kaliyordu; yeni kartlar var olmayan klasore aciliyordu. Artik varsayilan kod klasorunun altindaki `<...>/<eski>` klasoru `<...>/<yeni>` olarak, `<kok>/projeler/<eski>/` plan klasoru `<kok>/projeler/<yeni>/` olarak yeniden adlandirilir (hedef varsa islem reddedilir, hicbir sey yazilmaz; klasor tasinamazsa kayit yazilmaz, kayit yazilamazsa klasor adi geri alinir). Depodaki bagli calisma agaclari (`.ykt-wt/<ID>` vb.) `git worktree repair` ile onarilir. Kayitlardaki kod ve plan yolu kelime degisimine birakilmaz, klasorun gercek konumunu gosterir: baglanti dosyasindaki `kod_yolu` ile disaridan verilmis depo ve altyapi projesi yeniden adlandirilmaz, yollari aynen kalir. `--kuru` ve ozet "kod klasoru X -> Y" / "plan klasoru X -> Y" satirlarini gosterir; `--kaynak-dahil` yeni klasor yolunda calisir. Kadrodaki `ek_projeler` girdileri ("Proje" ve "sirket/Proje") de yeni ada cevrilir. Vault hub notu once sirketin kendi vault'unda (`ykt.json` `vaultlar` / `vault_yollari`), sonra varsayilan vault'ta aranir; onceden sirkete ozel vault'taki hub notu adlandirilmiyordu. Arsivdeki projenin adi degistirilemez (`--kuru` dahil; once arsivden geri alinmali): arsiv kaydi proje adiyla tutuldugu icin adi degisen arsivli proje etkin gorunuyor, geri alinamiyordu.
### Sinir
- **Antigravity bayragi belgelenmemistir:** `agy` bir gun `--gemini_dir`i kaldirirsa YKT otomatik olarak ortak `~/.gemini`ye geri duser ve kapi orada degilse `agy` kosularini reddeder (`ykt kur --yenile` kapiyi ortak dosyaya yazar). `antigravity-cli/settings.json` (`trustedWorkspaces`, `permissions`) YKT tarafindan yazilmaz; ortak dosyadaki bu ayarlar YKT'nin `agy` oturumlarina artik uygulanmaz.
- YKT'nin baslatmadigi Claude oturumlari (Patron'un kendi terminalinde `claude`, Claude masaustu) ortak `~/.claude`'u kullanmaya devam eder; Claude masaustundeki bir GM oturumu, giristen sonra Demir koprusunun baktigi klasorde olmaz (GM'yi `ykt gm` ile baslatin).

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
