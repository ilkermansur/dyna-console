# Spec: delivery — V1

Status: proposed · Modül: `delivery` (bkz. [capability-map](capability-map.md))

## Objective

Kodun yazılacağı zemini kurmak: depo düzeni, GitHub üzerinden iş takibi (issue + PR), otomatik kalite kapısı (CI) ve
tüm servislerin tek komutla ayağa kalktığı compose iskeleti. Bu modül iş mantığı içermez; sonraki her modül bu zemine oturur.

**Kullanıcı:** proje sahibi; yapılan ve yapılacak işleri GitHub'dan (issue, PR) izlemek istiyor.

## Çalışma düzeni (GitHub)

```
spec/SPEC-<modül>.md  ──PR──► onay (merge)
        │
        ▼
tasks/plan.md + issue'lar (her görev bir issue, label: module:<id>)
        │
        ▼
branch: <modül>/<issue-no>-<kısa-ad>  ──PR "Closes #<no>"──► CI yeşil + onay ──► merge (squash)
```

- `main` korumalı: doğrudan push yok; merge için PR + yeşil CI gerekir. **Merge'ü sen yaparsın**, Claude merge etmez.
- Commit mesajları Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`), gövde Türkçe olabilir.
- Label'lar: `module:<id>` (her modül için), `type:spec`, `type:feature`, `type:bug`, `type:chore`.
- Milestone: her modül bir milestone; ilerleme oradan görülür.

## Tech Stack

| Konu | Seçim |
|---|---|
| Dil | Python 3.12 |
| Paket/ortam | uv (tek `pyproject.toml` + uv workspace, servis başına alt paket) |
| Lint/format | ruff |
| Test | pytest, pytest-asyncio, pytest-cov |
| CI | GitHub Actions |
| Konteyner | Docker Compose v2 |
| Veritabanı (dyna-core) | PostgreSQL 16; birim testlerde SQLite |

## Commands

```bash
uv sync                                  # bağımlılıkları kur
uv run ruff check . && uv run ruff format --check .
uv run pytest -q                         # birim testler
docker compose up --build                # tüm servisler
docker compose ps                        # hepsi healthy olmalı
```

## Project Structure

```
core/            → dyna-core (FastAPI): kimlik, kaynaklar, yetki, proxy        [bu modülde sadece /health]
ui/              → dyna-ui (NiceGUI)                                            [bu modülde sadece boş kabuk sayfa]
mocks/inventory/ → mock API A (sayfalama/filtre destekli)                       [bu modülde sadece /health]
mocks/telephony/ → mock API B (sayfalama yok)                                   [bu modülde sadece /health]
spec/            → capability map + modül spec'leri
tasks/           → plan.md, todo.md
design/          → tasarım dili
.github/         → workflows/ci.yml, ISSUE_TEMPLATE/, pull_request_template.md
docker-compose.yml, pyproject.toml, .env.example
```

## Code Style

```python
# core/app/main.py
from fastapi import FastAPI

app = FastAPI(title="dyna-core", version="0.1.0")


@app.get("/health", tags=["system"])
def health() -> dict[str, str]:
    """Servisin ayakta olduğunu bildirir (compose healthcheck kullanır)."""
    return {"status": "ok"}
```

İsimler İngilizce, yorum ve docstring'ler Türkçe; her public fonksiyonda type hint ve docstring.

## Testing Strategy

- Her servis için `/health` testi (FastAPI `TestClient`), NiceGUI için `user` fixture ile kabuk sayfa testi.
- CI işleri: `lint` (ruff), `test` (pytest + kapsam raporu), `compose` (compose build + up + tüm healthcheck'ler yeşil).

## Boundaries

- **Always:** her değişiklik bir issue'ya bağlı PR ile; CI yeşil olmadan "bitti" denmez; `.env.example` güncel.
- **Ask first:** yeni bağımlılık; CI'ye yeni iş; branch koruma kurallarını değiştirmek; repo ayarları.
- **Never:** `main`'e doğrudan push (bu ilk iskelet commit'i hariç); PR'ı Claude'un merge etmesi; `.env`/sırları commit'lemek.

## Success Criteria

1. `docker compose up --build` dört servisi (core, ui, mock-inventory, mock-telephony) ve postgres'i ayağa kaldırır; `docker compose ps` hepsini healthy gösterir.
2. `http://localhost:8080` boş kabuk sayfayı (kırık beyaz zemin, sidebar, üst bar) açar.
3. Bir PR açıldığında CI'deki `lint`, `test`, `compose` işleri çalışır ve yeşildir.
4. `main` branch koruması aktiftir: PR ve yeşil CI olmadan merge edilemez.
5. Issue şablonları (Görev, Hata) ve PR şablonu GitHub'da görünür; label'lar ve modül milestone'ları oluşturulmuştur.
6. Sonraki modüller için `tasks/` klasörü ve plan/issue akışı README'de anlatılmıştır.

## Out of Scope (Deferred)

- Container imajlarını bir registry'ye yayınlamak, sürüm etiketleri/release otomasyonu — henüz dağıtım yok.
- Production deploy, TLS, reverse proxy.
- Dependabot / güvenlik taraması — ilk çalışan sürümden sonra.

## Open Questions

1. uv uygun mu, yoksa düz `pip` + `requirements.txt` mi tercih edersin?
