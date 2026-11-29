# B3. Kısa sorular

## 1) IoU hesabı
A kutusu (0,0)-(4,4), B kutusu (2,2)-(6,6).

- A'nın alanı = 4 × 4 = 16
- B'nin alanı = 4 × 4 = 16
- Kesişim: x ekseninde 2 ile 4, y ekseninde 2 ile 4 arası, yani (2,2)-(4,4). Alan = 2 × 2 = 4
- Birleşim = 16 + 16 − 4 = 28
- **IoU = 4 / 28 = 1/7 ≈ 0,14**

**Yorum:** Kutular sadece küçük bir bölgede örtüşüyor. Yaygın kullanılan 0,5 eşiğinin çok altında olduğu için bu tahmin doğru tespit sayılmaz.

## 2) FPS ve süre
- 30 FPS kamerada kareler arası süre = 1000 ms / 30 ≈ **33,3 ms**
- Kare başına 50 ms sürüyorsa saniyede işlenebilecek kare = 1000 / 50 = **20 kare/saniye**

**Yorum:** Kamera 30 kare üretirken sistem 20 kare işleyebildiği için işleme kameraya yetişemez. Kareler atlanır ya da gecikme birikir.

## 3) "%95 doğruluk" tuzağı
Test görüntülerinin %95'inde hedef yok. Hiç hedef bulamayan bir dedektör bu görüntülerin hepsini "hedef yok" diye doğru bilir, yani %95 doğruluk alır. Ama hedef olan %5'in hiçbirini bulamaz.

**Neden yanıltıcı:** Veri dengesiz olduğunda doğruluk (accuracy) çoğunluk sınıfını yansıtır. Dedektörün asıl görevi olan hedefi bulma becerisini göstermez.

**Hangi ölçütlere bakmalı:**
- **Recall (duyarlılık):** Gerçek hedeflerin yüzde kaçı bulundu? Bu dedektörde 0'dır.
- **Precision (kesinlik):** Bulunan tespitlerin yüzde kaçı gerçekten hedef?
- **Karışıklık matrisi** (TP, FP, FN, TN) ve **F1 skoru**
- **mAP** ve IoU eşiği: konum doğruluğunu da hesaba katar.
- Görüntü başına yanlış alarm sayısı

## Kaynaklar
- Hesaplar elle yapılmıştır.
- IoU: Baeldung, https://www.baeldung.com/cs/object-detection-intersection-vs-union (erişim: 29.11.2026)
- Precision, recall ve dengesiz veride doğruluk: Google Machine Learning Crash Course, "Classification: Accuracy, recall, precision, and related metrics", https://developers.google.com/machine-learning/crash-course/classification/precision-and-recall (erişim: 29.11.2026)
- Doğruluk paradoksu: Wikipedia, "Accuracy paradox", https://en.wikipedia.org/wiki/Accuracy_paradox (erişim: 29.11.2026)
