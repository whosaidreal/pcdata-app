<p align="center"><img src="img/simge-180.png" width="96" height="96" alt=""></p>
<h1 align="center">PCData</h1>
<p align="center"><b>Bilgisayarın, tek bakışta.</b><br>
İşlemci, ekran kartı, bellek, anakart ve disklerin: bilgileri, canlı sıcaklıkları ve sağlığı tek pencerede.</p>
<p align="center">
  <a href="https://whosaidreal.github.io/pcdata-app/indir.html"><b>⬇ İndir</b></a> ·
  <a href="https://whosaidreal.github.io/pcdata-app/">Tanıtım sayfası</a> ·
  <a href="https://whosaidreal.github.io/pcdata-app/destek.html">Destek</a> ·
  <a href="https://whosaidreal.github.io/pcdata-app/gizlilik.html">Gizlilik</a>
</p>
<p align="center"><img src="img/pc-ozet.webp" width="860" alt="PCData'nın Özet sayfası: işlemci ve ekran kartının canlı grafikleri, bellek doluluğu, anakart ve dört diskin sağlık halkaları"></p>

Bu depo PCData'nın herkese açık sayfalarını ve Windows sürümlerini barındırır. Kaynak kodu burada değildir.

## İndir

**[PCData.exe](https://github.com/whosaidreal/pcdata-app/releases/latest/download/PCData.exe)**: tek dosya, kurulum
gerekmez; çift tıkla açılır, USB bellekten de çalışır.

Windows 10 ve 11, 64 bit; gereken .NET Framework Windows'la birlikte gelir. Dosya kod imzalı değil: Windows "Windows
kişisel bilgisayarınızı korudu" derse **Ek bilgi › Yine de çalıştır**. Her sürümün SHA-256 özeti
[sürüm notunda](https://github.com/whosaidreal/pcdata-app/releases) yazar.

## Neler gösterir?

- **Özet:** işlemci ve ekran kartının son 90 saniyesi canlı grafikte; bellek doluluğu, anakart ve BIOS, her diskin
  sağlık halkası; tek tıkla tam rapor.
- **İşlemci:** çekirdek sıcaklıkları ve hızları ısı haritasında, iş parçacığı başına yük, voltaj, güç, Turbo sınırları
  (PL1/PL2), önbellekler ve komut setleri.
- **Ekran kartı:** model, kart üreticisi, mimari, bellek; NVIDIA kartlarda sıcaklık, saat hızları, güç ve sınırı, fan,
  P-State, kısıtlama nedeni ve canlı PCIe bağlantısı.
- **Bellek:** anakart yuva şeması, modüllerin üreticisi, parça numarası, JEDEC ve XMP profilleri, canlı zamanlamalar
  (CL, tRCD, tRP, tRAS…). Platformun hız sınırını tanır; yersiz XMP uyarısı vermez.
- **Anakart:** yonga seti, Super I/O, BIOS ve mikrokod, UEFI ve Güvenli Önyükleme, ekran kartının PCIe nesli ve hızı.
- **Depolama:** S.M.A.R.T. değerleri Türkçe adlarıyla, sağlık ve performans puanı, tahmini kalan ömür, SSD'lerde yazılan
  veri; sağlık kararı CrystalDiskInfo'nun kurallarıyla verilir.
- **Geçmiş:** her diskin sıcaklığı, sağlığı ve yeniden atanan kesimleri zaman içinde kaydedilir; kötüleşen değer için
  açık uyarı.
- **Rapor:** bütün bilgisayarın donanım ve sağlık raporu; bulunan sorunlar ve ne yapılacağı. `.txt` olarak kaydet,
  panoya kopyala ya da pencere açmadan al: `PCData.exe --rapor rapor.txt`
- **Görünüm:** Gece Mavisi, Karbon Koyu ve Açık Tema.

<p align="center">
  <img src="img/kart-islemci.webp" width="280" alt="İşlemci sayfası">
  <img src="img/kart-bellek.webp" width="280" alt="Bellek sayfası">
  <img src="img/kart-disk.webp" width="280" alt="Depolama sayfası">
</p>

PCData yalnızca okur: donanımın, BIOS'un ve disklerin hiçbir ayarını değiştirmez. İnternete bağlanmaz; hesap, reklam
ya da veri toplama yoktur. Ayrıntısı [gizlilik sayfasında](https://whosaidreal.github.io/pcdata-app/gizlilik.html).

**İşlemci sıcaklığı için:** işlemci sıcaklığı, voltajı ve gücü, belleğin canlı zamanlamaları ve yonga seti sıcaklığı
için PCData'yı yönetici olarak aç ve Microsoft imzalı, açık kaynaklı [PawnIO](https://pawnio.eu) sürücüsünü bir kez
kur. PCData'nın kullandığı PawnIO modülleri programın içindedir. PawnIO kurulu değilse PCData yine çalışır.

Disk okuma ve sağlık kuralları CrystalDiskInfo ve NVMeInterpreter'dan (MIT) uyarlanmıştır; sensörler PawnIO.Modules
(LGPL-2.1) ile okunur. Lisansları: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

---

**English.** This repository hosts the public pages and the Windows releases of PCData; the source code is not here.
PCData is a free hardware and disk-health monitor for Windows. It shows your processor, graphics card, memory,
motherboard and drives in one window, with live temperatures and 90-second graphs, a per-core heat map, a memory slot map
with XMP profiles, S.M.A.R.T. health and estimated lifetime for every drive, a health history that warns you when a drive
gets worse, and a one-click full report with suggestions. It is a single portable file: no installation, no internet
connection, no data collection, and it never changes any setting. CPU temperature and live memory timings need
administrator rights and the Microsoft-signed, open-source [PawnIO](https://pawnio.eu) driver. The interface is in
Turkish. [Download](https://whosaidreal.github.io/pcdata-app/indir.html) ·
[Support](https://whosaidreal.github.io/pcdata-app/destek.html#en) ·
[Privacy](https://whosaidreal.github.io/pcdata-app/gizlilik.html#en). The file is not code-signed, so Windows may warn on
first start (More info › Run anyway). Each release lists the SHA-256 of its file. See
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for the licences of the open-source parts.
