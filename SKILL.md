---
name: tif-kurus-farki-duzeltme
description: Use when TKYS/TİF giriş toplamı ile e-fatura toplamı arasında kuruş farkı varsa; miktar 2 basamak, birim fiyat 4 basamak veya KDV yuvarlaması fark yaratıyorsa (örn. "1 kuruş fark", "toplamlar uymuyor", "fatura ile TİF toplamı tutmuyor").
---

# TİF Kuruş Farkı Düzeltme

## Öz
Fatura esastır. TİF toplamı faturaya kuruşu kuruşuna eşitlenir. Fark satır yuvarlamalarından gelir; tek satırda küçük bir düzeltmeyle kapatılır. Kullanıcının Excel'ine dokunulmaz.

## Altın kurallar
1. Fatura doğrudur; TİF ona uydurulur. Excel'deki "Genel Toplam" hücresi yanlış olabilir; faturanın `PayableAmount` toplamı esastır.
2. Excel kullanıcının referansıdır; değiştirme, sadece oku.
3. Farkı tek satırda kapat; satırlara dağıtma.
4. KDV oranını, miktarı, ürün adını değiştirme. Hayali satır ekleme.
5. **TİF'te birim fiyat alanı düzenlenmez:** girilen alanlar miktar, KDV oranı ve KDV hariç satır toplamıdır; birim fiyatı sistem hesaplar. Faturadaki çok basamaklı fiyatı fiyat alanına girmeye çalışma, KDV hariç satır toplamını gir.
6. Her müdahaleden sonra toplamı doğrula.
7. **Yuvarlama politikası farkını ayır:** TİF genel toplamı `Σ LineExtensionAmount × (1 + KDV oranı)` değerine yuvarlamadan eşitse satır hatası yoktur; fark faturanın KDV'yi satır bazında yuvarlamasından gelir. Satır girişlerini suçlama, farkı yine tek satırda kapat.

## İş akışı
1. **Fatura toplamı:** her XML'de `LegalMonetaryTotal/PayableAmount` topla.
2. **TİF toplamı:** sistem ekranındaki genel toplam (Excel hücresi değil).
3. **Fark = TİF − fatura.** Farkı hesaplarken TİF genel toplamının `Σ net × (1+oran)` ile eşit olup olmadığını kontrol et; eşitse sebep yuvarlama politikasıdır. Excel hücresi TİF'den kopyalanmışsa doğru referanstır, "yanlış" diye atlama.
4. **Satır karşılaştır:** net = `LineExtensionAmount`, KDV = `TaxAmount`, brüt = net+KDV, miktar, birim fiyat. Excel'deki değerler tam hassasiyetli olabilir; TİF ekranındaki 4 basamaklı fiyat ve satır toplamını ayrıca kontrol et.
5. **Sebebi sınıflandır:**
   - *Miktar 2 basamağa yuvarlandı* (örn. 54,667 → 54,67): TİF'e miktarı 2 basamak, KDV hariç **satır toplamını faturadaki net tutar** gir. Birim fiyatı sistem hesaplasın. Fark 0,90 TL gibi büyükse sebep budur.
   - *Birim fiyat 4 basamağa yuvarlandı* (örn. 9,80198 → 9,8020): TİF'in gösterdiği fiyat × miktar, fatura netinden 1 kuruş sapabilir.
   - *KDV satır bazında yuvarlandı:* satır KDV'leri toplamı, net toplam × oran ile 1 kuruş oynayabilir.
6. **Kalan farkı tek satırda kapat:** fark +0,01 ise bir satırın KDV hariç toplamını 0,01 azalt; −0,01 ise artır. Tercihen zaten sapan satır veya en büyük satır. Seçilen satırın `eski_net × (1+oran)` ve `yeni_net × (1+oran)` değerlerinin 2 basamaklı yuvarlanmışını karşılaştır; aynı çıkıyorsa no-op'tur, başka satır seç.
7. **Doğrula:** satır brütleri 2 basamağa yuvarlanıp toplanınca fatura toplamı; TİF genel toplamı aynı.

## Yapma
- Excel'i güncelleme (kullanıcının referansı/sistem çıktısıdır).
- Farkı 2+ satıra bölme.
- KDV oranını değiştirme.
- Faturada olmayan miktar/fiyat uydurma.
- Faturadaki 4 basamaklı fiyatı 2 basamaklı miktarla çarpıp toplamı ona göre beklemek (90 kuruş hatası).
- Toplamı kafadan yapma; script/Excel ile doğrula.
- Yanlış bir ara toplamı baz alma.
- Önerdiğin değişiklik toplamı oynatmıyorsa (no-op), sebep başka satırdadır; orada ısrar etme.

## Hızlı karar tablosu

| Fark | Olası sebep | Yapılacak |
|---|---|---|
| 0 | — | Bitti |
| ±0,01–0,02 | KDV/fiyat yuvarlama | Tek satırda 1-2 kuruş düzelt |
| ±0,03–1,00 | Miktar 2 basamak / fiyat 2 basamağa inmiş | İlgili satıra fatura net toplamını gir, fiyat alanına dokunma |
| >1,00 | Yanlış satır/miktar | Eşleştirmeyi kontrol et |

Ek örnek: Fatura 200 × 3,7525 = 750,50 net, %20 KDV ile brüt 900,60. TİF'te fiyat 3,75 girilmişse net 750,00, brüt 900,00 → −0,60. Düzeltme: fiyat alanını elle değiştirme, **KDV hariç toplamı 750,50** gir; sistem birim fiyatı 3,7525 bulur.

## Örnek

Miktar faturada 3 basamaklı, TİF'te 2 basamaklı girilir (örn. 12,345 → 12,35):
- Miktarı 2 basamak gir, KDV hariç toplam alanına faturadaki net tutarı yaz; birim fiyatı sistem hesaplasın.
- Hâlâ 1 kuruş fark kaldıysa aynı satırın KDV hariç toplamını fark yönünde 0,01 değiştir ve yeni brütünün yuvarlanmış değerinin gerçekten değiştiğini doğrula (no-op kontrolü).
