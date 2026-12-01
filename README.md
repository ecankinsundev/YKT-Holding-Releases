<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.3</code> (2026-12-01) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.3">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.3)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.3_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.3/YKT-Holding_1.10.3_x64-setup.exe) | `871cc3f83e50c61b4423c1540b8be5c17d5090e32aae730a1f3c717ad66fa4c3` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.3_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.3/YKT-Holding_1.10.3_x64-portatif.zip) | `f59d2f8c7b42aae54a14745b0ad456dae68a1324228909fabc1f04e81a08cb7b` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.3/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.3_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "871cc3f83e50c61b4423c1540b8be5c17d5090e32aae730a1f3c717ad66fa4c3"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.3_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.3_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.3)

Uc is birlikte: (1) bir ajanin Patron'un kimligini ya da adini tasimasi engellendi, (2) 2.5D ve tepeden gorunumde varsayilan bina ici yerlesim kareye yakin dizilir ve sosyal / kahve odasi ofis boyunca uzanir, (3) sosyal alana etkinlikler, odalara role ozgu tek nesne, koridora ortak esyalar geldi.
### Yukseltmede yapilacak (bir kez)
- `ykt saglik` yeni `sahip-kimligi` kaleminde bulgu veriyorsa: adi gecen ajanin `sirketler/<sirket>/kadro.json` icindeki `id` ve `ad` alanlarini degistir (`ev_masa` / `proje_masalari` yollarindaki ve `kampus.json` icindeki `oda-<id>` oda kimligini de). Duzeltilene kadar o ajanin kartlari kosturulmaz. Bulgu yoksa yapilacak bir sey yok.
- Elle yerlesimli (`yerlesim: elle`) binalar aynen kalir. Yeni duzeni almak icin binanin icinde `Duzenle (E)` > `Otomatik yerlesim`.
### Sahip kimligi korumasi
- **Neden:** `patron` kimligi kart `onay:`, denetim `kim:` ve olay `ajan:` alanlarinda Patron'u gosterir. Proje sihirbaziyla acilmis bir e2e test ajaninin kimligi `patron`, adi "Patron" olmustu; kayitlari Patron'unkiyle karisirdi ve 1.10.2'de odasinda "Baliklari besliyor" gorunuyordu.
- **Kural (`ykt-core/src/marka.rs` `sahibe_ayrilmis_mi`):** insan olmayan bir ajanin kimligi ya da gorunen adi, sozcuklerinden biri `patron` ise ya da kadrodaki `rol: insan` kayitlarinin kimligini / adini art arda iceriyorsa ayrilmistir. `patron`, `Patron 2`, `patron2`, `patron-testci` ayrilmistir; sahibin adi "Eren" iken `eren-2` de. `patronaj`, `Erenay` serbesttir. Turkce harfler ASCII'ye katlanir, buyuk / kucuk harf fark etmez.
- **Nerede reddedilir:** Ayarlar > Personel ekle / duzenle (`yonetim::personel_uygula`), haritada ada cift tikla ad degistirme (`ad_degistir`), ise alma (`personel::ise_al`), proje sihirbazinda yeni ajan (`ykt/src/proje.rs`); ekip onerisi ad havuzundan boyle bir ad onermez (`ekip.rs`). `rol: insan` kaydi bu adlari tasir.
- **Var olan ihlal:** `ykt saglik` puansiz `sahip-kimligi` kaleminde ajan, ad ve sirketi yazar. Kart kosucusu (`calisan`) boyle bir ajanin kartini baslatmaz: kart `engel: izin` olur, Gunluk'e neden yazilir.
- **Bosta Patron ugrasi yalniz insan icin:** 1.10.2'deki ugras ("Baliklari besliyor" vb.) kimligi `patron` olan ajana da uygulaniyordu; artik yalniz `rol: insan`.
### Kareye yakin yerlesim ve ofis boyunca sosyal alan
- **Izgara (`kampus/ofis.rs` `izgara`, `diz`):** otomatik yerlesimde kat, eni ile boyu birbirine en yakin olacak sutun sayisiyla dizilir (esitlikte genis olan; en cok 6 hucre, en genis odanin hucre sayisi alt sinir). Ornek: 6 tek masali oda 3 sutun x 2 satir (23 x 22 karo); 12 oda 4 sutun x 3 satir. Onceden satira 6 hucre sigdigi icin ofisler yatay bir seritti. Siralar ayni: yonetim, proje odalari, ortak alanlar.
- **Sosyal / kahve odasi (`tur: mutfak`):** ortak alanlarin sonuna dizilir ve satirinin son odasiysa ofisin sag kenarina kadar uzar; tek basinaysa ofisin bir ucundan obur ucuna serit olur. Yaninda baska ortak oda (toplanti, lobi) varsa satirin kalanini doldurur. Yonetim Kati (tek kat, hepsi yonetici) eskisi gibi.
- **Degismeyen:** Merkez Ofis'in dort odali duzeni (iki yonetim odasi, lobi, kahve) ayni cikar; `yerlesim: elle` binalar okunur, dokunulmaz.
- Tepeden gorunum kipi de ayni izgarayi kullandigi icin orada da binalar kareye yakin dizilir.
### Sosyal etkinlikler (`kampus/iso_sosyal.rs`)
- **Bolgeler:** sosyal odasi genisligine gore soldan saga bolgelere ayrilir (bolge en az 136 birim): kahve kosesi, oyun konsolu (TV + iki minder), langirt, masa tenisi, dinlenme kosesi. 6 karoluk standart kahve odasi tek bolgedir ve eskisi gibi cizilir; 3 hucrelik serit kahve + oyun konsolu + langirt, 4 hucrelik serit masa tenisini de alir. Bolge sinirlarinda sebil ve otomat durur.
- **Dagitim (`dagit`):** bosta ajanlar etkinlik gruplarina ajan kimligi ve zaman diliminden uretilen karmayla dagitilir: ayni girdi hep ayni dagitimi verir, dilim degisince (yaklasik 3 dakikada bir) dagitim degisir. Bir grup sirasi gelince kalan ajanlardan yuvasi kadarini alir: oyun konsolunda iki oyuncu + iki izleyici, langirtta dort kisiye kadar, masa tenisinde iki kisi, kahve ve dinlenmede ikiser kisi. Iki kisilik oyuna tek kisi dusmez (tek kalan kahveye gider ya da tek basina TV izler). Yuvadan cok ajan varsa fazlasi eski sirali bekleme noktalarina dizilir.
- **Rozet:** "Kahve molasi", "PlayStation oynuyor", "Maci izliyor", "TV izliyor", "Langirt oynuyor", "Masa tenisi oynuyor", "Dinleniyor".
- **Bolgesiz kat:** katta birden cok bolgeye ayrilan sosyal odasi yoksa (or. Merkez Ofis) onceki sirali yerlesim aynen kullanilir.
- **Bosta 0 FPS korunur:** kampus dagitim icin yeniden cizim istemez; dilim, uygulamanin baska bir nedenle cizdigi ilk karede ilerler.
- Oyun masasinin (langirt, masa tenisi) arkasinda duran ajan masadan once cizilir; masa govdesini orter.
### Ofis esyalari
- **Role ozgu tek oda nesnesi (`oda_nesnesi`):** calisma odasinin arka duvarinda, odanin ilk masa sahibinin rolune gore tek bir nesne durur (masa kosesindeki kisisel esyayla ayni rol / beceri sinifi): yazilimci akis semali kod tahtasi, testci gecti / kaldi listeli test panosu, sistemci sunucu kabini, donanimci osiloskoplu olcum tezgahi, guvenlik testcisi celik kasa, mobil cihaz standi, arastirmaci kitaplik, tasarimci sovale, veri analisti grafik ekrani, icerik / ses mikrofon ve hoparlor, hukuk klasor dolabi, operasyon takvim panosu, kubikte oturan yonetici planlama panosu. Sahipsiz odada kosede saksi. Patron, Holding GM ve yonetici odalarinin kendi dekoru aynen durur.
- **Koridor:** sol omurgada her oda satirinin hizasinda sirayla sebil, saksi bitkisi, yazici. Asansorlu katta asansor kapisinin onu bos kalir.
### Testler
- Oda konumlari bilerek degistigi icin 10 kayitli goruntu yeni goruntulere bakilarak guncellendi (2 izometrik, 8 tepeden gorunum). `duzenle_ve_geri_al` ve `genis_binada_adlar_kisalmaz_tuval_kayar` yeni izgaraya uyarlandi (ikincisi tasmayi yatayda ya da dikeyde kabul eder).
### Dogrulanmayan
- Kart kosucusundaki sahip kimligi engeli ayri bir testle sinanmadi (derleniyor, mevcut testleri bozmuyor).
- Yeni esyalar ve etkinlik noktalari yalniz varsayilan kamera acisinda goruntuyle kontrol edildi; dondurulmus acilarda ortusmeye bakilmadi.
### Sinir
- Sozcuk bazli kural harf oyunlarini yakalamaz (`patr0n`, `p-a-t-r-o-n`).
- Ajan kimligini degistiren bir komut yok; var olan ihlal `kadro.json` elle duzenlenerek giderilir.
- Yan yana duran ajanlarin rozetleri birbirinin ya da arkadaki ajanin ustunu kapatabilir.
- Tepeden gorunum kipinde genis sosyal odanin ici eski esya yerlesimiyle (tezgah, buzdolabi, tek masa) cizilir; etkinlikler yalniz 2.5D kiptedir.

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
