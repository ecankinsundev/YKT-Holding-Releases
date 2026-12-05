<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.10</code> (2026-12-05) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.10">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.10)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.10_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.10/YKT-Holding_1.10.10_x64-setup.exe) | `24fcf82986ff24e5d0c6b18fc425e61c863e377467bfee1d357cd28a669eb5a3` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.10_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.10/YKT-Holding_1.10.10_x64-portatif.zip) | `50b4c8c437c825017e57367acd386741169ed350f6eb16e22203b84aec1441f2` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.10/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.10_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "24fcf82986ff24e5d0c6b18fc425e61c863e377467bfee1d357cd28a669eb5a3"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.10_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.10_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.10)

1.10.9'un "Sinir" bolumunde kalan uc kalem kapatildi; ikisi inceleme sirasinda gorunenden buyuk cikti. Kod Claude ile Antigravity (agy) arasinda gercek kaynak uzerinden uc turda capraz incelendi (`agy-28` DUZELT, `agy-29` DUZELT, `agy-30` ONAY; bulgularin hepsi islendi). Yukseltmede yapilacak bir sey yok.
### Degisiklikler
- **Kayip worktree kaydi yeni kosuyu durdurmaz (`ykt/src/yalitim.rs` `Yalitim::hazirla`, `ykt/src/calisan.rs` `kalinti_worktree`):** kartin `<kod>/.ykt-wt/<ID>` klasoru elle ya da baska bir aracla silinince kaydi `git worktree list`te `prunable` kalir ve git ayni yola yeni agac vermez (`missing but already registered worktree`). 1.10.9'da bu yalniz gorsel bir sinir diye yazilmisti; gercekte kartin yeni kosusu `worktree add`de duruyordu, kartin birlestirilmemis isini kendi dalindan surdurme de sessizce yeni dala dusuyordu. Artik iki yerde de `worktree add` oncesi YKT'nin kendi kayip kayitlari budanir (`kendi_kayitlarini_buda`: yalniz `.ykt-wt`, `.ykt-toplu-wt`, `.ykt-paket-wt` altindaki, kilitsiz, klasoru gercekten olmayan kayitlar; baska aracin kaydina dokunulmaz). Boylece uretimdeki butun `worktree add` cagrilarinin oncesinde budama var.
- **Geri yuklemeden sonra bos `.claude/` klasoru kalmaz (`ykt/src/yalitim.rs` `Anlik::al`, `Anlik::geri_yukle`):** anlik goruntu, alinirken kendisi de olmayan `.claude/` klasorlerini tutar. Kosu sirasinda olusmus `.claude/settings.json` / `settings.local.json` geri yuklemede kaldirilinca, kosu oncesi olmayan ve artik bos kalan klasor de kaldirilir (`remove_dir`: dolu klasore dokunmaz). Kosu oncesi var olan (bos da olsa) klasor ve icinde baska dosya olan klasor durur.
- **`ykt kalinti` `durum/` altindaki yetim kart dosyalarini da listeler (`ykt-core/src/kalinti.rs` `yetim_durum_yollari`, `ykt/src/kalinti.rs`):** karti `kartlar/` altinda bulunmayan kimliklerin `durum/{kanit,kosu,dersler,konsol,giris,artik,indirme,kapi,nagihan-kapi,devir}` altindaki girdileri ve `durum/durdur-<ID>.istek`. 1.10.9 notundaki "`durum/` esitlenen klasor" ifadesi yanlisti: `durum/` git ile esitlenmez (`.gitignore`). Bilerek disarida kalanlar:
  - `<kok>/devir`: esitlenir ve kapsamli makineye de gelir; karti bu makinede olmayan kimligin devir istegi baska makinenin olabilir.
  - `durum/ekler`: kart ekleriyle grup, kurulus ve ajan sohbetlerinin ekleri ayni adlandirmayla ayni klasorde durur ve `ada-aspar-2`, `proje-app-2` gibi sohbet kimlikleri kart kimligi bicimine uyar; addan tahmin yasayan sohbetin ekini gotururdu (`agy-28`).
  - `durum/artik/<ID>.json`: icinde hala surec yazan ya da okunamayan kayit (Sorunlar'daki "Kapat" o kayda bakar). Sureci kalmamis kayit listeye girer.
  - Kopya kokte (`--kok`) artik hata verilmez: ev klasorune bakilmaz, yalniz o kokun `durum/` dosyalari listelenir. Kapsamli makinede listeden sonra uyari satiri yazilir. "N girdi gonderildi" satiri gercekten gonderilenleri sayar.
- **Proje kisaltmasi degisince kart dosyalari yeni kimlige tasinir (`ykt-core/src/kalinti.rs` `durum_on_eki_tasi`, `ykt/src/proje.rs` `yeniden_adlandir_kapsamli`):** `ykt proje yeniden-adlandir --kisaltma` kart kimligini (`<S3>-<EK>-NNNN` -> `<S3>-<YK>-NNNN`) ve kart metnindeki kanit yollarini degistiriyor ama `durum/` altindaki dosyalari eski adla birakiyordu: karttaki kanit yollari bosa dusuyor, dosyalar da `ykt kalinti`de yetim gorunuyordu (`agy-28`). Artik kayitlar yazildiktan sonra `durum/` altindaki kart girdileri ve `durum/durdur-<ID>.istek` yeni kimlige tasinir; `durum/artik/<ID>.json` tasininca icindeki `kart` alani da guncellenir (`agy-29`). Hedef ad doluysa girdi yerinde kalir ve ozete not dusulur. `--kuru` yalniz sayiyi yazar.
### Davranis degisikligi
- `ykt kalinti` eskiden yalniz ev klasorundeki girdileri listelerdi; artik `durum/` altindaki yetim kart dosyalari da listede. `--evet` olmadan yine hicbir sey yapilmaz; ajan oturumunda `--evet` reddedilir.
- `ykt kalinti --kok <kopya>` eskiden hata verirdi; artik kopyanin `durum/` dosyalarini listeler.
- `ykt proje yeniden-adlandir --kisaltma` ozetine `durum       N kart dosyasi yeni kimlige tasindi` satiri eklendi.
### Testler
- Yeni: `ykt-core` `kalinti::yetim_durum_yollari_yalniz_karti_kalmayanlar` (sohbet ekleri, esitlenen `devir/`, acik artik kaydi, ASCII disi adlar), `kalinti::durum_on_eki_tasi_yalniz_o_on_ekin_kart_dosyalari` (hedefi dolu girdi, artik kaydi icerigi, elle degistirilmis kayit); `ykt` `yalitim::kayip_kayit_yeni_kosuyu_engellemez`, `yalitim::geri_yukleme_bos_kalan_claude_klasorunu_da_kaldirir`, `calisan::klasoru_elle_silinen_kartin_isi_dalindan_surer`, `proje::kisaltma_degisince_durum_dosyalari_yeni_kimlige_tasinir`.
- `cargo clippy --workspace --all-targets -- -D warnings` 0 uyari. `ykt-core` 446 (435 + 11), `ykt-guard` 118, `ykt` 904 (768 + 136), `ykt-holding` 532, `ykt-graph` 26, `ykt-voice` 31, `ykt-browser` 47; `test-paketle.js` 17 / 17. Kayitli arayuz goruntuleri (snapshot) guncellenmeden gecti.

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
