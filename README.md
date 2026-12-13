# Liu-entry.github.io
Personal Secret Knowledge Hub

Website: https://liu-entry.github.io/

## CET-6 Writing Knowledge Base

A structured, long-term knowledge base for College English Test Band 6 (CET-6) writing. It collects nine thematic writing topics plus six companion files of real exam questions and model essays. All Markdown sources are preserved in full and can be read directly in the browser.

- Web entry: https://liu-entry.github.io/pages/english/cet6-writing/index.html
- Local directory: `pages/english/cet6-writing/`
- Markdown sources: `pages/english/cet6-writing/topics/`
- Reader: `pages/english/cet6-writing/reader.html?doc=<filename>`
- Rendering: `pages/english/cet6-writing/assets/js/marked.min.js` (vendored locally, no CDN dependency)

### Nine topics

| # | Topic | Chinese | Markdown source |
|---|-------|---------|-----------------|
| 01 | Personal Growth and Self-improvement | 个人成长与自我提升 | [01-personal-growth-and-self-improvement.md](pages/english/cet6-writing/topics/01-personal-growth-and-self-improvement.md) |
| 02 | Education and Learning | 教育与学习 | [02-education-and-learning.md](pages/english/cet6-writing/topics/02-education-and-learning.md) |
| 03 | Technology and Digital Society | 科技与数字社会 | [03-technology-and-digital-society.md](pages/english/cet6-writing/topics/03-technology-and-digital-society.md) |
| 04 | Interpersonal Relationships and Social Interaction | 人际关系与社会交往 | [04-interpersonal-relationships-and-social-interaction.md](pages/english/cet6-writing/topics/04-interpersonal-relationships-and-social-interaction.md) |
| 05 | Social Responsibility and Moral Values | 社会责任与道德价值 | [05-social-responsibility-and-moral-values.md](pages/english/cet6-writing/topics/05-social-responsibility-and-moral-values.md) |
| 06 | Environmental Protection and Sustainable Development | 环境保护与可持续发展 | [06-environmental-protection-and-sustainable-development.md](pages/english/cet6-writing/topics/06-environmental-protection-and-sustainable-development.md) |
| 07 | Youth Development and Social Phenomena | 青年发展与社会现象 | [07-youth-development-and-social-phenomena.md](pages/english/cet6-writing/topics/07-youth-development-and-social-phenomena.md) |
| 08 | Culture and Cultural Heritage | 文化与文化传承 | [08-culture-and-cultural-heritage.md](pages/english/cet6-writing/topics/08-culture-and-cultural-heritage.md) |
| 09 | Health and Lifestyle | 健康与生活方式 | [09-health-and-lifestyle.md](pages/english/cet6-writing/topics/09-health-and-lifestyle.md) |

### Companion files: exam questions and model essays

| Topic | Companion file |
|-------|----------------|
| 01 | [01-personal-growth-exam-essays.md](pages/english/cet6-writing/topics/01-personal-growth-exam-essays.md) |
| 02 | [02-education-exam-essays.md](pages/english/cet6-writing/topics/02-education-exam-essays.md) |
| 03 | [03-technology-exam-essays.md](pages/english/cet6-writing/topics/03-technology-exam-essays.md) |
| 04 | [04-interpersonal-exam-essays.md](pages/english/cet6-writing/topics/04-interpersonal-exam-essays.md) |
| 05 | [05-social-responsibility-exam-essays.md](pages/english/cet6-writing/topics/05-social-responsibility-exam-essays.md) |
| 06 | [06-environmental-protection-exam-essays.md](pages/english/cet6-writing/topics/06-environmental-protection-exam-essays.md) |

### Real exam papers (PDF archive)

| Session | Papers | Web entry |
|---------|--------|-----------|
| 2025-12 | CET-6 writing, sets 1–3 | [六级写作真题 PDF](pages/english/cet6-writing/exams/index.html) |
| 2026-06 | 传统文化与文化自信 / 城市居民与自然 / 青年责任感 | [六级写作真题 PDF](pages/english/cet6-writing/exams/index.html) |

- Web entry: https://liu-entry.github.io/pages/english/cet6-writing/exams/index.html
- PDF files: `pages/english/cet6-writing/exams/pdfs/` (6 files, original content unchanged, ASCII filenames for stable URLs)
- The archive page embeds each PDF for preview and provides direct download links; no external service is used.

Earlier course pages (`六级作文-专题一.html`, `六级作文-专题二.html`, `六级作文-专题三.html`) are kept unchanged and remain linked from the knowledge base homepage.

### How to update

1. Edit or add a Markdown file in `pages/english/cet6-writing/topics/`. Keep filenames lowercase with hyphens and a numeric topic prefix.
2. Register the file in the `DOCS` array inside `pages/english/cet6-writing/reader.html` so the reader, table of contents, sidebar and previous/next navigation pick it up.
3. If it is a new topic, add a card to `pages/english/cet6-writing/index.html`, a link in `pages/english/index.html` and a row in this README.
4. Commit and push to `main`; GitHub Pages publishes automatically. No build step is required.
5. Keep exactly one level-1 heading per Markdown file; use `##` for main sections and `###` for subsections.

The Markdown files are the single source of truth. The reader fetches them at runtime and renders them with the locally vendored `marked.js`, so no external service is used.
