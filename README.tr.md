<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="BLGEA Pins"></p>

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Türkçe**

# BLGEA Pinleri

BLGEA dijital mağazasının pin görselleri. Her görsel, ürünün kendi önizleme görsellerinden kodla yapılmış 1000x1500 dikey bir pindir. Pinterest bu görselleri depodaki ham (raw) adreslerinden okur.

Bu depoda yalnız görseller var. Kod, kişisel bilgi ya da anahtar yoktur.

## Neden var

Pinterest her pin için herkese açık bir görsel adresi ister. BLGEA mağazası dijital ürünler satar ve her ürün için doğru biçimde dikey tanıtım görselleri gerekir. Bu depo söz konusu pinleri saklar ve ham (raw) adreslerle sunar; ayrı bir görsel barındırma hizmeti gerekmez.

## Ne yapar

- `pins/` klasöründe 96 pin görseli tutar; hepsi 1000x1500 piksel (dikey 2:3).
- Ürün başına bir çift kullanır, adları `NN-a-...` ve `NN-b-...`: `a` görseli ürün başlığını ve önizlemesini, `b` görseli bir fayda satırını gösterir.
- Her dosyayı ürününe ya da mesajına göre adlandırır; içerik dosya adından anlaşılır.
- Dosyaları Pinterest'in okuduğu ham adreslerle sunar.

## Ne işe yarar

- Pinterest'e her ürün için hazır dikey pinler vermek.
- Mağazanın tüm tanıtım görsellerini tek yerde tutmak.
- Numaralı adlara bakarak hangi ürünlerin pini olduğunu görmek.
- Aynı görselleri başka dikey biçimlerde yeniden kullanmak.

## Gelecek için fikirler

- Her pini ürününe, panosuna, başlığına ve açıklamasına bağlayan bir manifest (CSV ya da JSON) eklemek.
- Pinleri yeniden üretebilmek için üretici betiği ya da onunla ilgili bir not eklemek; görseller kodla yapılmış diye anlatılıyor ama kod bu depoda yok.
- Numaralandırmada boşluklar var (örneğin 04, 06 ve 07); bir not bunların kullanılmadığını mı yoksa kaldırıldığını mı belirtebilir.
- Erişilebilirlik ve Pinterest açıklamaları için alternatif metin dosyaları eklemek.
- Ürün birden çok dilde satılıyorsa her dil için bir varyant üretmek.
- Depo boyutunu azaltmak için JPEG dosyalarını daha fazla sıkıştırmak.

## Nasıl görünür

![Dokuz BLGEA pininin özet sayfası](docs/images/contact-sheet.png)

*96 pinden dokuzu: üstte ürün başlığı, altında ürün önizlemesi ve en altta Instant download BLGEA gibi bir satır.*

