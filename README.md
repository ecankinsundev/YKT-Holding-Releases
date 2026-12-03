<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.6</code> (2026-12-03) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.6">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.6)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.6_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.6/YKT-Holding_1.10.6_x64-setup.exe) | `75fd9996f475f368b25fd5d2f3e858fe27d609aa5c96f9e10839f339b4f83722` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.6_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.6/YKT-Holding_1.10.6_x64-portatif.zip) | `d664557351fb74ad89506f1f6affa9897c1394250c2a77103c7122652a475981` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.6/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.6_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "75fd9996f475f368b25fd5d2f3e858fe27d609aa5c96f9e10839f339b4f83722"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.6_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.6_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.6)

1.10.5'te dogrulanmayan "iki uygulama ayni kod deposunda" denemesi yapildi (YKT Holding + BYS Ofis, ayni depo, ayni kart kimlikleri). Yalitim adlari (`.ykt-wt/`, `ykt-kart/...`) tuttu; deneme sirasinda ve kaynak taramasinda bulunan alti YKT kusuru giderildi. Degisiklikler Claude ile Antigravity (agy) arasinda gercek kaynak uzerinden capraz incelendi (`KARAR: ONAY`). Yukseltmede yapilacak bir sey yok.
### Degisiklikler
- **Ozel kod yolu her yerde taninir (`ykt-core/src/proje_baglanti.rs` `bagli_kod_klasoru`; `ykt/src/planla.rs`, `pm.rs`, `ykt-core/src/kopru.rs`):** proje, kod kokunun disindaki bir depoya bagliyken (`<proje>-baglanti.json` `kod_yolu`) planlayici `dokunulur` yolunu "proje vault klasoru disinda" diye reddediyor, PY ilk kod kartinda kod kokunde ayri klasor acmaya yoneliyor, kopru calisma klasorunu yanlis yere kuruyordu. Uc cagri yeri de artik once baglanti dosyasina, yoksa kod kokune bakar.
- **Sihirbaz ozel kod yolunu baglanti dosyasina yazar (`ykt/src/proje.rs` `uret`):** proje acilirken verilen `kod` varsayilan yerde degilse `kod_yolu` kaydedilir; ayni adli eski projeden kalmis baglanti dosyasi varsa yedeklenip uzerine yazilir (sihirbaz durmaz). Varsayilan yerdeki projede dosya yazilmaz.
- **Yerel kurulum uygulamayi temiz ortamla acar (`ykt-holding/paket/paketle.js` `yerelKur`):** `--kur` uygulamayi betigi calistiran oturumun ortamiyla yeniden baslatiyordu; o oturumun ortam adlari (baska uygulamalarin adlari ve oturum anahtarlari dahil) uygulamaya, oradan kart oturumlarina geciyordu. Uygulama artik `explorer.exe` uzerinden, kullanicinin oturum ortamiyla acilir.
- **Birlestirme baskasinin yarim birlestirmesine dokunmaz (`ykt/src/yalitim.rs` `birlestir`):** ana agacta bitmemis bir birlestirme (`MERGE_HEAD`) varken kart birlestirmesi hic baslamaz, kart bekler; hata sonrasi `merge --abort` yalniz `MERGE_HEAD` bu kartin dal ucuysa calisir.
- **Acilis kurtarmasi kayitsiz kalinti klasorde ana agaca commit atmaz (`ykt/src/calisan.rs` `yarim_kurtar`):** `.ykt-wt/<ID>` kendi git agaci degilse git ana depoya dusuyor, ana agactaki commit'siz is "yarim is" diye ana dala yazilabiliyordu. Klasore dokunulmaz, Gunluk'e not duser.
- **`.git/info/exclude` bastan yazilmaz (`yalitim.rs` `klasoru_yok_say`):** satir dosyanin sonuna eklenir; ayni anda satir ekleyen baska bir aracin satiri silinmez.
- **Eski yerlesimden devralma yalniz kart dalinda (`yalitim.rs` `onceki_klasoru_devral`):** klasorun dali bu kartin dali degilse (ayrik `HEAD` dahil) devralinmaz.
### Testler
- Yeni: `birlestir_baskasinin_yarim_birlestirmesine_dokunmaz`, `yok_say_baskasinin_satirlarini_korur`, `yarim_kurtar_kendi_agaci_olmayan_klasorde_ana_agaca_dokunmaz`, `ozel_kod_yolu_baglantiya_yazilir`; `onceki_yerlesimden_yalniz_kendi_isi_devralinir` ayrik `HEAD` vakasini da dogrular.
- **1.10.6 numarasiyla tam kosu:** lint 0 uyari (calisma alani, butun hedefler); `ykt-core` 432, `ykt-guard` 118, `ykt` 895, `ykt-holding` 530, `ykt-graph` 26, `ykt-voice` 31, `ykt-browser` 47 gecti, kalan yok; `test-paketle.js` 17 / 17. Kayitli arayuz goruntuleri (snapshot) guncellenmeden gecti. Kosu iki kez yarida kaldi (sistemin sanal bellegi tukendi; YKT disi bir surec), kalan hedefler bellek acilinca tek tek kosuldu. `akis_grafi` icindeki `bes_yuz_kartta_kurulum_yerlesim_ve_cizim_50_ms_alti` sure olcumu yuk altinda esigi asiyor (52-69 ms), tek is parcacigiyla geciyor; bu surumle ilgisi yok.
- **Ayni depo denemesi (YKT Holding 1.10.5 + BYS Ofis, 2026-12-02 23:33 - 2026-12-03 00:09, BYS'nin `BirlikteDeneme` deposu, iki tarafta ayni kimlikler `BIR-BRL-NNNN`):** ayri dosyalarla YKT dort, BYS bir kart kosturdu (YKT: Claude ve Antigravity; BYS: Antigravity). YKT `BIR-BRL-0003` ile BYS `BIR-BRL-0002` ayni anda kostu (23:54-23:58); iki kapi (`ykt-guard denetle`, BYS'nin kapisi) ayni saniyelerde kendi klasorunde calisti. YKT `main`i once ilerletti, BYS geride kalmis tabanindan onun ustune temiz birlestirdi. Her uygulama yalniz kendi klasorunde (`.ykt-wt/<ID>` karsisinda `.kart-wt/<ID>`) ve kendi dalinda (`ykt-kart/...` karsisinda `kart/...`) calisti; karsi tarafin dali, klasoru, `info/exclude` satirlari, denetim / olay gunlukleri ve ortak ayar dosyalari degismedi (ozetler ayni). BYS, kosu sirasinda acilan `ykt-kart/...` dalini ihlal saymadi; kimlik cakismasi sorun cikarmadi. Depoya yazan surecler 0.4 sn aralikli ornekleyiciyle izlendi: yalniz her uygulamanin kendi surec agaci.
- **Ayni dosyada cakisma (2026-12-03 08:34-08:40):** iki uygulamanin karti ayni anda `README.md` sonuna satir ekledi. YKT once birlesti; BYS kendi birlestirmesinde cakismayi saptadi, ana agaci temiz birakti (izlemede `MERGE_HEAD` ya da commit'siz degisiklik gorulmedi), kartini guncel `main`den yeniden kosturup temiz birlestirdi. Uc satir da dosyada; YKT dallari ve `info/exclude` satirlari yerinde.
### Dogrulanmayan
- **Ters yon:** YKT'nin ikinci birlestiren oldugu canli cakisma ve ana agacta baska uygulamanin yarim birlestirmesi (`MERGE_HEAD`) varken YKT karti canli denenmedi; ikisi de birim testle dogrulandi (`birlestir_baskasinin_yarim_birlestirmesine_dokunmaz`).
- BYS Ofis'in Claude motoruyla kart kosusu (BYS dongusu kartlari Antigravity'ye yonlendirdi).
### Sinir
- Ayni depoda genel `git worktree prune` baska aracin kayip klasorlu worktree kaydini da budar; 10 dakikadan eski `index.lock` on kontrolde kaldirilir (sahibine bakilmaz).
- Kosu sonu geri yukleme, kod deposundaki `.claude/settings*.json` kosu sirasinda baska bir uygulama tarafindan degistirildiyse onu da kosu oncesine dondurur.
- Otomatik push acik ve `origin` tanimliysa `main`deki butun commit'ler (ayni depodaki baska uygulamaninkiler dahil) gonderilir.
- Kod kokunun disindaki depoda, o deponun ust klasorlerindeki talimat dosyalari (`CLAUDE.md`) `claudeMdExcludes` listesinde degildir (kullanici evi ve YKT koklerinin ustleri dislanir).
- Ayarlar > Depolama, ozel kod yoluna bagli projenin `.ykt-wt` / `.ykt-hedef` boyutunu gostermez (`depolama_ekran.rs`).

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
