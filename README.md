### Hi, I'm Kartik

Backend and full-stack developer in Delhi. I build the server side of products people use every day: APIs, databases, background jobs and the AI features on top. Node.js and Python on the back, React and Next.js on the front, PostgreSQL underneath, shipped in Docker.

Right now I'm a Full Stack Developer at 360 Digital Transformation, where I built the sales team's CRM, the website's AI chatbot and the lead pipeline that feeds them. I'm looking for a backend or full-stack role at a product startup.

**Portfolio: [kartikkuhar.vercel.app](https://kartikkuhar.vercel.app)**, with measured results for each project.

---

### What I've built

**[Sales Desk](https://github.com/kartik8567/sales-desk)** · `Node.js` `Express` `PostgreSQL` `Docker`
A mobile-first calling CRM for an inside-sales team. It ranks each day's calls by priority, logs calls and recordings, drafts WhatsApp replies and sends managers a daily report and hot-lead alerts. The original is used every day by the sales team: in its first week, calls logged per day rose 51% and the share logged live during the shift went from 12% to 75%. This is the production rebuild with a job worker, S3 storage and CI.

**[AI Website Chatbot](https://github.com/kartik8567/ai-website-chatbot)** · `Node.js` `PostgreSQL` `pgvector` `LLM API`
A RAG chatbot any site can add with one script tag. The live version on the company website handled 130 visitor chats in its first 6 weeks and turned 15% of them into sales leads. Keyword search (BM25) and vector search run side by side and are merged into one ranking, answers cite their sources, and an eval script measures how often the right content is found.

**[Lead Engine](https://github.com/kartik8567/lead-engine)** + **[WhatsApp Inbox](https://github.com/kartik8567/whatsapp-inbox)** · `Node.js` `PostgreSQL` `WhatsApp Cloud API`
One lead database fed by website forms, Meta ads, the chatbot and webinars. Duplicates are merged into real people (1,832 records became 903), the sales call queue is built automatically, and email and WhatsApp follow-ups respect opt-outs and caps. The inbox lets a team answer leads from one WhatsApp number.

**[Bahi](https://github.com/kartik8567/bahi)** · `React` `TypeScript` `IndexedDB` `Node.js` `SQLite`
My own product: offline-first billing, stock, payments and GST for Indian wholesalers, in English and Hindi. Bills save on the device and sync across counters and phones; GST is checked to the paisa across 5,000 random bills; 113 automated tests and checks. [Case study](https://kartikkuhar.vercel.app/projects/bahi/).

---

### Machine learning

**[SignalMind](https://github.com/kartik8567/signalmind)** · `Python` `YOLOv5` `PyTorch` `OpenCV` `Docker`
Smart traffic lights for a four-way junction. YOLOv5 counts the vehicles waiting on each road, a CNN rates each road's density (94.6% accuracy on held-out frames), and an adaptive controller sets every green to the queue instead of a fixed 60 s timer. On a simulated weekday built on real hourly traffic data, average wait fell 68% (92.7 s to 30.0 s) against a fixed timer and 46% against a Webster-tuned plan. 22 tests and CI. Rebuilt from my B.Tech project; results are from simulation.

- **[Trader Performance vs. Market Sentiment](https://github.com/kartik8567/trader-performance-vs-market-sentiment)** · `Python` `pandas` `scikit-learn`: 211,224 trades tested against the Bitcoin Fear & Greed index, three different ways, with a report and a Streamlit app.

---

### In Python

- **[Lead Pipeline](https://github.com/kartik8567/lead-pipeline)** · `Python` `FastAPI` `PostgreSQL` `Docker`: incremental ETL that cleans lead exports from four messy sources and groups rows into people with union-find (2,000 rows became 1,128 people), then serves a prioritised call queue over a FastAPI API. 100 pytest tests and CI.
- **[RAG Support Bot](https://github.com/kartik8567/rag-support-bot)** · `Python` `FastAPI` `pgvector`: a support chatbot that merges Postgres full-text search and vector search with rank fusion, streams cited answers over SSE, calls tools, and is scored by a retrieval eval on 50 labelled questions. 74 pytest tests and CI.

---

### Earlier projects

- **[Content Studio](https://github.com/kartik8567/content-studio)** · `Next.js` `TypeScript`: a multi-slide document composer that exports PNG and PDF entirely in the browser.
- **[Sheets to Twenty CRM](https://github.com/kartik8567/sheets-to-twenty-crm)** · `Node.js`: migrates a 12-stage sales pipeline from a spreadsheet into a CRM, with safe re-runs and rollback.
- **[SEO Schema Toolkit](https://github.com/kartik8567/seo-schema-toolkit)** · `Node.js`: audits structured data across pages and generates the missing schema.org JSON-LD.

---

### Stack

`Node.js` `Express` `Python` `FastAPI` `TypeScript` `JavaScript` `React` `Next.js`
`PostgreSQL` `MySQL` `MongoDB` `Redis` `Docker` `AWS` `GCP` `GitHub Actions`
`REST APIs` `RAG` `LLM APIs` `PyTorch` `OpenCV` `Git` `Linux`

### Contact

[Portfolio](https://kartikkuhar.vercel.app) · [LinkedIn](https://www.linkedin.com/in/kartik-kuhar) · kartik.kuhar.dev@gmail.com
