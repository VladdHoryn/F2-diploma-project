## Документація

| Артефакт | Посилання |
| --- | --- |
| Пояснювальна записка, Розділи 1–2 (Google Docs, моноліт) | <https://docs.google.com/document/d/ВСТАВИТИ_ID/edit> |
| Розділ 2 у репозиторії (Docs-as-Code) | [docs/2_design.md](docs/2_design.md) |
| Діаграма прецедентів (StarUML) | [docs/uml/use-cases.mdj](docs/uml/use-cases.mdj), [PNG](docs/uml/use-cases.png) |
| API-контракти | [docs/api](docs/api) |
| Міграції БД | [docs/db](docs/db) |

Перевірка якості документації (Docs Quality Gate) запускається на кожен Pull Request у `main`:
`.github/workflows/docs-linter.yml` — markdownlint (`.markdownlint.json`) і перевірка стилю тексту (`.github/scripts/prose_lint.py`).

Локальний прогін перед push:

```bash
npx markdownlint-cli2 "docs/**/*.md"
python .github/scripts/prose_lint.py docs
```
