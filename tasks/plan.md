# Implementation Plan: delivery

Source spec: [`spec/SPEC-delivery.md`](../spec/SPEC-delivery.md)

Görevler GitHub Issues'ta izlenir (milestone `delivery`, label `module:delivery`). Bu dosya sadece sıralı dizindir.

## Overview

Depo düzeni, uv workspace, dört servisin iskeleti (sadece `/health` ve boş UI kabuğu), compose, CI, GitHub şablonları ve
`main` koruması. İş mantığı yok; sonraki modüller bu zemine oturur.

## Architecture Decisions

- **uv workspace (tek repo, servis başına paket):** tek lockfile, CI ve Docker'da tekrarlanabilir kurulum. Spec'teki açık soru
  itirazsız merge edildiği için uv ile ilerliyoruz.
- **Tek `mocks/Dockerfile`:** iki mock aynı imajı farklı komutla çalıştırır; bakım tek yerde.
- **Compose `--wait` + healthcheck:** CI'de de aynı komut kullanılır, yerel ve CI aynı yoldan doğrulanır.
- **Branch koruması en sonda:** CI iş adları oluşmadan zorunlu kontrol tanımlanamaz.

## Task List

| Sıra | Issue | Görev | Bağımlı | Boyut |
|---|---|---|---|---|
| 1 | [#2](https://github.com/ilkermansur/dyna-console/issues/2) | uv workspace ve dyna-core `/health` | — | M |
| 2 | [#3](https://github.com/ilkermansur/dyna-console/issues/3) | Mock API iskeletleri | #2 | S |
| 3 | [#4](https://github.com/ilkermansur/dyna-console/issues/4) | dyna-ui boş kabuk sayfa | #2 | M |
| 4 | [#5](https://github.com/ilkermansur/dyna-console/issues/5) | Dockerfile'lar ve compose | #3, #4 | M |
| ✓ | [#6](https://github.com/ilkermansur/dyna-console/issues/6) | **Checkpoint:** iskelet yerelde çalışıyor | #5 | — |
| 5 | [#7](https://github.com/ilkermansur/dyna-console/issues/7) | GitHub Actions CI | #5 | S |
| 6 | [#8](https://github.com/ilkermansur/dyna-console/issues/8) | Issue/PR şablonları, çalışma düzeni | — | S |
| 7 | [#9](https://github.com/ilkermansur/dyna-console/issues/9) | `main` branch koruması (uygulamadan önce sorulur) | #7 | XS |
| ✓ | [#10](https://github.com/ilkermansur/dyna-console/issues/10) | **Checkpoint:** modül tamam | #7, #8, #9 | — |

Paralel yapılabilir: #3 ve #4 (ikisi de sadece #2'ye bağlı); #8 her an.

## Risks and Mitigations

| Risk | Etki | Önlem |
|---|---|---|
| NiceGUI'nin Docker'da port/host ayarı (0.0.0.0) ve websocket | Orta | Kabuk görevi compose'dan önce yerelde test edilir; compose görevinde curl + tarayıcı kontrolü |
| uv'nin bu Mac'te kurulu olmaması | Düşük | #2'de `brew install uv`; CI'de resmî `astral-sh/setup-uv` action'ı |
| CI'de compose işinin yavaşlığı | Düşük | uv ve Docker katman önbelleği |

## Open Questions

- Yok.
