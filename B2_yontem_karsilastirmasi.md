# B2. Hedef bulma yöntemleri karşılaştırması


## 1. Renk eşikleme ve kontur bulma
**Ne yapar:** Kare önce HSV renk uzayına çevrilir. Hedefin rengine denk gelen piksel aralığı (örneğin mavi için belli bir H aralığı) seçilerek ikili bir maske elde edilir. Maskedeki bağlantılı beyaz bölgeler kontur olarak bulunur ve en büyük/uygun konturun çevresine kutu çizilir. OpenCV'de `cvtColor` ve `inRange` fonksiyonları bu iş için kullanılır.

**İyi olduğu yer:** Hedef çevresinden belirgin bir renkle ayrılıyorsa çok basit ve çok hızlıdır. Eğitim verisi gerekmez.

**Başarısız olduğu yer:** Işık değişince renk değerleri kayar. Aynı renkte başka nesneler yanlış tespite yol açar. Hedef kısmen kapanırsa kontur bozulur. Eşikler ortama göre elle ayarlanmalıdır.

**Hız/doğruluk:** Çok hızlı (basit işlemler), doğruluk ortama çok bağlı.

## 2. Hareket tespiti (kare farkı, arka plan çıkarma)
**Ne yapar:** Kare farkında ardışık iki kare birbirinden çıkarılır, değişen pikseller hareketli bölge sayılır. Arka plan çıkarmada ise sahnenin durağan kısmı için bir arka plan modeli kurulur, her kare bu modelle karşılaştırılır ve fark eden pikseller ön plan (hareketli nesne) maskesi olur. Arka plan modeli iki adımda çalışır: başlatma ve güncelleme. OpenCV'de MOG2 ve KNN yöntemleri bulunur.

**İyi olduğu yer:** Kamera sabit ve sahne durağansa, hedefin rengini veya şeklini bilmeden hareket eden her şeyi bulur.

**Başarısız olduğu yer:** Hedef durduğunda (arka plana karışır) kaybolur. Gölgeler ve ışık değişimi hareket sanılır. Kamera hareket ederse tüm görüntü değişir. Hangi hareketli nesnenin hedef, hangisinin dost/yabancı olduğunu söylemez.

**Hız/doğruluk:** Hızlı, ama nesnenin ne olduğunu bilmediği için tek başına seçici değildir.

## 3. Derin öğrenme ile nesne tespiti (YOLO'nun temel fikri)
**Ne yapar:** YOLO, nesne tespitini tek bir regresyon problemi olarak ele alır. Tek bir sinir ağı, görüntüden doğrudan sınırlayıcı kutuları ve sınıf olasılıklarını tek geçişte tahmin eder. Bu sayede boru hattı tek bir ağdan oluşur ve uçtan uca eğitilebilir.

**İyi olduğu yer:** Renk, şekil ve doku gibi birçok özelliği öğrenir. Farklı sınıfları (hedef/dost) ayırt edebilir. Işık ve açı değişimine eşik yönteminden daha dayanıklıdır.

**Başarısız olduğu yer:** Etiketli veri ve eğitim gerektirir. Eğitimde görmediği ortamda performans düşebilir. İlk YOLO makalesine göre daha fazla konumlama hatası yapar, ama arka planda olmayan nesneyi tespit etme olasılığı daha düşüktür. Güçlü donanım ister.

**Hız/doğruluk:** İlk YOLO makalesinde temel model 45 FPS, küçük sürümü (Fast YOLO) 155 FPS işleyebilmiştir. Doğruluğu klasik yöntemlerden genelde yüksektir.

## Karşılaştırma tablosu

| Ölçüt | Renk eşikleme + kontur | Hareket tespiti | Derin öğrenme (YOLO tipi) |
|---|---|---|---|
| Ne arar? | Belirli renk | Değişen/hareketli pikseller | Öğrendiği nesne sınıfları |
| Eğitim verisi | Gerekmez | Gerekmez | Gerekir |
| Hız | Çok yüksek | Yüksek | Orta-yüksek (donanıma bağlı) |
| Işık değişimine dayanıklılık | Düşük | Düşük | Orta-yüksek (veriye bağlı) |
| Durağan hedef | Bulabilir | Bulamaz | Bulabilir |
| Hedef/dost ayrımı | Sadece renkle | Yapamaz | Yapabilir (sınıf etiketiyle) |
| Kamera hareketi | Etkilenmez | Çok etkilenir | Etkilenmez |
| Kurulum zorluğu | Kolay | Kolay | Zor (veri, eğitim) |

## Kaynaklar
1. Redmon, Divvala, Girshick, Farhadi, "You Only Look Once: Unified, Real-Time Object Detection", arXiv:1506.02640. https://arxiv.org/abs/1506.02640 (erişim: 28.11.2026)
2. OpenCV, "How to Use Background Subtraction Methods". https://docs.opencv.org/4.13.0/d1/dc5/tutorial_background_subtraction.html (erişim: 28.11.2026)
3. OpenCV, "Changing Colorspaces". https://docs.opencv.org/4.x/df/d9d/tutorial_py_colorspaces.html (erişim: 28.11.2026)
4. OpenCV, "Thresholding Operations using inRange". https://docs.opencv.org/5.0/tutorials/imgproc/threshold_inRange/threshold_inRange.html (erişim: 28.11.2026)
