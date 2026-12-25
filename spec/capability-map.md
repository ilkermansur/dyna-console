# Capability Map: dyna-console

Status: proposed (v3)

## Ne yapıyoruz

Herhangi bir API'nin `openapi.json`'unu alıp, veri tiplerine göre arayüzü kendisi çizen bir konsol. Asterisk, CUCM yalnızca
örnektir; konsol hiçbir sistemi özel olarak tanımaz.

- Admin, bir ekrandan birden fazla kaynak ekler: "şu, X'in openapi'si; bu, Y'nin openapi'si" (ad + base URL + openapi URL).
- Her kaynağın şeması periyodik olarak kontrol edilir; API değişince menü, tablo ve formlar kendiliğinden güncellenir.
- Bir kaynak silinince onun endpoint'leri menüden, yetki matrisinden ve rol atamalarından da kalkar.

## Temel mimari karar: yetkiyi bir ağ geçidi (gateway) uygular

Kaynaklar keyfi, üçüncü taraf API'ler olabilir; onlara kendi yetki kütüphanemizi koyamayız. Bu yüzden tarayıcı ile API'ler
arasında **dyna-core** adında bir servis durur. Kullanıcılar, roller, kaynak listesi ve yetki kontrolü burada yaşar; API
çağrıları buradan geçer. NiceGUI ince kalır: şemayı ve veriyi dyna-core'dan alır, çizer; doğrulama ve yetki kararı vermez.

```
Tarayıcı ──► dyna-ui (NiceGUI, ince) ──► dyna-core (FastAPI)
                                            ├─ kimlik: yerel kullanıcı, oturum, kurtarma kodları
                                            ├─ kaynak kaydı + şema kontrolü + yetki kataloğu
                                            ├─ yetki kontrolü: (kaynak, metot, endpoint) izinli mi?
                                            └─ proxy ──► Kaynak A (openapi.json)
                                                     ──► Kaynak B (openapi.json)
                                                     ──► ...
```

Bedeli: yetkinin anlamlı olması için hedef API'lere kullanıcıların doğrudan değil, yalnızca dyna-core üzerinden ulaşması
gerekir (ağ/kimlik bilgisi ile). Hedef API'nin kendi anahtarı dyna-core'da şifreli saklanır, kullanıcıya hiç gösterilmez.

## Modüller

| Module id | Sorumluluk | Bağımlı |
|---|---|---|
| delivery | Git deposu, GitHub (issue/PR şablonları, label'lar), CI (ruff + pytest), compose iskeleti | — |
| design-system | Kırık beyaz palet, Inter + JetBrains Mono, token'lar, uygulama kabuğu (sidebar, üst bar, sekmeler), 2/3/4 kolonlu orantılı grid | — |
| mock-apis | Test için en az 2 sıkı FastAPI (type hint, docstring, Pydantic v2), farklı alanlarda; biri sayfalama/filtre destekler, biri desteklemez | — |
| sources | Kaynak ekle/sil/düzenle, openapi.json çekme, periyodik kontrol + hash, şema ayrıştırma (OpenAPI → kaynak/alan/operasyon), yetki kataloğu üretimi; kaynak silinince bağlı katalog ve izinleri temizleme | — |
| identity | Yerel kullanıcılar (argon2), ilk girişte zorunlu şifre değişimi, kurtarma kodları (~8 adet, tek kullanımlık), admin "sıfırlama gerekli" işaretler ama kullanıcı adına giriş yapamaz; şifre hiçbir yerde gösterilmez | — |
| access | Roller; yetki = (kaynak, HTTP metodu, endpoint yolu); yeni endpoint varsayılan kapalı; proxy'de her çağrının kontrolü; denetim kaydı | sources, identity |
| data-proxy | Hedef API'ye çağrı aktarımı; büyük veri için sunucu taraflı filtre (çok kolon kesişimi) / sıralama / sayfalama: API destekliyorsa ona iletir, desteklemiyorsa dyna-core kendisi yapar (üst sınır + uyarı); CSV / Excel / PDF dışa aktarım | access |
| ui-core | Şemadan dinamik menü (kaynak › kaynak grubu › endpoint), tablo ve formlar (alan sayısına göre 2/3/4 kolon), tip → widget eşlemesi, API'nin 422 hatasını alanın altına yazma, bağlantı durumu | design-system, data-proxy |
| data-grid | Gelişmiş tablo: filtre çubuğu, kayıtlı görünümler, yoğunluk, dışa aktarım menüsü | ui-core |
| admin-ui | Yalnızca admin: kaynak yönetimi ekranı, kullanıcılar, roller, yetki matrisi (endpoint × metot) | ui-core, access |
| i18n | TR/EN: sabit metinler + şemadan gelen etiketler | ui-core |

Build order: delivery → design-system, mock-apis → sources, identity → access → data-proxy → ui-core → data-grid, admin-ui, i18n

## Kararlar (kullanıcı onaylı)

- Kurtarma kodları ile şifre sıfırlama (admin kodu hiç görmez). Kodları kaybeden kullanıcı için yedek yol: admin'in verdiği
  tek kullanımlık, 15 dk geçerli kod; kullanımı denetim kaydına düşer.
- Admin hesabı yalnızca yönetim alanına (kaynaklar, kullanıcılar, roller, yetkiler) bağlanır; veri ekranlarını kullanmaz.
- Büyük veri beklenir; filtre/sıralama/sayfalama/dışa aktarım sunucu tarafında.
- Testler mock FastAPI'lerle.
- Repo GitHub'da public.

## V1 dışı

- LDAP / Active Directory, SSO
- Bir kaynağı başka bir kaynağın verisiyle ilişkilendirme (foreign key arama)
- OpenAPI 2 (Swagger 1.2/2.0) şemaları; SOAP/WSDL
