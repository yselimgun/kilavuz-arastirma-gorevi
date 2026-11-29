# Yapay Zekâ Kullanım Beyanı (Ek-1)

Bu görevin metinlerinin taslaklarını hatrı sayılır düzeyde yapay zekâ aracı (Claude, Anthropic) hazırladı. Araç şartnameyi okudu, kaynakları buldu; metinleri ben kontrol ederek yazdım. Ben görevi aldım, planımı yaptım, yönlendirdim ve sonuçları teslim ettim. Aşağıdaki tablo hangi bölümde ne yapıldığını gösteriyor.

| Bölüm | Kullandığım araç | Ne için kullandım | Nasıl kontrol ettim | Neyi değiştirdim / yanlış buldum |
|---|---|---|---|---|
| A1 | Claude | Şartname PDF'ini bulup okumak ve özetin taslağını yazmak | Araç, PDF'in 23 sayfasını tarayıcıda tek tek okuyup madde numaralarını ve puanları PDF'ten aldı. Araçtan gelen özeti PDF'le ben tam karşılaştırmadım. | Aracın web sayfasından aldığı takvim PDF'tekinden farklıydı, PDF'teki takvim kullanıldı. |
| A2 | Claude | README metni için taslak | Kişisel bilgiler benim daha önce paylaştığım bilgilerden yazıldı. | Değişiklik yapmadım. |
| A3 | Claude | Kutu-ok şeması taslağı | Şemayı şartname 4.2, 5.4 ve 6 maddeleriyle ilişkilendirdi. | Değişiklik yapmadım. |
| B1 | Claude | Kavram açıklamaları ve örnekler | Araç, tanımları OpenCV belgeleri ve YOLO makalesiyle karşılaştırdı. | Değişiklik yapmadım. |
| B2 | Claude | Kaynak bulma ve karşılaştırma tablosu | Araç YOLO makalesinin özetinden (45 FPS ve 155 FPS) ve OpenCV sayfalarından doğruladı. | Değişiklik yapmadım. |
| B3 | Claude | Üç sorunun çözümü | IoU = 4/28 ≈ 0,14, 33,3 ms ve 20 FPS hesapları elle yeniden yapıldı. | Değişiklik yapmadım. |
| B4 | Claude | Senaryo cevabı | Kontrol edilecek bir kaynak yok, mantık kontrolü yapıldı. | Değişiklik yapmadım. |
| Demo | Kullanmadım | Yapılmadı | - | - |

## Yapay zekâ kullanımında bulunan yanlış/eksik nokta
Aracın web aramasında Teknofest sayfasından aldığı takvim (PDR 23.03.2026, KTR 09.06.2026, video 21.08.2026), şartname PDF'indeki takvimle (Tablo 2, madde 2.2: 17.03.2026, 02.06.2026, 17.08.2026) uyuşmuyordu. Ayrıca dosya adı v1.5 görünse de belgenin sürüm tablosu v1.4'te (23.06.2026) bitiyor (Tablo 1). Her ikisi de şartname PDF'ine bakılarak düzeltildi ve özette not edildi.

Doğrulanan bir bilgi: YOLO makalesinin özetine göre temel model 45 FPS, Fast YOLO 155 FPS işliyor. Kaynak: https://arxiv.org/abs/1506.02640 (erişim: 28.11.2026)
