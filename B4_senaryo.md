# B4. Senaryo: kapalı alanda balon ve maket hedefi


**Durum:** Kapalı alan, sabit kamera, 5-15 m uzaklıkta hareket eden balon ve maket hedefler.

## İlk denenecek yöntem
**Önce arka plan çıkarma (hareket tespiti) ile renk eşiklemeyi birlikte** denerdim.

Nedenleri:
- Kamera sabit olduğu için arka plan modeli kurulabilir ve hareket eden hedefler kolayca ayrılır.
- Hedeflerin renkleri biliniyorsa HSV eşikleme, hareket maskesinden çıkan adayları süzer. Böylece insan, kapı gibi hareketli ama hedef olmayan şeyler elenir.
- İkisi de hızlıdır, eğitim verisi gerektirmez ve bir günde denenebilir.
- Sonuç yetersiz kalırsa kendi çektiğim videolarla küçük bir YOLO modeli eğitmeyi dener, performansı karşılaştırırdım.

## Koşullar değişirse ne olur?

| Durum | Yöntemler üzerindeki etkisi | Ne yapardım? |
|---|---|---|
| **Işık değişimi** | HSV eşikleri kayar. Arka plan modeli parlaklık değişimini hareket sanabilir. | Eşiklerde S ve V aralığını geniş tutardım. Arka plan modelini sürekli güncelleyen yöntem (MOG2) kullanır, sabit pozlama/beyaz dengesi ayarlardım. Gerekirse farklı ışıkta veri toplayıp model eğitirdim. |
| **Hedef kısmen kapanması** | Kontur küçülür veya ikiye bölünür, kutu yanlış olur. Renk alanı azaldığı için eşik altında kalabilir. | Minimum alan eşiğini düşürür, yakın konturları birleştirir (morfolojik kapama), önceki karelerdeki konumdan takip (tracking) ederdim. Derin öğrenme modeli kısmi görünen nesnelerde daha iyidir. |
| **Görüntü bulanıklığı** | Kenarlar ve renkler bozulur, konturlar dağılır. Hızlı hareket aynı hedefi birden çok kareye yayar. | Pozlama süresini kısaltır (ışık artırarak), FPS'i yükseltir, maskeye bulanıklık azaltma ve morfolojik temizlik uygulardım. |

## Nasıl fark edersim?
Yöntemin bozulduğunu, test videolarında precision ve recall değerlerini ve kaçırılan hedefleri takip ederek görürüm. Ayrıca maskede ani gürültü artışı ve hedef sayısında tutarsız dalgalanma gibi işaretlere bakarım.
