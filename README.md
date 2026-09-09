### Hi, I'm Kartik

Full-stack developer. I build web applications and the data and automation tooling
around them — React and Next.js on the front, Node and Python behind it.

Most of what I enjoy is the unglamorous part: making a migration idempotent so it can
be re-run safely, keeping a UI layer swappable so the backend can change under it,
or checking whether a statistical result survives a second way of slicing the data.

---

### Projects

**[Trader Performance vs. Market Sentiment](https://github.com/kartik8567/trader-performance-vs-market-sentiment)** — `Python` `pandas` `scikit-learn` `SciPy`
Analysis of 211,224 trades against the Bitcoin Fear & Greed index. Every test is run
pooled, paired within account, and on a fixed cohort to strip out a calendar confound;
where the methods disagree, the report says so rather than quoting the flattering number.
Ten charts, a written report, and a Streamlit app.

**[Content Studio](https://github.com/kartik8567/content-studio)** — `Next.js 16` `React 19` `TypeScript` `Tailwind v4`
A multi-slide document composer that exports PNG and PDF entirely in the browser — no
rendering service, no headless Chrome. Built on a one-way data flow (page → hook →
service) that keeps the UI backend-agnostic, plus a rules engine that lints copy against
a spec before it can ship.

**[Sheets → Twenty CRM](https://github.com/kartik8567/sheets-to-twenty-crm)** — `Node.js` `REST` `Google Apps Script`
Zero-dependency migrator moving a 12-stage sales pipeline out of a spreadsheet into a
CRM, plus a live sync that keeps them aligned. Handles the parts that actually bite:
timezone-correct timestamps, phone country/dialling-code mismatches, rate limiting,
idempotent re-runs and a working rollback.

**[SEO Schema Toolkit](https://github.com/kartik8567/seo-schema-toolkit)** — `Node.js` `schema.org` `JSON-LD`
Audits metadata and structured-data coverage across a set of pages, then generates the
schema.org JSON-LD they're missing. FAQ markup is extracted from the rendered page rather
than hand-written, because Google requires the two to match — so the page stays the
source of truth.

---

### Tools

`JavaScript` `TypeScript` `Python` `React` `Next.js` `Node.js` `pandas` `NumPy` `SciPy`
`scikit-learn` `Tailwind` `TanStack Query` `Git` `REST APIs` `SQL`
