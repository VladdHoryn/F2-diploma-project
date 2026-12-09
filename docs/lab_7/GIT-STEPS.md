# Кроки для репозиторію (ЛР№7, завдання 5)

1. Створіть feature-гілку від `main` (або продовжіть гілку ЛР№6):
   `git switch -c docs/lab7-quality-gate`
2. Скопіюйте вміст архіву в корінь репозиторію `F2-diploma-project` (файл `docs/2_design.md` замінює версію ЛР№6).
3. Відкрийте `docs/uml/use-cases.mdj` у StarUML, за потреби вирівняйте елементи, збережіть і експортуйте діаграму:
   File → Export Diagram As → PNG → `docs/uml/use-cases.png` (замінює контрольний рендер).
4. Додайте блок із `README-snippet.md` у `README.md` і вставте посилання на Google Docs.
5. Коміти:

   ```bash
   git add .markdownlint.json .github/
   git commit -m "ci: add docs quality gate (markdownlint, prose lint)"
   git add docs/ README.md
   git commit -m "docs: consolidate chapter 2, add use case model, fix lint findings"
   git push -u origin docs/lab7-quality-gate
   ```

6. Відкрийте Pull Request у `main`. Вкладка Checks: `markdownlint (/docs)` і `prose lint` мають бути зеленими (All checks have passed).
7. Скопіюйте URL запуску (Actions → Docs Quality Gate → run) у сторінку «AI Insights: ЛР№7» (розділ «Завдання 5») у Confluence.

Локальна перевірка до push:

```bash
npx markdownlint-cli2 "docs/**/*.md"
python .github/scripts/prose_lint.py docs
```
