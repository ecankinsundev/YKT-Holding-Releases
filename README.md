<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.4</code> (2026-12-01) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.4">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.4)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.4_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.4/YKT-Holding_1.10.4_x64-setup.exe) | `5d18a9adf48db1b409e45db45b46cbfdb2b1fa5f709aaf6dcf6973bc16d23bc6` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.4_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.4/YKT-Holding_1.10.4_x64-portatif.zip) | `37bbef2fa1035783a335e162cb532c147c60c4bf88f3a139db52f247e301c724` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.4/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.4_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "5d18a9adf48db1b409e45db45b46cbfdb2b1fa5f709aaf6dcf6973bc16d23bc6"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.4_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.4_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.4)

1.10.3 sonrasi Patron'un istedigi iki duzeltme ile gercek ornek verisinde bulunan bir tek duzelik giderildi; 1.10.3'te dogrulanmayan kalemler sinandi. Yukseltmede yapilacak bir sey yok.
### Degisiklikler
- **Yonetim katlarinda sebil yok (`kampus/izometrik.rs` `yonetim_kati_mi`, `omurga_esyasi`):** koridordaki sebil yalniz normal ofis katlarinda durur. Yonetim Kati (sirket binasinin en ust kati) ve masali odalarinin hepsi yonetici / Patron odasi olan kat (Merkez Ofis) yonetim katidir; orada sebilin yerine saksi gelir. Proje katinda bir yonetici odasi bulunmasi kati yonetim kati yapmaz.
- **Oda nesnesi once role gore (`oda_nesnesi`):** 1.10.3 nesneyi masa esyasiyla ayni sirayla (once beceri, sonra rol) seciyordu; herkesin becerisi ayni olan sirkette (or. mobil sirketi) uc odada ayni cihaz standi cikiyordu. Artik once rol belirler (13 rol); beceri sinifi yalniz taninmayan rolde kullanilir. Masa kosesindeki kisisel esya (`masa_esyasi`) degismedi.
- **Derleme artigi temizligi (`paket/paketle.js` `hedefBuda`):** paketleme her kosusunda ortak cargo hedefi `%TEMP%\ykt-build` ve kendi hedef klasorundeki bayat derleme birimlerini siler. Cargo eski birimleri kendisi temizlemez: surum ya da bagimlilik degisince her hedef yeni bir ozet klasorune derlenir, eskisi yerinde kalir (`ykt-holding` test ikilileri hedef basina yaklasik 640 MB; ortak hedef dort gunde 152 GB olmustu). Kural: her paketin her hedefi (fingerprint adi) icin en yeni iki ozet klasoru ve `incremental` altinda her adin en yeni iki klasoru kalir. Silinen birim gerekirse yeniden derlenir; kaynak ve cikti dosyalarina dokunulmaz.
### Testler
- Yeni: `sebil_yalniz_normal_ofis_katinda`, `oda_nesnesi_role_ozgu_ve_tek_duze_degil` (rol beceriden once), `test-paketle.js` `hedefBuda` testi.
- **1.10.3'te sinanmayan kosucu engeli artik sinaniyor:** `crates/ykt/tests/katalog.rs` `vaka_43_sahip_kimligi_tasiyan_ajanin_karti_kosturulmaz`: kimligi `patron` olan ajanin karti `--kart` ile reddedilir ve motor baslamaz, dongu (`--tek`) karti `engel: IZIN` yapar ve nedeni Gunluk'e yazar, `ykt saglik` ihlali bildirir; kadroda kimlik ve ad duzeltilince ayni kart kosar.
- **Test yarisi giderildi (`crates/ykt/src/calisan.rs`):** `yalitim_build_rs_patron_onayi_bekler_test_eklemek_bekletmez` ile `yalitim_patron_degisikligi_geri_yuklenmez_ihlal_degil` ayni gecici klasor etiketini kullaniyordu; paralel kosuda biri digerinin klasorunu siliyor, test ara sira "kart kilidi alinamadi" ile kaliyordu. Etiket ayrildi. Urun kodu degismedi.
- `docs/TEST-KATALOG.md`: vaka 43 satiri eklendi (`vaka_37a_katalogda_sessiz_atlama_yok` bunu sart kosar).
- **1.10.4 numarasiyla tam kosu:** lint 0 uyari (calisma alani); `ykt-core` 432, `ykt-guard` 118, `ykt` 890, `ykt-holding` 527 gecti. Ilk kosuda kalan uc test: yukaridaki yaris ve eksik katalog satiri duzeltilip yeniden kosuldu; `bes_yuz_kartta_kurulum_yerlesim_ve_cizim_50_ms_alti` (50 ms sinirli zamanlama testi) makine yukluyken uc kez kaldi (50,7 / 82,1 / 56,9 ms), yuk bitince gecti, degistirilmedi.
- **Gorsel dogrulama (ornek verisinin Temp altindaki salt okunur kopyasiyla):** dort binanin butun katlari dort kamera acisinda goruntulendi. Varsayilan acida Merkez Ofis, iki ofis kati ve bir Yonetim Kati; bir ofis katinda 90 ve 180 derece tek tek bakildi: yerlesim, sosyal serit, oda nesneleri dogru, yonetim katlarinda sebil yok.
### Dogrulanmayan
- 270 derece kamera acisina ve ornekteki dorduncu binanin goruntulerine bakilmadi (uretildi).
### Sinir
- Dondurulmus kamerada oda nesneleri on duvardaki oda adinin yaninda durur; oyun kosesindeki TV ekrani arkadan da gorunur (cizim yon ayirt etmez).
- `hedefBuda` yalniz yeni cargo duzenini (`build/<paket>/<ozet>/`) tanir; eski duzende (`deps/`) hicbir sey silmez.

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
