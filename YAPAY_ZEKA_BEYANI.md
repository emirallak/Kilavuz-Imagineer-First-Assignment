# Yapay Zekâ Kullanım Beyanı (Ek-1)

Bu görevin **B1 (Kavramlar)** ve **B3 (Kısa Sorular)** bölümlerini kendim yaptım; diğer bölümlerin taslakları, şema çizimi ve PDF düzenlemesi için yapay zekâ aracından (**Antigravity / Gemini**) yararlandım. Süreci ben yönlendirdim, üretilen tüm çıktıları şartname ve ödev isterleriyle karşılaştırarak kontrol ettim, hatalı/eksik bulduğum yerleri düzelttirdim ve teslim ettim. Aşağıdaki tablo hangi bölümde ne yapıldığını göstermektedir.

| Bölüm | Kullandığım araç | Ne için kullandım | Nasıl kontrol ettim | Neyi değiştirdim / yanlış buldum |
| :--- | :--- | :--- | :--- | :--- |
| A1 | Antigravity (Gemini) | Şartname PDF'ini okuyup madde referanslı özet PDF taslağı oluşturmak | Çıktıyı şartname PDF'iyle karşılaştırıp hassas maddeleri tek tek inceledim. | Eşit puanda Madde 4.3'ü kural gibi sunmasını düzelttim, ebat sınırını `<100 cm` olarak netleştirdim, 6 sayfadan 2 sayfaya indirtip sadeleştirdim, kaynakçadan `t3kys`'yi çıkardım ve Bölüm 7'yi `[Öneri]` diye etiketlettim. |
| A2 | Kendim / Antigravity (Gemini) | İlk şablon `README.md` dosyasını araç açtı, içeriğini kendim yazdım. | GitHub üzerinden kendim düzenleyip kontrol ettim. | Şablon metni kendi bilgilerimle değiştirdim. |
| A3 | Antigravity (Gemini) | Kutu-ok sistem şeması (PDF ve PNG) taslağı | Şemayı şartname 4.2, 5.4 ve 6 maddelerindeki emniyet/acil durdurma kurallarıyla karşılaştırdım. | Değişiklik yapmadım. |
| B1 | Kendim (+ Antigravity düzenleme) | 9 kavramın tanımını kendim yazdım; araçtan yalnızca PDF düzeni ve kısa örnek eklemesi için yararlandım. | Kendi tanımlarımın korunduğunu PDF üzerinden kontrol ettim. | Aracın ilk yazdığı uzun tanımları silip kendi tanımlarımı koydurdum. |
| B2 | Antigravity (Gemini) | Üç yöntemin özeti, karşılaştırma tablosu ve kaynakça taslağı | Kaynak bağlantılarının doğrulanıp doğrulanmadığını sorguladım ve metni inceledim. | Genel `docs.opencv.org` linkini ilgili OpenCV 4.x öğreticilerinin tam adresleriyle değiştirdim ve metni kısalttırdım. |
| B3 | Kendim (+ Antigravity düzenleme) | Üç soruyu kendim çözdüm; araçtan yalnızca PDF aktarımı ve sadeleştirme için yararlandım. | IoU (`4/28 ≈ 0,143`), `33,33 ms` / `20 FPS` ve `%95` doğruluk çözümlerini kendim kontrol ettim. | Gereksiz uzun açıklamaları kısalttırdım. |
| B4 | Antigravity (Gemini) | Kapalı alan sabit kamera senaryosu için taslak metin | Aşırı teknik olmamasına ve saha mantığına göre kontrol ettim. | Metni daha kısa ve doğal olacak şekilde sadeleştirdim. |

## Yapay zekâ kullanımında bulunan yanlış/eksik nokta

A1 şartname özetinde aracın ilk ürettiği belge 6 sayfaydı ve gereksiz kutular içeriyordu; ayrıca eşit puan durumu için Madde 4.3'teki genel hakem yetkisini eşitlik bozma kuralı gibi aktarmış, ebat puanı sınırını yaklaşık `60–100 cm arası` şeklinde yazmış ve şartnamede açıkça yazmayan önerileri zorunluluk gibi ifade etmişti. Tüm bu noktalar şartname PDF'ine bakılarak düzeltildi; dosya adında `v1.5` geçmesine rağmen Tablo 1'in `V1.4 (23.06.2026)` ile bitmesi ve başvuru tarihinin Tablo 2'de `28.20.2026`, Madde 2.1'de `28 Şubat 2026` yazması da belgede not edildi.

B2 kaynakçasında araç önce OpenCV dokümantasyonunu yalnızca ana adres (`https://docs.opencv.org/`) olarak vermiş ve sayfa bağlantılarını canlı doğrulamamıştı; bunu fark edip ilgili OpenCV 4.x öğreticilerinin tam adresleriyle güncellettim. Ayrıca B1'de aracın ürettiği yapay ve uzun kavram açıklamalarını çıkarıp kendi tanımlarımı ekledim.
