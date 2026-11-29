# Pepe coin nasıl alınır: TL ile borsadan mı, kendi cüzdanından mı? Adım adım iki yol, masraf kalemleri ve aynı adlı token tuzağı (VIP ücret tablosuyla)

PEPE almanın iki yolu var. Birincisi TL'ni bir borsaya yatırıp spot piyasada PEPE işlem çiftinden almak, ikincisi kendi cüzdanını bir takas borsasına bağlayıp ETH karşılığında PEPE'ye geçmek. Elinde TL varsa ve ilk kez alıyorsan borsa yolu daha kısa: hesap, bakiye, emir. Cüzdan yolunda kurtarma ifadesini saklamaktan ağ ücretine kadar her adımın sorumluluğu sende.

Hangi yolu seçersen seç, işlemden önce tek bir kontrol var: aldığın token'ın kontrat adresi resmi kaynakla aynı mı? Aşağıda bu kontrolü nasıl yapacağını, iki yolun adımlarını, masrafların hangi kalemlerden oluştuğunu ve TL tarafında nelere bakman gerektiğini sırayla anlatıyorum.

> **Hızlı karar:** TL ile küçük bir tutar alacaksan ve cüzdan kurulumuyla uğraşmak istemiyorsan borsa yolu sana göre. Gate'in güncel tarifesinde varsayılan VIP0 seviyesinde spot maker/taker ücreti %0,1, işlem ücretini GT ile ödediğinde %0,09. Hesabı açtıktan sonra PEPE işlem çiftinin açık olup olmadığını arama çubuğundan kendin doğrula; listeleme durumu platforma ve tarihe göre değişir.
> 👉 [Gate'te hesap açıp işlem çiftlerine bak](https://bit.ly/GateVIP)

## İki yol bir bakışta

|  | Borsa yolu | Cüzdan yolu |
| --- | --- | --- |
| Gereken | Hesap, doğrulama, TL veya USDT bakiyesi | Cüzdan uygulaması, ETH, ağ ücreti |
| Süre | Yatırma onayına bağlı | Ağ yoğunluğuna bağlı |
| Anahtar kimde | Borsada | Sende |
| İlk alım için | Daha az adım | Daha çok adım, daha çok sorumluluk |

## Gate'in VIP seviyeleri: hangi basamakta kaç ödüyorsun?

VIP seviyesi satın alınan bir paket değil. 30 günlük toplam işlem hacmine ve 14 günlük ortalama GT bakiyene göre yükseldiğin bir basamak. Hesabı yeni açtığında VIP0'tasın ve spot işlemlerde maker/taker ücreti %0,1. Tek seferlik küçük bir PEPE alımında geçerli olan oran bu; tablodaki üst seviyeler günlük hacimle çalışanlar için anlamlı.

Ücret yapısı 9 Nisan 2026'da güncellendi, yani forumlarda dolaşan eski ekran görüntülerindeki oranlara değil canlı sayfaya bakmak gerekiyor. Alpha işlemlerinde oran tüm seviyelerde %0,8 sabit; PEPE alımıyla ilgisi olmadığı için tabloya almadım.

Ücret yalnızca gerçekleşen kısım için alınıyor. Emri iptal edersen boşta duran miktara ücret işlemiyor, kısmi gerçekleşmede sadece dolan kısım hesaplanıyor. GT ile ödeme özelliğini açtığında işlem ücreti önce GT bakiyesinden düşülüyor, bakiye yetmezse standart VIP oranına dönülüyor. Hacimle yükseldiğin seviye 60 gün boyunca korunuyor.

| VIP seviyesi | Maker / Taker | GT ile Maker / Taker | 24s çekim limiti (USD) | Ücret sayfası |
| --- | --- | --- | --- | --- |
| VIP0 | %0,100 / %0,100 | %0,090 / %0,090 | 3.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP1 | %0,099 / %0,099 | %0,089 / %0,089 | 3.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP2 | %0,098 / %0,098 | %0,088 / %0,088 | 3.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP3 | %0,097 / %0,097 | %0,087 / %0,087 | 3.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP4 | %0,095 / %0,096 | %0,086 / %0,086 | 3.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP5 | %0,090 / %0,095 | %0,081 / %0,085 | 5.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP6 | %0,085 / %0,090 | %0,076 / %0,081 | 5.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP7 | %0,080 / %0,085 | %0,070 / %0,076 | 5.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP8 | %0,075 / %0,080 | %0,060 / %0,072 | 5.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP9 | %0,070 / %0,075 | %0,050 / %0,068 | 8.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP10 | %0,040 / %0,058 | %0,040 / %0,058 | 8.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP11 | %0,030 / %0,045 | %0,030 / %0,045 | 8.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP12 | %0,020 / %0,037 | %0,020 / %0,037 | 10.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP13 | %0,010 / %0,030 | %0,010 / %0,030 | 20.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP14 | %0,008 / %0,023 | %0,008 / %0,023 | 30.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP15 | %0 / %0,020 | %0 / %0,020 | 40.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP16 | %0 / %0,0175 | %0 / %0,0175 | 50.000.000 | [Oranlar](https://www.gate.com/fee?ref=BVgVBl9c) |

Tablodaki oranlar ürün bazlı kampanyalarda veya bölgesel tarifelerde değişebiliyor; 👉 [Gate'in canlı ücret sayfası](https://www.gate.com/fee?ref=BVgVBl9c) bu yüzden asıl referans.

## Aldığın token gerçekten PEPE mi?

Resmi sitenin tokenomics bölümü üç şeyi yazıyor: toplam arz **420.690.000.000.000** adet, vergi yok, LP token'ları yakılmış ve kontrat sahipliği bırakılmış. Ön satış yapılmamış, token doğrudan piyasaya sürülmüş.

Aynı sayfadaki uyarı alım kararını doğrudan ilgilendiriyor. Token'ın Matt Furie veya Pepe the Frog ile bir bağlantısı olmadığı belirtiliyor; devamında "$PEPE is a meme coin with no intrinsic value or expectation of financial return" ifadesi geçiyor. Yani projenin kendi metni, token'ın içsel değeri olmadığını, resmi bir ekibi ve yol haritası olmadığını, para kazandırma beklentisi taşımadığını söylüyor. Aynı paragraf token için "tamamen işe yaramaz, sadece eğlence amaçlı" diyor. Bu bir yorum değil, projenin kendi açıklaması; elinde TL varken bunu bilerek karar vermen gerekiyor.

Aynı "PEPE" kodunu kullanan ama toplam arzı 100 milyar adet gösterilen başka token sayfaları da dolaşımda. 420 trilyon ile 100 milyar arasındaki fark yuvarlama farkı değil: farklı kontrat, farklı token. PEPE 2.0, PEPE 3.0 gibi eklerle çıkan sayfalar da aynı kategoriye giriyor ve bu isimler resmi projenin sürümleri değil.

Kontrol iki dakika sürüyor. Kontrat adresini resmi kaynaktan kopyala, alım yapacağın platformdaki token sayfasında gösterilen adresle karakter karakter karşılaştır. Arama motorunda ilk sırada çıkan "PEPE" sayfası bu kontrolün yerine geçmiyor.

## Adım adım: borsada PEPE alma

1. **Hesabı aç ve doğrulamayı tamamla.** Platformun istediği kimlik doğrulama adımları bitmeden para yatırma ve çekme kapalı kalabiliyor.
2. **Bakiye yükle.** Yatırma ekranında hangi para birimlerinin açık olduğunu görürsün. TL kanalı varsa banka havalesiyle, yoksa USDT gibi bir stablecoin ile bakiye oluşturup PEPE/USDT çiftine geçebilirsin.
3. **İşlem çiftini doğrula.** Arama çubuğuna PEPE yaz; çıkan çiftin adını ve varsa gösterilen kontrat bilgisini resmi adresle karşılaştır.
4. **Emri ver.** Limit emirde fiyatı sen belirlersin, emir defterinde bekler ve dolmayabilir. Market emirde anında dolar, karşılığında spread ödersin.
5. **Kartla alıyorsan süreyi takip et.** Kartlı alımda onay ekranındaki tutar genelde kısa bir süre için geçerli, bazı platformlarda bu süre 1 dakika. Süre dolarsa sistem tutarı güncel fiyattan yeniden hesaplar; yenile düğmesiyle yeni teklif alınır.
6. **İstersen çek.** Coin'i borsada bırakabilir ya da kendi cüzdanına çekebilirsin. Çekerken seçtiğin ağ, cüzdanının kullandığı ağla aynı olmalı; yanlış ağa gönderilen token geri gelmez.

## Adım adım: kendi cüzdanından PEPE alma

MetaMask üzerinden telefonla alım dokuz adımda tamamlanıyor:

1. Telefonuna MetaMask'i kur, masaüstünde tarayıcı eklentisini kullan.
2. Ana ekranda "Buy" düğmesine dokun.
3. Açılan ekranda tekrar "Buy" seç.
4. Bölgeni ve para birimini seç.
5. Pepe'yi ve ağı seç.
6. Alacağın tutarı gir.
7. Ödeme yöntemini seç; sağlayıcı adına dokunarak teklifleri karşılaştır.
8. Ödeme akışını tamamla.
9. İşlem onaylandığında PEPE cüzdanında görünür.

Kart, banka havalesi, Apple Pay, Google Pay ve PayPal seçenekleri listeleniyor; hangisinin açık olduğu bölgeye göre değişiyor. PEPE doğrudan senin kontrolündeki cüzdana geliyor, arada borsa hesabı yok. Cüzdan Ethereum, Solana ve Polygon gibi ağlarda alım sunduğu için PEPE'yi hangi ağda tuttuğunu bilmen transfer sırasında işine yarıyor.

Resmi sitenin anlattığı yol da benzer: cüzdan oluştur, ETH bul, Uniswap'a bağlan, kontrat adresini yapıştır, ETH'i PEPE'ye çevir. Site sıfır vergi olduğu için belirli bir slippage ayarlamana gerek olmadığını, ancak piyasanın dalgalı olduğu dönemlerde slippage gerekebileceğini kabul ediyor.

## Masraflar hangi kalemlerden oluşuyor?

- **Kontrat vergisi: %0.** Resmi sitedeki ifadeyle alım satımda token miktarından kesinti yapılmıyor.
- **Borsa komisyonu.** Gate'te VIP0 seviyesinde spot maker/taker %0,1, GT ile ödediğinde %0,09. 1.000 dolarlık bir alımda bu 10 dolar ya da 9 dolar demek.
- **Ağ ücreti.** Kendi cüzdanından takas yaptığında veya transfer ettiğinde ağa ödeme yapıyorsun; tutar ağın yoğunluğuna göre değişiyor.
- **Spread ve slippage.** Market emirde gösterilen fiyatla gerçekleşen fiyat arasındaki fark; emir defteri inceldiğinde büyüyor. Resmi site dalgalı dönemlerde slippage gerekebileceğini söylüyor.
- **Çekim ücreti.** Borsadan kendi cüzdanına çekerken alınan ücret, seçtiğin ağa göre değişiyor.
- **Kartla alım payı.** Kartlı alımda sağlayıcı komisyonu çoğu zaman teklifin içine gömülü gelir, ayrı satırda görünmez.

## Türkiye'de TL ile almanın pratik tarafı

TL ile alımda en bilinen yol banka havalesi. Borsanın yatırma ekranındaki hesap bilgilerine TL gönderiyorsun, tutar bakiyene geçiyor, sonra spot işlem ya da dönüştürme ekranından alım yapıyorsun. Bu akış TL'yi önce stablecoin'e çevirme zorunluluğu bırakmıyor.

Asıl kontrol listeleme tarafında. "PEPE nasıl alınır" başlığıyla açılan, kart ve yerel ödeme yöntemlerini tek tek sayan bir sayfanın altında "bu coin henüz listelenmedi" yazabildiğini görüyorsun. Başlığın varlığı, o token'ın platformda işlem gördüğü anlamına gelmiyor. Tersi de geçerli: listelenmiş gibi görünen token, aradığın kontrat olmayabiliyor.

Bu yüzden sıra şöyle: önce platformda aradığın kontratın listelendiğini doğrula, sonra ödeme yöntemine bak. Ödeme yöntemleri ülkeye göre değişiyor ve zamanla güncelleniyor; listeleme durumu ise token bazında net bir evet/hayır sorusu.

## Hangi durumda hangi yol?

- **Küçük tutarla, TL ile, tek seferlik alım:** borsa yolu. Gate'te VIP0 oranı %0,1, işlem ücretini GT ile ödersen %0,09.
- **Coin'i borsada tutmak istemiyorum:** kendi cüzdanın. MetaMask'te kart veya havale seçenekleri bölgene göre değişiyor.
- **Sık alım yapacağım:** komisyon farkı işlem sayısıyla anlamlı hâle geliyor, GT ile ödeme ve VIP basamağı burada devreye giriyor.
- **Tek seferlik büyük alım planlıyorum:** market emir yerine limit emir, spread maliyetini düşürüyor.

İşlemden önce iki şeyi kontrol et: kontrat adresi resmi kaynakla aynı mı, çekim ağı cüzdanınla uyumlu mu. Bu ikisi tamamsa geriye hangi platformda hesap açacağın kalıyor. 👉 [Gate'te hesabını aç, PEPE işlem çiftini kendin doğrula](https://bit.ly/GateVIP)
