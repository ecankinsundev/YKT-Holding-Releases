<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.7</code> (2026-12-03) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.7">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.7)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.7_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.7/YKT-Holding_1.10.7_x64-setup.exe) | `1a31d22943a504a61b14d44eecd5c17f7b6cf2b09d1edc43b0f1dd9adf0176b4` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.7_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.7/YKT-Holding_1.10.7_x64-portatif.zip) | `7240f67ceafe9563fc2b62ffdaa3f2a05a7ef384c36af296f13c873e1ecec831` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.7/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.7_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "1a31d22943a504a61b14d44eecd5c17f7b6cf2b09d1edc43b0f1dd9adf0176b4"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.7_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.7_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.7)

1.10.6'nin "Sinir" bolumunde kalan dort ortak depo davranisi ve uc kucuk kusur giderildi; 1.10.6'da dogrulanmayan "YKT ikinci birlestiren" yonu canli denendi. Tasarim ve kod Claude ile Antigravity (agy) arasinda gercek kaynak uzerinden capraz incelendi; agy'nin tasarim incelemesindeki duzeltmeler (push'ta tam commit, ilk kullanim, goreli worktree kaydi, kok eslesmesi) islendi. Yukseltmede yapilacak bir sey yok.
### Degisiklikler
- **Genel `git worktree prune` kalkti (`ykt/src/yalitim.rs` `kendi_kayitlarini_buda`; `calisan.rs`, `is_paketi.rs`):** sekiz cagri yerinde klasoru kaybolmus worktree kayitlarindan yalniz YKT'nin kendi klasorlerindekiler (`.ykt-wt/`, `.ykt-toplu-wt`, `.ykt-paket-wt/`) silinir. Kilitli kayda, `.kart-wt/` altindaki ve depo disindaki agaclarin kayitlarina dokunulmaz (baska bir aracin o an yerinde olmayan agaci kaydini kaybetmez). Goreli yazilmis kayit (`worktree.useRelativePaths`) da taninir.
- **Bayat `index.lock` sahibine bakilarak kaldirilir (`ykt/src/on_kontrol.rs` `git_kontrolu`, `Sonda::git_sureci_var`):** 10 dakikadan eski kilit yalniz makinede calisan hicbir `git` / `git-*` sureci yokken Geri Donusum'e alinir. Git calisiyorsa ya da surec listesi okunamadiysa kilide dokunulmaz; kart gecici engelle bekler ("git kilidi N dk'lik ama makinede calisan git sureci var").
- **Kosu sonu geri yukleme ustune yazdigi surumu saklar (`yalitim.rs` `Anlik::geri_yukle`):** korunan dosya (kod deposundaki `.claude/settings*.json` dahil) kosu oncesine dondurulurken o anki hali `~/.ykt/anlik/<ID>/once/<sira>.degisen-<zaman>` olarak kopyalanir, rapor satirina yolu yazilir. Geri yukleme kurali ayni (kapi gevsemedi); degisikligi denetimde gorunmeyen baska bir uygulama yaptiysa surumu kaybolmaz.
- **Otomatik push yalniz YKT'nin birlestirdigini gonderir (`ykt/src/calisan_push.rs`):** dal adi yerine birlestirme commit'inin kendisi gonderilir (`<commit>:refs/heads/main`); birlestirme ile push arasinda `main`e eklenen baska commit gitmez. `main`de YKT'nin birlestirmedigi, henuz `origin/main`de olmayan commit varsa push yapilmaz, Gunluk'e neden ve ilk commit yazilir; o commit'ler origin'e girince otomatik push kendiliginden surer. Kayit depo basina `<kok>/durum/push/<ozet>.json`. Iki uygulama ayni git kimligiyle commit attigi icin ayirt etmenin yolu YKT'nin kendi kaydidir.
- **Ayarlar > Depolama ozel kod yoluna bagli projeyi de tarar (`ykt-holding/src/depolama_ekran.rs` `depolar`):** proje klasoru `proje_baglanti::bagli_kod_klasoru` ile bulunur (kod koku tanimsiz olsa da); ayni klasorun farkli yazimi (`/` - `\`, buyuk/kucuk harf) tek sayilir.
- **Sure testi yuk altinda sapmaz (`ykt-holding/tests/akis_grafi.rs`):** `bes_yuz_kartta_kurulum_yerlesim_ve_cizim_50_ms_alti` ilk kareyi taze ekranla bes kez olcer, en kisa sureyi 50 ms esigiyle karsilastirir (esik ayni).
### Davranis degisikligi
- `main`e elle (kartsiz) commit atip push etmediyseniz, siradaki kart birlesmesinde otomatik push bekler ve Gunluk'e yazar; bir kez elle `git push` yeterlidir. Onceki surumler o commit'leri de gonderiyordu.
### Testler
- Yeni: `budama_yalniz_kendi_kayitlarini_siler`, `yabanci_commit_varken_push_yapilmaz_origine_girince_surer`, `git_sureci_adi_yalniz_git_ve_yardimcilari`; `git_kilidi_taze_gecici_bayat_onarilir` calisan git sureci vakasini, `ayar_dosyasinda_uygulama_alani_ihlal_degil_hooks_degisimi_ihlal` saklanan surumu, `depolar_ve_silme_yollari` ozel kod yolunu ve tekrarsizligi, `arguman_force_dal_silme_etiket_tasimaz_ve_porcelain` tam commit refspec'ini dogrular.
- **1.10.7 numarasiyla tam kosu:** lint 0 uyari (calisma alani, butun hedefler); `ykt-core` 432, `ykt-guard` 118, `ykt` 899 (763 birim + 136 butunlesme), `ykt-holding` 530 (324 + 206), `ykt-graph` 26, `ykt-voice` 31, `ykt-browser` 47 gecti, kalan yok; `test-paketle.js` 17 / 17. Kayitli arayuz goruntuleri (snapshot) guncellenmeden gecti. `akis_grafi` sure testi paralel kosuda gecti (ilk kare en kisa 17 ms).
- **Canli deneme, 3. tur (YKT Holding 1.10.6 + BYS Ofis, 2026-12-03 11:39-11:50, ayni depo, ayni dosya):** iki uygulamanin karti `README.md` sonuna satir ekledi. BYS once birlesti (`6eff0e1`, 11:43:22). YKT ikinci birlestiren olarak 11:43:46'da catismayi ana agaca dokunmadan on kontrolde yakaladi (`MERGE_HEAD` olusmadi, ana agac temiz, `main` degismedi), yalitim klasorunu kaldirip kartini guncel `main`den yeniden kosturdu ve 11:50'de temiz birlestirdi (`312e63c`); iki satir da dosyada. O saniyelerde BYS dongusu gunlugune hicbir sey yazmadi; BYS'nin denetim / olay kayitlarinda YKT izi yok, BYS kosu sirasinda acilan `ykt-kart/...` dalini ihlal saymadi. Ornekleyicide (11:38-11:55, 1287 ornek) ana agacta `MERGE_HEAD` ya da kilit dosyasi gorulmedi.
### Dogrulanmayan
- BYS Ofis'in Claude motoruyla kart kosusu yine yapilamadi: BYS'nin motor oncelik sirasi kartlari Antigravity'ye ceviriyor (tek kartlik zorlama yok) ve BYS'nin kullandigi ortak Claude evinde giris yoktu. BYS ayarlari degistirilmedi.
- 1.10.7'nin dort ortak depo degisikligi birim testle dogrulandi; iki uygulamayla canli denenmedi (3. tur 1.10.6 ile kostu). Ana agacta baska uygulamanin yarim birlestirmesi (`MERGE_HEAD`) varken YKT karti canli denenmedi (birim testi var).
### Sinir
- Otomatik push'un yabanci commit ayrimi YKT'nin kendi kaydina dayanir: defter ve `origin/main` izleme ref'i ikisi de yoksa (uzaga ilk gonderim) `main` oldugu gibi gider.
- Git kilidi icin "calisan git sureci" makine genelinde sorulur (kilidin hangi surece ait oldugu git'te yazmaz); ilgisiz bir depoda calisan git de bayat kilidin kaldirilmasini erteler, kart sonraki turda yeniden dener.
- Geri yukleme, kod deposundaki `.claude/settings*.json` `hooks` alanini kosu sirasinda baska bir uygulama degistirdiyse yine kosu oncesine dondurur (kart `engel` olur, degisen surum saklanir); elle geri almak gerekir.
- `ykt sirket kaldir`, kaldirilan sirketin kartlarina ait `durum/{kanit,kosu,dersler}`, `~/.ykt/anlik/<ID>` ve proje hafiza klasorunu yerinde birakir (deneme temizliginde elle `ykt cop` ile alindi).
- Kod kokunun disindaki depoda, o deponun ust klasorlerindeki talimat dosyalari (`CLAUDE.md`) `claudeMdExcludes` listesinde degildir (kullanici evi ve YKT koklerinin ustleri dislanir).

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
