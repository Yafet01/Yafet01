## Yafet Tedros Weldeab

Software engineer in Kampala. I build backend services and APIs, AI features such as document understanding, search and chat assistants, and the web and mobile apps on top of them.

I'm AI/ML Lead at E&M Technology House and a core developer at SME Tech Hub. Most of that work lives in private company repositories, so it shows here only as contributions. The projects and how they're built are described below.

### Enterprise document management platform · E&M Technology House

A multi-tenant system where organisations upload, approve, search and archive documents.

- **Architecture.** 10+ Spring Boot (Java) microservices behind an API gateway that validates JWTs and rate-limits traffic. Separate services handle auth, users, documents, workflow, configuration, audit and analytics. They talk to each other through Kafka events, and each owns its own PostgreSQL schema.
- **AI service.** A Python/FastAPI service runs OCR (PaddleOCR, docTR) on scans and indexes the text in Elasticsearch, so search covers document contents, not just file names. It also detects and masks personal data (Presidio, spaCy) with rules each tenant controls, and does classification and semantic search (sentence-transformers).
- **Workflows.** Maker/checker approvals run on a state machine with SLAs, a reviewer inbox and notifications, scoped by branch and department. Every action lands in a tamper-evident audit log.
- **Storage.** Files live in MinIO (S3-compatible). The system compresses them, detects duplicates and converts approved Office files to archival PDF.
- **Frontend and delivery.** An Angular frontend, Docker Compose locally, Helm charts, and a Jenkins pipeline that runs Maven and Angular tests and builds an image for each service.

### StokMini · point-of-sale and inventory for small shops

Piloting with real shops. I'm the top contributor.

- **Backend.** A Spring Boot REST API on Supabase (PostgreSQL, auth and file storage), with separate dev and production projects.
- **Web.** A React and TypeScript app built with Vite. It also installs as a PWA. A separate operator console lets the platform owner manage shops and subscriptions.
- **Android.** The same web app packaged with Capacitor, using ML Kit for barcode scanning, and built to Play Store requirements.

### ECHO · AI banking chatbot for Pearl Bank Uganda

- A Python backend with a message pipeline that classifies intent, sentiment and tone before answering.
- A knowledge base API, and an admin screen for model settings. It runs on self-hosted LLMs through Ollama, with Redis and a Next.js frontend.

### SaccoOS · platform for savings cooperatives

- A multi-tenant Spring Boot backend secured as an OAuth2 resource server, with a React frontend and PostgreSQL. Staff ID formats, sign-in methods and other rules are configured per tenant.
- I lead the architecture and the phased build plan the team works from.

### Public projects

| Project | What it is and how it's built |
|---|---|
| [drug-prescription-app](https://github.com/Yafet01/drug-prescription-app) | Predicts disease and medicine from prescription data. A Streamlit app with scikit-learn models, pandas, and bcrypt-hashed sign-in |
| [prediction](https://github.com/Yafet01/prediction) | Medicine demand forecasting with scikit-learn, explored in Jupyter notebooks |
| [blogging-platform](https://github.com/Yafet01/blogging-platform) | A REST API for posts with Node.js, Express and MongoDB (Mongoose) |
| [expense-tracker](https://github.com/Yafet01/expense-tracker) · [Task-Tracker-CLI](https://github.com/Yafet01/Task-Tracker-CLI) · [github-user-activity](https://github.com/Yafet01/github-user-activity) | Node.js command-line tools. They store data in JSON files and call the GitHub REST API |
| [AutomateFile](https://github.com/Yafet01/AutomateFile) | A Python script that sorts downloaded files into folders by type |

### Tools I use

Java · Python · TypeScript · Spring Boot · Node.js · FastAPI · React · Angular · PostgreSQL · MongoDB · Redis · Elasticsearch · Kafka · Docker · AWS · LLMs · NLP · scikit-learn

### Contact

[LinkedIn](https://www.linkedin.com/in/yafet-tedros/) · yafettedros1@gmail.com
