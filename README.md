<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.9</code> (2026-12-05) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.9">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.9)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.9_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.9/YKT-Holding_1.10.9_x64-setup.exe) | `35da248725641b591e5931af2b7c791ad5ef48930d9330268f195b2b2efebcc1` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.9_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.9/YKT-Holding_1.10.9_x64-portatif.zip) | `854692af212dce21788c9517831c1edeed19832eccea586eac0cfacbb9d37156` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.9/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.9_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "35da248725641b591e5931af2b7c791ad5ef48930d9330268f195b2b2efebcc1"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.9_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.9_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.9)

1.10.8'in "Sinir" ve "Dogrulanmayan" bolumlerindeki kalemler ele alindi: eski kaldirmalardan kalan anlik goruntu ve oturum klasorleri icin komut eklendi, sirket kaldirma bu makinenin kapsam listesini de duzeltir, arayuzdeki uc kaldirma yolu gercek tiklamayla test edildi. Git kilidi disindaki on kontrol engellerinin beklemesi incelendi ve bilerek degistirilmedi (gerekce "Sinir"da). Kod Claude ile Antigravity (agy) arasinda gercek kaynak uzerinden capraz incelendi (`agy-27` ONAY; onerdigi sikilastirmalar islendi). Dort turdur yapilamayan "BYS Ofis'in Claude motoruyla kart kosusu" da denendi (5. tur): iki uygulama ayni depoda, ikisi de Claude motoruyla, her biri kendi Claude evinde kostu. Yukseltmede yapilacak bir sey yok; eski kalintilari olan `ykt kalinti` ile gorebilir.
### Degisiklikler
- **`ykt kalinti [--evet]` (yeni; `ykt/src/kalinti.rs`, `ykt-core/src/kalinti.rs` `yetim_ev_yollari`):** bu makinedeki `kartlar/` altinda karti bulunmayan kimliklerin `~/.ykt/anlik/<ID>` anlik goruntulerini ve `~/.ykt/claude-ev/projects/<...>--ykt-wt-<ID>[-<alt>]` oturum klasorlerini listeler; `--evet` ile Geri Donusum Kutusu'na gonderir. 1.10.8 oncesinde kaldirilan sirket / projelerden kalanlar icindir (1.10.8'den beri kaldirma bunlari kendisi goturur). Kimlik, dosya adi ya da on bilgi `id` olarak (esitleme kopyasi `.cakisma-` dahil) `kartlar/` altinda herhangi bir yerde geciyorsa girdi yasayan karta aittir, listeye girmez. `kartlar/` yoksa ya da bir klasoru / kart dosyasi okunamiyorsa komut liste vermeden durur (eksik okunan kok butun girdileri yetim gosterirdi). Yalniz makine ayarindaki veri kokunde calisir (`--kok` ile verilen kopya kokte hata); `durum/` altina bakmaz (esitlenen klasor: bu makinede karti olmayan kimligin dosyasi baska makinenin olabilir). `--evet` ajan oturumunda (`YKT_ROL` / `YKT_AJAN` / `YKT_KART` dolu) reddedilir; liste serbesttir.
- **Sirket kaldirma makine kapsamini da duzeltir (`ykt-core/src/kapsam.rs` `kapsamdan_cikar`, `sirket.rs` `kaldir`):** kaldirilan sirket bu makinenin kapsam listesinde (`~/.ykt/ykt.json` `sirketler`) ise listeden cikar, ozet satirina "makine kapsamindan cikarildi" eklenir. Listedeki tek sirketse liste DEGISMEZ ve ozet bunu soyler: bos liste "hepsi" demektir, tek sirketlik makine butun sirketleri gormeye baslardi. Yalniz islem makine ayarindaki veri kokunde yapiliyorsa uygulanir; diger alanlar ve sira korunur.
- **Bos tur satiri gercek uykuyu yazar (`ykt/src/calisan.rs`):** "kart yok; N sn bekleniyor" satiri ayardaki degeri degil, o turda gercekten uyunan sureyi (butce ya da git kilidi beklemesiyle kisalmis olabilir) gosterir.
### Davranis degisikligi
- `ykt sirket kaldir` ve Organizasyon > Sirketi kaldir, sirket bu makinenin kapsam listesindeyse listeyi de gunceller (tek sirket haric).
### Testler
- Yeni: `kalinti` (`yetim_ev_yollari_yalniz_karti_kalmayanlar`), `kapsam` (`kapsamdan_cikar_tek_sirketi_birakir`), `sirket` (`kaldir_makine_kapsamindan_da_cikarir`), `ykt` (`ajan_oturumu_uc_degiskenden_biriyle`).
- **Arayuz kaldirma yollari gercek tiklamayla (kittest, basili onay, sahte Geri Donusum):** `tests/organizasyon.rs` `arsivle_geri_al_kaldir` (Organizasyon > Kaldir: kartlarin kanit, kosu, sohbet dosyalari ve anlik goruntusu de gider, baska sirketinkiler kalir, makine kapsami guncellenir), `tests/proje_kaldir.rs` (yeni) `arsivlenmis_proje_kaldir_dugmesi_kalintilari_da_goturur` ve `proje_sil_dugmesi_kalintilari_da_goturur` (proje adi yazilmadan silme dugmesi pasif; kart klasoru, kanit, kosu, ders, proje sohbeti, anlik goruntu ve oturum klasoru gider, baska projeninkiler kalir).
- **1.10.9 numarasiyla kosu:** lint 0 uyari (calisma alani, butun hedefler); `ykt-core` 444, `ykt-guard` 118, `ykt` 900 (764 birim + 136 butunlesme), `ykt-holding` 532 (324 + 208), `ykt-graph` 26, `ykt-voice` 31, `ykt-browser` 47 gecti, kalan yok; `test-paketle.js` 17 / 17. Kayitli arayuz goruntuleri (snapshot) guncellenmeden gecti.
- **Canli, kurulu 1.10.9 ile (2026-12-05):**
  - `ykt kalinti`: canli veride 6 girdi listeledi (dort `YMU-HZU-*` anlik goruntusu ve iki oturum klasoru; kartlari 1.10.8 oncesinde kaldirilmis bir projenin). `YKT_ROL` dolu oturumda `--evet` reddedildi (hicbir sey gitmedi), kopya kokte hata verdi. `--evet` ile 6 girdi Geri Donusum'e gitti; ikinci calistirmada "yok".
  - Sirket kaldirma ve makine kapsami: iki kart kosmus deneme sirketi `ykt sirket arsivle` + `ykt sirket kaldir birlikte-deneme --vault-grubu --evet` ile kaldirildi (17 girdi). Deneme icin makine kapsam listesi gecici olarak butun sirketlerle dolduruldu; kaldirma listeden yalniz deneme sirketini cikardi ("makine kapsamindan cikarildi"), ardindan ev dosyasi eski haline donduruldu (ozet ayni). Veri koku ve `~/.ykt` altinda adi sirket, proje ya da kart kimligini tasiyan 23 girdi vardi; sonrasinda 0. Saglik 100 / 100.
- **Canli deneme, 5. tur (YKT Holding 1.10.9 + BYS Ofis, 2026-12-05 14:33-14:37, ayni depo, yerel `origin`): BYS karti Claude motoruyla.**
  - BYS karti kart duzeyinde motor secimiyle (`motor: claude`; BYS'nin genel motor onceligine dokunulmadi) `claude/opus` ile kostu (14:34:44-14:35:33), ortak Claude evinde (`~/.claude`) oturum acti, `README.md` satirini ekleyip birlesti (`92661ca`), push etmedi.
  - YKT'nin iki karti ayni depoda Claude motoruyla, YKT'nin kendi Claude evinde (`~/.ykt/claude-ev`) kostu. Ilki BYS karti baslarken birlesti (`6f6b2a5`, origin'e gitti). Ikincisi BYS karti kosarken basladi (14:35:30), BYS birlesmesinin ustune temiz birlesti (`3a70a54`); otomatik push, BYS'nin push edilmemis commit'i yuzunden atlandi ve Gunluk'e yazildi (1.10.7 kurali).
  - Yalitim: ortak evde yalniz BYS'nin oturum klasoru olustu (`...--kart-wt-BIR-BRL-0001`), adi `ykt` gecen yeni klasor yok; YKT evinde yalniz YKT'nin iki oturum klasoru olustu. YKT oturum, olay ve denetim kayitlarinda BYS kancasi (`ajans-kapi`) izi 0; BYS kayitlarinda `ykt-guard` ve YKT izi 0 (`agy-25`). Ortak evin ve BYS'nin ayar dosyalarinin ozetleri degismedi. Depoda (ana agac, `.kart-wt/`, `.ykt-wt/`) kosu sirasinda ve sonrasinda `.claude/` dosyasi olusmadi.
### Dogrulanmayan
- Arayuzdeki kaldirma dugmeleri kurulu uygulamada elle tiklanmadi; ayni arayuz kodu test duzeneginde gercek tiklama ve basili onayla kosturuldu.
- `kapsamdan_cikar`in "listedeki tek sirket" vakasi canli denenmedi (birim testi var).
- 1.10.8'den kalan: git kilidi beklemesinin 60 dakika siniri, yasi okunamayan kilit ve ana agacta baska uygulamanin yarim birlestirmesi (`MERGE_HEAD`) canli denenmedi (birim testleri var).
### Sinir
- Git kilidi disindaki on kontrol engelleri (motor, kapi, yol, arac, izin, kota, yalitimsiz kartta commit'lenmemis dosya, yasi okunamayan ya da 60 dakikayi gecmis sahipli kilit) bilerek degismedi. 60 dakika calisan dongusunden degil, butun `engel: GECICI` kartlarin ortak kuralindan gelir (`durum_makinesi::azami_bekleme`); bu engeller birinin mudahalesini ister ve kart devam ettirilince (kart dosyasi degisir, durum `bekliyor`) dongu ayni surecte hemen alir. Sessiz kisa beklemeye cevirmek engeli gorunmez yapar, aralikli yeniden deneme Gunluk'u doldururdu. Kota engeli butce acilinca kendiliginden kalkar.
- `sirket::kaldir`, `ykt.json` icindeki `vaultlar.<ad>.sirket` baglantisina bilerek dokunmaz: vault kaydi ve notlar kullanicinindir; baglanti yalniz ayni kimlikle yeni sirket acilirsa anlam tasir ve o durumda ayni vault'ta surmek beklenen davranistir.
- `ykt kalinti` yalniz ev klasorune bakar; `durum/` altindaki eski kart dosyalari (esitlenen klasor) kapsam disidir. Kapsamli makinede, kapsamdan cikarilmis bir sirketin bu makinede eskiden kosmus kartlarinin yerel anlik goruntuleri de listede gorunur (makineye yereldir, baska makineyi etkilemez).

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
