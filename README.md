# GPU Ekspertiz

İkinci el ekran kartı alırken veya satarken kartı denetleyen ücretsiz Windows programı. Kartın kimliğini doğrular, yük altında sıcaklıklarını ölçer, belleğini ve hızını dener, sonucu tek sayfalık PDF rapora yazar.

**[Programı indir](../../releases)** · [Örnek rapor](ornek-rapor.pdf)

![Ekran görüntüsü](ekran.png)

## Ne yapar

- **Kimlik:** model, shader sayısı ve VRAM'i 407 masaüstü kartlık veritabanıyla karşılaştırır.
- **Yük testi:** kartı 5 veya 30 dakika yükler; sıcaklık, saat hızı ve hesaplama hatalarını izler.
- **Bellek testi:** boş VRAM'e desen yazıp geri okur; bozuk hücre ve sahte kapasite arar.
- **Performans testi:** hesap gücünü ve bellek hızını ölçer.
- **Elle kontrol ve rapor:** gözle bakılacak 8 madde, genel sonuç ve PDF.

Ölçümler altı basamakla notlanır: kusursuz, çok iyi, iyi, orta, kötü, çok kötü. Genel sonuç en kötü bölümün notudur.

## Kullanım

1. Zip'i indirip ayıklayın, `GpuEkspertiz.exe` dosyasını açın. Kurulum yoktur, 64 bit Windows gerekir.
2. Oyunları ve tarayıcıyı kapatın, "Bütün testleri yap" düğmesine basın. Yaklaşık 9 dakika sürer.
3. Elle kontrolü işaretleyip "PDF olarak kaydet" deyin.

**Testler kartı tam yükte çalıştırır.** Program, sıcaklık sınırı aşılırsa veya sıcaklık okunamazsa yükü kesecek şekilde yazıldı, ancak sınırda durma gerçek donanımda henüz denenmedi. Test sırasında bilgisayarın başında kalın.

Programın dijital imzası yoktur, bu yüzden Windows "bilinmeyen yayıncı" uyarısı gösterebilir. Dosyayı yalnız bu sayfadan indirin. 17 Aralık 2026'da VirusTotal'da 69 antivirüsün hiçbiri uyarı vermedi: [tarama sonucu](https://www.virustotal.com/gui/file/92c024f97ae4796dd76b8f50573ff63cd8a8f6ccb41712e268d7d88981176185). 0.1 sürümündeki `GpuEkspertiz.exe` dosyasının SHA-256 özeti:

```text
92C024F97AE4796DD76B8F50573FF63CD8A8F6CCB41712E268D7D88981176185
```

Program hiçbir ayarı değiştirmez ve hiçbir yere veri göndermez.

## Durum

Deneme sürümüdür.

- Ayrıntılı olarak RX 9070 GRE üzerinde denendi. Bir RTX 5070'te de çalıştığı bildirildi.
- Intel kartlarda denenmedi.
- Performans karşılaştırması şimdilik yalnız RX 9070 GRE için var.
- RTX 50 serisinde hotspot sıcaklığı okunamayabilir, bu arıza değildir.
- Sıcaklık sınırlarının bir bölümü üretici verisi, bir bölümü yaklaşık değerdir. Sonuç garanti yerine geçmez.

## Geri bildirim

[Issues](../../issues) sayfasına kart modelinizi, ne olduğunu ve varsa PDF raporu yazın. Raporu paylaşmadan önce elle girdiğiniz seri numarasını çıkarın.

## Kaynaklar

Kart verileri Wikipedia katkıcılarından derlenmiştir (CC BY-SA 4.0). Kullanılan bileşenler ve lisansları: [LISANSLAR.txt](LISANSLAR.txt)