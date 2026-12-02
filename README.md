<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.5</code> (2026-12-02) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.5">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.5)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.5_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.5/YKT-Holding_1.10.5_x64-setup.exe) | `aebe367a1e5920dc0bc524de02bca244a92a4d2832b3fe6ee646412a4940757e` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.5_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.5/YKT-Holding_1.10.5_x64-portatif.zip) | `762cc5ed9640cdfc31e55c13bd6033dad9f6a7f31b454b8acb7fe256388bb075` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.5/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.5_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "aebe367a1e5920dc0bc524de02bca244a92a4d2832b3fe6ee646412a4940757e"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.5_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.5_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.5)

1.10.4'un "Sinir" bolumundeki iki gorsel kusur giderildi ve bir rapor kartini 1 USD'de yarim birakan sabit butce tavani kaldirildi. Kod ve goruntuler Claude ile Antigravity (agy) arasinda iki tur capraz incelendi; yalniz iki tarafin onayladigi degisiklikler girdi. Yukseltmede yapilacak bir sey yok.
### Degisiklikler
- **Oda nesnesi her kamera acisinda gorsel arka duvarda (`kampus/izometrik.rs` `calisma_odasi_esyasi_ciz`, `oda_nesnesi_yeri`):** cam duvarlar ve oda adi gorunume gore cizilirken nesne dunyaya gore duruyordu; 180 derecede on duvardaki oda adinin ustune, 90 derecede acik on kenara dusuyor, panolar arkadan gorunuyordu. Nesne artik kamera acisina gore donmus oda alaninin arka duvarina, duvarin %72'sine yerlesir, izleyiciye donuktur ve dar odada yan duvarlardan tasmaz. 0 derecede konum degismedi.
- **Duvar panosu arkadaki odanin isim levhasina dusmez (`pano_levhaya_duser_mi`):** 90 ve 270 derecede odalar arasinda tek hucrelik aralik kalir; izdusumde sag arka duvardaki pano arkadaki odanin on duvar levhasinin tam yazisina biniyordu. Aralik `PANO_LEVHA_BOSLUGU`ndan (34) dar ve izdusum hizasi arkadaki odaya denk geliyorsa pano sol arka duvara asilir (levhalar yalniz on-sol duvardadir; sol arka duvar hicbirine dusmez). Pano hep arka katmanda cizilir.
- **Oyun kosesindeki TV arkadan bakinca ekran gostermez (`tv_arkadan_mi`, `oyun_kosesi_ciz`, `oyun_tv_ciz`):** 90 ve 180 derecede ekran yerine arka kapak (govde, havalandirma cizgileri, guc isigi) cizilir; bu acilarda TV ve konsol minderlerde oturanlarin onunde kaldigi icin onlardan sonra cizilir.
- **Kart basina USD / tur tavani yazilmaz (`ykt/src/pm.rs`, `rapor.rs`, `proje.rs`, `paket.rs`):** Patron'un 2026-10-28 karari (kart basina sinir yok, tek sinir haftalik kota) calisan dongusunde uygulaniyordu ama kart acan kod sabit tavan yazmaya devam ediyordu: rapor karti 1 USD / 20 tur, sapma karti 1 / 20, PY tur karti 1 / 15, WBS paket kartlari 3 / 40, kesif ve ilk kartlar 2 (ya da paket degeri) / 30. `YOM-GNL-0001` rapor karti bu yuzden `error_max_budget_usd: Reached maximum budget ($1)` ile kaldi. Bu kartlar artik `butce_usd` / `tur_siniri` satiri olmadan acilir; yalniz WBS'te acikca yazilan `Butce` / `Tur` karta gecer. Paket semasindaki `akis[].butce_usd` eski paketlerle uyum icin okunur, karta yazilmaz.
- **`ykt saglik` butcesiz karti kusurlu saymaz (`saglik.rs` `kart_eksikleri`):** `butce_usd` / `tur_siniri` bos ya da yoksa bulgu yok; doluysa sayi olmali.
- **Karne tablosu (`ykt-holding/src/yonetim.rs`):** kisinin kartlarinda acik butce yoksa "Maliyet (USD / butce)" sutunu `1.08 / 0` yerine `1.08 / -` gosterir.
- `docs/SAGLIK.md`, `docs/CALISAN.md`, `docs/PAKETLER.md`: ayni kural.
### Testler
- Yeni: `oyun_tvsi_yalniz_90_ve_180_derecede_arkadan_gorunur`, `oda_nesnesi_arka_duvarin_sag_yarisinda_ve_duvar_icinde_kalir`, `pano_yalniz_yakin_arkadaki_levhanin_izdusumune_duser`, `butce_ve_tur_siniri_olmayan_kart_kusurlu_sayilmaz`; `rapor_karti_ve_notu_uctan_uca` ve proje ilk kart testi kartta `butce_usd:` / `tur_siniri:` satiri olmadigini dogrular.
- **1.10.5 numarasiyla tam kosu:** lint 0 uyari (calisma alani, butun hedefler); `ykt-core` 432, `ykt-guard` 118, `ykt` 891, `ykt-holding` 530, `ykt-graph` 26, `ykt-voice` 31, `ykt-browser` 47 gecti, kalan yok; `test-paketle.js` 17 / 17. Kayitli arayuz goruntuleri (snapshot) guncellenmeden gecti. Ilk `ykt` kosusu `katalog` testleri sirasinda bellek azaldigi icin disaridan sonlandirildi (o an dort vaka kaldi gorundu); `katalog` tek basina yeniden kosuldu (49 gecti, 4 yoksayilan), kalan test dosyalari ayrica kosuldu.
- **Gorsel dogrulama (ornek verisinin Temp altindaki salt okunur kopyasiyla):** dort binanin butun katlari dort kamera acisinda (32 goruntu) duzeltmeden once ve sonra uretildi. 0 derecede sekiz goruntunun yedisi 1.10.4 ile bayt bayt ayni, biri 15 pikselde en cok 2 birimlik kanal farki tasiyor (pano kosesi, kayan nokta yuvarlamasi). 90 / 180 / 270 derecede uc binanin ofis katlarina iki inceleyici ayri ayri bakti: nesneler arka duvarda, levhalar acik, TV arka kapagi ve derinlik sirasi dogru.
- **Birlikte calisma denemesi (YKT Holding + BYS Ofis, 2026-12-02 09:22-09:24):** iki uygulama ayni anda uc gercek kart kosturdu (YKT: Claude ve Antigravity, BYS: Antigravity). Surec agaclari, oturum klasorleri (`~/.ykt/claude-ev`, `~/.ykt/gemini-ev` karsisinda ortak `~/.claude`, `~/.gemini`), denetim / olay gunlukleri, kancalar ve depo dallari her uygulamanin kendi alaninda kaldi; capraz iz bulunmadi.
### Dogrulanmayan
- BYS Ofis'in Claude motoruyla kart kosusu (BYS dongusu karti Antigravity'ye yonlendirdi) ve iki uygulamanin ayni kod deposunda kart kosturmasi denenmedi.
- Yeni cizim yalniz ornekteki dort binanin yerlesiminde goruldu; elle yerlesimli, cok dar ya da cok genis odali katta bakilmadi (birim testler dar oda sinirini kapsar).
### Sinir
- Sol arka duvara gecen pano bazi acilarda izdusumde asansor kabininin kenarina yaklasir (kat rozeti kapanmaz). Arka duvara yasli yuksek yer nesneleri (kabin, kitaplik) tek hucrelik aralikta arkadaki levhanin alt kenarina degebilir.
- Uzak makineden gelen kartta (`ortak/gelen.rs`) `butce_usd` / `tur_siniri` yerel ust sinira kirpilmaya devam eder (yoksa 3 USD / 40 tur yazilir): baska makineden gelen karta karsi guvenlik siniridir, bu surumde bilerek degistirilmedi.
- Bu surumden once acilmis kartlardaki `butce_usd` / `tur_siniri` degerleri yerinde kalir; yeniden kosturulacak kartta alan elle bosaltilmalidir.

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
