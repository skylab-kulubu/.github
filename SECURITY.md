# Güvenlik politikası

*To report a vulnerability, use "Report a vulnerability" on the Security tab
of the affected repository. If that is not possible, e-mail
info@yildizskylab.com with a subject that starts with `[SECURITY]` or
`[GÜVENLİK]`. Do not open a public issue.*

Bu politika, kendi `SECURITY.md` dosyası olmayan bütün `skylab-kulubu`
depolarında ve `yildizskylab.com` altında çalışan servislerde geçerlidir.

## Açık bildirmek

Güvenlik açığını herkese açık bir issue'da, PR'da ya da tartışmada **yazma**.

1. **GitHub'ın özel güvenlik bildirimi:** etkilenen deponun **Security**
   sekmesinde **Report a vulnerability**. Bildirim yalnız depo
   yöneticilerine görünür; konuşma ve düzeltme orada yürür.
2. **Yedek yol:** `info@yildizskylab.com`; konu satırı `[GÜVENLİK]` (ya da
   `[SECURITY]`) ile başlasın. Açık bir servisteyse ya da hangi depoya ait olduğunu
   bilmiyorsan bu yolu kullan.

Bildirimde şunlar olsun:

- etkilenen depo, ürün ya da adres;
- açığı yeniden üretme adımları;
- olası etkisi (kim, neye erişebiliyor);
- sana nasıl dönüleceği.

Bildirime başkasının kişisel verisini, parolasını ya da token'ını koyma. Kanıt
için böyle bir veri gerekiyorsa önce yaz; nasıl paylaşılacağını birlikte
belirleriz.

Bildirimin alındığını yanıtlarız, değerlendirmeyi ve düzeltmenin durumunu
seninle paylaşırız. Düzeltme yayına girmeden açığı herkese duyurmamanı isteriz.
İstersen düzeltmenin duyurusunda adın teşekkürle anılır.

## Desteklenen sürüm

Her ürünün son yayımlanan sürümü. Eski sürümlere ayrı yama çıkılmaz; düzeltme
bir sonraki sürümle gelir.

## Denerken

- Yalnız kendi hesabınla dene; başkasının verisine erişme, değiştirme, silme.
- Servisi yavaşlatan ya da durduran deneme (yük, DoS) yapma.
- Kişisel veriye eriştiğini fark edersen dur ve bildir.
- Platformu kendi bilgisayarında kurup denemek için:
  [e-skylab hızlı kurulum](https://github.com/skylab-kulubu/e-skylab/tree/main/deploy/quickstart).

## Kapsam dışı

- CTF, yarışma ve eğitim depolarındaki bilerek açık bırakılmış sorular.
- Üçüncü taraf hizmetlerin kendileri (Microsoft 365, Cloudflare, GitHub); bu
  hizmetlerdeki açıkları kendi sahiplerine bildir.
- Sosyal mühendislik, fiziksel erişim.
- Etkisi gösterilmemiş otomatik tarama çıktıları.
