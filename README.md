<div align="center">

# Wagner Lima 👋
### Backend Software Engineer | Java, Spring Boot, Kafka | AI Agents & Enterprise Integrations

I build backend systems that automate real business processes, from the first conversation with the business to code running in production.

🎓 MBA in Software Engineering (USP/ESALQ) · ☁️ AWS Certified Cloud Practitioner · 📍 Taubaté, SP, Brazil

[LinkedIn](https://www.linkedin.com/in/wagnerlimadev) · [RevestLabs](https://revestlabs.com.br) · [Decori](https://decorirevestimentos.com.br)

</div>

---

## 🚀 What I've built

**Sicredi (via Compass UOL): process automation with Java microservices**
- Automated a weekly INSS data request that took a branch manager a full day. The service reads the email with an internal LLM, queries Oracle, builds the Excel report and replies on its own, with retries and human hand-off for out-of-scope cases. Scenarios were mapped from 2 years of historical requests.
- Built a loan-portfolio reassignment service that consumes batches from Apache Kafka, applies business rules, updates client status in Oracle, reprocesses failures, sends a daily exceptions report and publishes segmented data to MongoDB for the analytics team. Covered by unit tests.

**V.tal (via Compass UOL): platform team**
- Production support for microservices: investigating reported failures, analyzing root cause and proposing fixes.

**[RevestLabs](https://revestlabs.com.br): B2B SaaS ERP (co-founder, product engineer)**
- Orders, inventory and billing for concrete-cladding factories, in production. Requirements gathered with manufacturers, data modeling, PostgreSQL with per-company data isolation (Row Level Security), serverless backend on Supabase, Stripe subscriptions, AI agents that use each customer's history, React + TypeScript front-end.

**[Decori Revestimentos](https://decorirevestimentos.com.br): website and product catalog (client project, built as a pair)**
- Product showcase with a dynamic catalog, product pages, an admin panel for the client, technical SEO and lazy-loaded routes. React, TypeScript, Supabase.

**[REST vs GraphQL vs gRPC benchmark](https://github.com/WagnerSousaLima/tcc-api-performance): MBA thesis (grade 9.45/10)**
- Same business logic in Java 21 + Spring Boot exposed through three APIs and 30 load tests with Grafana k6. Under sustained load, gRPC delivered 37% more throughput than REST with 3x lower variation.

---

## ⚙️ Stack

- **Backend:** Java · Spring Boot · Spring Data JPA · Microservices · Apache Kafka · RabbitMQ · REST · SOAP · gRPC · GraphQL
- **Data:** PostgreSQL · Oracle · MongoDB · Supabase
- **AI:** LLM integration · AI agents · Claude Code · Cursor · Spec-Driven Development
- **Cloud & tooling:** AWS · Docker · Git · Grafana k6 · Unit testing
- **Frontend (supporting):** React · TypeScript

---

## 🧭 How I work

- Start from the business problem and map real scenarios before designing.
- Document technical decisions before writing code.
- Plan for failure: retries, reprocessing, validation and human hand-off where automation should stop.
- Measure before choosing: architecture is a trade-off backed by data.

Before tech, I spent 10 years in B2B consultative sales. Today I also teach technology, which keeps my technical communication sharp.
