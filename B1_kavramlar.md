# B1. Görüntü işleme kavramları


| Kavram | Açıklama | Kısa örnek |
|---|---|---|
| **Piksel** | Dijital görüntünün en küçük birimi. Görüntü, satır ve sütunlara dizilmiş piksellerden oluşan bir tablodur ve her pikselin bir renk/parlaklık değeri vardır. | Gri tonlamalı 8 bitlik görüntüde piksel 0 (siyah) ile 255 (beyaz) arasında bir sayıdır. |
| **Çözünürlük** | Görüntünün genişlik × yükseklik olarak piksel sayısı. Çözünürlük arttıkça ayrıntı artar, ama işlenecek veri de artar. | 640×480 görüntüde 307.200, 1920×1080 görüntüde 2.073.600 piksel vardır. |
| **FPS** | Saniyede işlenen veya kameranın ürettiği kare sayısı. Hızlı hareket eden hedefler için önemlidir. | 30 FPS kamera saniyede 30 kare verir. |
| **RGB** | Rengi kırmızı, yeşil ve mavi bileşenlerin karışımıyla gösteren renk uzayı. Işık değişince üç bileşen birlikte değiştiği için renge göre ayırmak zordur. | (255, 0, 0) saf kırmızıdır. |
| **HSV** | Rengi ton (Hue), doygunluk (Saturation) ve parlaklık (Value) olarak ayıran renk uzayı. Renk ile parlaklık ayrı olduğundan renge göre nesne bulmak RGB'ye göre daha kolaydır. OpenCV'de 8 bitlik görüntülerde H değeri 0-179, S ve V değerleri 0-255 aralığındadır. | Mavi bir balonu bulmak için H değeri mavi aralıkta olan pikselleri seçebiliriz. |
| **Hareket bulanıklığı** | Pozlama süresi içinde nesne ya da kamera hareket edince görüntüde oluşan iz/bulanıklık. Kenarlar belirsizleşir ve tespit zorlaşır. | Hızlı geçen bir maket, kısa pozlamada net, uzun pozlamada çizgi gibi görünür. |
| **Nesne tespiti** | Görüntüde hangi nesnenin nerede olduğunu bulma işi. Çıktı genelde sınıf adı, konum ve güven skorudur. | "Bu karede 1 balon var, şu konumda" demek. |
| **Sınırlayıcı kutu (bounding box)** | Tespit edilen nesneyi çevreleyen dikdörtgen. Genelde sol-üst ve sağ-alt köşe koordinatlarıyla veya merkez, genişlik, yükseklikle verilir. | (100, 80)-(180, 160) kutusu 80×80 piksellik bir nesneyi çevreler. |
| **IoU** | İki kutunun örtüşme oranı: kesişim alanı / birleşim alanı. 0 ile 1 arasındadır. Tahminin gerçek kutuya ne kadar uyduğunu ölçer. | IoU 0,5 ve üstü çoğu zaman "doğru tespit" sayılır. B3-1'deki hesaba bak. |
| **Güven skoru** | Modelin tespitinden ne kadar emin olduğunu gösteren, genelde 0-1 arası sayı. Eşik değerin altındaki tespitler elenir. Skorun yüksek olması tespitin kesin doğru olduğunu garanti etmez. | Eşik 0,5 ise 0,8 skorlu tespit kabul edilir, 0,3 skorlu elenir. |

## Kaynaklar
- OpenCV, "Changing Colorspaces": https://docs.opencv.org/4.x/df/d9d/tutorial_py_colorspaces.html (erişim: 28.11.2026)
- OpenCV, "Thresholding Operations using inRange": https://docs.opencv.org/5.0/tutorials/imgproc/threshold_inRange/threshold_inRange.html (erişim: 28.11.2026)
- Redmon ve ark., "You Only Look Once" (bounding box ve güven skoru için): https://arxiv.org/abs/1506.02640 (erişim: 28.11.2026)
- Baeldung, "Intersection over Union (IoU) in Object Detection": https://www.baeldung.com/cs/object-detection-intersection-vs-union (erişim: 29.11.2026)
- PyImageSearch, "Intersection over Union (IoU) for object detection": https://pyimagesearch.com/2016-11-07/intersection-over-union-iou-for-object-detection/ (erişim: 29.11.2026)
