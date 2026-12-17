# TİF KURUŞ FARKI DÜZELTME

TKYS/TİF giriş toplamı ile e-fatura toplamı arasında 1 kuruş (veya birkaç kuruş) fark olduğunda, farkın sebebini bulup tek satırda düzeltmeye yarayan bir agent skill'idir.

Fatura esastır. TİF toplamı, faturanın `PayableAmount` toplamına kuruşu kuruşuna eşitlenir. Fark genelde hata değil, yuvarlamadır: miktar TİF'te 2 basamağa, birim fiyat 4 basamağa yuvarlanır; KDV satır bazında yuvarlanır.

## Kim için, ne işe yarar?

- **Kim için:** TKYS'de TİF girişi yapanlar. Faturaları girmişsin ama ekrandaki genel toplam, fatura toplamından 1 kuruş (veya birkaç kuruş) farklı çıkıyorsa bu dosya bunun için.
- **Ne işe yarar:** Farkın hangi satırdan geldiğini bulursun. Düzeltme tek satırlıktır: "Şu satırın KDV hariç toplamına şu tutarı yaz." Düzeltmeyi TİF ekranında sen yaparsın.
- **Dosyalar değişmez:** Fatura da Excel de olduğu gibi kalır; sadece TİF ekranındaki girişi düzeltirsin.
- **"Agent skill" ne demek?** Bu bir program değil. Bir AI asistanına "bu durumda şöyle davran" dediğin bir talimat dosyasıdır (`SKILL.md`). Asistanın yoksa aşağıdaki adımları kendin de uygulayabilirsin.

### Terimler

| Terim | Anlamı |
|---|---|
| TİF | Taşınır İşlem Fişi: TKYS'de mal girişinin kaydedildiği belge/ekran |
| TKYS | Taşınır Kayıt ve Yönetim Sistemi |
| Net tutar | KDV hariç satır tutarı |
| Brüt tutar | KDV dahil satır tutarı |
| `PayableAmount` | Faturanın gerçek toplam tutarı; TİF toplamı bununla eşitlenir |
| `Σ net × (1 + oran)` | Bütün satır netlerinin KDV ile genişletilmiş, yuvarlanmamış toplamı |
| No-op | Yaptığın 1 kuruşluk değişikliğin yuvarlama yüzünden toplama etki etmemesi |

## Gerekli dosyalar

Başlamadan önce şunlara ihtiyacın var:

| Dosya / bilgi | Ne için gerekli |
|---|---|
| E-fatura XML'leri (`.xml`) | Fatura toplamı (`PayableAmount`) ve satır bazında net, KDV, miktar, birim fiyat |
| TİF Excel çıktısı (`.xlsx`) | Satırların TİF'te nasıl girildiğini görmek: miktar, fiyat, KDV hariç satır toplamı. Referansındır: değiştirme. "Genel Toplam" hücresini esas alma |
| TİF ekranındaki genel toplam | Fark hesabı (`Fark = TİF − fatura`). Sayıyı ya da ekran görüntüsünü sistemden al, Excel hücresinden değil |

XML'leri e-fatura sisteminden, Excel çıktısını TKYS'den alırsın.

## Nasıl çalışır?

Üç kaynağa ihtiyacın var: e-fatura XML'leri, TİF Excel çıktısı ve sistem ekranındaki genel toplam. İki dosyayı da **olduğu gibi oku, değiştirme**; düzeltmeyi TİF ekranında yaparsın.

1. **XML'leri oku, fatura toplamını bul** — Her XML'den satır satır ürün adını, miktarı (birim koduyla), birim fiyatı (`PriceAmount`), neti (`LineExtensionAmount`) ve satır KDV'sini (`TaxAmount`, oranıyla birlikte) çıkar. Fatura toplamı, her dosyanın `LegalMonetaryTotal/PayableAmount` değerlerinin toplamıdır.
2. **Excel'i dök, yapısına bak** — Sütunları varsayma. Hangi hücrenin ürün adı, fiyat, miktar ve satır toplamı olduğunu dosyadan tespit et (her dosyada satır başlangıcı ve sütun düzeni değişebilir). "Genel Toplam" hücresini olduğu gibi kabul etme; o hücre hatalı da olabilir, TİF'ten kopyalanmış doğru bir referans da.
3. **Ürünleri eşleştir** — Fatura satırındaki ürün adı ile Excel satırındaki ad birebir aynı olmayabilir: son ekleri (örn. `(Ö.F.)`), `TTK/TK` gibi kısaltma farklarını, `(KG)` gibi birim eklerini, Türkçe karakter (İ/I) ve noktalama farklarını ayıkla. Eşleşmeyen satır varsa fark hesabına geçmeden önce eşleştirmeyi düzelt.
4. **TİF modelini kur** — TİF'in ekranda yaptığı hesabı şu formülle sen de hesapla:
   `fiyat₄ = yuvarla(fiyat, 4)` → `net = yuvarla(fiyat₄ × miktar, 2)` → `KDV = yuvarla(net × oran, 2)` → `brüt = net + KDV`.
   KDV oranını XML'deki `Percent` alanından al, sabit sayı varsayma.
5. **Farkı bul ve ayır** — `Fark = TİF − fatura`. Önce TİF genel toplamının `Σ net × (1 + oran)` değerine eşit olup olmadığını kontrol et: eşitse satır hatası yoktur, fark faturanın KDV'yi satır bazında yuvarlamasından gelir (bkz. "Sık yapılan hatalar").
6. **Sebebi sınıflandır:**
   - *Miktar 2 basamağa yuvarlandı* (örn. 54,667 → 54,67): miktarı 2 basamak gir, KDV hariç **satır toplamına faturadaki net tutarı** yaz. Birim fiyatı sistem hesaplasın. Fark 0,90 TL gibi büyükse sebep budur.
   - *Birim fiyat 4 basamağa yuvarlandı* (örn. 9,80198 → 9,8020): TİF'in gösterdiği fiyat × miktar, fatura netinden 1 kuruş sapabilir.
   - *KDV satır bazında yuvarlandı:* satır KDV'leri toplamı, net toplam × oran ile 1 kuruş oynayabilir.
7. **Farkı tek satırda kapat** — Önce modeli faturayla karşılaştırıp sapan satırları bul (brüt farkı ≠ 0 olanlar). Düzeltmeyi o satırda yap; sapan satır yoksa en büyük satırı seç. Seçtiğin satırın KDV hariç toplamını, fark toplamı kapatacak şekilde 1-2 kuruş azalt ya da artır, KDV'yi ve brütü yeniden hesapla. **No-op kontrolü:** değişikliğin yuvarlanmış brütü gerçekten oynattığını doğrula; aynı çıkıyorsa o satır toplamı değiştirmez, başka satır seç.
8. **Raporla ve doğrula** — Sonuç tek satırlık bir öneridir: "Satır: ürün — KDV hariç toplam: eski → yeni, beklenen brüt: X, **yeni genel toplam: fatura toplamıyla eşit ✓**". Satır brütleri 2 basamağa yuvarlanıp toplanınca fatura toplamı çıkmalı.

### Sık yapılan hatalar

- **Excel'deki "Genel Toplam" hücresi yanlış olabilir.** Baz alma; `PayableAmount` toplamına git. Tersine, Excel TİF'ten kopyalanmışsa o hücre doğru referanstır, çöpe atma.
- **Miktar 2 basamağa inince fark büyür.** 0,90 TL'lik fark "kuruş farkı" değildir; çok basamaklı fiyatı 2 basamaklı miktarla çarpıp toplam beklersen bu hatayı yaparsın. Çözüm: satır netini faturadaki net toplamla gir.
- **Birim fiyat alanını değiştiremezsin.** Girdiğin alanlar miktar, KDV oranı ve KDV hariç toplamdır; fiyatı sistem hesaplar (bkz. aşağıdaki kritik kural).
- **Yuvarlama politikası farkını satır hatası sanma.** TİF toplamı `Σ net × (1 + oran)`'a eşitse satırlara yüklenme; farkı yine tek satırda kapatırsın ama sebep satır girişi değildir.
- **0,01'lik düzeltme her satırda toplamı oynatmaz.** Yuvarlama yüzünden bazı satırlar no-op'tur; değişiklik toplamı oynatmıyorsa ısrar etme, başka satır seç.
- **Toplamı kafadan hesaplama.** Ondalık hesabı scriptle (veya Excel'le) yap; kuruş hassasiyetinde zihinden toplama güvenme.

### Kritik kural: birim fiyat alanına dokunma

TİF'te elle girilen alanlar miktar, KDV oranı ve KDV hariç satır toplamıdır; birim fiyatı sistem hesaplar. Faturadaki çok basamaklı fiyatı fiyat alanına girmeye çalışmak yerine KDV hariç satır toplamını gir, sistem doğru birim fiyatı bulur.

Örnek: fatura 200 × 3,7525 = 750,50 net, %20 KDV ile 900,60 brüt. TİF'te fiyat 3,75 girilmişse net 750,00, brüt 900,00 olur (−0,60 fark). Düzeltme: fiyat alanını değiştirme, **KDV hariç toplamı 750,50** gir.

## Hızlı karar tablosu

| Fark | Olası sebep | Yapılacak |
|---|---|---|
| 0 | — | Bitti |
| ±0,01–0,02 | KDV / fiyat yuvarlama | Tek satırda 1-2 kuruş düzelt |
| ±0,03–1,00 | Miktar 2 basamak / fiyat 2 basamağa inmiş | İlgili satıra fatura net toplamını gir, fiyat alanına dokunma |
| >1,00 | Yanlış satır / miktar | Eşleştirmeyi kontrol et |

## Kurallar

- Fatura doğrudur; TİF'i faturaya uydur. `PayableAmount` esastır, Excel'deki genel toplam hücresi değil.
- Excel senin referansındır: oku, değiştirme.
- Farkı tek satırda kapat; satırlara dağıtma.
- KDV oranını, miktarı, ürün adını değiştirme; hayali satır ekleme.
- Her müdahaleden sonra toplamı doğrula.

## Yapma

- Excel'i güncelleme
- Farkı 2+ satıra bölme
- KDV oranını değiştirme
- Faturada olmayan miktar/fiyat uydurma
- Çok basamaklı birim fiyatı, 2 basamaklı miktarla çarpıp toplamı ona göre bekleme (90 kuruş sınıfı hatalar)
- Toplamı kafadan hesaplama; script veya Excel ile doğrula
- Değişiklik toplamı oynatmıyorsa aynı satırda ısrar etme; sebep başka satırdadır

## Repo içeriği

| Dosya | Açıklama |
|---|---|
| `SKILL.md` | Asıl talimat burada: kurallar, iş akışı ve karar tablosu. Bir agent'a verip uygulatırsın ya da kendin okuyup uygularsın. |
| `README.md` | Bu dosya |

Bu bir program değil; indirip çalıştıracağın bir şey yok. Adımları kendin izlersin ya da bir agent'a izletirsin.
