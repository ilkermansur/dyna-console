# Tasarım Referansı

Status: proposed (design-system modül spec'ine girdi olacak)

Referans: kullanıcının seçtiği bir Pinterest görseli (telif başkasına ait olduğu için depoya konmadı; yerelde `design/reference-01.jpg`). Notion/ClickUp çizgisinde, açık zeminli, sakin, iş odaklı bir arayüz.

## Referanstan alınanlar

| Öğe | Referansta | Bizde |
|---|---|---|
| Zemin | Sidebar açık gri, içerik beyaz | Saf beyaz yok (göz yormasın): `--bg #FAF9F6` (kırık beyaz), `--surface #FDFCFA` (kart/buton), `--bg-sidebar #F2F1ED`, `--table-head #F4F3EF` |
| Kenarlık | İnce, düşük kontrast, gölge neredeyse yok | `--border #E6E4DF` (sıcak gri), gölge sadece açılır menü/çekmecede |
| Köşe | Yumuşak, ~8–10 px | `--radius 10px` (kart/tablo), `6px` (pill, input) |
| Tipografi | Inter benzeri, küçük punto, başlıklar semibold | Inter 13px gövde / 12px ikincil; teknik değerler JetBrains Mono |
| Birincil buton | Siyah dolgu, beyaz yazı ("Add New") | `--primary #111113`; vurgu rengi sadece ilerleme/odak için mavi `#4F6BED` |
| Sidebar | Çalışma alanı seçici, `/` kısayollu arama, ikonlu menü, "Favorites" / "Your Spaces" grupları, aktif öğe gri pill | Çalışma alanı = bağlı API/sistem seçici; "Spaces" = sistemler (Asterisk, CUCM…), altında kaynaklar (Endpoints, Trunks, Queues…); `/` veya Ctrl+K komut paleti |
| Üst bar | İkonlu breadcrumb, sağda Share / Ask AI / bildirim | Breadcrumb (Sistem › Kaynak), sağda API durum pill'i, TR/EN, tema, bildirim |
| Görünüm sekmeleri | Overview / List / Board / + Add View, alt çizgili | Overview (sistem özeti) / Tablo / + Kayıtlı görünüm (filtre setleri) |
| Hızlı eylem kartları | Pastel gradyan illüstrasyonlu 3 kart | Overview'da kaynak sayıları ve sağlık kartları (pastel ton, ikonlu) |
| Tablo | Yuvarlak çerçeveli kap, sıralanabilir başlıklar, iki satırlı hücre (kalın başlık + gri meta), avatar+isim, ince ilerleme çubuğu, renkli pill | AG Grid "Quartz" teması bu token'larla özelleştirilir; iki satırlı ana hücre (ör. `1001` + "PJSIP · Ofis"); durum pill'leri (Registered=yeşil, Unreachable=kırmızı, Ringing=amber); ilerleme çubuğu = kanal/kapasite kullanımı |
| Pill'ler | Açık zemin + koyu yazı + küçük ikon | Aynı; renk sadece durum anlamı taşır |

## Uyarlamalar (referanstan bilinçli sapmalar)

- **Yoğunluk:** referans satır yüksekliği ~44 px (iki satırlı). Büyük tablolar (CDR) için "Rahat / Sıkı" yoğunluk düğmesi; sıkı modda tek satır, 32 px.
- **Koyu mod:** referans sadece açık. Aynı token'lardan türetilmiş bir koyu tema eklenir (varsayılan açık).
- **Formlar:** modal yerine sağdan açılan çekmece (tablo görünür kalır), referansın sakin diliyle.
- **Filtre çubuğu:** tablo başlığının üstünde kolon filtrelerinin pill olarak listelendiği bir satır (aktif kesişim filtreleri görünür ve tek tıkla kaldırılır), sağda Dışa aktar (CSV/Excel/PDF) menüsü.
- **"Ask AI":** V1 dışı; ileride LM Studio'daki yerel modelle doğal dilden filtre üretimi için yer tutucu olabilir.
