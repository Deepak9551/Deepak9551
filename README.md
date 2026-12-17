<h1 align="center">Deepak Kumar</h1>
<h3 align="center">☕ Java Backend Developer · Spring Boot · Microservices · Spring AI</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=3345C7&center=true&vCenter=true&width=700&lines=Secure+REST+APIs+with+Spring+Boot+%26+Spring+Security;Microservices+%7C+Kafka+%7C+Redis+%7C+Docker;RAG+%2B+MCP+%2B+Tool+Calling+with+Spring+AI;Open+to+Java+Backend+Developer+roles" alt="typing" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/deepak-kumar-a09a63205"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:12pcm.deepak@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Open%20to-Work-2ea44f?style=for-the-badge" />
  <img src="https://komarev.com/ghpvc/?username=Deepak9551&label=Profile%20views&color=3345c7&style=for-the-badge" />
</p>

---

## 👨‍💻 About

- 🎓 Final-year B.Tech CSE, DSMNRU Lucknow · 📍 Lucknow, India
- ☕ I build secure, tested REST APIs and microservices with **Java + Spring Boot**
- 🤖 I add AI features to Java services using **Spring AI** (RAG, MCP, tool calling, chat memory)
- 🧪 I test with **JUnit** and integration tests, and ship with **Docker**
- 🎯 Looking for my first **Java Backend Developer / Software Engineer** role

---

## 🛠️ Tech Stack

### Backend (Java & Spring)
<p>
  <img src="https://skillicons.dev/icons?i=java,spring,hibernate,maven,gradle&perline=10" /><br>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20MVC-6DB33F?style=flat-square&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
  <img src="https://img.shields.io/badge/Microservices-0b7f7a?style=flat-square" />
  <img src="https://img.shields.io/badge/AOP-6b4fbb?style=flat-square" />
</p>

### AI Engineering (Spring AI)
<p>
  <img src="https://img.shields.io/badge/Spring%20AI-6DB33F?style=flat-square&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-0b7f7a?style=flat-square" />
  <img src="https://img.shields.io/badge/MCP-5f3dc4?style=flat-square" />
  <img src="https://img.shields.io/badge/Tool%20Calling-e8590c?style=flat-square" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenRouter-6741d9?style=flat-square" />
  <img src="https://img.shields.io/badge/AWS%20Bedrock-FF9900?style=flat-square&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Chat%20Memory%20(JDBC)-1971c2?style=flat-square" />
</p>

### Security & APIs
<p>
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
  <img src="https://img.shields.io/badge/RBAC-c92a2a?style=flat-square" />
  <img src="https://img.shields.io/badge/REST-3345c7?style=flat-square" />
  <img src="https://img.shields.io/badge/Swagger%20/%20OpenAPI%203.1-85EA2D?style=flat-square&logo=swagger&logoColor=black" />
  <img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" />
</p>

### Databases & Messaging
<p>
  <img src="https://skillicons.dev/icons?i=mysql,mongodb,redis,kafka,rabbitmq&perline=10" /><br>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/ActiveMQ-c92a2a?style=flat-square&logo=apache&logoColor=white" />
</p>

### DevOps, Cloud & Testing
<p>
  <img src="https://skillicons.dev/icons?i=docker,aws,linux,git,github,postman&perline=10" /><br>
  <img src="https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white" />
  <img src="https://img.shields.io/badge/Integration%20Testing-3345c7?style=flat-square" />
  <img src="https://img.shields.io/badge/Log4j-868e96?style=flat-square" />
</p>

### Languages & Web
<p>
  <img src="https://skillicons.dev/icons?i=java,python,js,nodejs,express,react,html,css,eclipse,pycharm&perline=10" />
</p>

### Core Concepts
`Data Structures & Algorithms` · `OOP` · `SOLID Principles` · `Design Patterns` · `AOP` · `Java 8 Features`

---

## 🏗️ Architecture I Build

### 1. Layered architecture (used in my Spring Boot APIs)
```mermaid
flowchart LR
    C[Client] --> F[Security Filter<br/>JWT]
    F --> CT[Controller<br/>REST + Validation]
    CT --> S[Service<br/>Business Logic]
    S --> R[Repository<br/>Spring Data JPA]
    R --> DB[(MySQL)]
    S --> RD[(Redis Cache)]
    CT -.DTO.- S
    EX[Global Exception<br/>Handler] -.-> CT
```

### 2. JWT authentication and RBAC flow
```mermaid
sequenceDiagram
    participant U as User
    participant A as Auth API
    participant F as JWT Filter
    participant API as Protected API
    U->>A: POST /login (credentials)
    A-->>U: JWT (role in claims)
    U->>F: Request + JWT
    F->>F: Validate signature, expiry, role
    F->>API: Allowed (ROLE_USER / ROLE_ADMIN)
    API-->>U: Response
```

### 3. Event-driven microservices
```mermaid
flowchart LR
    GW[API Gateway] --> B[Booking Service]
    GW --> D[Driver Service]
    GW --> P[Payment Service]
    B -- events --> K{{Kafka / RabbitMQ}}
    P -- events --> K
    K --> N[Notification Service]
    B --> DB1[(DB)]
    P --> DB2[(DB)]
```

### 4. RAG + tool calling pipeline (Spring AI)
```mermaid
flowchart LR
    PDF[PDF Documents] --> E[ETL: read, split, embed]
    E --> Q[(Qdrant Vector Store)]
    U[User Question] --> CC[ChatClient]
    CC --> A[RAG Advisor<br/>similarity search]
    A --> Q
    CC --> M[(JDBC Chat Memory)]
    CC --> T[Tool Calling<br/>create / fetch tickets via JPA]
    CC --> L[LLM<br/>OpenRouter / AWS Bedrock]
    L --> R[Streamed Response]
```

---

## 🧩 Design Patterns

| Pattern | Where it appears |
|---|---|
| **Adapter** | Applied in **BookMyCab** to keep booking logic independent of external providers |
| **DTO** | Request/response objects in my APIs, so entities never leak to clients |
| **Layered Architecture** | Controller → Service → Repository in every Spring Boot project |
| **State via Enums** | Booking lifecycle managed with Enums in **BookMyCab** |
| **Repository** | Spring Data JPA repositories in StayNest, Journal API, AI-Engineer |
| **Dependency Injection / IoC** | Spring beans and constructor injection everywhere |
| **Singleton** | Spring beans (default scope) |
| **Proxy (AOP)** | Logging, transactions and security via Spring AOP |
| **Builder** | Building DTOs and Spring AI prompts/requests |
| **Strategy** | Swapping behaviors (e.g. different AI models through one interface) |
| **Factory** | Bean creation and model clients via Spring configuration |
| **Observer** | Event-driven flows with Kafka/RabbitMQ and Spring events |

**Principles:** SOLID · separation of concerns · fail-fast validation · centralized exception handling

---

## 🚀 Featured Projects

| Project | Highlights | Stack |
|---|---|---|
| 🤖 **[AI-Engineer](https://github.com/Deepak9551/AI-Engineer)** | RAG helpdesk with PDF ingestion, LLM tool calling for tickets, MCP server and client, JDBC chat memory, token-usage advisor, streaming APIs | Spring AI, Qdrant, JPA, Docker, OpenRouter, AWS Bedrock |
| 🏠 **[StayNest](https://github.com/Deepak9551/stay_nest_backend)** | Airbnb-like platform: JWT + RBAC, reservations, Stripe payments with webhook verification, global exception handling, Swagger | Spring Boot, Spring Security, MySQL, Stripe |
| 🚖 **BookMyCab** | Ride-booking backend: layered architecture, DTOs, JWT cookie auth, Adapter pattern, enum-driven lifecycle | Spring Boot, Microservices, JWT |
| 📝 **Journal REST API** | Secure notes API: Admin/User roles, Redis caching, email notifications, OpenAPI 3.1 docs | Spring Boot, JPA, Redis, Swagger |

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Deepak9551&show_icons=true&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Deepak9551&layout=compact&hide_border=true" />
</p>

---

## 📫 Let's Connect

I'm looking for a **Java Backend Developer / Software Engineer** role.
📧 12pcm.deepak@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/deepak-kumar-a09a63205)
