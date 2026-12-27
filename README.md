<p align="center">
  <img src="./route-map.svg" alt="Route map of my work from 2024 to 2026. Three lines, Backend, AI & ML and Web & mobile, run through my jobs and projects: Impiger, medicine forecasting, gesture to text, ZikiTunes, the document platform, the ECHO chatbot, credit scoring, StokMini, African House, SaccoOS, KITS and the payment ledger." width="100%" />
</p>

I build backend services and APIs, AI features such as document understanding, search and chat assistants, and the web and mobile apps on top. The map above is my career so far: each line is a skill, and each stop is a job or project.

**Now:** AI/ML Lead at E&M Technology House, and a core developer at SME Tech Hub.

**[See my portfolio](https://yafet-tedros.is-a.dev)** for every stop on the map, with screenshots and case studies.

---

### Five stops worth a look

#### Payment ledger: mobile money that stays correct
<img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" />

**[Live demo](https://payment-ledger-demo.onrender.com)** · [case study](https://github.com/Yafet01/payment-ledger/blob/main/docs/case-study.md) · [code](https://github.com/Yafet01/payment-ledger)

- Pick how the payment provider fails, such as a timeout, a repeated callback or a false "paid", and watch both sets of books end up equal. The provider is simulated.
- Double entry is enforced by PostgreSQL itself, and silence is never treated as failure.
- Load-tested with 1,300 payments, each sent twice, and crash-tested mid-payment, with every balance exact.
- Java, Spring Boot, PostgreSQL and React.

#### KITS: simulated traffic and toll platform for Kampala
<img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" />

**[Live demo](https://kits-poc.pages.dev)**: open Tolls and pick one to follow it from camera to payment or enforcement. All data is invented, and the code is private.

- Payment calls are safe to retry, and a hash-chained audit log shows any edit. Plates and phone numbers are encrypted, and plates are masked unless you sign in with a demo staff account.
- An adaptive signal controller, tested in a SUMO model of real Kampala roads. Under heavy demand it was worse than the junction's own plan, and the dashboard says so.
- FastAPI, React and PostgreSQL, with 96 tests in CI.

#### Medicine forecasting, and an MCP server for it
<img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" />

**[Live demo](https://medicine-demand-forecast.onrender.com)** · [app code](https://github.com/Yafet01/medicine-demand-forecast) · [MCP server code](https://github.com/Yafet01/forecast-mcp)

- Forecasts monthly medicine demand for a clinic pharmacy. It backtests seven methods and picks the best; a simple two-months-back rule beat Random Forest and gradient boosting.
- The MCP server lets an AI assistant such as Claude ask the app what to order.
- Go, SQLite, React and TypeScript.

#### Enterprise document platform, at E&M Technology House
<img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" />

- A multi-tenant system where organisations upload, approve, search and archive documents. I'm its top contributor.
- OCR and full-text search inside documents, personal data masking, approval workflows, and an AI assistant that acts only after the user confirms.
- Spring Boot, Kafka, PostgreSQL, Elasticsearch and Angular. The code is private.

#### StokMini: point of sale for small shops
<img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" />

- A point-of-sale and inventory app now piloting with real shops. I'm its top contributor.
- The till keeps working without a connection and syncs when it's back.
- Spring Boot, Supabase, React and an Android app. The code is private.

The live demos run on free servers that sleep when idle, so a first visit can take up to a minute.

---

### Tools, by line

| Line | What I use |
|---|---|
| ![Backend](https://img.shields.io/badge/-Backend-ff6f59?style=flat-square) | Java, Spring Boot, Node.js, Express, Python, FastAPI, Kafka, REST, PostgreSQL, Redis, MongoDB |
| ![AI & ML](https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square) | LLMs and tool-calling agents, Ollama, OCR, spaCy, Presidio, sentence-transformers, scikit-learn, SHAP, PyTorch |
| ![Web & mobile](https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square) | TypeScript, Angular, React, Next.js, Tailwind CSS, Android with Capacitor |
| ![Infrastructure](https://img.shields.io/badge/-Infrastructure-00463c?style=flat-square) | Docker, Helm, Jenkins, Elasticsearch, MinIO, Supabase, Neon, Render, Cloudflare Pages, AWS |

---

### Next stop

I'm open to backend, AI and full-stack roles, remote or in Kampala.
Email me at **yafettedros1@gmail.com** or find me on [LinkedIn](https://www.linkedin.com/in/yafet-tedros/).
