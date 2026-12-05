# YKT Holding — Sürüm Geçmişi

## v1.10.10 (2026-12-05)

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
### Canli dogrulama (2026-12-05, kurulu `ykt 1.10.10 (release)`, deneme sirketi `kuyruk-deneme`, depo `YKT_Git/KuyrukDeneme` + yerel `origin`)
- **Kayip worktree kaydi.** Kartin yolunda klasoru silinmis bir worktree kaydi birakildi (`git worktree list`: `prunable`). Kurulu 1.10.9 ile kart iki kez `missing but already registered worktree` hatasiyla baslayamadi (16:05, 16:15; "gecici hata, deneme 2/3"). 1.10.10 kurulunca ayni kart kendiliginden kostu (16:29), kayit budandi, dal birlesti (`459dd97`) ve `origin`e gitti.
- **Klasoru silinen kartin isi dalindan surer.** Birlestirilmemis isi olan (`engel`, dali ve yalitim klasoru duran) kartin `.ykt-wt/<ID>` klasoru elle silindi (`prunable`), kart `bekliyor`a cekildi: Gunluk `onceki yalitilmis kosu surduruluyor ... dal ykt-kart/KYR-KDN-0005-20261205T135010Z; ajan onceki isin ustunde calisir`, `yalitim_dal` degismedi, ajan `ZATEN-YAPILMIS` dedi, ayni dal birlesti (`2f350d0`).
- **Geri yukleme ve bos `.claude/`.** Kart kosarken depo kokune disaridan `.claude/settings.local.json` (`hooks` alaniyla) yazildi; kosu oncesi `.claude/` yoktu. Kosu sonunda: `KART SINIRI: ... Geri Donusum'e (kosu oncesi yoktu), bos kalan .claude klasoru kaldirildi; degisen surum saklandi`. Dosya da klasor de kalmadi; kart `engel` (kart siniri) oldu.
- **Git kilidi, 60 dakika siniri.** `.git/index.lock` 65 dakika oncesine tarihlendi, makinede yasayan bir `git cat-file --batch` sureci vardi: kart `engel: GECICI`, Gunluk `git kilidi 65 dk'lik ama makinede calisan git sureci var (sahibi olabilir), kilide dokunulmadi`. Kilit yerinde kaldi.
- **Yasi okunamayan kilit.** Ayni kilit 3 saat ileriye tarihlendi: `git kilidinin yasi okunamadi, kilide dokunulmadi`, kart yine gorunur engel. Kilit kaldirilip kart `bekliyor`a cekilince kostu ve birlesti (`b48ce2b`).
- **Ana agacta yarim birlestirme.** Ana agacta baska bir aracin `git merge --no-commit` ile yarim biraktigi birlestirme varken kart yalitim klasorunde kostu ve denetimden gecti; birlestirme iki bicimde de durdu ve `MERGE_HEAD` ayni kaldi: (a) agac kirliyken `birlestirme engeli: ana depo agaci kirli`, (b) agaci temiz birakan yarim birlestirmede (`-s ours --no-commit`) `ana agacta bitmemis baska bir birlestirme var (MERGE_HEAD); dokunulmadi, kart bekler`. Yabanci birlestirme kalkinca `ykt calisan --birlestir` karti birlestirdi (`1a62a46`).
- **`ykt kalinti`.** Kosmus bir kart dosyasi elle Geri Donusum'e gonderildi: liste 6 girdi verdi (dort `durum/kanit|kosu` dosyasi, anlik goruntu, oturum klasoru). `YKT_ROL` dolu oturumda `--evet` reddedildi; Patron oturumunda `6 girdi Geri Donusum'e gonderildi`, ikinci listede girdi yok, diger kartlarin 12 dosyasi yerinde. Kopya kokte (`--kok`) yalniz o kokun `durum/` dosyasi listelendi.
- **Kisaltma degisikligi (kopya kok, kum ev klasoru `YKT_HOME`).** `ykt proje yeniden-adlandir --eski KuyrukDeneme --yeni KuyrukYeni --kisaltma KYN`: `--kuru` "12 kart dosyasi yeni kimlige tasinacak", gercek kosu "12 kart dosyasi yeni kimlige tasindi"; `durum/kanit|kosu` altinda yalniz `KYR-KYN-*` kaldi, kart metnindeki kanit yollari var, kopya kokte `ykt kalinti` bos.
- **Kapsamdaki tek sirket (1.10.9'dan acik kalan; kum ev klasoru, kurulu 1.10.9 ikilisi).** Ev ayarinda `sirketler = ["tek-deneme"]` iken `ykt sirket kaldir tek-deneme --evet`: "makine kapsamindaki tek sirketti, kapsam listesi degistirilmedi"; ev dosyasinin ozeti ayni kaldi. Canli ev ayarina dokunulmadi.
- **Temizlik ve yayin.** Deneme sirketi `ykt sirket arsivle` + `kaldir --vault-grubu --evet` ile kaldirildi (22 girdi), deneme deposu, push defteri kaydi ve kum klasorleri Geri Donusum'e gitti. Ada gore eslesen kalinti 0, `kampus.json` ve `ykt.json` deneme oncesiyle ayni, `ykt kalinti` bos, saglik 100 / 100. `latest.json` ozetleri yerel paketle ayni (`setup` `24fcf829...b5a3`, `portatif` `50b4c8c4...41f2`).
- Duzeltme: 1.10.10 hazirlanirken canli veride "alti yetim `durum/` dosyasi" oldugu not edilmisti; o dosyalarin kartlari duruyor, yetim degiller. Kurulu surum bunlari dogru olarak listelemedi.
### Surum sonrasi (gelistirme ortami; kurulum paketi degismedi)
- `paketle.js` `hedefEtiketi`: ortak cargo hedefinin (`%TEMP%\ykt-build`) `CACHEDIR.TAG` dosyasi her paketlemede ve `--snapshot` yolunda yeniden yazilir. Dosyayi cargo yalniz klasoru olustururken yazar; isletimin gecici dosya temizligi 7 gun sonra silince `ykt-holding` `konusmalar::grup_uctan_uca_sahte_motor` "cekirdek klasoru bulunamadi" ile dustu (kod hatasi degil; dosya geri yazilinca 532 / 532). `test-paketle.js` 18 / 18. Capraz inceleme `agy-31` ONAY. Kalan: uzun sure paketleme yapilmazsa dosya yine silinebilir; cozum dosyayi elle geri yazmak ya da ortak hedefi Temp disina almak (yapilmadi).
### Dogrulanmayan
- `durum/artik/<ID>.json` kaydinin tasinmasi ve `kart` alaninin guncellenmesi canli denenmedi (deneme kartlarinda artik surec kaydi olusmadi); birim testi var.
- Kisaltma degisikligi canli veride degil, kopya kokte denendi.
- Arayuzdeki kaldirma dugmeleri kurulu uygulamada elle tiklanmadi (1.10.9'daki gibi: ayni arayuz kodu test duzeneginde gercek tiklamayla kosuyor).
### Sinir
- `ykt kalinti` sunlara bakmaz: `durum/ekler` (sohbet ekleriyle ayni adlandirma), icinde surec yazan ya da okunamayan `durum/artik` kaydi, `<kok>/devir` (esitlenir), baska makinenin `durum/` klasoru.
- Kisaltma degisikliginde tasinmayanlar (`agy-29`): `<kod>/.ykt-hedef/<ID>` derleme klasoru; tasinan dosyalarin icindeki eski kimlik (`dersler` `- kart:` satiri, `kanit` denetim dosyasindaki `kart:` / `yol:` / `dal:`); `durum/konsol/kip.json` kart listesi; karttaki `yalitim_dal` yeni kimlige cevrilir ama git dali eski adiyla kalir (birlestirilmemis isi olan kartta dal elle yeniden adlandirilir); baska projelerin kartlarindaki capraz basvurular (`bagimli`, `ust`, `test_karti`, `test_edilen`); olay / denetim / harcama kayitlari; Drive `YKT/ykt-devir/<ID>/`; ev klasorundeki anlik goruntu ve oturum klasorleri; `.ykt-wt/<ID>`; `<kok>/devir`; `durum/ekler`; baska makinenin `durum/` klasoru. Bunlardan ev klasorundekiler ve `durum/` altindakiler sonradan `ykt kalinti` listesine duser.
- On kontrolun 60 dakika kurali (git kilidi disindaki `engel: GECICI` kartlar) ve `vaultlar.<ad>.sirket` baglantisi 1.10.9'daki gerekceyle degismedi.

## v1.10.9 (2026-12-05)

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

## v1.10.8 (2026-12-04)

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

## v1.10.7 (2026-12-03)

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

## v1.10.6 (2026-12-03)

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

## v1.10.5 (2026-12-02)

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

## v1.10.4 (2026-12-01)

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

## v1.10.3 (2026-12-01)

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

## v1.10.2 (2026-11-30)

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

## v1.10.1 (2026-11-30)

1.10.0 YKT'nin Claude oturumlarini kendi yapilandirma klasoruyle (`CLAUDE_CONFIG_DIR=~/.ykt/claude-ev`) baslatiyordu, ama Claude Code calisma klasorunden surucu kokune dogru her UST klasordeki `CLAUDE.md`, `CLAUDE.local.md` ve `.claude/` talimatlarini da "proje talimati" olarak yukler ve bunu `CLAUDE_CONFIG_DIR` engellemez. Ornek ya da kod klasoru ev klasorunun altindaysa (`C:/Users/<ad>/YKT-Holding-App`, `C:/Users/<ad>/YKT_Git/...`) ortak `~/.claude/CLAUDE.md` (baska araclarin talimatlari) bu yolla yine YKT oturumlarina giriyordu (bu makinede denendi: ev altindaki calisma klasorunde yukleniyor, ev disinda yuklenmiyor). Ortak `~/.claude/settings.json` kancalari bu yolla yuklenmiyor (denendi); sizan yalniz talimat dosyalariydi.
### Yukseltmede yapilacak (bir kez)
- **`ykt kur --yenile`**: dislama listesi kurulumda yazilir. Kurulu paket ilk acilista bunu kendisi kosar; kaynaktan kuranlar elle calistirir. Yapilmazsa `ykt saglik` `claude-evi` kaleminde (puansiz) "ust klasordeki talimat dosyalari yuklenebilir: `ykt kur --yenile`" der.
### Degisiklikler
- **Dislama listesi (`ykt-core/src/kosu_ayari.rs` `talimat_dislamalari`):** kokler ornek, kod ve hafiza (vault) klasorleri ile ev klasorudur. Her kokun tum ust klasorleri (surucu kokune kadar) ve ev klasorunun kendisi adaydir; ornek, kod ya da hafiza klasorunun kendisi ya da icindeki aday atlanir (o klasorun talimatlari YKT'nindir; ornek ev klasoruyse ev de atlanir). Her aday `A` icin `A/CLAUDE.md`, `A/CLAUDE.local.md`, `A/.claude/CLAUDE.md`, `A/.claude/CLAUDE.local.md`, `A/.claude/**` yazilir; yollar `/` ile, sirali ve tekil (her kurulumda ayni). `~/.ykt` hicbir zaman aday degildir. Ornek: ev `C:/Users/x`, ornek `C:/Users/x/YKT-Holding-App`, kod `C:/Users/x/YKT_Git` icin `C:/`, `C:/Users` ve `C:/Users/x` altindaki bes girdi (15 girdi).
- **Nereye yazilir (`ykt/src/kur.rs` `kur_claude`):** (1) `~/.ykt/claude/settings.json` (`--settings` ile verilen kosu ayari; kart kosusu, sohbet koprusu, `ykt gm` / `ykt gm-yerel`): dosya YKT'nindir, her kurulumda yeniden uretilir. (2) `<ornek>/.claude/settings.json` (ornek klasorunde acilan oturumlar: yerel planlayici, grup sohbeti cevabi, `ykt kurulus`, Patron'un orada elle actigi `claude`): birlestirilir. (3) `~/.ykt/claude-ev/settings.json` (YKT'nin Claude evinin kullanici ayari; `--settings` vermeyen ama `CLAUDE_CONFIG_DIR` alan cagrilar: kota yoklamasi, ekip siniflandirmasi, Patron PowerShell'indeki `claude` ve "Oturumu Devral"): birlestirilir. Birlestirilen dosyalarda yalniz YKT'nin onceki kurulumda yazdigi girdiler (`~/.ykt/kurulum-manifest.json` `talimat_dislama`) guncellenir; kullanicinin girdileri ve dosyanin diger alanlari kalir, `claudeMdExcludes` dizi degilse dokunulmaz (uyari).
- **Saglik (`ykt/src/saglik.rs` `claude_evi`):** kosu ayarinda beklenen `claudeMdExcludes` girdilerinden biri eksikse puansiz bulgu.
### Dogrulanmayan
- `claudeMdExcludes` canli denemede yalniz `--settings` ile verilen dosyadan denendi (mutlak yol ve `/**` glob birlikte yazildi; hangisinin eslestigi ayri denenmedi). Ornek klasorunun proje ayari ve YKT'nin Claude evindeki kullanici ayari katmanindan okunmasi Claude Code belgelerine dayanir, bu surumde canli denenmedi.
- Surucu harfi buyuk yazilir (`C:/`); Claude Code'un yol eslestirmesi buyuk/kucuk harf duyarliysa ve calisma klasoru kucuk harfli surucuyle verilirse eslesmeyebilir (denenmedi). Parantez gibi glob ozel karakteri iceren ust klasor adlari kacislanmaz.
### Sinir
- Disaridan baglanmis bir kod deposu (`kod_yolu`) ornek/kod/hafiza koklerinin disindaysa onun ust klasorleri listeye girmez (ev ve ev'in ustleri yine dislanir).
- Model havuzunda acik profil klasoru olan hesapla kosan oturumlar o profilin ayarini kullanir; kart kosusu `--settings` ile dislamayi yine alir, ama o profille elle acilan oturumlar almaz.
- YKT'nin Claude evinde giris yapilmamissa (geri dusus) ortak `~/.claude/CLAUDE.md` Claude Code icin kullanici talimatidir; liste onu da kapsar, ama Claude Code'un kullanici talimatina dislama uygulayip uygulamadigi denenmedi. Kesin yalitim icin `ykt claude giris`.

## v1.10.0 (2026-11-29)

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

## v1.9.2 (2026-11-28)

Ayni kod deposunda baska bir uygulamayla yan yana calisabilmek icin kod deposuna yazilan klasor ve dal adlari bu uygulamaya ozgu oldu.
### Kirici Degisiklikler (yukseltme oncesi okuyun)
- **Yalitim klasorleri:** `.kart-wt` -> `.ykt-wt`, `.kart-hedef` -> `.ykt-hedef`, `.toplu-wt` -> `.ykt-toplu-wt`, `.toplu-hedef` -> `.ykt-toplu-hedef`, `.paket-wt` -> `.ykt-paket-wt`, `.paket-hedef` -> `.ykt-paket-hedef`, `.dogrulama-wt` -> `.ykt-dogrulama-wt`. Yeni adlar ilk kullanimda deponun `.git/info/exclude` dosyasina eklenir.
- **Dal adlari:** kart dali `kart/<ID>-<zaman>` -> `ykt-kart/<ID>-<zaman>`, is paketi dali `paket/<PKT>` -> `ykt-paket/<PKT>`.
- **Acik isler korunur:** onceki surumde acilmis, kartinda `yalitim_dal` kaydi olan isin `.kart-wt/<ID>` klasoru, kayittaki dalla eslestigi dogrulanarak ilk dokunusta (yeniden kosu, onay/birlestirme, temizlik) `.ykt-wt/<ID>` altina tasinir; dal adi degismez ve `kart/<ID>-...` olarak kalir. Kayitla eslesmeyen eski adli klasor ve dallara dokunulmaz.
- **Elle temizlik:** eski `.kart-hedef` derleme onbellegi ve birlestirilmis eski `kart/...` dallari kendiliginden silinmez (baska bir uygulamanin olabilir); yer acmak icin elle silinebilir. Acik is paketi (`paket/<PKT>`) varsa yukseltmeden once birlestirin.
### Degisiklikler
- 1.9.1'de eklenen yalitim sahiplik isareti (`<ID>.ykt`) kaldirildi; klasor adi artik uygulamaya ozgu oldugu icin gereksiz.
- Kapi (`ykt-guard`) ortak derleme klasoru adi ve ilgili kural/ornek metinleri yeni adlara esitlendi.
### Sinir
- Adlar ayrildi, ama iki uygulama da isini deponun ayni ana dalina birlestirir: ayni dosyaya dokunan iki is her zamanki gibi git birlestirme cakismasi uretebilir.

## v1.9.1 (2026-11-28)

1.9.0 degisikliginin bagimsiz incelemesinde (8 inceleyici + 2 dogrulayici) dogrulanan bulgularin duzeltmeleri.
### Bagimsizlik (ayni makinede baska uygulamalarla yan yana calisma)
- **Ortak `~/.gemini/AGENTS.md` dosyasina yazilmaz (`ykt/src/kur.rs`, `calisan.rs`):** bu dosya makinedeki butun Antigravity oturumlarina yuklendigi icin `ykt kur` oraya artik `@import` yazmaz ve onceki surumun ekledigi `# YKT Holding` blogunu cikarir (baska satirlara dokunmaz). Holding kurallari `agy` / `ollama` kosusuna istemdeki yonergeyle verilir.
- **GM oturumu yalniz kendi kokunde aranir (`ykt-core/src/demir.rs`):** `~/.claude/sessions` icinde ad onekiyle eslesen oturum, calisma klasoru bu ornegin koku (ya da alti) degilse secilmez; ayni GM adini kullanan baska bir uygulamanin oturumuna ileti yazilmaz. `demir_oturum` kimligiyle secim degismedi.
- **Yalitim klasoru sahipligi (`ykt/src/yalitim.rs`, `calisan.rs`):** kurulan her yalitim klasorune sahiplik isareti (`.kart-wt/<ID>.ykt`) konur; kalinti temizligi isaretsiz ve kartin kaydindaki dalda olmayan klasoru kaldirmaz. Sicak derleme tabani `_ykt-taban` adina tasindi.
- **Drive koku (`ykt/src/bulut/drive.rs`):** kayitli kok kimligi yalniz `YKT/` ust klasoru altinda cozulduyse kullanilir; onceki surumden kalan kimlik birakilir ve esitleme `YKT/<klasor>` altinda bastan kurulur (yerel dosyalar durur, ilk esitleme yeniden yukler).
- **Ortak gecit servisi (`ykt/src/motor/gecit.rs`):** calisan claude-code-router gecidi bu uygulamanin istemci anahtarini tanimiyorsa `ykt motor gecit kur|baslat|durdur` yapilandirmayi ezmez ve sureci durdurmaz, nedenini soyleyip durur.
- **Profildeki gizli klasorler (`ykt-core/src/proje_baglanti.rs`, `ykt/src/dis_icerik.rs`):** ev klasorunun dogrudan altindaki adi `.` ile baslayan klasorler (hangi uygulamanin olursa olsun) kod silme ile silinmez ve `ykt dis topluluk` ile okunmaz.
- **Linux kurulum/kaldirma:** onceki surumlerin `~/.local/bin` altinda YKT ikililerine baglayip biraktigi ek komut baglantilari, hedefi YKT kurulum klasoru olan baglanti olduklari dogrulanarak temizlenir.
- **Kurulum hedefi denetimi (NSIS):** secilen hedef klasor bos degilse ve icinde `ykt-holding.exe` yoksa kurulum o klasore yazmaz.
### Duzeltmeler
- **Paketleme disk temizligi:** `paketle.js` artik ortak derleme klasoru `%TEMP%\ykt-build`i silmez.
- **Ana hafiza kasasi kapsami (`ykt-core/src/kapsam.rs`):** ana vault anahtari bir sirket adi sayilmaz; ayni kisa adli sirket kapsamda olsa da ana vault acikca baglanmadikca kapsamli makinede okunmaz.
- **`AGENTS.md` kopyasi:** ornek kokundeki isaretli kopya, isaretteki ad ne olursa olsun tazelenir (onceki surumun urettigi kopya bayat kalmaz).
- **Ilk kurulum iletisi, bilinmeyen komut iletisi, guncelleme sonrasi acilis denetimi (ikili basina tek kez), yukseltme provasi (kanca artik `~/.ykt/claude/settings.json` icinde aranir).**
- **Artik temizligi:** toplu yeniden adlandirmadan kalan cift liste ogeleri, kendine donen yedekler, anlamini yitirmis yorum ve testler, silinmis Node yoluna atiflar; kapi kural dosyalarinda yalniz birebir kopya girisler silindi (hicbir kural gevsetilmedi).
- **Test:** `Ayarlar > Surecler` alt bilgisi testte sabit surum etiketi cizer (surum artisi ekran goruntusunu bozmaz).
### Bilinen sinir
- Kapi kurallari yalniz bu uygulamanin kurulumunu ve `~/.ykt` klasorunu korur. Ayni makinedeki baska bir uygulamanin klasorlerini ve komutlarini ajan oturumlarina yasaklamak isteniyorsa ornegin `kurallar/kapilar.json` dosyasina (sahip oturumunda) o yollar icin `yazma_yasak` / `okuma_yasak` / `komut_yasak` girisleri eklenir.
- Yalitim klasoru ve kart dali adlari (`.kart-wt`, `kart/`) degismedi: iki uygulama AYNI kod deposunda AYNI kart kimligiyle calistirilmamalidir.

## v1.9.0 (2026-11-28)

### Kirici Degisiklikler (yukseltme oncesi okuyun)
- **Tek sozlesme, takma ad yok:** uygulama yalniz `YKT_*` ortam adlarini, `~/.ykt` ev klasorunu ve `ykt.json` ayar dosyasini tanir. Baska bir uygulamanin ortam adlari, ev klasoru, ayar dosyasi, kancasi ya da sureci okunmaz, yazilmaz, durdurulmaz.
- **Disk ve bulut bicim adlari degisti:** ornek kokunde `.ykt-yedek/` (ustune yazilan dosyalarin tarihli kopyalari), `.ykt-cop/`, `.ykt-arsiv/` (yerel yedek deposu, isaret dosyasi `ykt-yedek.json`); ortak/bulut klasorunde `.ykt-kira`, `.ykt-manifest-*`, `.ykt-bulut-cop`, `.ykt-gecici`, `.ykt-sifre.json`; Drive ozelligi `ykt_sha256`; makine nabiz alani `ykt_acik`; guncelleme imza basligi `ykt-holding-guncelle 1`. Onceki surumle alinmis yerel/bulut yedekleri bu surum OKUMAZ: yukseltmeden once ornek klasorunun kopyasini alin, yukselttikten sonra yeni yedek alin.
- **Yerlesik tarayici CDP portu `7715` -> `7815`** (ayni makinede baska bir uygulamanin tarayici paneliyle cakismasin).
- **Eski ornek gocleri kalkti:** eski merkez bina kimligi, eski sahip kimligi/adi, eski kart durum takma adi ve `--patron-onayi` bayraginin eski takma adi artik okunmaz. (GM icin `demir` -> `gm` ve `butce-durdu` -> `engel` okuma uyumu duruyor.)
- **Eski Node onyukleme yolu silindi:** `bin/kur.js`, `bin/ykt.js`, `bin/test-kapi.js`, `bin/test-kur.js` ve `hooks/*.js` yok. Tek kurucu `ykt kur`, tek kanca ikilisi `ykt-guard`.

### Yenilikler ve Duzeltmeler
- **Kurulum paketi baska uygulamalara dokunmaz (`paket/ykt-holding.nsi`, `paket/linux/*.sh`, `bin/paketle-linux.sh`):** "eski kurulum temizligi" tamamen kaldirildi. Onceki surumler her kurulumda baska bir uygulamanin kurulum klasorunu, kisayollarini ve kayit defteri anahtarlarini siliyor, Linux'ta `~/.local/bin` altina o uygulamanin komut adlariyla baglanti kuruyor ve `.deb` paketinde onu `Replaces/Conflicts` ile kaldiriyordu. Kurulum artik yalniz kendi klasorunu, kisayolunu ve `YKT Holding` kayit anahtarini yazar/siler; paket testi bunu denetler.
- **Ortak `~/.claude` klasorune yazilmaz:** kanca, rol ve skill kopyalari `~/.ykt/claude/` altinda uretilir, kart kosusu ve sohbet koprusu bunlari Claude'a kosu basina verir. `ykt kur` onceki surumun ortak klasorde biraktigi kendi kayitlarini temizler, baska uygulamalarin kayitlarina dokunmaz.
- **Kapi kurallari yalniz kendi kurulumunu korur (`ykt-guard/src/kapi.rs`):** gomulu yazma/okuma yasaklari `YKT Holding` kurulum klasoru ve `~/.ykt` ile sinirlidir.
- **Paketleme ortami:** yalniz `YKT_KANAL`, `YKT_D_NO`, `YKT_PAKET` okunur.
- **Tek ad:** kaynak, sablon, skill, rol ve belgelerde onceki urun adi ve ona bagli crate/ikili adlari kaldirildi; kart kimligi oneki `HLD-YKT-`, hafiza sablonu `70 YKT/YKT.md`, skill `ykt-altyapi-bakimi`.

## v1.8.17 (2026-11-25)

### Yenilikler ve Duzeltmeler
- **Tek Birlesik 'Kota Olc' Butonu (`ykt-holding/src/kullanim_ekran.rs`, `ayarlar.rs`):**
  - `Kullanim` ve `Ayarlar > Kota ve butce` ekranlarindaki ayri `Yenile`, `Fable Dahil Olc` ve `Antigravity Olc` butonlari tek bir **`Kota Olc`** butonunda birlestirildi (`ykt butce --canli --fable`).
  - Tek tiklamayla makinede kurulu ve olculebilir tum AI motorlarinin (Claude 5 saatlik + haftalik + Fable ayri havuzu ve Antigravity `agy -p /usage` 0-token canli kotalari) olcumu eszamanli calisir; kurulu olmayan motor digerini bozmadan atlanir.
- **Otomatik Fable -> Haiku Geri Dusus (`ykt/src/butce_canli.rs`):**
  - `claude_probe_tam` once `claude --model fable` ile tek seferde tum havuzlari olcer; hesap veya CLI `fable` modelini desteklemiyorsa ya da `rate_limit_event` donmezse otomatik olarak hafif `haiku` yoklamasina duser ve son kosu pencerelerini korur.

## v1.8.15 (2026-11-24)

### Yenilikler ve Duzeltmeler
- **Kapanis Rol ve Uyum Tablolari (`crates/ykt/src/denetci/kapanis.rs`):**
  - `OLCUT_TABLOSU` 18 aktif rolu eksiksiz kapsayacak bicimde genisletildi: `veri-analisti` -> `Arastirma`; `proje-lideri`, `hukuk-uyum-uzmani`, `icerik-editoru`, `operasyon-uzmani`, `ux-tasarimcisi`, `senarist`, `sanatci`, `ses-tasarimcisi` -> `Rapor`. Bu roller artik kod karti olcutune dusup haksiz ret/engel yemez ve `icerik-editoru` / `operasyon-uzmani` uzerinde `tekrar:` periyodik kartlari sorunsuz calisir.
  - `hukuk-uyum-uzmani` yayin oncesi `UYUM_ROLLERI` listesine eklendi.
- **3 Katmanli Kanit / Varsayim / Teyit Disiplini (`agents/*.md`, `sablonlar/`):**
  - Olgu ve uyum rollerinde (`arastirmaci`, `veri-analisti`, `hukuk-uyum-uzmani`, `operasyon-uzmani`, `donanimci`) kesin kaynak kurali korundu; `veri-analisti` icindeki "tahmin yasak / projeksiyon yap" celiskisi gercek olcum vs `Varsayim:` projeksiyon ayrimiyla giderildi.
  - Yaratici/tasarim rollerinde (`sanatci`, `senarist`, `ux-tasarimcisi`, `ses-tasarimcisi`, `icerik-editoru`) bos tasarim kararlari `acik: <neden>` / `Varsayim:` olarak ayrildi; `teyit edilmeli (kim, neyle)` yalniz dogrulanmamis dis olgu, lisans ve sayilar icin sahipli bicime kavustu.
  - Kirik `holding.md madde 14` / `holding kurali 19` atiflari duzeltildi; `sablonlar/ornek/kurallar/holding.md` madde 7 ve madde 13 koddaki gercek kapanis akisiyla esitlendi.
- **Tek Komutlu Yerel Kurulum ve Disk Hijyeni (`crates/ykt-holding/paket/paketle.js`):**
  - `paketle.js` artik WinLibs MinGW + GNU toolchain ortamini otomatik bulur, `--kur` bayragiyla sessiz yerel kurulum + `ykt kur --yenile` + yeniden baslatma ve eski paket/hash/temp temizligini PowerShell sarmalayicisiz yapar.

## v1.8.14 (2026-11-24)

### Duzeltmeler
- **Patron Makaminda Kalma Kurali (`kampus/iso_hareket.rs`):**
  - Patron odasinda veya lobi kuyrugunda karar/onay bekleyen en az bir ajan varken Patron (`rol == "insan"` / `sahip`) artik Kahve & Dinlenme veya Lobi'ye gitmez; kendi masasinda **`Karar gorusmesi`** (`Karar gorusmesi (N)`) durumuyla bekleyen ajanlari karsilar.
  - Onay kuyrugu tamamen bosaldiginda Patron tekrar dinlenme/sosyal alana gecebilir ve yeni bir karar geldiginde koridordan yumusak yuruyusle odasina doner.

## v1.8.13 (2026-11-24)

### Yenilikler ve Duzeltmeler
- **Engelli Kartlarin Patron Odasina Gelmesi ve Onceligi (`ykt-core/src/kart.rs`, `kampus/iso_hareket.rs`):**
  - `Kart` yapisi `yukseltme_nedeni` alanini okur; `patron_onayi_karti` artik `tahta::sinifla` ile uyumlu olarak `durum: engel` + `onay: patron` / `KARAR` kartlarini da Patron odasina yonlendirir.
  - Teknik engelli (`durum: engel`) veya engelden yukseltilmis (`yukseltme_nedeni` dolu) ajanlar 3 kisilik Patron odasinda rutin onaylardan oncelikli yer alir.
- **Kirmizi Engel + Onay Ayrimi (`kampus/izometrik.rs`):**
  - Engelli/yukseltilmis Patron onayi bekleyen ajanlar artik rutin onaylarla ayni altin gulen yuz yerine **kirmizi `!` kafa simgesi**, kirmizi cerceve ve kirmizi **`! Engel · Patron onayi`** (lobideyse **`! Engel · Lobide (#N)`**) rozetiyle aninda ayrilir.
  - Hizli Ajan Karti da ayni kirmizi vurguyla **`! Engel (<sinif>) · Patron onayi bekliyor`** durumunu gosterir.

## v1.8.12 (2026-11-24)

### Yenilikler
- **Patron Odasi Ziyareti & En Cok 3 Ajan Kapasitesi (`kampus/mod.rs`, `kampus/iso_hareket.rs`, `kampus/izometrik.rs`):**
  - Patron onayi/karari bekleyen yerel ajanlar (`patron-onayi` veya `onay-bekliyor` + `onay: patron`) dis haritada cam koprulerden Merkez Ofis'e (`ykt-merkez`) yurur ve Patron odasina (`yk-odasi` / `baskan-odasi`) gelir; kendi binalarinda klonlanmaz.
  - Patron odasinin icine ayni anda en cok **3 ajan** (`PATRON_ODA_KAPASITE = 3`) cakismayan ziyaretci noktalarina (`Patron onayi` + altin gulen yuz) alinir.
- **Lobi Kuyrugu & Onay Sonrasi Yumusak Giris (`kampus/iso_hareket.rs`):**
  - 3'ten fazla onay bekleyen ajan varsa fazlaliklar Merkez Ofis'teki **Lobi** odasinda (lobi yoksa Patron odasinin kapi onunde koridorda) deterministik sira numarasiyla (`Lobide sira (#1)`, `#2`, ...) bekler.
  - Patron icerdeki bir ajana onay verdiginde o ajan kendi binasina doner ve lobide bekleyen siradaki ajan koridordan yumusak yuruyusle (`IcHareket`) Patron odasina girip varista 0 FPS'e doner.

## v1.8.11 (2026-11-24)

### Duzeltmeler
- **Kart Bagimlilik Okumasi (`ykt-core/src/kart.rs`):**
  - `Kart` yapisi kart on-bilgisindeki `bagimli: [...]` listesini artik dogrudan okur.
- **Durust 2.5D Gorev Teslimi (`ykt-holding/src/kampus/iso_hareket.rs`):**
  - Katlar arasi (`bina_katlar_arasi_ziyaretler`) ve ayni kat (`hedefleri_hesapla`) teslim/dagitim akisi ortak `aktif_teslim_karti` kuralina baglandi.
  - `bekliyor` durumundaki bir kart yalniz tum `bagimli` onkosullari `bitti` oldugunda ve lider o an gercekten aktif (`Calisiyor` veya uzerinde `durum: calisiyor` karti varken) teslim olarak gosterilir; uyuyan/bosta liderler veya bagimliligi bitmemis kartlar icin artik sahte `YK · Gorev -> ...` / `Gorev aliyor` gosterilmez.

## v1.8.10 (2026-11-24)

### Yenilikler ve Duzeltmeler
- **Kanonik `onay: gm` Yazimi (`ykt-core/src/kart.rs`, `ykt/src/{proje,pm,denetci,calisan}.rs`):**
  - Tum uretim kart yazicilari (`proje.rs`, `pm.rs`, `denetci.rs`, `calisan.rs` ve `ykt_core::kart::onay_sahibi`) eski `onay: demir` yerine kanonik `onay: gm` (`marka::GM_KIMLIGI`) yazar; eski kartlar `marka::gm_mi` ile geriye uyumlu okunmaya devam eder.
- **Gercek Eskalasyon — Kalici Engel 24 Saat Asiminda Otomatik Patron'a Yukseltme (`ykt-core/src/kart/durum_makinesi.rs`, `ykt-core/src/sohbet.rs`, `ykt/src/calisan.rs`, `ykt-holding/src/ekran.rs`):**
  - Durum makinesine `Engel -> PatronOnayi` gecisi eklendi; gecici olmayan `engel` kartlari 24 saat `zaman_asimi` doldugunda sessizce takili kalmak yerine otomatik olarak `durum: patron-onayi` (`onay: patron`, `sahip: patron`, `yukseltme_nedeni: <engel_sinifi>`, `engel` temizlenerek ve `Sorular`'a engel ozeti eklenerek) durumuna yukseltilir.
  - Yukseltilmis engel kartlari kart panelinde "is bitti" yerine durustce **"Engel · Karar"** ve **"Engel yukseltildi (<sinif>) - yonetici/GM sure icinde cozemedi, senin kararini bekliyor"** olarak gosterilir.
  - `durum_cek_ic` kart `engel` durumundan cikarken eski `engel:` alanini temizler.
- **Durust 2.5D Ofis ve Lider Etiketi (`ykt-holding/src/kampus/iso_hareket.rs`):**
  - Yalniz gercekten yonetici/GM incelemesi bekleyen (`onay-bekliyor`, Patron onayi olmayan) kartlar ajani liderin odasina (`Lidere soruyor` + mavi `?`) goturur; teknik `engel` (kirmizi `!`) ve `patron-onayi` (altin gulen yuz) kartli ajanlar kendi masalarinda kalir.
  - Uyuyan veya bosta olan bir liderin ustunde artik sahte `"Soru yanitliyor"` yazmaz: yalniz `Calisiyor` durumundaki lider `"Soru yanitliyor"`, bosta/uykuda olan lider `"Inceleme bekliyor"` gosterir.

## v1.8.9 (2026-11-24)

### Yenilikler ve Duzeltmeler
- **Canli Ajan Kafa Simgeleri (`kampus/izometrik.rs`, `kampus/mod.rs`):**
  - Ajanlarin kafalarinin sag-ustunde saf 2D vektor durum baloncuklari eklendi: is tikandiginda / 10+ dk ilerlemediginde (`takildi`) / hata veya teknik engelde **kirmizi unlem (`!`)**, Patron'a soru veya Patron onayi/karari gerektiginde **altin gulen yuz**, liderden veya GM'den cevap beklendiginde **mavi soru isareti (`?`)**.
- **Kompakt, Cakismasiz Ajan Rozetleri ve Kat Kisaltmasi (`kampus/izometrik.rs`, `kampus/iso_hareket.rs`):**
  - Ajan ustu rozetinden AI motoru/model ve uzak makine tekrari kaldirildi; yan yana duran ajan rozetleri dikey basamaklanarak cakismaz.
  - Baska kata cikan/inen ajanlarda uzun `"Asansorle cikti"` / `"Asansorle geldi"` yerine kaynak kat kisaltmasi (`K1 · Lidere soruyor`, `YK · Gorev -> ...`) gosterilir.
- **Ferah Hizli Ajan Karti & Okunakli Model Etiketleri (`kampus/izometrik.rs`, `ykt-core/src/motor_secim.rs`):**
  - Ajana tiklandiginda acilan Hizli Ajan Karti (`336px`) ad, gorev/unvan, acik durum, `AI Motoru:` rozeti (`AGY Neon (Med)` vb.), ilgili kart ve fonksiyon dugmelerini kendi satirlarinda kesilmeden ve ust uste binmeden gosterir.
- **Engel / Onay Karti Baglama Duzeltmesi (`kampus/mod.rs`, `kampus/iso_hareket.rs`):**
  - Acik `engel` / `onay-bekliyor` / `patron-onayi` karti bulunan ajanlarin kart bilgisi `Ajan.kart` alanina baglandi; boylece lider odasina cikan ajanlara tiklandiginda `"Aktif kart yok"` gorunmesi giderildi ve karti olmayan ajanlar icin sahte danisma ziyareti engellendi.

## v1.8.8 (2026-11-24)

### Duzeltmeler
- **Sade Ajan Ustu Etiketi (`kampus/izometrik.rs`):**
  - 2.5D ic kat kesitinde her ajanin uzerindeki cam rozette artik adinin yaninda unvani tekrarlanmaz (odalarin cam duvarinda zaten isim + unvan yer alir); boylece yan yana gelen ajan etiketleri sade ve cakismasiz gorunur.
  - Ajanin uzerine tiklandiginda acilan Hizli Ajan Karti'nda gorevi/unvani (`Ad — Unvan`, unvan bossa `rol` yedekli) gosterilmeye devam eder.
- **Canli Orkestrasyon Odalari Esitlemesi:**
  - `YKT Orkestrasyon Muhendislik` binasindaki 6 bireysel odanin adlari diger sirketlerle ayni `<Ad> - <Rol>` standardina esitlendi.

## v1.8.7 (2026-11-23)

### Yenilikler ve Duzeltmeler
- **2.5D Izometrik Oda Duvari Plaketleri ve Bina Cati Tabelalari (`kampus/izometrik.rs`):**
  - Ic kat kesitinde odalarin onunde havada durup cok odali katlarda birbirine karisan zemin etiketleri kaldirilarak her odanin **on-sol cam duvarinin icine tam duvar egiminde gomulu 2.5D mimari plaket** (`oda_duvar_etiketi_ciz`) eklendi.
  - Tek satira sigmayan uzun `ISIM - UNVAN` etiketleri `" - "` / `" · "` / `" / "` ya da en dengeli kelime sinirindan otomatik olarak **2 temiz satira bolunur** (`etiketi_ikiye_bol`, `metni_sigdir`), 0.5 px adimli font olcekleme (`font_adim`) ve dusuk zoom gorunurlugu ile komsu odalarla cakismaz.
  - Dis bina gorunumlerinde sokak seviyesindeki yuzer isim rozeti kaldirilarak her binanin catisina celik destekli ve 4 kamera acisina uyumlu **2.5D mimari cati tabelasi** (`cati_tabelasi_ciz`) sabitlendi; bina durum kartlari tabelanin ustunde cakismadan konumlanir.
- **Tam Ekran (Maximized) Baslangic (`main.rs`):**
  - Uygulama sifirdan acildiginda dogrudan ekrani tamamen kaplayarak (`.with_maximized(true)`) acilir; pencere kucultuldugunde (Restore) son kaydedilen normal boyut/konuma (yoksa `1280x800`) doner.
- **Eski Surum Metinleri, 17 Ajan Profili (`agents/*.md`) ve Sablon Temizligi:**
  - `Tum ofis` grubundaki `"Demir'in yerine konusma planlayicisi"` basligi `"Ofis is planlayicisi"` olarak duzeltildi; arayuz, CLI, cekirdek mesajlari, 17 `agents/*.md` rol profili (`yonetici.md` ve `ux-tasarimcisi.md` tutarliligi dahil), `sablonlar/` ve `docs/KONUSMALAR.md` eski surum artiklarindan (`Demir`, `ajans`, `ajans.json`, `~/.ajans`, `cop.js`, ic kart kimlikleri) arindirildi.
  - Tum dahili geriye uyumluluk sozlesmeleri (`~/.ajans`, `ajans.json`, `onay: demir`, `--kimden gm|demir`, `Demir otomatik onayi:` + `GM otomatik onayi:`, `kapilar.json` regex desenleri) korundu.
- **K0 Guvenlik Kapisi `ykt cop` Sertlestirmesi (`ykt-guard/src/kapi.rs`):**
  - `kesin_segment` ve `yazan_komut()` icinde yalniz `ajans cop` degil, `ykt cop` / `ykt.exe cop` / `ykt --kok <yol> cop` komutlari da yazma hedefi olarak denetlenerek kart siniri ve K0 korunan yol kontrollerine baglandi (`komut_yapilacak` iki bicimi de tanir).

## v1.8.6 (2026-11-23)

### Yenilikler ve Duzeltmeler
- **Proje Baslatma ve Kapsam Kesfi Kapisi (`proje.rs`, `kurulus.rs`, `sihirbaz.rs`, `agents/yonetici.md`):**
  - Yeni bir proje kuruldugunda artik ekip kartlari Patron'dan girdi ve onay almadan kendi basina kosmaya baslamaz.
  - Her yeni projede **`<ONEK>-0001`** numarali ilk kart projenin **yoneticisine (`rol: yonetici`, `pm: kesif`, `onay: patron`, `cwd: <kok>`)** acilir; yonetici bu kartta uretim/kodlama/yayin yapmadan proje turune ve aciklamaya gore eksik kritik bilgileri (hedef platform/kanallar, erisim/hesap/kaynak, teslimat bicimi/ton, kapsam siniri, oncelik ve takvim) **2-4 secenekli onerilerle** (`(onerilen)` ilk sirada) Patron'a sorar.
  - Sonraki tum ekip kartlari (`0002`, `0003`, ...) kendi bagimlilik zincirlerini indeks kaymasiz koruyarak **`<ONEK>-0001`'e bagimli** acilir ve baslamadan once kesif notundaki / hub notundaki Patron cevaplarini okumasi zorunlu kilinir; Patron kesif kartini cevaplayip onaylamadan hicbir ekip karti kosmaz.
  - Kesif karti `cwd: <kok>` ile kod deposunda gereksiz bos worktree acmaz; Rapor `KANIT: TAM` + ters tirnakli `- Belge: \`...\`` bicimiyle kanit kapisindan dogrudan gecer.
- **Temiz Worktree Kurtarma Duzeltmesi (`calisan.rs::kalinti_worktree`):**
  - Sifir commitli veya bitmis/birlestirilmis **temiz ve ignore'suz** `.kart-wt` kalinti klasorlerinde Windows Geri Donusum Kutusu (`SHFileOperationW`) kilit/tasima hatasiyla kartlarin kalici `engel`e dusmesi giderildi: once resmi `git worktree remove` + `prune` denenir (dal korunur), gerekirse Geri Donusum yedegine dusulur ve iki hata birlikte raporlanir.

## v1.8.5 (2026-11-23)

### Duzeltmeler
- **GitHub Releases Yonlendirme Zinciri Destegi (`sistem/guncelleme.rs`):**
  - `latest_getir()` ve `indir()` artik OAuth icin tum yonlendirmeleri kapatan `bulut::istemci()` (`Policy::none()`) yerine, yalnizca resmi HTTPS GitHub yayin adreslerine (`github.com/ecankinsundev/YKT-Holding-Releases/...`, `release-assets.githubusercontent.com`, `objects.githubusercontent.com`) izin veren ozel guvenli `indirme_istemcisi()` (`.https_only(true)`, port/userinfo reddi, en cok 5 adim) kullanir.
  - Boylece guncelleme denetimi ve `setup.exe` indirmesi sirasinda GitHub'in `302/303` CDN yonlendirmelerinden kaynaklanan `HTTP 302/303` hatasi kokten giderildi; OAuth istemcisi `Policy::none()` izolasyonu korundu.

## v1.8.4 (2026-11-23)

### Yenilikler ve Duzeltmeler
- **Windows Sistem Tepsisi Versiyon ve Guncelleme Menusu (`sistem/tepsi.rs`, `sistem/guncelleme.rs`, `sistem/ekran.rs`, `lib.rs`, `main.rs`):**
  - Sag alt sistem tepsisi uzerine gelindiginde gorunen ipucu (`szTip`) ve sag tik menusu basligi canli uygulama surumunu (`YKT Holding v1.8.4`) ve guncelleme durumunu (`(Guncel)`, `Yeni surum vX.Y.Z hazir!`, `indiriliyor...`, `kuruluma hazir`) gosterir.
  - Sag tik menusune **`Guncellemeleri denetle`** ve yeni surum bulundugunda **`Guncelle (vX.Y.Z)` / `Simdi kur (vX.Y.Z)`** secenekleri eklendi; pencere tepsiye gizliyken bile `eframe::App::logic` uzerinden arka planda `latest.json` denetlenir, sonuc Windows tepsi balon bildirimiyle (`NIF_INFO`) gosterilir, `setup.exe` SHA-256 dogrulamasiyla indirilir ve guvenli kapatma uzerinden kurulum baslatilir.
  - Indirilen kurulum dosyasinin beklenen surum dosyasiyla birebir eslesmesi (`kurulum_dosyasi`) ve kapanis kutusunda `Vazgec` secildiginde bekleyen kurulum planinin temizlenmesi guvence altina alindi.

## v1.8.3 (2026-11-23)

### Duzeltmeler
- **Oda Disi Bos Kat Kosesine Yerlesme Hatasi Giderildi (`iso_hareket.rs`):**
  - Ust kattaki yonetici alt kata gorev teslimi (`Teslim`) icin indiginde, o katta soru/onay/engel bekleyen baska bir ajanin bu katta ofisi olmayan ziyaretci yoneticiyi hedefleyip oda disi bos kat kosesine (`yedek_konum(None)`) dusmesi hatasi kokten giderildi.
  - **Net Katlar Arasi Koreografi:** Lidere soru/onay/engel sorulacagi zaman (`Danis`) calisan asansorle **liderin ofisine** (`Yonetim Kati`) cikar ve sorulan lider soruyu yanitlamak icin kendi ofisinde kalir; odasinda danisan ajan yoksa lider is vermek icin asansorle **ajanin bireysel odasina** iner (`Teslim`). Ayni-kat danisma gecisi de yalniz bu katta gercek ofisi bulunan (ziyaretci olmayan) liderleri hedef alir; hicbir ajan oda disi bos koseye yerlestirilmez.

## v1.8.2 (2026-11-22)

### Yenilikler ve Duzeltmeler
- **2.5D Cam Asansor, Ferah En Ust Kat Luks Yonetim Kati & Katlar Arasi Yonetici Ziyareti (`proje.rs`, `proje_yasam.rs`, `kampus.rs`, `ofis.rs`, `iso_hareket.rs`, `izometrik.rs`):**
  - Her cok katli sirket binasinin **en ust kati daima Yonetim Kati'dir (`id: "yonetim"`, `ad: "Yonetim Kati"`, `katlar.last()`)**: tek yonetici varsa ust katta tek basina luks penthouse odasinda (`10x7` karo, gece-lacivert hali + cift seritli altin/camgobegi cerceve, strateji panosu, 2 kose salon bitkisi, misafir koltuklari, pirinc lamba), birden fazla yonetici varsa tumunun luks odalari ayni Yonetim Kati'nda (`8x6` karo) yer alir; alt proje katlarinda tek tek yonetici odasi acilmaz.
  - Cok katli binalara sol omurgada 4 kamera acisina donen tiklanabilir **2.5D cam asansor safti** eklendi (`K1`/`K2`/`YK` gostergesi, yon oklari, bosta 0 FPS).
  - Ust kattaki yonetici alt katta aktif is verirken asansorle inip ilgili personelin bireysel odasina yurur (`Teslim`), alt kattaki calisan soru/engel durumunda ust kattaki yoneticiye asansorle cikar (`Danis`); tek kaynakli deterministik ziyaret hesabiyla ajanlar asla iki katta birden klonlanmaz ve varista 0 FPS'e doner.
  - `tema_tahmini` icindeki kisa (`<5` karakter, or. `"sla"`) anahtar kelimelerin ilgisiz proje adlarinda yanlis tema secmesi hatasi giderildi.
- **Ctrl+V Panodan Dogrudan Gorsel Ekleme (`bildir.rs`, `ekran.rs`, `konusmalar.rs`, `sihirbaz.rs`, `lib.rs`):**
  - Kart Paneli (`Okunakli` ve `Teknik`), `Konusmalar` (Grup/Ajan/Kurulus), Proje Sihirbazi Adim 2 ve `Gelistiriciye bildir` metin kutularinda `Ctrl+V` (`egui::Event::PasteImage` + Windows `CF_DIB` yedegi), `+ Gorsel` dugmesi ve surukle-birak ile dogrudan ekran goruntusu eklenebilir.
  - Tum gorseller mevcut kati guvenlik boru hattindan (`<= 5 MB`, `<= 8192px`, symlink reddi, magic-byte + EXIF/polyglot temizligi + PNG yeniden kodlama, atomik yazim) gecerek `<kok>/durum/ekler/` altina kaydedilir; 32x32 onizleme cipi + `[x]` kaldirma sunulur ve gonderilmeden vazgecilen taslak gorselleri diskten otomatik temizlenir.
- **Yonetici Model & Devir Politikasi + Efor Tavani (`ekip.rs`, `havuz.rs`, `motor.rs`, `politika.rs`, `pm.rs`, `proje.rs`, `agents/{yonetici,proje-lideri}.md`):**
  - Kota dolmadikca tum yoneticiler (`rol == "yonetici"`) proje uzmanlik alanina gore **`claude / fable` (Fable 5.2)** (mimari, guvenlik/uyum, finans, gomulu/donanim, masaustu/oyun) veya **`antigravity / gemini-4-neon-high` (AGY Neon High)** (web, mobil, sosyal medya, icerik, pazarlama/SEO, satis/CRM, destek, veri/arastirma) olarak atanir.
  - Yonetici kota devri **`Fable 5.2 <-> AGY Neon High`** olarak degisir; yalniz ikisinin de kotasi dolarsa **`Claude Opus 5.5`**'e duser (gizli kartlarda K0/Claude siniri korunur).
  - Patron elle degistirmedikce otomatik efor, `proje politikasi` ve `ykt plan kartlar` WBS kartlari **en fazla `high`** ile sinirlanir; Patron'un kartta veya kadroda elle verdigi `xhigh`/`max` tercihleri korunur.
- **Arka Planda Calisma & Windows Sistem Tepsisi + Sol Menu `Cikis` Dugmesi (`sistem/tepsi.rs`, `ekran.rs`, `lib.rs`, `main.rs`):**
  - Sol menunun en altina **`Cikis`** dugmesi eklendi; normal guvenli kapatma sureci (`Sistem::kapat`, calisan ajan/taslak sorusu, cocuk temizligi) yalniz sol menu `Cikis` veya sistem tepsisi sag tik `Cikis` secildiginde yurutulur.
  - Pencere carpisina (`X`) basildiginda uygulama kapatilmaz, sag alt Windows sistem tepsisine gizlenerek arka planda calismaya devam eder (`eframe::App::logic` ile gizliyken de olay/veri tazeleme, calisan dongusu izleme ve saglik/butce tiki surer); tepsi simgesine tikla `Goster`/`Gizle`, sag tik ile `Goster` / `Gizle (Tepsiye al)` / `Cikis` secilebilir, ikinci exe acilisi gizli pencereyi geri getirir.
- **Konusmalar Vazgecilen Kurulus Filtresi & Grup Ayrimi (`konusmalar.rs`):**
  - Kurmaktan vazgecilen (`durum: "iptal"`) proje kurulus taslaklari artik `Konusmalar` listesini kirletmez; grup listesi acikca **`OFIS VE SIRKETLER`** ve **`PROJELER`** basliklarina ayrildi.

## v1.8.1 (2026-11-22)

### Yenilikler ve Duzeltmeler
- **Kampus ve 2.5D Ofis Mimari Degismezleri (`kampus.rs`, `kampus_yaz.rs`, `proje_yasam.rs`, `izometrik.rs`):**
  - **1 Organizasyon = 1 Cok Katli Bina, 1 Proje = 1 Kat:** Ayni sirkete acilan her yeni proje artik ikinci bos bina olusturmaz; organizasyon binasinin (`tip: "alan"`) yeni bir kati (`id: <proje-slug>`) olarak acilir.
  - **Zorunlu Kat Odalari:** Her proje katinda (a) diger odalardan gorsel olarak ayirt edilen **1 Yonetici Odasi** (`tur: "yonetici"`), (b) ekipteki her standart ajan icin **ayri 1 bireysel cam oda** (`tur: "kubik"`, oda basina 1 masa) ve rolune ozgu masa nesnesi, (c) bostaki ajanlarin dinlenmesi icin **1 Kahve & Dinlenme sosyal odasi** (`tur: "mutfak"`, 0 masa) olusturulur.
  - Ambar/cok-masali tek oda uretimi ve `yk` alt-dizgisi gibi gevsek eslesmelerle normal odalarin Baskan Suiti'ne donusmesi hatasi (`baskan_odasi_mi`) giderildi; cok katli binada proje arsivleme/geri alma/silme islemleri `kampus.json` uzerine kalici kaydedilir.
- **Proje Sihirbazi: Model/Kota Politikasi, 125-Skill Dinamik Roller ve Rol Sihirbazi (`ekip_uygunluk.rs`, `kurulus.rs`, `proje.rs`, `politika.rs`, `calisan.rs`, `sihirbaz.rs`):**
  - Yaniltici eski *"Ekip hangi model seviyesinde calissin?"* / *"Butce ve model tercihi?"* sorusu 21 paket sablonundan ve planlayici suzgecinden kaldirildi; cift `(onerilen) (onerilen)` etiketi duzeltildi.
  - Adim 4 (`Ekip`) icine **Model ve Kota Politikasi** karti eklendi: **`Ekip lideri secsin (onerilen)`** veya **`Tek tek ben seceyim`** (her uye icin 12-model secici, K0 `agy_kapi_hazir` korumali) + 3 kota devir secenegi (`Otomatik devir (Claude -> AGY)`, `AGY oncelikli (AGY -> Claude)`, `Devir kapali`). `elle` kipte `kadro.json` bireysel secimleri `motor-politikasi.json` tarafindan ezilmez; `devir_acik: false` tum proaktif/reaktif devir noktalarinda korunur.
  - **125-Skill Dinamik Rol Onerileri & 15 Yerlesik Rol:** Adim 4 rol listesi projeye gore 125 skill'den dinamik rol onerir ve **`Tum roller (15)`** acilir listesiyle tum yerlesik rollere erisim saglar.
  - **Yeni Sirkette de Etkin `+ Ozel rol` & Rol Sihirbazi:** Yeni sirket acarken bile `+ Ozel rol` etkindir (K0 guvenligi icin LLM/planlayici ciktisindan ayiklanir, yalniz kullanici sihirbazi uzerinden dogrulanarak kaydedilir). **Rol Sihirbazi** ile yaptirilmak istenen is yazildiginda 125 `SKILL.md` dosyasindan otomatik skill eslestirmesi yapilip rol taslagi doldurulur ve `Skill ara` ile ozellestirilebilir.
  - Adim 2 (`Ne yapalim?`) icine dogrulamali **`Mevcut kod klasoru (istege bagli)`** alani eklendi.
- **Paket ve Ilk Kart Akisi Duzeltmeleri (`masaustu.json`, `paket.rs`, `proje.rs`):**
  - `sablonlar/paketler/masaustu.json` sabit `["dotnet", "node"]` makine etiketlerinden arindirildi (`[]`).
  - Yeni proje ilk kartlari paralel yigilmak yerine sirali bagimlilik zinciriyle (`arastirma` -> `is-plani` -> `uygulama` -> `test`) ve dogru rol eslesmeleriyle olusturulur.
- **Genel Mudur (GM) Adlandirma Temizligi (`marka.rs`, `tahta.rs`, `grup.rs`, `demir.rs`, `ekran.rs`, `konusmalar.rs`, `sihirbaz.rs`):**
  - Arayuzde ve mesajlarda sabit kalan eski `"Demir"` kisi adi kaldirilarak **`Genel Mudur` / `GM`** (ve kadrodaki dinamik `holding-gm` adi) kullanilmaya baslandi; `marka::gm_mi` ile eski `onay: demir` kartlari ve `@demir` hitaplari geriye donuk tam uyumlu okunur.

## v1.8.0 (2026-11-22)

### Yenilikler ve Duzeltmeler
- **Genisletilmis Holding Rol, Skill ve Paket Katalogu (17 Rol, 125 Skill, 28 Paket):**
  - Holding kapsamini yazilim disi disiplinlerle dengeleyen **4 yeni rol** eklendi: `icerik-editoru`, `veri-analisti`, `operasyon-uzmani`, `hukuk-uyum-uzmani` (`agents/*.md`).
  - **10 yeni dogrulanmis skill** (`115 -> 125`: finansal butce/nakit akisi, fatura/maliyet mutabakati, satis hunisi/teklif, CRM/musteri segmentasyonu, musteri destek/SLA, bilgi bankasi/SSS, performans reklam/kampanya, SEO icerik/anahtar kelime, video senaryo/storyboard, marka sesi/yayin takvimi) ve **5 yeni ekip paketi** (`23 -> 28`: `finans-muhasebe`, `satis-crm`, `musteri-destek`, `pazarlama-seo-reklam`, `video-medya-produksiyon`) eklendi.
  - Agirlikli is odaklari olan **masaustu uygulamalar, mobil uygulama, mobil oyun ve sosyal medya yonetimi** paketleri (`masaustu.json`, `mobil-uygulama.json`, `mobil-oyun.json`, `sosyal-medya.json`) ve yonetici kapsam belgeleri (`agents/yonetici.md`, `agents/proje-lideri.md`) butce-maliyet bilincinde otomatik motor/model secim matrisiyle guclendirildi.
- **Akilli IDF Ekip Onerici ve Maliyet-Etkin Motor Politikasi (`ekip.rs` + `ekip-onerileri.json`):**
  - 28/28 alan-paket birebir eslesmesi, `is_turu` (`yazilim`, `donanim`, `surekli-operasyon`, `uyum-denetim`, `icerik-medya`, `analitik`) ve `kod_gerekli` siniflandirmasi ile dinamik IDF-agirlikli puanlama, deterministik esitlik kirici, siki kesinlik esigi ve hibrit coklu-alan birlestirme (`testci`/`guvenlik-testci` korunur) eklendi.
  - `rol_maliyet_motoru` ile `guvenlik-testci` -> `Fable 5.2`, cekirdek kod rolleri -> `Opus 5.5`, yonetim/test/sistem -> `Sonnet 5.5`, arastirma/icerik/veri/hukuk/operasyon/tasarim -> `Antigravity` (`AGY Argon`/`Neon`) atayarak Claude kotasini korur; kod-disi 10 uzman rol `KAPISIZ_ROLLER` kapsaminda yalitimsiz da calisabilir (kod/donanim/guvenlik rolleri K0 kancasi veya git yalitimi ile korunmaya devam eder).
- **Projeler Sayfasi: Yerel Dosya Yolu, Ayri Kaynak/Release Repo, 2-Kapsamli Yeniden Adlandirma ve Onay-Kapili Proje Silme (`proje_baglanti.rs`, `proje_yasam.rs`, `projeler.rs`):**
  - Proje sayfasina **Adim 1 (Yerel dosya yolu)**, **Adim 2 (Kaynak kod reposu `origin`)** ve **Adim 3 (Ayri Release/Dagitim reposu `release`)** baglantilari eklendi; katı HTTPS/SSH URL dogrulamasi (bayrak/kimlik/CRLF reddi, `kaynak == yayin` engeli) ve mevcut `origin` uzerine sessiz yazmama korumasi uygulanir.
  - **2-Kapsamli Yeniden Adlandirma:** **`Yalniz YKT Holding'de gorunen ad`** (varsayilan) ve **`Kaynak kod dahil gectigi her yer`** (zorunlu kuru tarama onizlemesi, kirli git agaci engeli, `.git`/`target`/`node_modules`/ikili/kilit dosyalarini atlama ve CRLF/LF koruma).
  - **Onay-Kapili Dogrudan `Proje sil`:** Arsivleme zorunlulugu olmadan cift onay (proje adi yaz + basili tut); varsayilan olarak kaynak repo ve hafiza HARIC her seyi Geri Donusum Kutusuna (`ykt cop`) tasir. Varsayilan kapali iki opt-in onay kutusuyla istenirse (a) izin listesi/symlink/monorepo korumali kaynak repo ve/veya (b) yalniz bu projenin Vault hub klasoru (`20 Projeler/.../<proje>`) de Geri Donusum Kutusuna tasinabilir.
- **Personel Ekrani: AI Model Secimi, Coklu-Proje/Holding Kapsami ve Yoneticiye Ozel Capraz Sirket Gorev Yetkisi (`kadro.rs`, `personel.rs`, `yonetim.rs`):**
  - `Ayarlar > Ekip > Personel` ekraninda `holding-gm` dahil tum yapay zeka ajanlarinin motor/modeli dogrudan degistirilebilir (`insan` haric).
  - Ajanlar mevcut kimlik ve hafizalari korunarak farkli projelere tasinabilir; **Tek proje**, **Secili projeler**, **Tum sirket**, **Secili sirketler** veya **Tum holding** kapsaminda calisabilir. `YKT Merkez` (`holding`) altinda ise alinan avukat/uzmanlar (or. 3 avukat) tum sirketlerin secilen projelerine atanabilir.
  - Yalniz **sirket yoneticisi (`rol == "yonetici"`)** icin gorunen **`Baska sirketlere gorev verebilsin`** anahtari (`capraz_sirket_gorev` + istege bagli hedef sirketler) eklendi; diger rollerde sunucu ve arayuz katmaninda kesin engellidir.
- **4-Havuz Butce-Koruyucu Capraz-Motor Kota Devri (`modeller.json`, `havuz.rs`, `devir.rs`, `calisan.rs`):**
  - 4 ayri/hiyerarsik canli havuz (`claude-fable`, `claude-genel`, `agy-gemini`, `agy-claude`) tanimlandi: `Fable` dolunca Claude genel kotasini korumak icin once `AGY Neon High`, sonra `Claude Opus 5.5`, sonra `AGY Opus 5.5` devralir; `AGY Neon` dolunca `Fable` -> `Claude Opus 5.5` -> `AGY Opus 5.5` zinciri isler; `Claude genel` dolunca ust havuza bagli `Fable` da otomatik atlanir.
  - Tek zorunlu gizlilik+K0 devre kesicisi (`gizli` kartlar asla `motor == "claude"` disina cikmaz), gizli anahtar maskeli devir ozeti, `agy-kullanim.json` + `havuz-kota.json` karamsar birlesimi ve kalici kart devri siniri (`AZAMI_KART_DEVRI = 6`) ile hem kosu oncesi proaktif hem kosu ortasi otomatik devir saglanir.

## v1.7.0 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **Antigravity Canli Kota & Tam Gorunurluk (`ykt butce --canli` + `--agy`):**
  - Resmi ve **0 token** tuketen `agy --output-format json -p="/usage"` komutu `butce_canli.rs` icine entegre edildi; her `ykt butce --canli` (ve yeni `--agy`) calismasinda `Gemini Models` ve `Claude and GPT models` (Haftalik + 5 Saatlik) kalan/kullanilan yuzdeleri ile kesin yerel sifirlama saatleri `durum/agy-kullanim.json` dosyasina atomik yazilir.
  - `Kullanim ve Limitler` ve `Ayarlar > Kota ve butce` ekranlarina **`Canli olcum`** rozeti (yas ve `reset_time` tazelik denetimli) ile **`Antigravity Olc`** dugmesi eklendi; hata/zaman asimi durumunda son gecerli dosya korunur ve Claude olcumu kesintiye ugramaz.
- **Fable 5.2 & Tum Antigravity Modellerinin Tam Gorunurlugu (`motor_secim.rs` + `modeller.json`):**
  - Eski `Fable 5.1` etiketi **`Fable 5.2`** olarak guncellendi; tum model secicilerde (Kart Paneli, Ajan Sag-Tik Menusu, Ajan Ozellikleri, `Model havuzu`) **Claude Code** (`Fable 5.2`, `Opus 5.5`, `Sonnet 5.5`, `Haiku 5.5`) ve **Antigravity** (`AGY Neon (High)`, `AGY Neon (XHigh)`, `AGY Carbon`, `AGY Argon`, `AGY Hydrogen`, `AGY Flash 3.8`, `AGY Opus 5.5`, `AGY Sonnet 5.5`) gruplu ve acik bicimde listelenir.
  - Ajan Ozellikleri acilir kutusundaki Antigravity model adlarindan tire silen hata giderildi; `sablonlar/modeller.json` kataloguna `agy-neon-xhigh` ve `agy-hydrogen-high` eklendi.
- **Gelistiriciye Bildir Dogrudan E-posta API Arayuzu (`ekinsun@yktera.com`):**
  - `Ayarlar > Hakkinda > Gelistiriciye bildir` altina acilir **`Dogrudan e-posta API ayari (Resend)`** bolumu eklendi: maskeli `BILDIRIM_EPOSTA_ANAHTAR` ve istege bagli `BILDIRIM_EPOSTA_KIMDEN` dar erisim izniyle (`~/.ykt/anahtarlar.json`, ajan ortamlarina asla verilmez) kaydedilip silinebilir, **`Test bildirimi gonder`** dugmesiyle tek tikla dogrulanabilir.
  - `ykt-core::anahtar` tum kontrol karakterlerini (CRLF/null) reddeder; Resend 401/403/422 hata mesajlari anahtari ve ham yaniti asla sizdirmaz.
- **Resimli Turkce Kullanici Kilavuzu PDF (`docs/YKT-Holding-Kullanim-Kilavuzu.pdf`):**
  - "Sirket mi, Proje mi, Kart mi?" karar rehberi (sosyal medya hesabi yonetimi dahil 7 gercek hayat ornegi), 23 hazir ekip paketi, 2.5D ofis, `Okunakli | Teknik` hibrit terminal, canli kota ve K0 guvenlik kapisi ekran goruntuleriyle 10 sayfalik PDF olarak GitHub depolarina eklendi.

## v1.6.0 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **Hibrit Gercek Terminal & Tek Tikla Oturumu Devral (`ykt kosu izle` + `devral` / `geri-ver`):**
  - Ortak stream-json bicimleyici `ykt-core::kosu_akis` modulune tasindi ve **`ykt kosu izle <ID> [--takip]`** CLI alt komutu eklendi; `Teknik` kipteki gercek gomulu PowerShell artik ham JSONL yerine renkli, Claude CLI tarzinda okunakli canli cikti gosterir (`Ctrl+C` ile temizce `PS>` satirina doner; raw ESC/kontrol kacislari ve gizli veriler temizlenir).
  - Kosan/bekleyen Claude kartlarina tek tikla **`Oturumu Devral (Claude)`** ve **`Ajana geri ver (Baslat)`** eklendi: ajan guvenle durdurulur, yalitim worktree'si korunur, `devralan: patron` kilidi cift calisma ve `cevapla` cakismasini engeller, PowerShell ortami tum `AJANS_*` / `YKT_*` degiskenlerinden arindirilir ve `Ajana geri ver` acik terminali kapatip ajana kaldigi oturumdan devam etmesini soyler.
- **Silikon Vadisi 2.5D Kampus Peyzaji (`izometrik.rs`):**
  - Gereksiz/sahte bina eklenmeden yalniz gercek holding binalarinin cevresine Apple Park / Bay View tarzinda pahli tas avlu meydani, yuruyus yollari, mimari cim adalari, yansimali havuz, 3 farkli 2.5D agac/cit stili (Kaliforniya selvisi, zeytin/mese taci, saksili simsir), ahsap avlu banklari ve gece sicak isik halkali yol lambalari eklendi (Gece & Gunduz palet uyumlu, 4 kamera acisinda tam derinlik siralamali, bosta **0 FPS**).
- **Guvenli Gelistiriciye Bildir (`ekinsun@yktera.com` + Ekran Goruntusu):**
  - `Ayarlar > Hakkinda > Gelistiriciye bildir` her zaman etkin hale getirildi; yorum kutusu, dosya secici (`GetOpenFileNameW`), panodan yapistirma (`CF_DIB`) ve surukle-birak ile en cok 3 ekran goruntusu eklenebilir.
  - Guvenlik kapisi yalniz **PNG, JPG, JPEG, WEBP** kabul eder (`<= 5 MB` okuma oncesi sinir, symlink reddi, magic-byte + boyut `<= 8192px` dogrulama, EXIF/tEXt/COM ve polyglot son-ek temizligi, PNG piksel yeniden kodlama, sabit `ekran-N` adlandirma, CRLF baslik temizligi ve sifir gomulu sir).
- **Opsiyonel Otomatik Guncelleme & Surum Notlu Bildirim:**
  - `Ayarlar > Surecler` ve `Ayarlar > Hakkinda` altina **`Otomatik guncelle`** anahtari eklendi (varsayilan kapali). Acikken yeni surum resmi HTTPS kaynaktan indirilir, SHA-256 iki kez (yazarken ve baslatmadan once) dogrulanir ve kosan isler bitince otomatik kurulur. Kapaliyken ust seritte **`Yeni surum mevcut`** bildirimiyle kisa degisiklik ozeti + **`Indir ve kur`** / **`Sonra`** dugmeleri gosterilir.
- **Kurulu Tum Motorlar & Antigravity Kotalari (`Kullanim` + `Ayarlar > Butce`):**
  - `Kullanim ve Limitler` ve `Ayarlar > Butce` ekranlari artik yalniz Claude'u degil, `motorlar-onbellek.json`'daki **kurulu tum motorlari** (Claude, Antigravity, kuruluysa Ollama ve Gecit) gosterir; Antigravity icin gunluk havuz sayaclari, UTC sifirlama geri sayimi, aktif rate-limit bekleme kartlari ve elle Antigravity kota/sifirlama kaydi eklendi.
- **Ayarlar Alt Oge Hiyerarsisi + Ust Ogeyi Kapatma & 1 Cumlelik Onay Ozeti:**
  - Ayarlar sol menusunde ust gruplar acik/kapali oku (`▾`/`▸`) ve vurgu seridiyle, alt ogeler ise dikey agac cizgisi + girintiyle net bicimde ayrildi; acik ust gruba tekrar tiklandiginda grup kapanip **Ayarlar Ana Sayfasi** kart gorunumune doner.
  - Sol **Onay bekleyenler** panelinde artik teknik log satiri yerine kartin amacini anlatan **1 cumlelik sade ozet** gosterilir (`ENGEL:` ve acik kararlar oncelikli).

## v1.5.0 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **4'lu Sekme Kalabaliginin Kaldirilmasi -> Tek ve Net `Okunakli | Teknik` 2 Modlu Yapi:**
  - Kart paneli ve `Konusmalar` icindeki kafa karistiran `Sohbet | Ham cikti` alt sekmeleri tamamen kaldirildi; tum uygulamada tek ve net **`Okunakli | Teknik`** kipi kullanilir ([ekran.rs](crates/ykt-holding/src/ekran.rs), [kosu_akis.rs](crates/ykt-holding/src/kosu_akis.rs), [konusmalar.rs](crates/ykt-holding/src/konusmalar.rs), [ayarlar.rs](crates/ykt-holding/src/ayarlar.rs)).
  - **`Okunakli` Mod (Varsayilan — AgentSpace / Linear Tarzi Temiz Patron Gorunumu):**
    - Yan terminal bolmesi, muhendislik dugmeleri (`Duzenle`, `Baska projeye tasi`, `Harcama`, `Kart diff`, `Motor`, `Devret`, `Push izni`) ve ham arac ciktilari tamamen gizlenir.
    - Tek sutunlu ferah yerlesimde yalniz **`ISTENILEN IS`**, **`YAPILANLAR VE SONUC`** (kosarken ajanin sade Turkce canli guncellemeleri), varsa **`SORULAR VE ENGELLER`** ve **`SOHBET GECMISI`** (balon gorunumu) yer alir.
    - Ekranin altinda her zaman gorunur sabit bir **`KARAR VE AKSIYON`** doku bulunur: acik karar secenekleri, yorum/talimat kutusu (`Gonder`, kosarken canli stdin teslimi) ve duruma uygun **`Onayla`**, **`Geri gonder`**, **`Iptal et`** dugmeleri.
  - **`Teknik` Mod (Gercek Gomulu PowerShell ConPTY + Muhendislik Paneli):**
    - Kartin calisma klasorunde (`cwd`) dogrudan **gercek etkilesimli Windows PowerShell ConPTY** oturumu acar; pencere boyutuna gore dinamik yeniden boyutlanir (`ResizePseudoConsole`) ve **5000 satir geri kaydirma** (scrollback) destekler ([konsol.rs](crates/ykt-core/src/konsol.rs), [konsol_ekran.rs](crates/ykt-holding/src/konsol_ekran.rs)).
    - Ust arac cubugunda tek tikla **`Dis PowerShell`** (bagimsiz pencere), **`Claude (--resume)`** (guvenli `session_id` beyaz listesiyle dogrudan PowerShell satirina yazar; [sohbet.rs](crates/ykt-core/src/sohbet.rs)), kosan kartta **`Canli kaydi izle`** ve **`Yeniden baslat`** yer alir.
    - Kart degistirildiginde veya panel kapatildiginda onceki kartin yerel PowerShell sureci otomatik kapatilir (surec birikmesi onlenir; [lib.rs](crates/ykt-holding/src/lib.rs)).
- **Canli Coklu-Model Kota & Kesin Yerel Reset Saatleri (`Kullanim ve Limitler`):**
  - `motor::kota_olayi` artik `rate_limit_event.rate_limit_info.unifiedWindows` altindaki **tum** pencereleri (`five_hour`, `seven_day`, Fable/overage `seven_day_overage_included`, `seven_day_sonnet`, `seven_day_opus` vb.) ayristirir; `butce::yaz_kota` mevcut gecerli pencereleri olcum zamaniyla koruyarak atomik birlestirir ([motor.rs](crates/ykt/src/motor.rs), [butce.rs](crates/ykt/src/butce.rs), [ykt-core/src/butce.rs](crates/ykt-core/src/butce.rs)).
  - `ykt butce --canli --fable` secenegi ve **`Fable Dahil Olc`** dugmesi eklendi; normal `ykt butce --canli` hafif `haiku` yoklamasi yapip son kosulardaki taze ek havuzlari gercek kosu zamani damgasiyla birlestirir ([butce_canli.rs](crates/ykt/src/butce_canli.rs)).
  - `Kullanim ve Limitler` ekraninda her pencere icin hem `%` hem kesin yerel reset tarih/saati + kalan sure (`Sifirlama: 21 Kas 21:10 (4 sa 30 dk)` / ileri sarilmissa `Tahmini sifirlama` / eskiyse `bayat`), altinda **`Model Bazli Haftalik Kullanim`** tablosu (`claude-fable-5-2` fiyat tanimli) ve Antigravity icin seffaf yerel sayac + rate-limit takibi gosterilir ([kullanim_ekran.rs](crates/ykt-holding/src/kullanim_ekran.rs)).

## v1.4.0 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **Secilebilir `Okunakli | Teknik` Anlati Kipi (`~/.ykt/arayuz-anlati.txt`):**
  - Hem **Tahta** ust cubugundan, hem **Kart paneli** basligindan hem de **`Ayarlar > Makine ve surecler > Tema`** altindan tek tikla degistirilebilen kalici **`Okunakli | Teknik`** gorunum kipi eklendi ([lib.rs](crates/ykt-holding/src/lib.rs), [ekran.rs](crates/ykt-holding/src/ekran.rs), [ayarlar.rs](crates/ykt-holding/src/ayarlar.rs)).
  - **Okunakli kip (varsayilan):** Tahta kartlarinda insan okunur baslik one cikar, kritik uyarilar (`takildi?`, `? karar`, bekleme nedeni) korunurken gurultulu teknik rozetler gizlenir; kart panelinde bos `"yok"` satirlari ve bos `Kart diff` satiri gizlenir; yeni acilan `Ajani izle` panelleri varsayilan **`Sohbet`** sekmesinde acilir ([kosu_akis.rs](crates/ykt-holding/src/kosu_akis.rs)).
  - **Teknik kip:** Tahta kartlarinda tum rozet/maliyet/oncelik bilgisi gorunur, kart panelinde tum teknik ozet alanlari gorunur ve yeni acilan `Ajani izle` panelleri varsayilan **`Ham cikti`** sekmesinde acilir (`Terminal` sekme adi gercek ConPTY `Konsol` ile karismamasi icin **`Ham cikti`** olarak netlestirildi; [kosu_akis.rs](crates/ykt-holding/src/kosu_akis.rs), [konusmalar.rs](crates/ykt-holding/src/konusmalar.rs)).
- **3 Saniyede Anlasilan Kart Yonetici Ozeti & Jargon Temizligi:**
  - Kart panelinin en ustunde buyuk insan okunur baslik + kucuk soluk kart kodu ve 4 satirlik sade yonetici ozeti (**`Neden acildi`**, **`Sorumlu`**, **`Durum`**, **`Senden ne bekleniyor`**) yer alir ([ekran.rs](crates/ykt-holding/src/ekran.rs), [sohbet.rs](crates/ykt-core/src/sohbet.rs)).
  - `(kartin Istek bolumu)`, `(AJ4)`, `engel: sinif yok` gibi ic jargonlar ve henuz onay asamasina gelmemis kartlardaki yersiz `"Son kontrol adimlari bolumu bos"` uyarisi kaldirildi ([onay_paneli.rs](crates/ykt-holding/src/onay_paneli.rs)).
- **Karar & Onay Mekanizmasi Duzeltmeleri:**
  - Acik bir `karar` sorusu olan kartta secenek secilmeden kartin kapatilmasi engellendi: cekirdek `sohbet_yaz` reddeder ([kart_yaz.rs](crates/ykt-core/src/kart_yaz.rs)), kart paneli `Onayla` dugmesini gizler ve sol onay paneli **`Karar ver`** gosterir ([onay_paneli.rs](crates/ykt-holding/src/onay_paneli.rs)).
  - `butce-durdu` durumundaki kartlarin dugmesiz kalmasi giderildi (`Geri gonder (bekliyor)` ve `Iptal et` eklendi).
- **Ayarlar > Haftalik Otomatik Durum Raporu Anahtari:**
  - **`Ayarlar > Kota ve butce`** altina **`Haftalik otomatik durum raporu`** ac/kapa anahtari (`rapor_dongu`, varsayilan **acik**) eklendi; `<kok>/ykt.json` (ve varsa `ajans.json`) dosyasina kaydedilir ([ayarlar.rs](crates/ykt-holding/src/ayarlar.rs)).

## v1.3.1 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **Sifir Surtunmeli Varsayilan Ajan Izinleri (Hem 0-dan Kurulum Hem `--yenile`):**
  - `ykt kur` ve `ykt kur --yenile` artik ornek klasorundeki `<kok>/.claude/settings.json` dosyasina (kullanici-genel `~/.claude/settings.json` dosyasini ve YKT disi depolari etkilemeden; bozuk dosyayi ezmeden ve yedek alarak) kapsami daraltilmis `permissions.allow` (`Read`, `Glob`, `Grep`, `ykt` is akisi alt komutlari, yerel `git`, `cargo`, `npm test`, `pytest` — Bash ve PowerShell) ile `permissions.additionalDirectories` (`ornek`, `vault`, `kod`) kurallarini kullanicinin mevcut izin ve `deny`/`ask` tercihlerini ezmeden birlestirir ([kur.rs](crates/ykt/src/kur.rs)). Tum arac cagrilari yine once `ykt-guard.exe kapi` (PreToolUse, K0) kancasindan gecer.
  - Ilk kurulumdaki calisma alani guveni (`guven_isaretle`) artik `kok` ve `app` yaninda `vault` klasorunu de `~/.claude.json` icinde guvenli isaretler (`kod` ust dizini ucuncu taraf repolari otomatik guvenmemek icin disarida tutulur).
  - `guvenli` mod (`acceptEdits`) ek dizin listesine (`ek_dizinler`) `ayar.kod` klasoru de eklendi ([calisan.rs](crates/ykt/src/calisan.rs)).
- **Haftalik Rapor & Temiz Kapanis Duzeltmeleri:**
  - Haftalik durum raporu karti ve taslagi artik eski `ajans plan sapma` yerine `ykt plan sapma` komutunu kullanir ([rapor.rs](crates/ykt/src/rapor.rs)).
  - Calisan dongusunun normal kapanisinda yarim kalan kosu yoksa (`idler.is_empty()`) `durum/olaylar.jsonl` icine sahte `exe-kapandi` alarmi yazilmaz ([calisan.rs](crates/ykt/src/calisan.rs)).
- **0-dan Kurulum Sablon Temizligi:**
  - Ilk sirket `CLAUDE.md` sablonundaki sahte `(ornek) ProjeAdi` satiri kaldirildi (haftalik rapor ajanlarinin olmayan `ProjeAdi` hakkinda soru sormasi onlendi) ve `sablonlar/ornek/kampus.json` icindeki her iki baslangic binasina **`Kahve & Dinlenme`** sosyal odasi eklendi.
- **Okunabilir Ajan Akisi & Arayuz Dili:**
  - `Ajani izle` -> **`Sohbet`** gorunumunde ajanin ve Patron'un mesajlari artik 300 karakterde kesilmez ve satir sonlari korunur (`Kopyala` dugmesiyle birlikte); arac hata sonuclari da genisletildi, boylece ajanin ne dedigini okumak icin `Terminal` gorunumune gecmeye gerek kalmaz ([kosu_akis.rs](crates/ykt-holding/src/kosu_akis.rs)).
  - Arayuzdeki `nihai` ifadeleri (`Patron'un nihai testi`, `nihai surum degil` vb.) daha dogal **`Son kontrol`** / **`kararli surum`** ifadeleriyle degistirildi ([ekran.rs](crates/ykt-holding/src/ekran.rs), [onay_paneli.rs](crates/ykt-holding/src/onay_paneli.rs)).

## v1.3.0 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **Her Binada Sosyal / Takilmalik Alanlar & Bosta Ajan Davranisi:**
  - Yeni olusturulan her binaya (`Islem::BinaEkle`) otomatik olarak **`Toplanti Odasi`** (`tur: "toplanti"`) ve **`Kahve & Dinlenme`** (`tur: "mutfak"`) odalari eklenir ([kampus_yaz.rs](crates/ykt-core/src/kampus_yaz.rs)).
  - 2.5D kat kesitinde artik `mutfak`/`kahve` odalari **espresso bari + kafe masalari**, `dinlenme`/`lobi` odalari **L-koltuk + sehpa + ic mekan bitkisi**, `toplanti` odalari ise **oval cam masa + sandalyeler + is dagitiminda parlak holografik halka** ile cizilir ([izometrik.rs](crates/ykt-holding/src/kampus/izometrik.rs)).
  - **Kideme Gore Masa Mimarisi & Rol/Skill Kisisel Esyalari:** Calisma masalari artik kademeye gore farklilasir (**Holding/GM:** altin seritli buyuk yonetici masasi, panoramik kavisli monitor ve pirinc lamba; **Proje Lideri:** L-bicimli yonetici masasi ve genis uclu monitor; **Uzman:** modern cift monitorlu studyo masasi) ve her kullanilan masanin uzerinde ajanin rol ve skill'lerine ozgu 2.5D kisisel esya (altin kupa/dosya, strateji kuresi, Kanban tableti, PCB devresi, guvenlik kalkani, test kupasi, mini sunucu kulesi, mobil telefon standi, kahve+mekanik klavye veya teknik kitaplar) yer alir.
  - Isi olmayan (`Bosta` / `Uykuda`) ajanlar masalarinda sabit beklemek yerine binanin sosyal alanlarinda (`Kahve molasi`, `Dinleniyor`, `Lobide`) takilir; aktif is baslayinca masalarina yurur ([iso_hareket.rs](crates/ykt-holding/src/kampus/iso_hareket.rs)).
- **Lider Is Dagitimi, Birebir Gorev Teslimi ve Lidere Danisma Hareketleri:**
  - **Coklu is dagitimi (2+ alt kart):** Ekip lideri (`yonetici` / `holding-gm`) **`Toplanti Odasi`** masasi basina gecip isi dagitir (`Is dagitiyor`).
  - **Tekli gorev verme (1 alt kart):** Ekip lideri dogrudan isi verdigi ajanin masasinin yanina giderek gorevi teslim eder (`Gorev veriyor -> <Ad>`).
  - **Lidere soru / onay sorma (`SeniBekliyor` / `onay-bekliyor` / `engel`):** Soru/onay bekleyen ajan liderin odasina/masasinin yanina gidip ziyaretci noktasinda bekler (`Lidere soruyor`), lider ise odasinda kalir.
  - Kat ici tum konum gecisleri koridordan yumusak yuruyusle animasyonlanir ve hedefe varinca yeniden **bosta 0 FPS** kuralina doner.
- **Canli Claude Kota Olcumu (`ykt butce --canli`):**
  - `Kullanim` ve `Ayarlar > Kota ve butce` sayfalarindaki **`Yenile`** dugmesi artik `ykt butce --canli` calistirarak 1 turluk hafif `haiku` sorgusuyla gercek Anthropic `rate_limit_event` yuzdelerini (`Haftalik` + `5 Saatlik` + sifirlanma saatleri) ve kalibrasyon tavanini otomatik ceker ([butce_canli.rs](crates/ykt/src/butce_canli.rs)); taze/kalibrasyonsuz kurulumda uygulama oturum basina bir kez otomatik kendini kalibre eder (`%0 / %?` takilmasi biter).
- **Otomatik `sirket + masa` Esleme (`ev_masa_coz`):** `kadro.json` icinde tam `ev_masa` yolu yazmasa bile kisa `masa` kimligi ve `sirket` bilgisinden ajan otomatik olarak binasina ve masasina yerlestirilir, ayni masa silinmeye karsi korunur ([kampus.rs](crates/ykt-core/src/kampus.rs)).

## v1.2.0 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **2.5D Izometrik 4 Yonlu Kamera Dondurme (`< Sol` / `Sag >`, `Q` / `R`):** Hem dis kampuste hem bina ici 2.5D kat kesitinde 90° adimlarla 4 izometrik bakis acisi (`On 0°`, `Sag 90°`, `Arka 180°`, `Sol 270°`) eklendi ([izometrik.rs](crates/ykt-holding/src/kampus/izometrik.rs)). Binalar, cam kopruler, kopruden suzulen ajanlar, kat odalari, masalar, ajan figurleri ve poligon isabet testi aktif aciya gore gercek zamanli dondurulup derinlik siralanir.
- **Hem 2.5D Hem Klasik Icin Yerinde Duzenleme ve 2.5D Bina Kozmetikleri (`Duzenle (E)`):**
  - 2.5D gorunumde `Duzenle (E)` artik klasik kipe atlamadan dogrudan 2.5D uzerinde acilir.
  - **Dis Kampus 2.5D Duzenleme:** Secili binayi yeniden adlandir, aktif kamera acisina gore ekrana uyumlu tasi (`Sola / Saga / Yukari / Asagi`, `tasima_deltasi`), `Geri al` ve `BinaKozmetik` ile her projenin/sirketin 2.5D mimarisini ozellestir (**Stil:** `Oto | Kule | Pavyon | Studyo`, **Vurgu:** `Oto | Camgobegi | Zumrut | Kehribar | Mor`, **Kat:** `Oto | 1..4`; [kampus_yaz.rs](crates/ykt-core/src/kampus_yaz.rs)). Merkez binasi (`YKT Merkez`) kozmetik/ad/silme degisikliklerine karsi korunur, secim ve kamera duzenleme boyunca korunur.
  - **Bina Ici 2.5D Kat Duzenleme:** Odaya tiklayip secme (duzenleme acikken hizli ajan kartiyla cakismaz), `Otomatik / Elle` yerlesim gecisi, `+ Oda`, `Adlandir`, ekrana gore `Sola / Saga / Yukari / Asagi` tasima, `+ Masa`, `- Masa`, onayli `Oda sil` ve `Geri al`.
- **`Klasik Piksel` Gorunumu ve Acik `Aydinlik / Karanlik` Modu `Ayarlar > Makine ve surecler > Tema` Altinda:**
  - Varsayilan ofis gorunumu **2.5D Izometrik**'tir; ust cubuktaki `2.5D / Klasik` dugmeleri kaldirilip **`Ayarlar > Makine ve surecler > Tema`** altina tasindi (`2.5D Izometrik` / `Klasik Piksel`, `~/.ykt/arayuz-ofis-kipi.txt`; [ayarlar.rs](crates/ykt-holding/src/ayarlar.rs)).
  - Ayni sayfada tum uygulamaya (2.5D Ofis dahil) uygulanan **`Gorunum modu (Aydinlik / Karanlik)`** secimi (`Gunduz`, `Gece`, `Otomatik`) belirgin baslik ve aciklamalarla netlestirildi.
- **Sehir Gorunumu Aktifken Sabit `Tahta | Konusmalar` Gelmez:** `Sehir gorunumu` kapaliyken `Tahta | Konusmalar` yan yana acilmaya devam eder; `Sehir gorunumu` tekrar acildiginda ekranda yalniz bu varsayilan paneller varsa otomatik kapanir ve 2.5D Ofis engelsiz gorunur ([lib.rs](crates/ykt-holding/src/lib.rs)). Kullanicinin actigi `Hafiza` gibi baska paneller veri kaybi olmadan katlanir.

## v1.1.0 (2026-11-21)

### Yenilikler ve Duzeltmeler
- **3 Katmanli 2.5D Izometrik Cam Kule Ofis (`OfisKipi::Izometrik`, varsayilan):** Eski piksel-art haritanin yanina saf 2D `egui::Painter` vektor cizimiyle (3D motor / shader yok) yeni varsayilan **2.5D** Ofis gorunumu eklendi ([izometrik.rs](crates/ykt-holding/src/kampus/izometrik.rs)). Ust cubuktaki `2.5D` / `Klasik` secimi `~/.ykt/arayuz-ofis-kipi.txt` dosyasinda kalici saklanir; `Duzenle (E)` mevcut klasik izgara duzenleyicisine sorunsuz gecer.
  - **Katman 1 (Dis Kampus):** Altin tacli cam kule (`YKT Merkez`) ve kat sayisina olcekli sirket pavyonlari, aktif/onay bekleyen kat isiklari, cam kopruler, yalniz gercek hedef degisiminde kopruden suzulen 2.5D ajan figuru + isik izi ve bina ustu tiklanabilir canli durum kartlari.
  - **Katman 2 (Bina Ici 2.5D Kat Kesiti):** Binaya cift tiklandiginda `kampus.json` odalari cam bolmeli 2.5D kat kesiti olarak acilir (cok katli binalarda kat secici + alt hayalet levhalar); 6 `Durum` + ortogonal `uzak` hologram gorunumu ve `veri.kartlar` (`ust` / `test_edilen` / `test_karti`) uzerinden gercek delegasyon Bezier yaylari cizilir.
  - **Katman 3 (Hizli Ajan Karti):** 2.5D gorunumde ajana sol tiklandiginda (HLD-AJS-0206 guncellemesi, Patron 2026-11-21) tuvali kapatmadan yaninda buzlu cam kontrol karti acilir: **`Canli Izle`** (binadan cikmadan `AjaniIzle` acar), **`Mesaj Yaz`**, **`Karti Ac`** ve **`Motor Degistir`** ([ajan_menu.rs](crates/ykt-holding/src/ajan_menu.rs)); ilk `Esc` karti, ikinci `Esc` binayi kapatir.
- **Bosta 0 FPS Yeniden Cizim & WCAG AA Tema Uyumu:** 2.5D kipte kopru gecisi/kamera hareketi veya odakta kosan is yokken kampus kendi yeniden cizim istemez (`izometrik_cizim_araligi` -> `None`; bosta 0 FPS), aktif kopru gecisinde ~20 FPS (50 ms), odakta kosan iste ~8 Hz (125 ms) calisir. Gece ve Gunduz izometrik paletleri uygulama temasini izler ve WCAG AA (`>= 4.5:1`) kontrast testiyle kilitlidir.

## v1.0.4 (2026-11-20)

### Yenilikler ve Duzeltmeler
- **Sol Menu Ac/Kapa (Toggle):** Sol menude halihazirda ekranda acik/gorunur olan bir bolmeye (`Konusmalar`, `Tahta`, `Projeler`, `Ajani izle` kosan karti izlerken, `Kullanim`, `Hafiza`, `Tarayici`, `Ayarlar`) tekrar tiklandiginda o bolme kapatilir ve kalan bolmeler bosluk birakmadan tam alana genisler ([ekran.rs](crates/ykt-holding/src/ekran.rs)). `Tahta` acikken `Projeler`'e (veya tersine) tiklamak kapatmak yerine diger gorunume gecer; tam ekran modunda arka planda gizli kalan bir bolmeye tiklamak ise o bolmeyi one getirir.
- **Sehir Gizliyken `Ofis` = Varsayilan `Tahta | Konusmalar` (Bos Ekran Yok):** `Sehir gorunumu` gizliyken sol menuden **`Ofis`** sekmesine tiklandiginda (veya gizli tercihli acilista / sehir gizlendiginde acik bolme yoksa) artik bos genel bakis ekrani yerine **`Tahta` (sol) ve `Konusmalar` (sag)** dogrudan yan yana acilir ([lib.rs](crates/ykt-holding/src/lib.rs)). Yalniz `Hepsini kapat` ile tum paneller kapatilirsa acilan genel bakis ekranina tek tik **`Tahta + Konusmalar ac`** dugmesi eklendi.
- **Belirgin Kalici Durum Rozeti:** `Sehir gorunumu` gizliyken ust seritteki `Kosan is: N  |  Patron onayi bekleyen: M  |  Ajan: K` bilgi satiri belirgin cerceveli durum rozeti icinde surekli gorunur kalir ([ekran.rs](crates/ykt-holding/src/ekran.rs)).

## v1.0.3 (2026-11-20)

### Yenilikler ve Duzeltmeler
- **Otomatik Butce Kalibrasyonu & Sakin Arayuz:** `ykt butce` artik kalibrasyonsuz taze kurulumda hata vermez, oturum verilerini sessizce tarar ve ilk gercek Claude Code `rate_limit_event` olcumuyle kendi tavanini otomatik kalibre eder; `%0` / `%5` alti dusuk yuzde olcumleri mevcut gecerli tavani bozmaz (`HAFTA_ESIGI = 5.0`). Calisan dongusu kapaliyken arayuz arka planda 15 dakikada bir sessizce `ykt butce` calistirir. Ust seritteki ve `Kullanim` / `Ayarlar > Kota ve butce` ekranlarindaki sari kalibrasyon uyarilari kaldirildi; elle kalibrasyon `Ayarlar > Kota ve butce` altinda istege bagli acilir bolume (`Elle kalibrasyon (istege bagli)`) alindi.
- **Sade Ust Serit:** Ust seritteki sabit 3'lu butce/limit cubuklari kaldirildi (tum limitler soldaki `Kullanim` sekmesinde). Ust serit tek satirda yalniz onay/kosan/olay cipleri, `Sehir gorunumu` anahtari ve sehir gizliyken kalici `Kosan is: N  |  Patron onayi bekleyen: M  |  Ajan: K` ozet bilgisini gosterir.
- **Sehir Gorunumu Gizliyken Varsayilan `Tahta | Konusmalar`:** `Sehir gorunumu` kapatildiginda (veya gizli tercihli acilista acik panel yoksa) ekran bos kalmaz; `Tahta` ve `Konusmalar` varsayilan olarak yan yana acilir, ozet bilgi satiri gorunmeye devam eder.
- **`Projeler` ve `Tahta` Sekme Duzeltmesi:** Sol menude **`Projeler`**'e tiklamak dogrudan `Proje listesi` (`+ Yeni proje` ve proje kartlari) gorunumunu, **`Tahta`**'ya tiklamak ise Kanban is tahtasini acar.

## v1.0.2 (2026-11-20)

### Yenilikler ve Duzeltmeler
- **Uygulama Ici Tam Yerlesik Bolmeli Pencere Yoneticisi (Serbest Pencere Yok):** `Konusmalar`, `Projeler`, `Kullanim`, `Hafiza`, `Tarayici`, `Ayarlar` ve kart panelleri artik serbest (yuzen) pencere olarak acilmaz; tek panel acikken calisma alanini tam ekran (%100) doldurur, ikinci ve sonraki paneller otomatik yan yana / alt alta bolunur. Baslik surukleyerek hedef bolmenin `Sola / Saga / Uste / Alta` yarisina birakabilir, ortadaki ayiricilari surukleyebilir, baslik dugmeleriyle `Sola / Saga / Alta yasla` veya `Tam ekran` (`Ctrl+Shift+X` / cift tik) kullanabilirsin; bir panel kapatilinca kalan paneller bosluk birakmadan genisler. Sol menudeki `Yerlesim` kismina `Tam ekran`, `Yan yana`, `Alt alta` eklendi (`Kademeli` kaldirildi).
- **Kalici `Sehir gorunumu` Ac/Kapa Anahtari (CPU/GPU Tasarrufu):** Ust seride kaydirmali **`Sehir gorunumu`** anahtar dugmesi eklendi. Gizli konumdayken (veya acik bolmeli paneller ekrani kaplarken) harita cizimi ve 30 FPS yenileme dongusu tamamen durur; secim `~/.ykt/arayuz-harita.txt` dosyasinda kalici olarak saklanir ve gizli modda hafif YKT Holding genel bakis ekrani gosterilir.
- **"Kampus" Ifadesinin Kaldirilmasi:** Kullanici arayuzundeki tum `Kampus` etiketleri kurumsal holding yapisina uygun olarak **`Ofis`** ve **`Sehir gorunumu`** olarak yenilendi.

## v1.0.1 (2026-11-20)

### Yenilikler ve Duzeltmeler
- **Sol Menu > Kullanim Sekmesi (`Ctrl+8`):** Tum yapay zeka motorlarinin 5 saatlik, gunluk ve haftalik kullanim limitleri tek ekranda toplandi: Claude Code (5 Saatlik, Haftalik, ayri Haftalik Fable havuzu ve durdurma esikleri), Antigravity (`Gemini 4 Neon / Carbon / Argon` ve `AGY Claude` 5 saatlik/haftalik dilimleri + gunluk UTC istek sayaclari), aktif rate-limit kota beklemeleri, yerel Ollama durumu, haftalik ajan kullanimi tablosu ve tek tik `"Olcumu yenile"` (`ykt butce`).
- **Kota Olcumu Bayatlama Duzeltmesi (`ykt butce` & `ykt-core`):** Onceki haftalik pencereden kalan `claude-code-rate-limit` veya elle kota olcumlerinin yeni haftada `durum/butce.json` dosyasini dondurup 70+ saatlik eski deger gostermesi giderildi (`elle_korunur` haftalik pencere sinirini denetler, ayni hafta icinde suresi dolan 5 saatlik pencereyi donmadan tazeler ve yeni haftada gecmis `bes_saat_sifirlama` kaydini temizler); taze gercek kota olcumu varken ust seritte eski kalibrasyon yasi uyarisi cikarilmaz.
- **Haritada Gezen Piksel Temizligi (Kampus):** Gokyuzunden gecen kus piksel surusu (`kuslar`) kaldirildi, otopark araclari yalniz aktif is varken (`kosan > 0`) cizilecek sekilde sinirlandirildi ve uzak gorunumde ajanlarin 8x8 renkli kare noktalar yerine gercek piksel-art karakter olarak cizilmesi saglandi.
- **Sol Menu & Ust Bar Kozmetik Duzeltmesi:** Sol menudeki marka satiri (`YKT HOLDING` + 24px logo) `MENU_GENISLIK` (`150px`) icinde sabitlenecek sekilde sinirlandirildi (`set_max_width` + `Truncate`), boylece sol menunun Kampus ust bari ve limit seridinin ustune binip harfleri kesmesi tamamen giderildi.

## v1.0.0 (2026-11-19)

### Yenilikler
- **YKTera / YKT Holding Marka Kimligi & Yeni Logo:** Altin geometrik `Y` monogrami ve elektrik-camgobegi yapay zeka elmas dugumuyle yeni `icon.png` / `icon.ico` / `icon.icns` uygulama simgeleri, sol menu marka rozeti ve `Ayarlar > Hakkinda` logosu tek elden yenilendi.
- **Gomulu Tarayici (Windows Glow + WebView2):** `eframe 0.37` Windows'ta varsayilan `Glow` (OpenGL) cizici + `WS_CLIPCHILDREN` ile gomulu WebView2 sekmeleri tam calisir hale getirildi (OpenGL yoksa otomatik `Wgpu` yedeklemesi); gercek URL'den kilit simgesi, sayfa ici URL senkronizasyonu, `Git` odak korumasi, `baglanti_istendi` CDP kuyruk korumasi, yetim WebView2 temizligi ve siki `localhost`/userinfo URL siniri eklendi.
- **Sade Kampus & WCAG AA Arayuz:** Sehir gorunumunden turuncu/beyaz parcacik yagmuru, konteyner/vinc/forklift/duman/kivilcim ogeleri kaldirildi; araclar yalniz aktif is varken gorunur. Sol menu 6 bolume indi (`Organizasyon` -> `Projeler` ust sekmesi), `Hesap`/`Bulten` kaldirildi, `Maliyet` -> `Kota ve butce` altinda birlestirildi, `"Nagihan"` -> `"Kalite denetimi"` oldu, Gece/Gunduz WCAG AA (`>= 4.5:1`) kontrast oranlari testle kilitlendi.
- **Motor Otomatik Guncelleme (`ykt motor guncelle`):** `claude update` ve `agy update` icin CLI alt komutu, `Ayarlar > Baglantilar > Motorlar > Motorlari guncelle` dugmesi, OS cekirdek `File::try_lock()` kilidi, zaman asiminda `taskkill /T /F` temizligi ve 6 saatlik ayri arka plan guncelleyici eklendi.
- **Tuketim Butcesi Duyarli `Fable` & `Gemini 4 Neon`:** Ayri haftalik Fable havuzu (`hafta_fable_yuzde`, `fable_esik`) arayuze baglandi; derin mimari/kok-neden/guvenlik isleri sayac taze ve koruma sinirinin altindayken `opus -> fable` terfi edilir, kuyrukta kota dolarsa yalniz otomatik terfiler `opus`'a iner (acik Patron secimi korunur). Kataloga `agy-neon-high` (`gemini-4-neon-high`) ve `agy-neon` (`gemini-4-neon-medium`) eklendi (15 model, `-xhigh` destekli).
- **Yayin Hatti (`YKT-Holding-Releases`):** `YAYIN_DEPOSU` `ecankinsundev/YKT-Holding-Releases` olarak yapilandirildi ve `crates/ykt-holding/paket/yayinla.js` ile her surumde kurulum/kullanim rehberi (`README.md`), `CHANGELOG.md`, `latest.json` ve GitHub Release varliklarinin otomatik yayinlanmasi eklendi.
