# dyna-console

Herhangi bir API'nin `openapi.json`'unu okuyup veri tiplerine göre arayüzü kendisi çizen, rol tabanlı yetkili (RBAC) bir yönetim konsolu.

- Birden fazla kaynak (API) tek ekrandan eklenir; şemalar periyodik kontrol edilir, API değişince arayüz kendiliğinden güncellenir.
- Yetki = (kaynak, HTTP metodu, endpoint); yetkiyi **dyna-core** ağ geçidi uygular, arayüz (NiceGUI) incedir.
- Büyük veri için sunucu taraflı filtre / sıralama / sayfalama ve CSV / Excel / PDF dışa aktarım.
- Türkçe / İngilizce.

## Durum

Tasarım ve şartname aşamasında. Yol haritası: [`spec/capability-map.md`](spec/capability-map.md) · Tasarım dili: [`design/README.md`](design/README.md)

Çalışma düzeni: her modül önce `spec/SPEC-<modül>.md` olarak PR ile onaylanır, sonra görevler issue olarak açılır ve her görev ayrı bir PR ile kapanır.
