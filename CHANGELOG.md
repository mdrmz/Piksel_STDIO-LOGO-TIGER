# Değişiklik günlüğü

## v0.13.0 — 2026-11-30
**Hız ve gelişmiş filtre.**
- **Ekranlar arası geçiş hızlandı:** son açılan analizler bellekte tutulur; aynı analiz, ambar ve filtreyle ekran
  değiştirince tablolar yeniden okunmaz, ABC/trend gibi hesaplar yeniden yapılmaz. Panelin aylık grafiği de
  önbelleğe alınır; ay anahtarı üretimi hızlandırıldı. Demo veride panel ilk açılışta ~2,2 sn, sonrakilerde ~0,35 sn.
- **Gelişmiş filtre (ortak üst çubuk):** tarih çubuğuna **Gelişmiş filtre** eklendi: cari (kod ya da ad, virgülle
  birden fazla), ürün, malzeme grubu (çoklu), satış temsilcisi (çoklu) ve iadeleri hesaba katmama. Analiz başına
  saklanır; panel, ABC listeleri, en çok satanlar, kârlılık, depo, temsilci, Excel ve PDF'e uygulanır. Faturalar
  ekranında cari ve ürün aranır. Stok ürün ve gruba göre süzülür. Ürün/cari kartı ve veri kontrolü yalnızca tarih ve
  ambarı kullanır. Açık filtre çubukta rozetle görünür; **Tüm filtreleri kaldır** düğmesi vardır.

## v0.12.1 — 2026-11-30
- **Hizmet faturaları varsayılan olarak dahil:** verilen hizmet faturaları (TRCODE 9) satışa, alınan hizmet
  faturaları (TRCODE 4) alışa sayılır; başlatma ekranındaki kutu artık işaretli gelir, kapatılabilir. Hizmet
  satırlarının hizmet kartı numarası malzeme kartıyla karışmasın diye malzemesiz sayılır. Faturalar ekranındaki
  satış/alış özetleri ve satır dökümü aynı kuralı izler.
- **Faturalar listesi:** Logo'nun KDV hariç net tutarı (`NETTOTAL − TOTALVAT`) ayrı sütun oldu; genel toplamın (KDV dahil) yanında görünür, sıralanabilir.

## v0.12.0 — 2026-11-16
**En çok satanlar:** seçilen tarih aralığında (ör. sadece Ekim) en çok satılan ürünler, kârdan bağımsız.
- Panelde **En çok satılan ürünler** kutusu: "Bu dönemde en çok satılan ürün: …" satırı ve ilk 10 ürün; **Tutara göre**
  (net satış TL) ya da **Adede göre** (net satılan miktar). Üstte **En çok satanlar** düğmesi tüm listeyi açar: net
  satış, net miktar, iade miktarı, ortalama fiyat, fatura ve müşteri sayısı, ciro payı, son satış, brüt kâr, marj ve
  **Kâr sırası** (aynı ürün kârlılığa göre ABC'de kaçıncı). Arama kutusu ve **Excel'e indir** (tutara ve miktara göre
  iki sayfa). Tarih filtresi ve ambar seçimi uygulanır.
- Neden: ABC varsayılan olarak **kârlılığa** göre sıralı olduğundan listenin başı en çok kâr getiren üründü, en çok
  satılan değil; ayrıca maliyeti bilinmeyen ürünler (alışı başka firmada ya da dönemde kalan) kâr ABC'sine hiç
  girmiyordu. En çok satanlar listesinde bu ürünler de var (kâr sütunu boş).
- Ürün ABC ekranında bu fark yazıyor ve kâr ABC'sine girmeyen ürünlerin sayısı ve satış tutarı gösteriliyor
  (müşteri ABC'sinde de).
- Excel raporuna **En Çok Satanlar** sayfası (Özet'ten hemen sonra).

## v0.11.0 — 2026-11-16
Karşılaştırmalar: dönem/yıl, cari ve firma. Panelde **Karşılaştır** düğmesi.
- **Dönem / yıl karşılaştırma:** iki tarih aralığı yan yana. Hazır seçimler verinin kapsadığı tarihlere göre çıkar:
  bu yıl başından bugüne ↔ geçen yılın aynı dönemi, tam yıllar, son 12 ay ↔ önceki 12 ay, son ay ↔ geçen yılın aynı
  ayı; ya da iki aralık elle seçilir. Özet (net satış, iade, brüt kâr, marj, fatura, müşteri, ürün, alış) fark ve
  % değişimle; aylık tablo ve grafik; ürün, cari, malzeme grubu, ambar ve temsilci kırılımı. Her kayıt **Yeni**,
  **Kaybedildi**, **Arttı**, **Azaldı** olarak işaretlenir. **Farkı kim oluşturdu?** kutusu müşteri ve ürün
  bazında net satış farkını yeni gelen + artan − azalan − kaybedilen olarak böler; ürünlerde fark ayrıca **miktar
  etkisi** (daha çok/az adet) ve **fiyat etkisi** (birim fiyat değişimi) olarak ayrılır. Dönemlerin uzunluğu farklıysa
  ya da dönemin bir kısmı yedekte yoksa uyarı verir. Yıl yıl ayrı açılmış Logo firmaları tek analizde birleştirilince
  yıllar burada karşılaştırılır. Tamamı Excel'e iner (Özet, Aylık, Ürün, Cari, Grup, Ambar, Temsilci sayfaları).
- **Cari karşılaştırma:** 2–4 cari yan yana: net satış, ciro payı, fatura, ortalama fatura, ürün çeşidi, iade,
  brüt kâr, marj, ilk/son alım; aylık tablo ve grafik; her birinin en çok aldığı ürünler, ortalama birim fiyatları ve
  aynı ürünü farklı carilerin kaçtan aldığı (fiyat farkı). Cari kartında **Başka carilerle karşılaştır** düğmesi.
  Ekranın üstündeki tarih filtresi uygulanır. Excel.
- **Firma karşılaştırma:** önceki analizlerden 2–4 Logo firması yan yana: özet göstergeler, aylık satış, en çok
  satan ürünler, en büyük müşteriler, malzeme grupları, ambarlar, temsilciler; **ortak müşteriler** (ada göre;
  "Ltd. Şti.", "A.Ş." ve Türkçe karakter farkları yok sayılır) ve **ortak ürünler** (koda göre, ortalama fiyatlarıyla).
  Varsayılan olarak firmaların ortak tarih aralığı kullanılır. Ana sayfada **Firmaları karşılaştır**. Excel.

## v0.10.1 — 2026-11-16
- **Linux/macOS (Docker): tarayıcıdan seçilen yedek açılamıyordu** ("Cannot open backup device … Operating system
  error 5 (Access is denied)"). Yüklenen dosya yalnızca sahibinin okuyabildiği izinle konteynerin klasörüne
  taşınıyordu; konteynerdeki SQL Server başka kullanıcıyla çalıştığı için okuyamıyordu. Dosyaya artık okuma izni
  veriliyor (kopyalanan yedeklerde de). Hata mesajındaki "Windows:" ifadesi kaldırıldı.

## v0.10.0 — 2026-11-16
Rakamların nereden geldiğini satır satır gösteren döküm ve otomatik güncelleme.
- **Fatura satırları ekranı ("rakamlar nereden geliyor"):** tüm faturaların tüm satırları tek listede. Her satırda
  tarih, fatura, cari, malzeme, ambar, satır tipi, miktar ve Logo'nun ham alanları (`PRICE`, `TOTAL`, `DISTDISC`,
  `VATMATRAH`) ile programın kullandığı tutar, **hesaba giren tutar** (iadeler eksi) ve hesaba girmiyorsa nedeni
  (iptal, indirim/masraf satırı, transfer, hesaplama dışı…) yazar; Logo'da bulmak için tablo adı + `LOGICALREF`.
  Üstte **Hesap** kutusu: satış satırları − iade satırları = net satış, alış − alış iadesi = net alış; filtre yokken
  paneldeki rakamın kendisi. Yanında hesaba girmeyen satırlar nedenlerine göre adet ve tutarıyla.
  Faturalar ekranındaki tüm filtreler (tarih, cari, ürün, fatura no, ambar, tür) ve "sadece hesaba girenler /
  girmeyenler" seçimi; sütunlara göre sıralama. **Excel'e indir**: Hesap + tüm satırlar (ham alanlarla) tek dosyada.
  Panelde **Bu rakamlar nereden geliyor?** bağlantıları, Faturalar ekranında **Satır satır döküm** düğmesi.
  Fatura detayında da her satırın `TOTAL` / `DISTDISC` / `VATMATRAH` değeri görünür; Faturalar Excel'inin satır
  sayfasına da eklendi. Ham alanlar yeni analizlerde okunur; önceki analizlerde hesap yine doğru, ham alanlar boştur.
- **Otomatik güncelleme:** program açılışta (en fazla 6 saatte bir) GitHub'daki en son sürüme bakar. Yeni sürüm varsa
  arka planda indirir, GitHub'ın verdiği SHA-256 ile doğrular ve hazırlar; program bir sonraki açılışında kendini
  günceller. Beklemek istemeyenler için sayfanın üstünde **Şimdi güncelle** düğmesi. Analizler, ayarlar, API anahtarı
  ve SQL Server kurulumu korunur. Windows'ta küçük bir betik program kapanınca klasörü değiştirip yeni sürümü açar;
  macOS/Linux'ta aynı pencerede yeni sürüme geçilir. Değiştirme yarıda kalırsa eski sürüm geri konur; açılışta en
  fazla iki kez denenir. İnternet yoksa sessizce atlanır. **Ayarlar** sayfasında kurulu/en son sürüm, **Şimdi kontrol
  et** ve **Otomatik güncelle** seçeneği. Kaynak koddan (git) çalışırken **git pull ile güncelle** düğmesi çıkar.
  Program yazılamayan bir klasördeyse (ör. Program Files) indirme sayfasına yönlendirilir.
- Faturalar ekranında üstteki tarih çubuğunun kutuları tam genişliğe yayılıyordu; düzeltildi.

## v0.9.0 — 2026-11-14
Tüm ekranlarda tarih filtresi, Logo ile farklı faturaların nedeni, "nan" görünen yerlerin temizlenmesi.
- **Tarih filtresi (her ekranda):** sayfanın üstündeki çubuktan başlangıç–bitiş tarihi seçilir ya da hızlı düğmelerle
  (yıllar, son 12 / 6 / 3 ay, son ay, son çeyrek) bir kez seçilir; panel, ABC listeleri, ürün ve cari kartları,
  Faturalar, Veri kontrolü, Excel raporu, PDF özet, Power BI paketi ve yapay zekâ aynı aralığı kullanır. Seçim analizle
  birlikte saklanır; **Tüm tarihler** ile kaldırılır. Stok ve cari bakiye/alacak son durumdur (süzülmez). Müşteri kaybı,
  ölü stok ve sipariş önerisi bitiş tarihine kadarki geçmişe bakar. "Geçen yılın aynı dönemi" karşılaştırması seçilen
  aralığın bir yıl öncesiyle yapılır; veri o dönemi kapsamıyorsa yanıltıcı olmasın diye gösterilmez.
- **Veri kontrolü sayfası** (panelde **Veri kontrolü** düğmesi ve uyarı kutusu):
  - **Logo ile farklı faturalar** ve her birinin otomatik bulunan nedeni: masraf satırı, iptal edilmiş satır, dağıtılmamış
    dip indirim, KDV tevkifatı (oranıyla), ek vergi, satırı yedekte olmayan fatura, yuvarlama ya da "açıklanamadı".
    Her nedenin analize etkisi (ör. "Etkisi yok", "Ciroda eksik") yazar. Fatura detayında da neden gösterilir.
  - **Logo ile sağlama köprüsü:** Logo başlık toplamı → satır toplamı → analize alınmayan satırlar → hesaplama dışı →
    programdaki net satış.
  - **Eksik / boş veriler:** carisi seçilmemiş (perakende/kasa) satışlar, kartı yedekte olmayan cari ve malzemeler,
    maliyeti bulunamayan satışlar, miktarı 0 olan satırlar, tarihi okunamayan satırlar, grubu/şehri boş kartlar,
    temsilcisi atanmamış satışlar, Logo toplamı boş faturalar, eksi stok, adı tanımsız ambar. Her biri için adet,
    tutar, ekranda neye yol açtığı ve kayıtların listesi. Hepsi tek Excel dosyasına iner.
- **"nan" düzeltmesi:** Logo'da cari seçilmeden kesilen (perakende) faturalar ve kartı silinmiş cari/malzemeler
  listelerde ad, şehir ve grup yerine "nan" yazdırıyordu. Artık "(Cari seçilmemiş — perakende/kasa satışı)",
  "(Cari kartı yedekte yok — Logo ref N)" gibi açıklayıcı adlarla görünür, kartları açılır. Boş sayısal alanlar
  (ör. maliyeti bilinmeyen üründe marj) hiçbir ekranda "nan" / "None" yazmaz, boş kalır. Önceki analizler de açılırken
  kendiliğinden düzelir.
- Yeni analizlerde fatura başlığındaki masraf (`TOTALEXPENSES`) ve ek vergi (`TOTALADDTAX`) toplamları da okunur;
  Logo farkının nedeni daha kesin bulunur.
- Veri notlarında "Faturalanmamış irsaliye satırı: None" yerine ayarın ne olduğu yazıyor.

## v0.8.3 — 2026-11-14
- Eski sürümle (v0.7.0 öncesi) oluşturulmuş analizlerde fatura dökümü, Faturalar ekranı ve hesaplama dışı bırakma
  sessizce gizleniyordu. Artık panelde bunun nedeni ve çözümü (yedeği yeniden açıp analizi baştan oluşturmak) açıkça
  yazıyor; toplam kutuları her zaman tıklanabilir ve eski analizde aynı açıklamayı gösterir.

## v0.8.2 — 2026-11-14
- **Faturaları toplu hesaplama dışı bırakma:** Faturalar ekranında her satırın başında kutucuk var. İşaretleyip
  **İşaretlileri çıkar** ile, ya da filtreleyip (tarih, cari, ürün, tür, fatura no, ambar) **Filtredeki faturaların
  hepsini çıkar** ile toplu çıkarılır; aynı şekilde toplu geri alınır. İsteğe bağlı "neden" notu yazılabilir.
  Filtre yokken "hepsini çıkar" sunulmaz (yanlışlıkla her şeyi çıkarmamak için).
- Hesaplama dışı sayfası: düşülen toplam tutar, faturaların tarihi ve carisi, **Tüm faturaları geri al** düğmesi;
  çok sayıda kayıtta da hızlı açılır.

## v0.8.1 — 2026-11-14
- **Toplamlar tıklanabilir:** paneldeki Net satış, Fatura sayısı ve Net alış kutularına tıklayınca o toplamı oluşturan
  faturalar tek tek açılır (üstteki toplam panelle aynıdır). Ürün kartı, cari kartı ve ay detayındaki Net satış kutusu da
  aynı şekilde o ürünün / carinin / ayın faturalarına gider. Müşteri / ürün kutusu müşteri listesini açar.

## v0.8.0 — 2026-11-13
Ürün ve cari kartları, aya tıklayıp içine inme, hesaplama dışı bırakma.
- **Ürün kartı:** panelde ya da listelerde bir ürüne tıklayınca açılır (ya da arama kutusundan). Aylara göre satış
  (miktar / tutar / kâr / birim fiyat) tıklanabilir grafikle; bir aya tıklayınca **o ay bu ürünü hangi müşteriler
  aldı** açılır. Hangi firmaya ne kadar satıldığı, müşteri bazında birim fiyat (ortalamanın %10 altı kırmızı),
  ay ay satış ve alış fiyatı, kimden alındığı.
- **"Ne zaman satılmış, neden?" bulguları** (otomatik): en çok gittiği aylar ve o ayın nedeni (tek müşteri mi, yayılmış mı,
  fiyat düşük müydü), her yıl tekrarlayan mevsim, tek müşteriye bağımlılık, son 6 ayın önceki 6 aya göre artışı/düşüşü
  ve bunun hangi müşterilerden geldiği, aylardır satılmayan ürün, marj erimesi (alış fiyatı artmış, satış fiyatı
  yetişmemiş), ortalamanın çok altında fiyat alan müşteri. Bulgular verideki örüntülerden çıkar; kampanya, ihale gibi
  dış nedenleri bilemez.
- **Cari kartı:** aynısının müşteri tarafı: aylara göre alım, bir aya tıklayınca o ay ne aldığı, aldığı ürünler ve
  diğer müşterilere göre fiyat farkı, malzeme grubu dağılımı, alacak, bulgular.
- **Ay detayı:** panelde aylık grafiğin altındaki ay düğmeleri. O ayın satışını hangi cariler ve ürünler oluşturdu;
  önceki aya ve geçen yılın aynı ayına göre farkı en çok artıran / düşüren müşteriler.
- **Hesaplama dışı bırakma:** seçilen cariler (cari kartından ya da kod listesiyle) ve tek tek faturalar (fatura
  detayından) ciro, kâr, ABC, kartlar, Excel, Power BI paketi ve yapay zekâ cevaplarından çıkarılır. Hiçbir şey silinmez,
  geri alınabilir; panelde kaç kaydın ve ne kadar tutarın düşüldüğü yazar. Stok ve cari bakiye/alacak etkilenmez.
  Hariç tutulan faturalar fatura listesinde "hariç" işaretiyle durur.
- **Arama:** panelde ürün ya da cari arama kutusu.
- **Power BI raporu:** üç yeni sayfa. **Ürün Detay** ve **Cari Detay** (soldan ürün/cari seçilir; aylık grafik, ay ay
  tablo, hangi firmaya/hangi ürün tablosu) ve **Aylık Detay** (aylık grafik + cariler + ürünler). Grafikte bir aya
  tıklanınca sayfadaki tablolar o aya süzülür. Yeni ölçüler: Ortalama Birim Fiyat, Ürün Çeşidi.
- **Excel raporu:** **Ürün-Cari** (hangi ürün hangi firmaya ne kadar), **Ürün Aylık** ve **Cari Aylık** sayfaları.
- Listelerdeki ürün ve müşteri adları artık kartlarına gider; faturalarına kartın içinden ya da "Faturalar ›" ile ulaşılır.

## v0.7.1 — 2026-11-13
- **ABC artık kârlılığa göre:** ürün ve müşteri ABC'sinde A sınıfı, tahmini brüt kârın çoğunu (ilk %80) getirenlerdir
  (önceden net satış tutarına göreydi). Panelde ve tam listede brüt kâr, marj, net satış ve maliyet birlikte görünür;
  ciroya göre sınıf da yanında durur. Kârı sıfır ya da eksi olanlar listenin sonunda **zarar** işaretiyle yer alır.
  **Ciroya göre** düğmesiyle eski görünüme geçilir. Maliyet verisi olmayan yedeklerde ABC ciroya göre kalır.
- Maliyet, her satış için o tarihteki son alış fiyatıdır (tahmini); hiç alış/devir kaydı olmayan ürünler kâr ABC'sinde
  yer almaz.
- Excel raporunda **Ürün ABC (Kâr)** ve **Müşteri ABC (Kâr)** sayfaları öne eklendi; eski sayfalar
  **Ürün ABC (Ciro)** / **Müşteri ABC (Ciro)** adıyla duruyor. Tedarikçi ABC alış tutarına göredir.
- PDF özet, Power BI raporu ve yapay zekâ özeti şimdilik ciroya göre ABC kullanmaya devam ediyor.

## v0.7.0 — 2026-11-13
Faturaları tek tek görme, filtreleme ve Logo ile sağlama.
- **Faturalar ekranı** (panelde **Faturalar** düğmesi): yedekteki tüm faturalar (iptaller dahil) tek tek listelenir.
  Filtreler: tarih aralığı, fatura türü (satış, satış iadesi, satınalma, iade, hizmet), cari, ürün, fatura/belge no,
  ambar, durum (iptal, Logo toplamıyla farkı olan, analize alınmayan satırı olan). Sütun başlığına tıklayarak sıralama.
  Üstte filtreye uyan faturaların toplamı (net satış, net alış, Logo genel toplam).
- **Logo ile sağlama:** her faturada Logo'nun kendi başlık toplamları (`NETTOTAL`, `TOTALVAT`) ile programın satırlardan
  hesapladığı KDV hariç tutar yan yana; fark varsa kırmızı. Her fatura ve satır, Logo'da bulunabilmesi için tablo adı
  (`LG_001_01_INVOICE`, `LG_001_01_STLINE`) ve `LOGICALREF` ile verilir.
- **Fatura detayı:** faturaya tıklayınca satırları açılır: ürün, miktar, birim fiyat, indirimli net birim fiyat, tutar.
  Analize alınmayan satırlar nedeniyle birlikte gösterilir (iptal, indirim/masraf satırı, transfer…).
- **ABC'den faturalara:** panelde ve yeni **tam ABC listesi** sayfalarında (ürün, müşteri, tedarikçi; arama ve sınıf
  filtresi) bir ürüne ya da müşteriye tıklayınca o tutarı oluşturan faturalar açılır; ürünün faturalardaki toplamı
  ABC'deki tutarla aynıdır (testlerde her kalem için doğrulanır).
- **Excel:** filtrelenmiş fatura listesi ve satırları Excel'e iner; Excel raporuna **Faturalar** ve **Fatura Satırları**
  sayfaları eklendi (filtreli başlıklar).
- Anonimleştirme açıkken yapay zekâ fatura açıklaması sütununu (serbest metin) okuyamaz.
- Önceki sürümlerle oluşturulmuş analizlerde fatura listesi yoktur; yedeği yeniden açıp analizi baştan oluşturun.

## v0.6.5 — 2026-11-13
- **Düzeltme:** tarayıcıdan seçilen yedek v0.6.2'den beri SQL Server'ın klasörüne kopyalanmak yerine taşınıyordu.
  Windows aynı diskte taşınan dosyanın eski (kullanıcı klasörü) izinlerini koruduğu için SQL Server dosyayı
  okuyamıyor, "Operating system error 5 (Erişim engellendi)" veriliyordu. Taşınan ve kopyalanan yedeğin izinleri
  artık yeni klasörden yeniden alınır ve SQL Server servisine açıkça okuma izni verilir; izin verilemezse taşıma geri
  alınıp kopyalanır.
- Yine de erişim engellenirse izin düzeltilip bir kez daha denenir. Olmazsa "dosya bozuk olabilir" yerine erişim
  sorunu olduğu ve ne yapılacağı söylenir.

## v0.6.4 — 2026-11-13
- **Düzeltme:** v0.6.3'teki "C: doluysa başka diske geç" kontrolü SQL Server'ın `DATA` klasörünün boş alanını
  ölçmeye çalışıyordu. Bu klasöre normal kullanıcı erişemediği için ölçüm sessizce başarısız oluyor ve kontrol
  atlanıyordu; geri yükleme SQL Server'ın 3257 "insufficient free space" hatasıyla düşüyordu. Boş alan artık sürücü
  kökünden (`C:\`) ölçülür.
- **Ek güvence:** SQL Server yine de 3257 hatası verirse program geçici veritabanını yeri olan diğer diske
  (`D:\LogoAnalizVeri\veri`) açıp bir kez daha dener. Hiçbir diskte yer yoksa gereken alanı ve diğer disklerin boş
  alanını söyler.
- README'deki sorun giderme satırında yol düzeltildi.

## v0.6.3 — 2026-11-13
- **C: dolu, başka disk boşsa kendiliğinden oraya geçer.** Yedeğin SQL Server için kopyası ve geri yüklenen
  geçici veritabanı, C: sürücüsünde yer yetmiyorsa yeterli boş alanı olan diğer sabit diske
  (`D:\LogoAnalizVeri\yedek` ve `D:\LogoAnalizVeri\veri`) konur; SQL Server servisine o klasör için izin verilir.
  Ayar gerekmez; iş bitince oradaki geçici dosyalar da silinir. Firmanın kendi yedek dosyasına dokunulmaz.
- Kural: C: hem kopyayı hem açılmış veritabanını rahatça alıyorsa her şey eskisi gibi C:'de kalır; almıyorsa en boş
  disk seçilir. Hiçbir diskte yer yoksa ne kadar yer açılması gerektiği söylenir.

## v0.6.2 — 2026-11-13
Disk alanı: "No space left on device" (Errno 28) hatasına yol açan durumlar giderildi.
- **Tarayıcıdan yüklenen yedek artık diskte bir kez yer kaplar.** Önce Windows'un geçici klasörüne, sonra programın
  klasörüne, sonra da SQL Server'ın klasörüne kopyalanıyordu (yedeğin 3 katı). Artık doğrudan programın klasörüne
  yazılır ve SQL Server'ın klasörüne kopyalanmadan taşınır (aynı sürücüde anında).
- **Geri yüklemeden önce yer kontrolü:** yedeğin açılmış hâlinin boyutu (sıkıştırılmış yedeklerde `.bak`'tan kat kat
  büyük olabilir) boş alanla karşılaştırılır; yetmiyorsa "X GB gerekiyor, C: sürücüsünde Y GB boş" denir.
- Kopya sığmıyorsa ya da yarıda kalırsa yarım dosya silinir ve yedek bulunduğu yerden okunur (önceden yarım kopya
  diskte kalıyor, ardından bir klasörde daha deneniyordu).
- **Önceki denemelerden kalan artıklar temizlenir:** program kapatıldığında ya da çöktüğünde silinemeyen
  `LOGOANALIZ_XXXXXXXX` geçici veritabanları, yedek kopyaları ve yarım yüklemeler bir sonraki yedek açılışında silinir.
- Geri yükleme yarıda kalırsa geçici veritabanı ve kopya hemen silinir.
- Yükleme sırasında disk dolarsa anlaşılır mesaj (507) çıkar ve yarım dosya silinir.
- Tarayıcı yüklemeyi yarıda keserse (Werkzeug `ClientDisconnected`) de v0.6.1'deki açıklayıcı mesaj gösterilir ve
  yarım dosya hemen silinir (v0.6.1 bu durumu yakalamıyordu).

## v0.6.1 — 2026-11-13
- Yedek tarayıcıdan yüklenirken yarıda kesilirse (dosya seçildikten sonra değişti/kilitlendi, USB/ağ sürücüsü
  okunamadı, sayfa yenilendi) artık boş "Bad Request" sayfası yerine nedenini ve çözümünü anlatan bir hata sayfası
  çıkar: dosyanın tam yolunu yazmak. Olay tanılama günlüğüne de yazılır.
- Ana ekranda Başlat'a basılınca düğme kilitlenir ve "Yedek yükleniyor (… MB)" yazar; ikinci tıklama yüklemeyi kesmez.

## v0.6.0 — 2026-11-13
- **İki yedek birlikte:** Logo'nun firma tanımlarını ayrı bir sistem veritabanında (`LOGODB`) tuttuğu kurulumlarda
  firmadan iki `.bak` gelir. Ana ekranda **İkinci yedek var mı?** alanından ikisi birlikte seçilir; program ikisini de
  geri yükler ve tek kaynak gibi okur. Hangisinin firma verisi, hangisinin LOGODB olduğunu içeriğinden kendisi anlar,
  sıra önemli değildir. Firma adları (`L_CAPIFIRM`), dönem tarihleri (`L_CAPIPERIOD`) ve ambar adları (`L_CAPIWHOUSE`)
  LOGODB'den gelir.
- **Yıl yıl ayrı açılmış firmalar tek analizde:** firma seçim ekranında birden fazla firma işaretlenebilir
  (ör. 001 = 2024, 002 = 2025). Seçilen firmalar birleştirilir: müşteri ve malzemeler **koduna** göre eşleştirilir
  (her firmada iç numaralar farklıdır), satış/alış/kâr tüm yıllardan toplanır, geçen yıla göre karşılaştırma yıllar
  arasında çalışır, maliyet önceki yılın alışlarından devam eder. Stok ve cari bakiye en yeni firmanın son döneminden
  alınır. Tarih aralıkları çakışırsa (çift sayım riski) ya da firmalar neredeyse hiç ortak cari kodu paylaşmıyorsa
  (farklı şirket olabilir) panelde ve veri notlarında uyarı çıkar. Tek firma seçildiğinde sonuçlar değişmez.
- **Ambar (depo) bazında görünüm:** panelin üstünde ambar seçici (Tüm ambarlar / MERKEZ DEPO / …). Bir ambar seçilince
  bütün panel — ciro, fatura, müşteri, ürün ABC, kâr, aylık grafik, alış, stok, ölü stok, sipariş önerisi — yalnızca
  o ambardan çıkan/giren hareketlerle hesaplanır; Excel raporu ve PDF özet de o ambar için iner. Cari bakiye/alacak
  ambara bağlı olmadığından tüm firmayı gösterir.
- Depo tablosu genişledi: ambar başına fatura sayısı, ortalama fatura, müşteri, ürün çeşidi, iade, kâr marjı, stok.
  Panelde her ambarın en çok çıkan 10 ürünü.
- Excel: **Ambar-Ürün** (hangi ambardan hangi ürün ne kadar çıktı, tam liste) ve **Ambar Aylık** sayfaları.
- Power BI raporuna **Ambar** sayfası: ambar dilimleyicisi, ambar bazında aylık satış, fatura özeti ve ambar × ürün tablosu.
- Yapay zekâ anonimleştirmesi ve tanılama paketi birleştirilen tüm firmaların adlarını gizler.
- Yalnızca LOGODB seçilirse program "firma verilerinin olduğu yedeği de ekleyin" der.
- **Firma seçim ekranı:** çok firmalı yedeklerde arama kutusu; dönemlerin tarih aralığı; birden çok firma varsa hiçbiri
  önceden seçili gelmez, seçilen firma vurgulanır ve "sadece bu firmanın verileri analiz edilir" yazar. LOGODB'de tanımlı
  olup yedekte verisi olmayan firmalar ayrıca listelenir.
- İkinci yedek açılamazsa ilk yedekten oluşturulan geçici veritabanı da silinir.
- Entegrasyon testine gerçek SQL Server'da iki ayrı `.bak` ile uçtan uca adım eklendi.

## v0.5.0 — 2026-11-11
- **Hazır Power BI raporu:** panelde **Power BI raporu aç** düğmesi. Program beş sayfalık raporu (Özet, Kârlılık,
  Alacak, Müşteri ve Temsilci, Stok) model, ilişkiler ve ölçüleriyle birlikte kendisi üretir ve Power BI Desktop'ta
  açar; veriler açılışta kendiliğinden yüklenir, elle tablo bağlamak gerekmez. Windows'ta Power BI Desktop
  (ücretsiz) kurulu olmalıdır; kurulu değilse program bunu söyler.
- Power BI paketi (zip) artık bu hazır raporu (`LogoTigerAnaliz_Rapor.pbit`) da içerir.

## v0.4.0 — 2026-11-11
Altı yeni analiz ve PDF yönetici özeti. Hepsi `.bak` içindeki Logo tablolarından çıkar; ek veri gerekmez.
- **Kârlılık:** ürün, müşteri ve malzeme grubu bazında tahmini brüt kâr ve marj. Maliyet, her satışa o tarihten
  önceki en son alış (yoksa devir/üretim girişi) birim fiyatı atanarak hesaplanır ("son alış maliyeti").
  Logo'nun maliyetlendirme servisinin çalıştırılmış olması gerekmez; sonuç yönetim amaçlı tahmindir, muhasebe kârı değildir.
- **Alacak / borç yaşlandırma:** cari hareketlerden (`CLFLINE`) bakiye ve 0-30 / 31-60 / 61-90 / 91-180 / 180+ gün
  dilimleri (ödemeler en eski kayıttan düşülür — FIFO), ortalama tahsilat süresi.
- **Satış temsilcisi performansı:** temsilci bazında net satış, pay, fatura, müşteri, iade, tahmini kâr (`LG_SLSMAN`).
- **Müşteri kaybı:** kendi ortalama alım aralığının 3 katı (Kayıp) ya da 2 katı (Risk) süredir alım yapmayan müşteriler.
- **Sipariş önerisi:** son 90 günün satış hızına göre stoğu 15 günden az yetecek ürünler ve 45 günlük ihtiyaca
  tamamlayan miktar; son tedarikçi ve tahmini tutar.
- **Depo (ambar) kırılımı:** ambar bazında satış, stok kalemi ve stok değeri (`L_CAPIWHOUSE`).
- **PDF yönetici özeti:** tek sayfa A4; temel göstergeler, aylık grafik, ilk 5 ürün/müşteri, alacak yaşlandırma ve
  kural tabanlı "Öne çıkanlar".
- **Panel:** yeni göstergeler, "Öne çıkanlar" ve yukarıdaki analizlerin tabloları. **Excel raporu:** 9 yeni sayfa.
  **Power BI paketi:** `fact_cari_hareket`, `dim_temsilci`, `dim_ambar`, `stok_ambar`, `malzeme_maliyet` ve hazır
  analiz tabloları; brüt kâr ve cari bakiye DAX ölçüleri. **Yapay zekâ:** yeni analizler özetine ve şemaya eklendi;
  satış temsilcisi adları da takma adla (`Temsilci-01`) gider.
- Önceki sürümle oluşturulmuş analizler açılmaya devam eder; yeni bölümler için yedeğin yeniden analiz edilmesi gerekir.
- **Düzeltme:** panel sayfasının sekme başlığına betik kodu karışıyordu.
- Demo veriye cari hareketler, satış elemanları ve ikinci ambar eklendi (satış rakamları değişmedi).

## v0.3.2 — 2026-11-10
- **Düzeltme (Windows):** SQL Server Express otomatik kurulumu, program yönetici olmadan açıldığında
  `WinError 740 — İstenen işlem için yükseltme gerekiyor` hatasıyla duruyordu. Microsoft'un önyükleyicisi
  (`SQL2022-SSEI-Expr.exe`) yönetici izni istiyor; medya indirme ve dosya açma adımları artık kurulumla birlikte
  yönetici betiğinde çalışıyor. Sonuç: tek bir UAC penceresi ("Evet"), programı yönetici olarak açmaya gerek yok.

## v0.3.1 — 2026-11-06
- **Tanılama paketi:** hata ekranında ve sayfa altında "Tanılama paketi" düğmesi. Günlükler, sürüm, SQL Server/Docker
  durumu ve analizlerin sadece meta bilgisi; müşteri verisi, firma ve kullanıcı adları içermez.
- İşlem günlüğü artık diske de yazılıyor (`LogoAnaliz/gunluk.txt`); beklenmeyen hatalar ayrıntısıyla kaydediliyor.
- Test: entegrasyon testi artık paketlenmiş programı (exe) da derleyip Windows ve Linux'ta
  `.bak → analiz → Excel / Power BI / YZ paketi` akışını baştan sona sınıyor.

## v0.3.0 — 2026-11-06
- **Yapay zekâ:** Gemini, DeepSeek, OpenAI ve Claude API desteği; model güncel listeden otomatik seçilir.
  - Panelde "Yapay zekâya sor": gerekirse salt-okur SQL ile veriye bakan çok turlu soru-cevap.
  - "Yönetici yorumu": Excel raporuna "YZ Yorumu" sayfası.
  - **Claude Desktop bağlantısı (MCP):** Claude Pro aboneliğiyle ek ücret olmadan; tek tıkla kurulum.
  - **Yapay zekâ paketi:** ChatGPT Plus vb. sohbetlere sürüklenecek özet + CSV + hazır ilk mesaj.
  - **Anonimleştirme** (varsayılan açık): cari/firma adları yapay zekâya takma adla gider.
  - API anahtarı diskte şifreli.
- Geçen yılın aynı dönemine göre müşteri/ürün karşılaştırması.

## v0.2.1 — 2026-11-06
- Linux/Docker: Docker yok / kapalı / yetki yok durumları için açık yönlendirmeler; ARM Linux uyarısı.
- Entegrasyon testi Ubuntu + Docker üzerinde de çalışıyor.

## v0.2.0 — 2026-11-06
- **SQL Server otomatik kurulum:** Windows'ta SQL Server 2022 Express sessiz kurulum (yönetici izniyle),
  sabit port, şifreli `sa` şifresi; macOS/Linux'ta Docker konteyneri.
- Türkçe karakterler: `varchar` kolonlar sunucuda Unicode'a çevriliyor; bozuk kodlama onarılıyor.
- Gerçek Windows'ta entegrasyon testi: kurulum + Logo yapısında veritabanı + BACKUP + geri yükleme + karşılaştırma.

## v0.1.0 — 2026-11-06
- İlk sürüm: `.bak` geri yükleme, firma/dönem tarama, ABC (ürün/müşteri/tedarikçi), aylık trend, grup satış,
  ölü stok, stok devir; panel, Excel raporu, Power BI paketi; Windows/macOS/Linux paketleri.
