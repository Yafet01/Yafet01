<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=28&pause=1200&color=2EA98F&center=true&vCenter=true&width=640&lines=Hi%2C+I'm+Yafet+Tedros;Software+Engineer+%C2%B7+Backend+%26+AI;Spring+Boot+%C2%B7+FastAPI+%C2%B7+React+%C2%B7+LLMs;Building+from+Kampala%2C+Uganda" alt="Hi, I'm Yafet Tedros. Software engineer, backend and AI." />

<p>
  <a href="mailto:yafettedros1@gmail.com"><img src="https://img.shields.io/badge/Email-yafettedros1%40gmail.com-00463C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/yafet-tedros/"><img src="https://img.shields.io/badge/LinkedIn-yafet--tedros-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Based_in-Kampala%2C_Uganda-FF6F59?style=for-the-badge" alt="Based in Kampala, Uganda" />
</p>

<img src="https://komarev.com/ghpvc/?username=Yafet01&label=Profile%20views&color=00463C&style=flat-square" alt="Profile views" />

</div>

---

### About me

I'm a software engineer who builds production systems end to end: backend services and APIs, AI features such as document understanding, search and chat assistants, and the web and mobile apps people use on top of them.

- **Now:** AI/ML Lead at **E&M Technology House**, and a core developer at **SME Tech Hub**
- **Focus:** microservices, event-driven systems, OCR and NLP pipelines, and self-hosted LLMs
- **Ask me about:** Spring Boot, FastAPI, Kafka, Elasticsearch, or running AI on your own servers
- **Languages:** English (fluent) · Tigrinya (fluent)

---

### What I've built

Most of this work lives in private company repositories, so it shows on my graph as private contributions. Click a project to see how it's built.

| Project | What it is | My part |
|---|---|---|
| **Enterprise document platform** | Multi-tenant system to upload, approve, search and archive documents | Top contributor: services, AI pipeline, workflows, frontend |
| **StokMini** | Point-of-sale and inventory app piloting with real shops | Top contributor (238 of 476 commits): API, web app, Android |
| **ECHO** | AI banking chatbot for Pearl Bank Uganda | Language understanding pipeline and knowledge base |
| **SaccoOS** | Platform for savings cooperatives | Architecture and the team's delivery plan |
| **The African House** | Multi-vendor marketplace for a client | Rebuilt it from WordPress as a custom platform |

<details>
<summary><b>Enterprise document platform</b>: how it's built</summary>
<br>

- **Services:** 10+ Spring Boot (Java) microservices behind an API gateway that validates JWTs and rate-limits traffic. Auth, users, documents, workflow, configuration, audit and analytics each run on their own.
- **Messaging and data:** the services talk through Kafka events, and each owns its own PostgreSQL schema. Files live in MinIO (S3-compatible), with compression and duplicate detection.
- **AI service:** Python and FastAPI. OCR (PaddleOCR, docTR) turns scans into text indexed in Elasticsearch, so search covers what's inside documents. Personal data is detected and masked with Presidio and spaCy, using rules each tenant controls. Classification and semantic search use sentence-transformers.
- **Workflows:** maker/checker approvals run on a state machine with SLAs, a reviewer inbox and notifications, scoped by branch and department, and every action lands in a tamper-evident audit log.
- **Delivery:** an Angular frontend, Docker Compose locally, Helm charts, and a Jenkins pipeline that runs the Maven and Angular tests and builds an image for each service.

</details>

<details>
<summary><b>StokMini</b>: how it's built</summary>
<br>

- **Backend:** a Spring Boot REST API on Supabase (PostgreSQL, auth and file storage), with separate dev and production projects.
- **Web:** React and TypeScript, built with Vite, and installable as a PWA. A separate operator console lets the platform owner manage shops and subscriptions.
- **Android:** the same app packaged with Capacitor, with ML Kit barcode scanning, built to Play Store requirements.

</details>

<details>
<summary><b>ECHO</b>: how it's built</summary>
<br>

- A Python backend whose message pipeline classifies intent, sentiment and tone before answering.
- A knowledge base API, and an admin screen for model settings. It runs on self-hosted LLMs through Ollama, with Redis and a Next.js frontend.

</details>

<details>
<summary><b>SaccoOS</b>: how it's built</summary>
<br>

- A multi-tenant Spring Boot backend secured as an OAuth2 resource server, with a React frontend and PostgreSQL.
- Staff ID formats, sign-in methods and other rules are set per tenant instead of being hard-coded.

</details>

<details>
<summary><b>The African House</b>: how it's built</summary>
<br>

- Node.js and PostgreSQL in place of WordPress, WooCommerce and Dokan, with all live business data migrated.
- Token-guarded routes, checkout totals verified on the server, and image compression in the browser before upload.

</details>

#### Open source

| Repo | What it is |
|---|---|
| [drug-prescription-app](https://github.com/Yafet01/drug-prescription-app) | Predicts disease and medicine from prescription data. Streamlit, scikit-learn, pandas, bcrypt-hashed sign-in |
| [prediction](https://github.com/Yafet01/prediction) | Medicine demand forecasting. Compares Random Forest, gradient boosting and linear models in Jupyter |
| [blogging-platform](https://github.com/Yafet01/blogging-platform) | REST API for blog posts. Node.js, Express, MongoDB |
| [Task-Tracker-CLI](https://github.com/Yafet01/Task-Tracker-CLI) · [expense-tracker](https://github.com/Yafet01/expense-tracker) · [github-user-activity](https://github.com/Yafet01/github-user-activity) | Node.js command-line tools that store data in JSON files or call the GitHub API |

---

### Tech stack

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <br />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka" />
  <br />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <br />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white" alt="Elasticsearch" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <br />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
</p>

---

### Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Yafet01&theme=transparent&hide_border=true&ring=2EA98F&fire=FF6F59&currStreakLabel=2EA98F" alt="GitHub streak" />

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yafet01/Yafet01/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Yafet01/Yafet01/output/github-contribution-grid-snake.svg">
  <img alt="A snake eating through my contribution graph" src="https://raw.githubusercontent.com/Yafet01/Yafet01/output/github-contribution-grid-snake.svg">
</picture>

</div>
