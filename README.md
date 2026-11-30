<p align="center">
  <img src="assets/ykt-holding-logo.png" alt="YKT Holding — YKTera" width="128" height="128" />
</p>

<h1 align="center">YKT Holding</h1>

<p align="center">
  <strong>YKTera</strong> tarafından geliştirilen çok-motorlu yapay zeka organizasyon ve ajan yönetim platformu.<br/>
  Yerli masaüstü uygulamasından şirketlerinizi, projelerinizi, otonom ajanlarınızı, kalıcı hafızanızı ve gömülü tarayıcınızı yönetin.
</p>

<p align="center">
  <strong>Güncel Sürüm:</strong> <code>v1.10.2</code> (2026-11-30) &nbsp;·&nbsp;
  <a href="https://github.com/ecankinsundev/YKT-Holding-Releases/releases/tag/v1.10.2">Sürüm Sayfası</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Tüm Sürüm Notları</a>
</p>

---

## İndirme (v1.10.2)

| Platform | Paket Türü | İndirme Bağlantısı | SHA-256 |
|---|---|---|---|
| **Windows x64** | Kurulum Sihirbazı (Önerilen) | [`YKT-Holding_1.10.2_x64-setup.exe`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.2/YKT-Holding_1.10.2_x64-setup.exe) | `dc308459e5f5f3418cf739a648a59bfe6930eb9a78d2b470385b0b4e64994c43` |
| **Windows x64** | Portatif Arşiv (Kurulumsuz) | [`YKT-Holding_1.10.2_x64-portatif.zip`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.2/YKT-Holding_1.10.2_x64-portatif.zip) | `07e2ec221499473d5234a3c13057710a3fcd9b93ced28f3abced82e5edca8f2c` |
| **Güncelleme Manifestosu** | Sürüm Kaydı | [`latest.json`](https://github.com/ecankinsundev/YKT-Holding-Releases/releases/download/v1.10.2/latest.json) | — |

> **Bütünlük Doğrulama (PowerShell):**
> ```powershell
> (Get-FileHash .\YKT-Holding_1.10.2_x64-setup.exe -Algorithm SHA256).Hash.ToLower() -eq "dc308459e5f5f3418cf739a648a59bfe6930eb9a78d2b470385b0b4e64994c43"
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
1. Yukarıdaki tablodan **`YKT-Holding_1.10.2_x64-setup.exe`** dosyasını indirin ve çalıştırın (yönetici izni gerektirmez).
2. Uygulama `%LOCALAPPDATA%\YKT Holding` klasörüne kurulur, kullanıcı `PATH` ortam değişkenine `ykt` komutunu ekler ve Başlat Menüsü / Masaüstü kısayollarını oluşturur.
3. **YKT Holding** uygulamasını açın; ilk açılış sihirbazı çalışma klasörünüzü, şirket/ekip yapınızı ve `ykt-guard` güvenlik kapılarını otomatik yapılandırır.

### Seçenek 2 — Portatif ZIP (Kurulumsuz)
1. **`YKT-Holding_1.10.2_x64-portatif.zip`** arşivini dilediğiniz klasöre çıkartın.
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

## Mevcut Sürümde Neler Var? (v1.10.2)

2.5D kat kesitinde odalarin ic duzeni "gercek oda" duzenine alindi ve Patron bostayken lobiye inmek yerine kendi odasinda oyalanir. Yalniz arayuz (`ykt-holding`) degisti; kart, kapi, kurulum ve veri bicimi ayni. Yukseltmede yapilacak bir sey yok.
### Degisiklikler
- **Masali odalarda oturma yonu (`kampus/iso_hareket.rs` `masa_merkezi`, `kampus/izometrik.rs` `masa_acisi`):** oturan artik masanin arka yaninda, sirti arka duvara donuk oturur ve odanin onune (kapiya) bakar; masa oda derinliginin %56'sindadir. Patron odasi, Holding GM ve yonetici odalari, proje/kubik ve testci odalari ayni duzendedir. Masasiz odalar (lobi, kahve/dinlenme, toplanti) degismedi. Hareket ve cizim masa yerini ayni fonksiyondan alir.
- **Konuk koltuklari masanin onunde:** Patron odasinda iki konuk koltugu Patron'un arkasindan masanin karsi yanina alindi (sirtliklari odanin onune donuk); odul konsolu ve kose bitkileri arka duvarda, Patron'un arkasinda kalir. Yonetici odalarindaki misafir koltugu, cam sehpa ve masa lambasi yeni masa yerine gore dizilir. Patron onayi bekleyen en cok 3 ajan masanin onunde durur.
- **Lidere danisan masanin onunde durur (`DANIS_MASA_OFSETLERI`, `danis_masa_noktasi`):** `onay-bekliyor` kartiyla lidere soru sormaya gelen ajan liderin koltugunun arkasinda degil, masasinin onunde durur. Masasi olmayan (yedek konumdaki) lider icin onceki ofsetler aynen kullanilir.
- **Bosta Patron kendi odasinda (`RolNiyet::Ugras`, `patron_ugrasi`):** kimse karar beklemiyorken Patron (`rol: insan`) lobiye ya da kahve alanina gitmez; kendi masasinin oldugu odada sirayla oyalanir: baliklari besler, masasinda oturur, on camdan kampusu izler, baliklari besler, odullere bakar, telefonla konusur. Ugras 45 saniyede bir degisir (`UGRAS_DILIM_SN`); rozetinde ugrasin adi yazar. Karar bekleyen ajan varken, calisirken ya da cevap beklerken masasinda kalir (onceki davranis). Patron'un bu katta masasi yoksa onceki gibi sosyal odaya gider.
- **Akvaryum (`akvaryum_ciz`, `patron_akvaryum_alani`):** Patron odasinin sol duvarina sehpa ustunde kucuk bir cam akvaryum eklendi (kum, su bitkileri, uc balik). Duragan cizilir.
- **Oturan figur masanin arkasinda dogru ortulur (`masa_ciz` `Oturan`):** koltuk masanin arkasinda kaliyorsa masasinda oturan ajanin figuru koltukla masa arasinda cizilir; masa govdeyi orter, bas ve omuz gorunur. Onceden figur her zaman en ustte cizildigi icin kamera 180 derece cevrildiginde masanin ustune binmis gorunuyordu; bu da duzeldi. Yuruyen ve ayakta duran figurler onceki gibi en ustte cizilir.
- **Bosta 0 FPS korunur:** kampus ugras degisimi icin yeniden cizim istemez (`izometrik_cizim_araligi` ayni). Dilim, uygulamanin baska bir nedenle cizdigi ilk karede ilerler; Patron o an yeni yerine yurur ve varinca yine durur.
- **Testler:** `hedefleri_hesapla` yeni `dilim` parametresi alir. Iki kayitli goruntu (`izometrik_ic_kat_kesiti.png`, `izometrik_hizli_kart.png`) yeni oda duzeniyle guncellendi.
### Dogrulanmayan
- Ugras noktalari yalniz varsayilan kamera acisinda ve 180 derece cevrilmis kamerada goruntuyle kontrol edildi; 90 ve 270 derecede figurun mobilyayla ortusmesine bakilmadi.
- Kurulu uygulamada gozle bakilmadi; dogrulama test goruntuleri ve testlerle yapildi.
### Sinir
- Akvaryumun yaninda dururken Patron'un zemin halkasi masanin arka kosesine hafif biner. Karar bekleyen soldaki konugun rozeti akvaryumun onunu kapatabilir.
- Ayakta duran figurler mobilyaya gore siralanmaz (her zaman en ustte); yuruyus sirasinda mobilyanin onunden geciyormus gibi gorunebilir (onceki davranis).
- Elle boyutlandirilmis, derinligi 4 karodan az odalarda masa one tasmasin diye geride tutulur; koltuk arka duvara ya da konsola sikisir.
- Tepeden gorunum kipi (`ic.rs`) degismedi; bu surum yalniz 2.5D izometrik kat kesitini etkiler.

---

> Detaylı sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.  
> **YKT Holding** · Geliştiren: **YKTera** · Tüm hakları saklıdır.
