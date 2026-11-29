<h1 align="center">Hi 👋, I'm Akhilesh Chitare</h1>

<h3 align="center">
Java Backend Developer | Spring Boot · Microservices · Spring Security · Docker | IEEE Published
</h3>

<p align="center">
Backend developer building secure, scalable systems using Java 17 and Spring Boot.
6 months of internship experience. 3 deployed projects. 1 IEEE publication.
</p>

---

## 👨‍💻 About Me

- 🎓 B.Tech, Computer Science & Engineering — G.H. Raisoni College of Engineering and Management, Nagpur (2026, CGPA 8.31)
- 💼 Java Developer Intern at **AB Infotech Solutions Pvt. Ltd.** (Dec 2025 – Jun 2026) — built the Spring Boot backend of a CRM platform
- 🚀 Built **HireForge AI** — evolved from a Spring Boot monolith to a **6-service microservices system** with Spring Cloud Gateway, Netflix Eureka, Redis caching, Docker and GitHub Actions CI/CD
- 🔐 Hands-on with Spring Security, JWT, Hibernate/JPA, REST APIs, Spring Data JPA, BCrypt, Bean Validation
- 🧪 Wrote **51 unit tests** (JUnit 5 + Mockito) across 5 services — found and fixed CI pipeline skipping all tests with `-DskipTests`
- 📡 Microservices: Spring Cloud Gateway · Netflix Eureka · Service Discovery · API Gateway
- 📰 Co-author, **IEEE CNC-2025** publication — YOLOv8-based soybean leaf disease detection with severity grading
- 🎯 Goal: Build production-ready, scalable backend systems

---

## 🚀 Tech Stack

### Backend
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="45" title="Java"/>
<img src="https://www.vectorlogo.zone/logos/springio/springio-icon.svg" width="45" title="Spring Boot"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" width="45" title="MySQL"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" width="45" title="Docker"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="45" title="Git"/>
<img src="https://www.vectorlogo.zone/logos/getpostman/getpostman-icon.svg" width="45" title="Postman"/>
</p>

**Core:** Java 17 · Spring Boot · Spring Framework · Spring MVC · Spring Web · Spring Security · Spring Data JPA · Hibernate (ORM) · REST APIs · JWT Authentication · BCrypt · Bean Validation · Lombok

**Microservices:** Spring Cloud Gateway · Netflix Eureka · Service Discovery · API Gateway · Spring RestClient

**Caching:** Redis (Spring Cache abstraction · @Cacheable · MD5-based cache keys · Docker Compose integration)

**Testing:** JUnit 5 · Mockito · Postman · Swagger/OpenAPI

**Database:** MySQL · SQLite · RDBMS · SQL · Database Design · JPA Repositories

**DevOps:** Docker · Docker Compose · Maven · Git · GitHub · GitHub Actions (CI/CD)

**Engineering:** OOP · Design Patterns · SOLID Principles · Clean Code · DSA · Exception Handling · Multithreading · JDBC · JVM Fundamentals

**Tools:** IntelliJ IDEA · Postman · Swagger/OpenAPI · Apache PDFBox · Apache POI

**AI Tools:** Claude (Claude 101 · AI Fluency — Claude Academy, Nov 2026) · Prompt Engineering (IBM SkillsBuild, Nov 2026)

---

## 📌 Projects

### 🚀 HireForge AI — AI-Powered Resume Analyzer & Job Toolkit

> Evolved from a Spring Boot monolith to a **6-service microservices architecture**

**Repos:**
- Monolith: [github.com/Akhilesh9911/hireforge-ai](https://github.com/Akhilesh9911/hireforge-ai)
- Microservices: [github.com/Akhilesh9911/hireforge-ai-microservices](https://github.com/Akhilesh9911/hireforge-ai-microservices)

**Architecture:**

| Service | Responsibility |
|---|---|
| API Gateway | JWT validation, routing, X-User-Id header injection |
| Eureka Server | Service discovery and registry |
| Auth Service | Registration, login, JWT issuance |
| Resume Service | PDF/DOCX parsing, Gemini API integration, Redis caching |
| Interview Service | AI-generated interview questions |
| Job Tracker Service | CRUD job application tracking |

**Key Engineering:**
- JWT validation centralized at API Gateway — downstream services fully decoupled from auth via `X-User-Id` header injection
- Redis caching on the resume analysis endpoint using `@Cacheable` with MD5 file hash as cache key — avoids redundant Gemini API calls for the same resume; 24-hour TTL via Docker Compose
- Multi-format resume parsing pipeline — PDF (Apache PDFBox) + DOCX (Apache POI) → Google Gemini API (gemini-2.5-flash) for ATS scoring and skills gap analysis
- Wrote **51 unit tests** (JUnit 5 + Mockito) across 5 services covering JWT validation, service logic, file parsing and cache hit/miss behavior
- Found CI pipeline was running `mvn clean package -DskipTests` — every green build ran zero tests; fixed it and caught 4 real bugs including a gateway security flaw where any path containing `/api/auth/login` skipped authentication (now exact match)
- Containerized all 6 services with multi-stage Dockerfiles and Docker Compose with MySQL + Redis health checks
- GitHub Actions CI/CD matrix pipeline building all 6 services in parallel

**Tech:** Java 17 · Spring Boot · Spring Security · JWT · Spring Data JPA · Hibernate · MySQL · Redis · Spring Cloud Gateway · Netflix Eureka · Spring RestClient · Apache PDFBox · Apache POI · Google Gemini API · Docker · Docker Compose · GitHub Actions · JUnit 5 · Mockito · Maven

---

### 💼 CRM System — Customer Relationship Management Platform

> Spring Boot backend built during internship at AB Infotech Solutions Pvt. Ltd.

**Repo:** [github.com/Akhilesh9911/crm-system-fullstack](https://github.com/Akhilesh9911/crm-system-fullstack)

**Key Engineering:**
- Spring Boot REST API layer with 45+ endpoints covering Leads, Contacts, Deals, Tasks, Activities and Notifications
- Normalized **9-table MySQL schema** with FK constraints and cascade rules
- **5-stage deal pipeline** (PROSPECTING → PROPOSAL → NEGOTIATION → CLOSED_WON/LOST) with dedicated `PATCH /deals/{id}/stage` endpoint
- Immutable **Activity audit log** tracking all entity lifecycle events automatically
- **RBAC** (USER/ADMIN) with Spring Security, JWT stateless auth and `@PreAuthorize` method-level security
- **Cross-entity global search API** across Leads, Contacts, Deals, Tasks with case-insensitive matching
- **4 analytics dashboard endpoints** — pipeline summary, deals-by-stage, leads-by-month, tasks-by-priority
- JavaMailSender integration for transactional emails and secure password reset with time-limited tokens

**Tech:** Java 17 · Spring Boot · Spring Security · JWT · Spring Data JPA · Hibernate · MySQL · JavaMailSender · Lombok · Maven

---

### 🌿 Soybean Leaf Disease Detection — IEEE CNC-2025

> Co-authored research paper published at IEEE International Conference on Communication Networks and Computing (CNC-2025)

**Publication:** [ieeexplore.ieee.org/document/11484568](https://ieeexplore.ieee.org/document/11484568)
**Repo:** [github.com/Akhilesh9911/Soyabean_Leaf_Disease_Detection](https://github.com/Akhilesh9911/Soyabean_Leaf_Disease_Detection)

**Key Engineering:**
- YOLOv8-based detection model and a PyTorch CNN for severity classification on a 1,147-image soybean leaf dataset; reported accuracy 97% (detection) and 98% (severity classification)
- Handled image preprocessing, annotation and model training
- Flask web application with session-based authentication, SQLite-based per-user analysis history and secure password reset with time-limited tokens
- Deployed on Render via Gunicorn

**Tech:** Python · PyTorch · YOLOv8 · OpenCV · Flask · SQLite · Gunicorn · Render

---

## 📜 Certifications

- Claude 101 — Claude Academy (Nov 2026)
- AI Fluency: Framework & Foundations — Claude Academy (Nov 2026)
- Craft Precise Prompts for AI Models — IBM SkillsBuild (Nov 2026)
- Spring Boot — ScholarHat
- Java OOP — Udemy
- Accenture Developer Job Simulation — Forage

---

## 🎯 Current Focus

- ✔ Building production-ready Java backend systems
- ✔ Deepening microservices and distributed systems knowledge
- ✔ Writing clean, maintainable, SOLID code
- ✔ Improving DSA and problem-solving skills
- ✔ Open to entry-level Java Backend Developer / Software Developer roles

---

## 🤝 Connect With Me

<p align="left">
<a href="https://www.linkedin.com/in/akhilesh00/">
<img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" width="35"/>
</a>
</p>

📧 akhileshchitare04@gmail.com
🔗 [linkedin.com/in/akhilesh00](https://www.linkedin.com/in/akhilesh00/)
💻 [github.com/Akhilesh9911](https://github.com/Akhilesh9911)

---

## ⚡ Fun Fact
🧩 Rubik's Cube solver — average solve time under 30 seconds
