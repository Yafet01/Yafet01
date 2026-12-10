<p align="center">
  <img src="./route-map.svg" alt="Route map of my work from 2024 to 2026. Three lines, Backend, AI & ML and Web & mobile, run through my jobs and projects: Impiger, medicine forecasting, gesture to text, ZikiTunes, the document platform, the ECHO chatbot, credit scoring, StokMini, African House, SaccoOS and KITS." width="100%" />
</p>

I build backend services and APIs, AI features such as document understanding, search and chat assistants, and the web and mobile apps on top. My career is drawn above as a metro map. Each line is a skill track, and each stop is a job or project. Where lines meet, a project used all of them.

**Website:** [yafet01.github.io/portfolio](https://yafet01.github.io/portfolio/)

**Now:** AI/ML Lead at E&M Technology House, and a core developer at SME Tech Hub. Most of that code is in private company repositories, so the stops are described below. Open one to see how it's built.

---

### The stops

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" /> &nbsp;<b>KITS</b> · simulated traffic and toll platform for Kampala · 2026</summary>
<br>

A fully simulated platform for traffic-signal control and toll billing. Every camera, signal, registry and payment provider is a mock, and the pages say so. **Live demo:** [kits-poc.pages.dev](https://kits-poc.pages.dev), a read-only public view with invented data. The code is in a private repository.

- **Signal control:** an adaptive two-stage junction controller with amber and all-red time, pedestrian minimums and emergency priority, shown live on five junctions. I tested it against fixed, tuned and actuated plans, and in a SUMO model of real Kampala roads. Under heavy demand it was worse than the junction's own plan (27.2 s stopped per vehicle against 18.4 s), and the dashboard shows that result.
- **Billing:** payment calls happen outside the database lock, requests are idempotent, and after five failed tries a toll is parked for a person to requeue. The audit log is hash-chained, so any edit shows. Plates and phone numbers are encrypted with keys that can be rotated.
- **Access:** roles decide who sees signals, revenue or the audit log, and combined access needs a second person to approve it. A read-only public viewer sees signals and maps only.
- **Vision:** a YOLOv8 plate detector and a plate reader trained on Ghanaian plates. The reader got 41% exact on a small held-out set, so plate reading never feeds billing.
- **Delivery:** a FastAPI backend and a React and MapLibre dashboard, hosted on Render, Cloudflare Pages and Neon. 86 tests run in CI, on SQLite and on PostgreSQL. Putting the database in the same region as the server cut each simulation step from seconds to about 20 ms.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>Forecast MCP</b> · MCP server for an AI assistant · 2026</summary>
<br>

- In [forecast-mcp](https://github.com/Yafet01/forecast-mcp), an AI assistant such as Claude can ask the medicine forecasting app what to order, through four tools: list medicines, forecast demand, suggest an order and report accuracy.
- It gives the same order quantity as the app's own Order page; I checked both on a live forecast (41 packets).
- A wrong medicine name returns the list of real names, so the assistant can correct itself. It reads only the app's public, aggregated figures: no patient records and no sign-in.
- Written in Go on the official MCP Go SDK, over stdio. Tests drive it through a real MCP client against a fake copy of the app.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" /> &nbsp;<b>Enterprise document platform</b> · E&M Technology House · 2026</summary>
<br>

A multi-tenant system where organisations upload, approve, search and archive documents. I'm its top contributor, working across the backend services, the AI features and the frontend.

- **Services:** Spring Boot (Java) services for auth, users, documents, workflow, configuration, audit and analytics, plus OCR and AI extraction services, all behind an API gateway. I added gateway trust, so services accept identity headers only from the gateway, and signed service-to-service tokens.
- **Data:** each service owns its PostgreSQL schema, versioned with Flyway. Services exchange Kafka events, and I made listener concurrency configurable. Scheduled jobs use ShedLock so they run once across replicas. Files live in MinIO.
- **Documents and OCR:** PDFs are split and OCR'd page by page in batches, including TIFF scans, and pages that already hold text skip OCR. The text is indexed in Elasticsearch, so search covers what's inside documents. Personal data is detected with Presidio and spaCy and masked by rules each tenant manages.
- **Workflows:** maker/checker approvals with delegations, return to a previous reviewer, comments, signatures and a "no approval" path that files a document straight away. Drafts are locked pessimistically so two people can't overwrite each other. Branch access can be granted for a limited time: nobody approves their own request, and a scheduled job removes expired grants. Departments and branches are isolated from each other, and every action goes to an audit log.
- **AI assistant:** document chat with summaries, voice input, and actions that run only after the user confirms a proposal token. When the LLM is switched off, summaries fall back to an extractive method.
- **Delivery:** an Angular frontend, Docker, Helm charts and a Jenkins pipeline. I brought 80+ screens into one design system, set production resource limits, sped up the document list and capped the workflow inbox, so the full stack runs on a 16 GB machine.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" /> &nbsp;<b>StokMini</b> · point of sale for small shops · 2026</summary>
<br>

A point-of-sale and inventory app now piloting with real shops. I'm its top contributor, working on the backend, the web app and the Android build.

- **Backend:** a Spring Boot modular monolith with modules for identity, inventory, sales, credit, expenses, procurement, reporting, subscriptions and sync. It runs on Supabase: Supabase issues the JWTs and Spring verifies them, and row-level security backs that up in the database. The schema has 50 SQL migrations, with separate dev and production projects.
- **Hard problems:** stock and sale operations ran as database functions and could race under concurrent tills, so I serialised them. I also took away anonymous access to the security-definer functions, which skip row-level security.
- **Offline:** the till keeps working without a connection. It unlocks with the login PIN, reads from a local cache, queues product edits and new items until the server is back, and checks the signed licence token on the device. A Playwright test covers an offline cold start.
- **Features I built:** a credit book (sell on credit, track who owes what, record repayments) with role rules such as cashiers can read it but not export it, expenses and a profit report, voiding sales, and the shop's activity log.
- **Operator console:** a separate console where the platform owner lists shops, manages per-person roles and sees an audit trail of operator actions.
- **Android:** the React and TypeScript app is packaged with Capacitor, with ML Kit barcode scanning. Requests go through native HTTP so the WebView's origin doesn't trip CORS, and native libraries are 16 KB aligned for the Play Store.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> &nbsp;<b>SaccoOS</b> · platform for savings cooperatives · 2026</summary>
<br>

A multi-tenant platform for SACCOs. I lead its development and build it test first.

- **Tenant isolation in the database:** every table carries a tenant ID under forced row-level security. Foreign keys include the tenant ID too, because Postgres skips row-level security when it checks a foreign key. A schema test fails the build if a new table breaks these rules, and an isolation test proves one tenant can't read another's data.
- **Auth:** Spring Boot runs as an OAuth2 resource server on Supabase Auth. A token hook adds each user's tenant, role and member ID to their token and strips any of those claims a client tried to send. Permissions are checked on every request. Clients can't reach the database API directly, so all access goes through Spring.
- **Staff and audit:** invitations that can be cancelled, staff codes that are never issued twice, former staff who keep their member access, and an append-only audit log.
- **Process:** an 18-part build plan the team claims tasks from, with scripts that track progress and Git hooks that block direct pushes to the main branches.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>ECHO</b> · banking chatbot for Pearl Bank Uganda · 2026</summary>
<br>

- I wrote the first version of the AI service in Python: a pipeline that classifies intent, sentiment and tone, then retrieves knowledge base answers (RAG) or calls banking tools.
- Sensitive tools ask for a one-time code first, through step-up verification, and every tool call is audit logged. A Node.js orchestrator manages chat sessions.
- Later I split the pipeline into auth, routing and LLM-execution middleware. I also added a knowledge base upload API, model settings that admins change at runtime, and a script that benchmarks models. It runs on self-hosted LLMs through Ollama, with Redis.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>Credit scoring</b> · loan default prediction for a SACCO · 2026</summary>
<br>

- Trained on 17,000 past loans. I added debt-to-income and loan-to-value features, and balanced the classes with SMOTE on the training split only, so no test data leaks into training.
- Logistic regression, decision tree, Random Forest and XGBoost are compared on ROC AUC, and the best one is kept. Random Forest won.
- A Flask API validates each application, scores it and explains the score with SHAP. Business rules then override the model: an applicant must be 18 to 75, debt-to-income can't exceed 60% and loan-to-value can't exceed 100%.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" /> &nbsp;<b>The African House</b> · marketplace for a client · 2026</summary>
<br>

A live multi-vendor marketplace that ran on WordPress, WooCommerce and Dokan. I moved it to my own Node.js server on PostgreSQL and kept the brand's look.

- **Migration:** a script pages through the WordPress and WooCommerce APIs and exports the catalogue: 15 products with prices and galleries, 36 categories, 17 Dokan vendor stores, 339 media files, 23 pages and the blog. Import scripts load it into Postgres with upserts, so a re-run updates rows instead of duplicating them. They then reset the ID sequences.
- **Schema:** relational tables for vendors, categories (a self-referencing tree), products, orders and users. Flexible product data such as galleries, attributes and order lines lives in JSONB, with a GIN index for category filters. The same code runs on SQLite when no database URL is set, so it works offline in development.
- **Auth:** passwords are hashed with scrypt and sessions use HMAC-signed tokens. Customers and vendors activate their accounts by email, and admins can suspend accounts.
- **Checkout:** the server re-prices every cart line from the database, so a tampered price in the browser changes nothing. Payment webhooks are checked against a shared secret. Images are compressed in the browser before upload.
- **Vendors:** onboarding, a setup wizard, a vendor studio for products and store settings, and order fulfilment. It's set up to deploy to Render with a Neon Postgres database, and there are backend and frontend test scripts.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> &nbsp;<b>ZikiTunes</b> · music streaming · 2024 to 2025</summary>
<br>

- I built Node.js and Express services and REST APIs for streaming and user interactions, tuned MongoDB and PostgreSQL queries, and secured sessions with JWTs.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>Gesture to text</b> · BSc final project · 2024</summary>
<br>

- In [hand-gesture-recognition](https://github.com/Yafet01/hand-gesture-recognition), hand signs shown to a webcam are typed as a message. MediaPipe finds 21 landmarks per hand. They are made relative to the wrist and scaled, and a small TensorFlow Lite network names the sign. It reads 99.4% of signs right on hands of people it never trained on.
- A sign types its phrase only after winning 12 of the last 15 frames with at least 80% confidence, and it must be released before it can type again, so flicker and a held hand don't type twice.
- It builds on an open-source MediaPipe gesture project, credited in the repo. I added the OK sign from 337 samples I recorded, the typing, a retraining script with a per-sign report, tests, and a port to MediaPipe's current Tasks API.
- [Try it in the browser](https://gesture-to-text.onrender.com): nothing is uploaded, and anyone can teach it new signs. Record samples from the webcam and the network retrains in the page in a few seconds.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>Medicine forecasting</b> and <b>Impiger Technologies</b> · 2024</summary>
<br>

- As a machine learning intern at Impiger, I helped build models for business use and automated data preparation and training.
- In the first version, I compared Random Forest, gradient boosting, decision tree and linear models on historical medicine data, then served the best one in a Streamlit app.
- I later rewrote it as [drug-prescription-app](https://github.com/Yafet01/drug-prescription-app): a Go API on SQLite with sign-in and roles, and a React and TypeScript app with forecast, what-if, explore and model pages. The forecasting method is now picked by backtesting seven candidates over ten past cutoffs. A simple two-months-back rule beat Random Forest and gradient boosting, and the app says so.
- [Try the live demo](https://medicine-demand-forecast.onrender.com). It runs on a free server that sleeps when idle, so the first visit can take up to a minute.

</details>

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
