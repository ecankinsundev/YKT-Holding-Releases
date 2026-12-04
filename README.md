<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.8</code> (2026-12-04) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.8">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.8)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.8_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.8/YKT-Holding_1.10.8_x64-setup.exe) | `939258b8b707ffd9ff8cad18ff6c42cd2086907484fd01612d8cd8feba106c42` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.8_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.8/YKT-Holding_1.10.8_x64-portatif.zip) | `f63a09aa3d0d9613f4fb9baf4764f7a9876afbe710ed36e036bc079136b31949` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.8/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.8_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "939258b8b707ffd9ff8cad18ff6c42cd2086907484fd01612d8cd8feba106c42"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.8_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.8_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.8)

1.10.7'nin "Sinir" bolumundeki `ykt sirket kaldir` eksigi kapatildi: sirket ya da proje kaldirilinca kartlarin `durum/` altindaki dosyalari, anlik goruntuleri ve Claude oturum klasorleri de Geri Donusum'e gider (ayni kimlikle yeniden acilan kart eski kanit / kosu dosyalarini gormez). 1.10.7'nin dort ortak depo degisikligi YKT Holding ve BYS Ofis ile ayni depoda canli denendi (4. tur). Kod Claude ile Antigravity (agy) arasinda gercek kaynak uzerinden capraz incelendi (kalinti: `agy-17` DUZELT islendi, `agy-21` ONAY; git kilidi beklemesi: `agy-22` DUZELT islendi, `agy-23` ONAY). Yukseltmede yapilacak bir sey yok.
### Degisiklikler
- **Kalinti listesi (`ykt-core/src/kalinti.rs`, yeni):** adi kart, proje ya da sirket kimliginden turetilen girdileri listeler (silmez; cagiran Geri Donusum'e gonderir). Kart: `durum/{kanit,kosu,dersler,konsol,giris,artik,indirme,kapi,nagihan-kapi,devir}` ve `<kok>/devir` altinda `<ID>`, `<ID>-...`, `<ID>....`; `durum/durdur-<ID>.istek`; `durum/ekler/<damga>-<id>-<n>.<uzanti>`; `~/.ykt/anlik/<ID>`; `~/.ykt/claude-ev/projects/*--ykt-wt-<ID>[-<alt>]`. Proje: `durum/ikiz/<P>.json`, `durum/sohbet/proje-<P>.jsonl` ve gelen kutusu. Sirket: `durum/rapor/<s>-<tarih>.md`, `durum/toplanti/<s>-<tarih>.md`, `durum/sohbet/sirket-<s>.jsonl` ve gelen kutusu. Kimlik bicimine uymayan ad, baska klasorde de yasayan kimlik ve baska sirkette de bulunan proje adi listeye girmez; yol karsilastirmasi Windows'ta buyuk / kucuk harfe duyarsizdir.
- **`ykt sirket kaldir` ve Organizasyon > Sirketi kaldir (`ykt-core/src/sirket.rs` `kaldirilacaklar`, `kaldir`):** liste artik kart, proje ve sirket kalintilarini da icerir; `--evet` oncesi ekrana yazilir. Ilk klasor (`sirketler/<s>`) gitmezse hicbir sey degismez; sonraki girdilerden gitmeyen olursa sirket yine kaldirilir ve kalan yollar hata olarak soylenir. Ozet satiri giden girdi sayisini verir.
- **Proje kaldirma ve dogrudan silme (`ykt-core/src/proje_yasam.rs` `kaldir`, `sil_dogrudan`):** kart klasoru gitmeden once kimlikler toplanir, kart ve proje kalintilari da gonderilir; `kaldir` baglanti / politika dosyalarini da goturur (`sil_dogrudan` zaten goturuyordu).
- **Ev klasoru yalniz gercek kokte (`kalinti::evi_kok_icin`, `ykt/src/sihirbaz.rs` `YerSecenek::ykt_evi`, `ykt-holding`):** `~/.ykt` altindaki girdiler yalniz islem makine ayarindaki veri kokunde yapiliyorsa listelenir; `--kok` ile verilen kopya kokte gercek eve dokunulmaz.
- **Git kilidi beklemesi karti bir saat bekletmez (`ykt/src/on_kontrol.rs` `Rapor::kisa_bekleme`, `KILIT_UZUN_DK`; `calisan.rs` `GIT_KILIT_ERTELE_DK`):** 4. tur denemesinde bulundu: kod deposunda `index.lock` varken (taze, ya da eski ama makinede git calisiyor) kart `engel: GECICI` oluyor ve 60 dakika yeniden denenmiyordu; ayni depoyu kullanan baska bir uygulamanin birkac saniyelik git islemi icin de. Artik kart `bekliyor` kalir (engel ve Gunluk satiri yazilmaz), dongu 1 dakika sonra yeniden dener; neden `ykt durum` kaydinda gorunur. Kilit 60 dakikayi gecip hala sahipli gorunuyorsa eskisi gibi `engel: GECICI` olur. Yasi okunamayan kilit kisa bekleme sayilmaz (gorunur engel). Bekleme karta yazilmadigi icin dongude "kesin" tutulur: yeniden kosu isareti ya da kart dosyasinin degismesi onu kaldirmaz (`Deneme::kesin`), bos tur uykusu kalan sureyi asmaz. Kilide dokunma kurali ayni (yalniz 10 dakikadan eski ve hicbir git sureci yokken kaldirilir).
### Davranis degisikligi
- `--vault-grubu` (ve arayuzdeki esdegeri) artik sirketin kendi projelerinin grup klasoru disindaki hafiza klasorunu da (`20 Projeler/<Proje>`) goturur; ayni adla baska sirkette de bulunan proje ve `genel` korunur.
- Kod deposunda git kilidi bekleyen kart artik `engel` gorunmez; `bekliyor` kalir ve dakikada bir yeniden denenir.
- Bilerek disarida: kod deposu (`.ykt-wt/<ID>`, `ykt-kart/<ID>-...` dallari), ortak dosyalarin icindeki anahtarlar, ajan adiyla yazilan sohbet dosyalari, denetim / olay gunlukleri, `.ykt-yedek`, `durum/push` defteri.
### Testler
- Yeni: `kalinti` (`kimlik_bicimi`, `kimlikler_klasorden_baska_yerde_yasayan_haric`, `kimlikler_klasor_yazimi_farkli_olsa_da_bulunur`, `ev_yalniz_ayni_kok_icin`, `kart_yollari_yalniz_kimlikle_adlananlar`, `proje_ve_sirket_yollari_tam_adla`), `sirket` (`kaldir_kartlarin_disarida_kalan_dosyalarini_da_goturur`, `kaldir_kalinti_gitmezse_kalani_soyler`), `proje_yasam` (`kaldir_ve_sil_kart_kalintilarini_da_goturur`). `git_kilidi_taze_gecici_bayat_onarilir` kisa beklemeyi, 60 dakika sinirini, yasi okunamayan kilidi ve karma engeli; `p2_madde1_yeniden_kos_alani_ayni_surecte_karti_yeniden_aldirir` kesin beklemeyi dogrular.
- **1.10.8 numarasiyla kosu:** lint 0 uyari (calisma alani, butun hedefler); `ykt-core` 441, `ykt-guard` 118, `ykt` 899 (763 birim + 136 butunlesme), `ykt-holding` 530 (324 + 206), `ykt-graph` 26, `ykt-voice` 31, `ykt-browser` 47 gecti, kalan yok; `test-paketle.js` 17 / 17. Kayitli arayuz goruntuleri (snapshot) guncellenmeden gecti.
- **Canli deneme, 4. tur (YKT Holding 1.10.7 + BYS Ofis, 2026-12-04 10:55-11:37, ayni depo, yerel `origin`):**
  - Worktree kaydi: depoda klasoru silinmis uc kayit vardi (YKT'nin `.ykt-wt/ESK-KYT-0001`, yabanci `.baska-wt/X-1`, depo disi bir agac). Dort YKT kosusu ve bir BYS kosusu boyunca iki yabanci kayit yerinde kaldi; YKT'nin kayip kaydi budama cagrisi olan ilk yolda (kayitsiz yalitim klasoru temizligi) silindi. Duz kosuda (klasor sorunsuz kaldirilirken) budama cagrilmadigi icin kayit o ana kadar durdu; zararsiz.
  - Git kilidi: 15 dakikalik `index.lock` ve calisan bir git sureci varken kart baslamadi (`ENGEL GECICI (git): ... calisan git sureci var`), kilide dokunulmadi. Git sureci kapaninca siradaki kart kilidi Geri Donusum'e alip (`onarim: bayat git kilidi (35 dk)`) kostu ve birlesti.
  - Otomatik push: ilk YKT birlesmesi origin'e gitti (`113a4f3..b951f6b`). BYS karti birlesip push etmeyince (`ec1627e`) sonraki YKT birlesmesinde push atlandi ("main'de YKT'nin birlestirmedigi 1 commit var (ilki: ec1627e ...)"); elle `git push` sonrasi siradaki birlesmede kendiliginden surdu (`ea9014b..0e0b3bd`).
  - Geri yukleme: kart kosarken depodaki `.claude/settings.json` disaridan yazildi (`hooks`); kosu sonunda dosya kosu oncesine donduruldu (yoktu: Geri Donusum), degisen surum `~/.ykt/anlik/BIR-BRL-0004/once/5.degisen-20261204T083705Z` olarak saklandi ve yolu Gunluk'e yazildi; kart `engel: KART_SINIRI` oldu (kural ayni).
  - BYS tarafi (`agy-19`): BYS karti `README.md` satirini ekleyip birlesti, push etmedi; BYS kayitlarinda YKT izi yok.
- **Canli, kurulu 1.10.8 ile (2026-12-04 13:54-14:00, ayni deneme deposu):**
  - Git kilidi beklemesi: depoya taze `index.lock` konuldu; kart `bekliyor` kaldi (engel ve Gunluk satiri yok), bekleme kaydinda "git kilidi bekleniyor ... 1 dk sonra yeniden denenir" gorundu, dongu 63 saniye arayla iki kez denedi. Kilit kaldirildiktan 25 saniye sonra kart alindi, kostu, birlesti ve origin'e gitti (`0e0b3bd..c616463`).
  - Sirket kaldirma: bes kart kosmus deneme sirketi `ykt sirket arsivle` + `ykt sirket kaldir birlikte-deneme --vault-grubu --evet` ile kaldirildi (liste 34 girdi). Oncesinde veri koku ve `~/.ykt` altinda adi sirket, proje ya da kart kimligini tasiyan 43 girdi vardi (alt girdiler dahil); sonrasinda 0. `kampus.json` / `ykt.json` icinde sirket izi yok, saglik 100 / 100. Kod deposundaki izler (kart dallari, `.ykt-wt/`, `info/exclude` satiri) ve `durum/push` defteri bilerek disarida oldugu icin elle alindi.
### Dogrulanmayan
- BYS Ofis'in Claude motoruyla kart kosusu yine yapilmadi (BYS motor onceligi ve ortak Claude evi girisi Patron karari).
- Git kilidi beklemesinin 60 dakika siniri (eski ve sahipli kilit), yasi okunamayan kilit ve yeniden kosu isaretli kartta kesin bekleme canli denenmedi (birim testleri var).
- Ana agacta baska uygulamanin yarim birlestirmesi (`MERGE_HEAD`) varken YKT karti canli denenmedi (birim testi var).
- Arayuzdeki uc kaldirma yolu (Organizasyon > Sirketi kaldir, arsivlenmis projeyi kaldir, dogrudan sil) elle tiklanarak denenmedi; birim testleri ve ayni cekirdek islevi kullanan komut satiri denemesi var.
### Sinir
- Git kilidi disindaki on kontrol engelleri (motor, kapi, yol, arac, 60 dakikayi gecmis sahipli kilit) karti yine 60 dakika bekletir: kart `engel` olur, calisan dongu ayni karti 60 dakika yeniden almaz.
- Kayip YKT worktree kaydi yalniz budama cagrisi olan yollarda silinir; sorunsuz kosularda bir sonraki kalinti temizligine kadar `git worktree list`te `prunable` gorunur.
- Geri yuklemede kosu oncesi olmayan `.claude/settings.json` kaldirilinca bos `.claude/` klasoru depoda kalir.
- `sirket::kaldir`, `ykt.json` icindeki `vaultlar.<ad>.sirket` ve makine kapsamli `sirketler[]` kayitlarini ve eski (sirketi coktan kaldirilmis) kartlarin kalintilarini temizlemez.

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
