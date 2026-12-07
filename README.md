<p align="center">
  <img src="./route-map.svg" alt="Route map of my work from 2024 to 2026. Three lines, Backend, AI & ML and Web & mobile, run through my jobs and projects: Impiger, medicine forecasting, ZikiTunes, African House, the document platform, the ECHO chatbot, credit scoring, StokMini and SaccoOS." width="100%" />
</p>

I build backend services and APIs, AI features such as document understanding, search and chat assistants, and the web and mobile apps on top. My career is drawn above as a metro map. Each line is a skill track, and each stop is a job or project. Where lines meet, a project used all of them.

**Now:** AI/ML Lead at E&M Technology House, and a core developer at SME Tech Hub. Most of that code is in private company repositories, so the stops are described below. Open one to see how it's built.

---

### The stops

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" /> &nbsp;<b>Enterprise document platform</b> · E&M Technology House · 2026</summary>
<br>

A multi-tenant system where organisations upload, approve, search and archive documents. I'm its top contributor.

- **Services:** 10+ Spring Boot (Java) microservices behind an API gateway that validates JWTs and rate-limits traffic. Auth, users, documents, workflow, configuration, audit and analytics each run on their own.
- **Messaging and data:** the services talk through Kafka events, and each owns its own PostgreSQL schema. Files live in MinIO, with compression and duplicate detection.
- **AI service:** Python and FastAPI. OCR (PaddleOCR, docTR) turns scans into text indexed in Elasticsearch, so search covers what's inside documents. Personal data is detected and masked with Presidio and spaCy, using rules each tenant controls.
- **Workflows:** maker/checker approvals run on a state machine with SLAs, a reviewer inbox and notifications. They're scoped by branch and department, and every action is written to a tamper-evident audit log.
- **Delivery:** an Angular frontend, Docker, Helm charts, and a Jenkins pipeline that tests and builds every service. I also brought 80+ screens into one design system and cut the stack's memory needs so it runs on a 16 GB machine.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" /> &nbsp;<b>StokMini</b> · point of sale for small shops · 2026</summary>
<br>

A point-of-sale and inventory app now piloting with real shops. I'm the top contributor, with 238 of its 476 commits.

- **Backend:** a Spring Boot REST API on Supabase (PostgreSQL, auth and file storage), with separate dev and production projects.
- **Web:** React and TypeScript, built with Vite and installable as a PWA. A separate operator console lets the platform owner manage shops and subscriptions.
- **Android:** the same app packaged with Capacitor, with ML Kit barcode scanning, built to Play Store requirements.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>ECHO</b> · banking chatbot for Pearl Bank Uganda · 2026</summary>
<br>

- I built the message pipeline that classifies intent, sentiment and tone before the bot answers.
- I also built a knowledge base API and an admin screen for model settings. It runs on self-hosted LLMs through Ollama, with Redis and a Next.js frontend.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>Credit scoring</b> · loan default prediction for a SACCO · 2026</summary>
<br>

- A scikit-learn Random Forest trained on past loans, with a layer of business rules on top.
- SHAP values explain every prediction, so each score can be justified.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> &nbsp;<b>SaccoOS</b> · platform for savings cooperatives · 2026</summary>
<br>

- A multi-tenant Spring Boot backend secured as an OAuth2 resource server, with a React frontend and PostgreSQL.
- Staff ID formats, sign-in methods and other rules are set per tenant, not hard-coded. I lead the architecture and the phased plan the team builds from.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> <img src="https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square" alt="Web and mobile" /> &nbsp;<b>The African House</b> · marketplace for a client · 2025</summary>
<br>

- I rebuilt a live WordPress, WooCommerce and Dokan marketplace on Node.js and PostgreSQL, keeping the brand and migrating all live business data.
- It has token-guarded routes, checkout totals verified on the server, and image compression in the browser before upload.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-Backend-ff6f59?style=flat-square" alt="Backend" /> &nbsp;<b>ZikiTunes</b> · music streaming · 2024 to 2025</summary>
<br>

- I built Node.js and Express services and REST APIs for streaming and user interactions, tuned MongoDB and PostgreSQL queries, and secured sessions with JWTs.

</details>

<details>
<summary><img src="https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square" alt="AI and ML" /> &nbsp;<b>Medicine forecasting</b> and <b>Impiger Technologies</b> · 2024</summary>
<br>

- As a machine learning intern at Impiger, I helped build models for business use and automated data preparation and training.
- In [prediction](https://github.com/Yafet01/prediction), I compared Random Forest, gradient boosting, decision tree and linear models on historical medicine data, then served the best one in a Streamlit app.

</details>

---

### Off the main line

Smaller public projects I built to practise.

| Repo | What it is |
|---|---|
| [drug-prescription-app](https://github.com/Yafet01/drug-prescription-app) | Predicts disease and medicine from prescription data. Streamlit, scikit-learn, pandas, bcrypt-hashed sign-in |
| [blogging-platform](https://github.com/Yafet01/blogging-platform) | REST API for blog posts. Node.js, Express, MongoDB |
| [Task-Tracker-CLI](https://github.com/Yafet01/Task-Tracker-CLI) · [expense-tracker](https://github.com/Yafet01/expense-tracker) · [github-user-activity](https://github.com/Yafet01/github-user-activity) | Node.js command-line tools that store data in JSON files or call the GitHub API |

---

### Tools, by line

| Line | What I use |
|---|---|
| ![Backend](https://img.shields.io/badge/-Backend-ff6f59?style=flat-square) | Java, Spring Boot, Node.js, Express, Python, FastAPI, Kafka, REST, PostgreSQL, Redis, MongoDB |
| ![AI & ML](https://img.shields.io/badge/-AI_%26_ML-c9e7a1?style=flat-square) | LLMs and tool-calling agents, Ollama, OCR, spaCy, Presidio, sentence-transformers, scikit-learn, SHAP, PyTorch |
| ![Web & mobile](https://img.shields.io/badge/-Web_%26_mobile-5fd3c4?style=flat-square) | TypeScript, Angular, React, Next.js, Tailwind CSS, Android with Capacitor |
| ![Infrastructure](https://img.shields.io/badge/-Infrastructure-00463c?style=flat-square) | Docker, Helm, Jenkins, Elasticsearch, MinIO, Supabase, AWS |

---

### Next stop

I'm open to backend, AI and full-stack roles, remote or in Kampala.
Email me at **yafettedros1@gmail.com** or find me on [LinkedIn](https://www.linkedin.com/in/yafet-tedros/).
