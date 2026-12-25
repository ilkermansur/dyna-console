# Spec: Dinamik CRUD Arayüzü (NiceGUI ← FastAPI OpenAPI) — V1

Status: superseded — capability-map v3 ile geçersiz; ui-core modülüne gelindiğinde yeniden yazılacak

## Objective

FastAPI'nin yayımladığı `/openapi.json` şemasını okuyup **kendi kendine CRUD arayüzü üreten** bir NiceGUI uygulaması.

- Kullanıcı bir kez API adresini ayarlar (`API_BASE_URL`), sonra hiçbir şeye dokunmaz.
- FastAPI'ye yeni bir kaynak/endpoint/alan eklendiğinde, silindiğinde ya da değiştiğinde NiceGUI bunu **periyodik kontrolle** fark eder ve açık sayfa dahil menüleri, tabloları ve formları yeniden kurar. NiceGUI kodunda değişiklik gerekmez.
- Deneme için örnek bir CRUD FastAPI servisi ve Postgres de yazılır; üçü `docker compose` ile birlikte ayağa kalkar.

**Kullanıcı:** API'yi geliştiren kişi (sen). API'yi değiştirirken arayüzü ayrıca yazmak/güncellemek istemiyorsun.

**Başarı:** Örnek API'ye yeni bir model + router ekleyip kaydettiğinde, tarayıcıyı yenilemeden ≤ 15 sn içinde yeni kaynağın listesi ve formu menüde belirir ve çalışır.

### Varsayımlar (yanlışsa düzelt)
1. Dinamik UI sadece **OpenAPI 3.x** şemasına dayanır; FastAPI'ye özel bir iç bilgiye bağlanmaz. Yani başka bir FastAPI'yi de gösterebilir.
2. "Kaynak" tespiti REST kalıbına göre yapılır: `GET/POST /x` + `GET/PUT/PATCH/DELETE /x/{id}`. Bu kalıba uymayan endpoint'ler "İşlemler" bölümünde genel bir form (parametreler + gövde → yanıtı JSON olarak göster) ile sunulur.
3. Kimlik doğrulama yok (V1). API ve UI yerel ağda/geliştirme ortamında çalışır.
4. Örnek API: FastAPI + SQLModel + Postgres. Geliştirme modunda kaynak kodu container'a mount edilir ve `uvicorn --reload` çalışır; böylece kodu kaydetmek API'yi (ve dolayısıyla şemayı) anında değiştirir.
5. Periyot varsayılanı 10 sn, `SCHEMA_POLL_SECONDS` ile ayarlanır. Değişiklik, şemanın hash'i ile tespit edilir; şema aynıysa UI yeniden kurulmaz (formdaki yazılı veri kaybolmaz).
6. NiceGUI uygulaması da ayrı bir container'da çalışır; API'ye compose ağı üzerinden `http://api:8000` ile bağlanır.

## Tech Stack

| Katman | Seçim |
|---|---|
| Dil | Python 3.12 |
| UI | NiceGUI (en son kararlı sürüm, `requirements.txt`'te sabitlenir) |
| HTTP istemci | httpx (async) |
| Örnek API | FastAPI + SQLModel + Pydantic v2 |
| Veritabanı | PostgreSQL 16 (resmî image) |
| Orkestrasyon | Docker Compose v2 |
| Test | pytest, pytest-asyncio, NiceGUI `user` test fixture'ı |
| Lint/format | ruff |

## Commands

```bash
# Hepsini ayağa kaldır (db + api + ui)
docker compose up --build

# Adresler
#   UI:  http://localhost:8080
#   API: http://localhost:8000/docs

# Testler (yerel venv)
python -m venv .venv && source .venv/bin/activate
pip install -r ui/requirements.txt -r api/requirements.txt -r requirements-dev.txt
pytest -q
pytest -q tests/e2e            # compose ayaktayken uçtan uca testler

# Lint
ruff check . --fix && ruff format .

# Tek başına UI (API başka yerdeyse)
API_BASE_URL=http://localhost:8000 python -m ui.main
```

## Project Structure

```
docker-compose.yml        → db + api + ui servisleri, healthcheck'ler
.env.example              → API_BASE_URL, SCHEMA_POLL_SECONDS, DB bilgileri
api/                      → Örnek FastAPI servisi (test aracı; asıl ürün değil)
  Dockerfile
  app/main.py             → FastAPI app, router'ları bağlar
  app/db.py               → SQLModel engine/session
  app/resources/          → Her kaynak bir dosya (ör. products.py, customers.py)
ui/                       → Asıl ürün: dinamik NiceGUI arayüzü
  Dockerfile
  main.py                 → NiceGUI giriş noktası, sayfa düzeni
  schema/loader.py        → /openapi.json çekme, hash, değişiklik tespiti
  schema/parser.py        → OpenAPI → iç model (Resource, Field, Operation); $ref çözme
  views/table.py          → Liste görünümü (ui.table / aggrid)
  views/form.py           → Şemadan form üretimi (tip → widget eşlemesi)
  views/operation.py      → CRUD'a uymayan endpoint'ler için genel form
  client.py               → Dinamik API çağrıları (httpx)
tests/
  unit/                   → parser, tip eşleme, hash (saf fonksiyonlar)
  ui/                     → NiceGUI user fixture ile UI testleri (sahte şema)
  e2e/                    → compose'a karşı: endpoint ekle → UI'da göründü mü
  fixtures/               → Örnek openapi.json dosyaları
SPEC.md
```

## Code Style

Değişken/fonksiyon isimleri İngilizce, yorumlar Türkçe. Saf (I/O yapmayan) parser ile UI'ı birbirinden ayır; UI sadece iç modeli görür, ham OpenAPI dict'ini görmez.

```python
# ui/schema/parser.py
from dataclasses import dataclass, field


@dataclass(frozen=True)
class FieldSpec:
    name: str
    type: str            # "string" | "integer" | "number" | "boolean" | "enum" | "date" | "datetime" | "object" | "array"
    required: bool
    enum: tuple[str, ...] = ()
    read_only: bool = False


@dataclass(frozen=True)
class Resource:
    name: str            # "products"
    collection_path: str # "/products"
    item_path: str | None  # "/products/{product_id}"
    id_param: str | None
    fields: tuple[FieldSpec, ...] = field(default_factory=tuple)
    operations: frozenset[str] = frozenset()  # {"list", "create", "read", "update", "delete"}


def parse_resources(openapi: dict) -> list[Resource]:
    """OpenAPI şemasından REST kalıbına uyan kaynakları çıkarır.

    Saf fonksiyon: ağ veya UI'a dokunmaz, böylece fixture'larla test edilir.
    """
    ...
```

- Tip → widget eşlemesi tek bir tabloda durur (`views/form.py`), dağınık `if`'lerde değil.
- Ağ hataları kullanıcıya `ui.notify` ile gösterilir; uygulama çökmez, son bilinen şema ile çalışmaya devam eder.
- Log: `logging` modülü, şema değişimlerinde INFO (ne eklendi/silindi), ağ hatalarında WARNING.

## Testing Strategy

| Seviye | Ne test edilir | Nerede | Araç |
|---|---|---|---|
| Unit | OpenAPI → Resource ayrıştırma, `$ref`/`anyOf`(nullable)/enum çözme, CRUD kalıp tespiti, şema hash'i ve fark (eklenen/silinen kaynak) | `tests/unit/` | pytest + `tests/fixtures/*.json` |
| UI | Sahte şemayla menü/tablo/form üretimi; şema değişince menünün güncellenmesi; form validasyonu | `tests/ui/` | NiceGUI `user` fixture |
| E2E | Compose ayaktayken: listele/ekle/güncelle/sil; API'ye yeni router eklenince UI'da ≤ 15 sn'de görünmesi | `tests/e2e/` | pytest + httpx (+ gerekirse tarayıcı) |

- Parser modülü için satır kapsamı hedefi ≥ %90; UI katmanı için sayı hedefi yok, davranış testleri yeterli.
- Her hata düzeltmesi önce onu yeniden üreten bir testle başlar.

## Boundaries

- **Always:** Testleri çalıştırıp geçtiğini görmeden "bitti" deme. Parser'ı saf tut. Şema okunamazsa son bilinen şemayla devam et. Gizli bilgileri `.env`'de tut, `.env.example`'ı güncel tut.
- **Ask first:** Spec dışı yeni bağımlılık eklemek; kimlik doğrulama eklemek; port/servis adlarını değiştirmek; OpenAPI dışı bir şema kaynağına (ör. FastAPI iç objesi, DB introspection) bağlanmak; git deposu başlatmak/commit atmak.
- **Never:** `.env` veya parolaları commit'lemek; API'ye UI için özel "yardımcı" endpoint eklemeyi zorunlu kılmak (UI her standart FastAPI ile çalışmalı); başarısız testi silmek/atlamak.

## Success Criteria

1. `docker compose up --build` tek komutla db, api, ui'yi ayağa kaldırır; ui, api sağlıklı olana kadar bekler ve hata vermeden açılır.
2. UI açıldığında örnek API'deki her kaynak (en az 2: ör. `products`, `customers`) sol menüde görünür.
3. Her kaynak için: tabloda listeleme, formla ekleme, satırdan düzenleme, onaylı silme çalışır ve değişiklik DB'ye yansır.
4. Form alanları şemadan gelir: zorunlu alanlar işaretli, `integer/number` sayı girişi, `boolean` switch, `enum` select, `date/datetime` tarih seçici; `readOnly`/id alanı oluşturma formunda gösterilmez.
5. API'den dönen 422 doğrulama hataları ilgili form alanının altında gösterilir.
6. **Dinamik güncelleme:** API kodunda yeni bir kaynak eklenip kaydedildiğinde, tarayıcı yenilenmeden ≤ 15 sn içinde menüde belirir; bir kaynağa alan eklenince tablo sütunu ve form alanı belirir; bir kaynak silinince menüden kalkar. Değişiklikte kullanıcıya kısa bir bildirim gösterilir.
7. Şema değişmediyse periyodik kontrol UI'ı yeniden kurmaz (açık formdaki veri korunur).
8. API kapanırsa UI çökmez; "API'ye ulaşılamıyor" durumu gösterilir ve API geri gelince kendiliğinden toparlanır.
9. CRUD kalıbına uymayan endpoint'ler "İşlemler" altında genel formla çağrılabilir.
10. `pytest -q` (unit + ui) yeşil; e2e testleri compose ayaktayken yeşil.

## Out of Scope (Deferred)

- Kimlik doğrulama / API key / OAuth — V1 yerel geliştirme içindir.
- Webhook/anlık bildirim ile güncelleme — periyodik kontrol yeterli; API'ye kod eklemeyi gerektirir.
- İlişkili kaynaklar (foreign key için arama yapılabilir select, iç içe nesne düzenleme) — şemada ilişki bilgisi standart değil.
- Sunucu taraflı sayfalama/sıralama/filtre kalıplarının otomatik tespiti — API'ler arasında standart değil; V1 `skip/limit` varsa onu kullanır, yoksa tümünü çeker.
- Birden fazla API'yi aynı anda gösterme.
- Dosya yükleme (multipart) endpoint'leri için özel widget.
- Üretim (production) deploy, TLS, reverse proxy.

## Open Questions

1. Örnek API'de hangi kaynaklar olsun? Varsayılan: `products` (ad, fiyat, stok, aktif mi, kategori enum) ve `customers` (ad, e-posta, kayıt tarihi).
2. Liste görünümü için `ui.table` mı (sade) yoksa `ui.aggrid` mi (sıralama/filtre hazır, daha ağır)? Önerim: `ui.table`.
3. Arayüz dili Türkçe mi İngilizce mi? (Alan adları şemadan geldiği için sadece sabit metinleri etkiler.)
4. Git deposu başlatayım mı?
