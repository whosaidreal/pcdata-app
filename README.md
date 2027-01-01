<p align="center"><img src="img/simge-180.png" width="96" height="96" alt=""></p>
<h1 align="center">PCData</h1>
<p align="center"><b>Bilgisayarın, tek bakışta.</b><br>
İşlemci, ekran kartı, bellek, anakart, PCIe kartlar, bağlı aygıtlar, disk sağlığı ve oyun içi FPS sayacı tek pencerede.</p>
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

- **Özet (Kokpit):** işlemci ve ekran kartının son 30 dakikası canlı grafikte; bellek doluluğu, anakart ve BIOS, her
  diskin sağlık halkası; sağ üstte **Sayacı Aç** ve **Tam Rapor Al** düğmeleri — tek ekranda kaydırmasız.
- **Bağlantılar:** bilgisayarın kendi biçimiyle çizilir (masaüstü, küçük kasa, mini PC, All-in-One ya da dizüstü); her
  porttan aygıta bir kablo gider: klavye, fare, USB hub ve altındakiler, USB Ethernet'e ya da ikinci LAN'a bağlı sensörler,
  modem ve internet, monitör, kulaklık. Ağdaki yazıcı, fotokopi makinesi, NAS, telefon ve TV kendi görünüşüyle çıkar.
  Aygıta tıklayınca resmi ve bütün kodları (VID/PID, seri no, sürücü, IP/MAC, COM portu) açılır; yerel ağ, ping,
  tanıma ve tek tıkla `ipconfig /all`. Kendiliğinden internete bağlanmaz.
- **Anakart:** kart gerçek ölçülerle ve kendi boyuna göre çizilir: tam boy, Mini-ITX ya da dizüstü. Soketinde kendi
  işlemcin, yuvalarında taktığın bellekler, M.2 ve SATA diskler, PCIe yuvaları, yonga seti ve Super I/O; bileşenlere
  tıklayarak ilgili sayfaya geçiş.
- **İşlemci:** çekirdek sıcaklıkları ve hızları ısı haritasında, iş parçacığı başına yük, voltaj, güç, Turbo sınırları
  (PL1/PL2), önbellekler ve komut setleri.
- **Ekran kartı:** canlı hızında dönen fanlı 2/3 fanlı ekran kartı görseli ve **PCB (X-Ray)** VRAM çip görünümü;
  NVIDIA kartlarda sıcaklık, saat hızları, güç ve sınırı, fan, P-State, kısıtlama nedeni ve canlı PCIe bağlantısı.
- **Bellek (yeni):** çubuklar yuvalarında gerçek görünüşleriyle (Vengeance, Trident Z, FURY…; dizüstü ve lehimli bellekler
  de). Seçtiğin çubuğun **model kodu** etiketteki gibi; Corsair, G.Skill, Kingston ve Crucial kodları parça
  parça açıklanır, tek tıkla kopyalanır ya da karekodla telefona geçer. Fiziksel RAM çubuğu ve **X-Ray DRAM çip haritası**
  (Samsung C-Die, B-Die, SK hynix, Micron, 8 × 1 GB vb.), anakart yuva şeması, JEDEC/XMP profilleri, canlı zamanlamalar
  (CL, tRCD, tRP, tRAS…). 10. nesil Intel Core işlemcilerde (masaüstü ve H serisi, DDR4) **ikincil zamanlamalar** da: tRRD,
  tFAW, tWR, tWTR, okuma/yazma geçişleri ve yenileme yükü; iki kanal ayrı ayrı. Platform sınırını tanır.
- **Depolama:** şeffaf kapaklı ve gerçek devir hızıyla (5.400 / 7.200 RPM) orantılı dönen HDD, NVMe ve SATA SSD vitrini;
  bölüm doluluk çubuğu; varsayılan **ONLUK** ve her satırı sade Türkçeyle açıklayan S.M.A.R.T. tablosu (CrystalDiskInfo
  kuralları).
- **PCIe Kartlar:** harici ses kartları (Sound Blaster vb.), ağ/Ethernet adaptörleri ve USB/genişletme denetleyicilerinin
  kart görselleri, PCIe bağlantı hızı (`GT/s`), veri yolu adresi ve sürücü bilgileri.
- **Oyun İçi Sayaç & Sistem Tepsisi:** programı tepsiye indirip oyunda **Ctrl+Shift+F10** ile açılan, sol üst köşeye dayalı, koyu kenarlı iri rakamlı sayaç (zemin %95 saydam ya da yok): canlı
  **FPS**, **%1 Low**, **%0,1 Low**, kare süresi grafiği ve sıcaklık renkli GPU/CPU/RAM/VRAM/W değerleri. Oyuna DLL
  enjekte etmez (salt okunur ETW; Riot Vanguard ve diğer hile korumalarıyla uyumlu).
- **Geçmiş:** her diskin sıcaklığı, sağlığı ve yeniden atanan kesimleri zaman içinde kaydedilir; kötüleşen değer için
  açık uyarı.
- **Rapor:** bütün bilgisayarın 88 sütunluk donanım ve sağlık raporu; bulunan sorunlar ve çözüm önerileri. `.txt` olarak
  kaydet, panoya kopyala ya da pencere açmadan al: `PCData.exe --rapor rapor.txt`
- **Dil:** Türkçe ve İngilizce; Windows'un dilini izler, ⋯ menüsünden değişir.
- **Bilgisayar türü:** kendiliğinden bulunur; yanılırsa ⋯ menüsünden düzeltilir.
- **Görünüm:** Gece Mavisi, Karbon Koyu ve Açık Tema.

<p align="center">
  <img src="img/kart-baglantilar.webp" width="210" alt="Bağlantı haritası">
  <img src="img/kart-anakart.webp" width="210" alt="Anakart haritası">
  <img src="img/kart-bellek.webp" width="210" alt="Bellek X-Ray çip haritası">
  <img src="img/kart-disk.webp" width="210" alt="Depolama şeffaf HDD ve Türkçe S.M.A.R.T.">
</p>
<p align="center">
  <img src="img/kart-ekran.webp" width="210" alt="Ekran kartı vitrini">
  <img src="img/kart-pcie.webp" width="210" alt="PCIe ses ve ağ kartları">
  <img src="img/kart-osd.webp" width="210" alt="Oyun içi FPS sayacı">
  <img src="img/kart-rapor.webp" width="210" alt="Tam rapor">
</p>

PCData yalnızca okur: donanımın, BIOS'un ve disklerin hiçbir ayarını değiştirmez. Kendiliğinden internete bağlanmaz;
hesap, reklam ya da veri toplama yoktur. Ayrıntısı [gizlilik sayfasında](https://whosaidreal.github.io/pcdata-app/gizlilik.html).

**Sensör sürücüsü (PawnIO):** işlemci sıcaklığı, voltajı ve gücü, belleğin canlı zamanlamaları, SPD çip bilgisi
ve yonga seti sıcaklığı Microsoft imzalı, açık kaynaklı [PawnIO](https://pawnio.eu) ile okunur. Resmi PawnIO kurulumu
ve imzalı modülleri **PCData.exe'nin içindedir**: kurulu değilse ilk açılışta bir kez sorulur, "Kur" dersen internet
gerekmeden kurulur ("PawnIO'suz aç" dersen PCData sıcaklıksız açılır). Özet sayfasının sağ üstündeki anahtarla tek tıkla
kurulup kaldırılır.

Disk okuma ve sağlık kuralları CrystalDiskInfo ve NVMeInterpreter'dan (MIT) uyarlanmıştır; sensörler PawnIO (GPL-2.0) ve
PawnIO.Modules (LGPL-2.1) ile okunur. Lisansları: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

---

**English.** This repository hosts the public pages and the Windows releases of PCData; the source code is not here.
PCData is a free hardware, sensor and drive-health monitor for Windows, in **English and Turkish**: it follows your
Windows language, and you can switch it in the ⋯ menu.

<p align="center"><img src="img/pc-summary-en.webp" width="860" alt="The Summary page of PCData in English: live processor and graphics card charts, memory use, motherboard and the health rings of four drives"></p>

It shows your processor, graphics card, memory (down to the DRAM chips), motherboard, PCIe cards and drives in one window,
with a map of everything plugged into the computer and a S.M.A.R.T. table that explains every row in plain words. The
motherboard is drawn to scale with your own processor and memory sticks, and desktops, compact cases, mini PCs and laptops
each get their own drawing, as do printers, NAS boxes and phones on the network. Pick a memory stick to see its part number
explained piece by piece, copy it with a click or scan it with your phone. Live memory timings are shown too; on
10th-generation Intel Core (desktop and H series, DDR4) that includes the secondary ones (tRRD, tFAW, tWR, tWTR…), channel by
channel. In games,
**Ctrl+Shift+F10** opens an overlay with FPS, 1% Low, 0.1% Low and hardware values; it only reads Windows ETW events and
injects nothing into the game. It is a single portable file. The official Microsoft-signed [PawnIO](https://pawnio.eu)
driver is bundled inside and optional; it is needed for CPU temperature and similar sensors. PCData never goes online by
itself and collects no data.
[Download](https://whosaidreal.github.io/pcdata-app/indir.html) ·
[Support](https://whosaidreal.github.io/pcdata-app/destek.html#en) ·
[Privacy](https://whosaidreal.github.io/pcdata-app/gizlilik.html#en). The file is not code-signed, so Windows may warn on
first start (More info › Run anyway). Each release lists the SHA-256 of its file. See
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for the licences of the open-source parts.
