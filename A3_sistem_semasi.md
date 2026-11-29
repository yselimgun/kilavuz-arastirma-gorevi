# A3. Sistem şeması (isteğe bağlı)


```mermaid
flowchart LR
    K["KAMERA<br/>Görüntüyü alır"] --> G["GÖRÜNTÜ İŞLEME / KARAR<br/>Hedefi bulur, dost/düşmanı ayırır"]
    G --> H["HAREKET<br/>Taret hedefe yönelir (yatay ve dikey eksen)"]
    H --> A["ATIŞ / EMNİYET KONTROLÜ<br/>Atış sadece güvenli ve izinli bölgede"]
    A --> ATIS["ATIŞ"]
    E(("ACİL DURDURMA<br/>E-Stop")) -. keser .-> H
    E -. keser .-> A
    G -. yasak bölge / dost hedef .-> A
```

## Kutuların açıklamaları
- **Kamera:** Test alanının görüntüsünü alır.
- **Görüntü işleme / karar:** Görüntüde hedefi bulur ve renkten dost (mavi) ile düşman (kırmızı) hedefi ayırır (şartname 5.4).
- **Hareket:** Taret, hedefe doğru yatay ve dikey eksende döner (şartname 5.1).
- **Atış / emniyet kontrolü:** Ateş etmeden önce hedefin düşman olduğunu ve yasak bölgede olmadığını kontrol eder (şartname 4.2).
- **Acil durdurma:** Bir sorun çıkarsa hareketi ve atışı anında keser, devam etmek için hakem kurulunun onayı gerekir (şartname 6).
