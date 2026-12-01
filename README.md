## Harshwardhan Bhaskar

Final-year B.Tech CSE undergraduate at BIT Mesra (2027) targeting Software Development Engineer and Backend Engineering roles. I build concurrent backend services in Java (Spring Boot), Python (FastAPI), and Go, with hands-on experience in async pipelines, transaction safety, multi-tenant PostgreSQL isolation, and Prometheus observability.

### Focus Areas

- Backend architecture, system design, and transactional consistency (Spring Boot, PostgreSQL, Redis)
- Concurrency, async worker pools, and event-driven systems (Java, Go, gRPC, NATS JetStream)
- Applied AI/CV integration (OpenCV, FastAPI inference pipelines, ReAct tool orchestration)

### Skills

- **Core CS & Architecture:** Data Structures & Algorithms (400+ LeetCode), System Design, OOP, Operating Systems, DBMS, Computer Networks
- **Languages:** Java, Python, Go, C++, TypeScript, SQL
- **Backend & Concurrency:** Spring Boot, FastAPI, REST APIs, gRPC, WebSockets, Async Thread Pools (`@Async`, `ThreadPoolExecutor`), JWT, Multi-Tenancy
- **Databases & Caching:** PostgreSQL, SQL Transactions & Row-Level Locking (`FOR UPDATE`), Row-Level Security (RLS), Redis, Supabase
- **Testing & Observability:** JUnit 5, Pytest, Prometheus, Correlation IDs (`X-Request-ID`), Latency Tracing
- **Infra & Applied AI:** Docker, AWS (EC2), Linux, CI/CD, Git, OpenCV, LLM API Orchestration

### Selected Projects

| Repository | Engineering Scope & Verified Results | Stack |
|---|---|---|
| [Cypherdon](https://github.com/HarshwardhanBhaskar/Cypherdon) | Async vetting pipeline (`<180 ms` HTTP 202 vs `~15 s` blocking), `10`-thread `CountDownLatch`-verified double-entry ledger, `TenantFilter` isolation, `<50 ms` p95 FastAPI ops, `13/13` Pytest | Java 21 · Spring Boot · FastAPI · PostgreSQL · Prometheus |
| [AIEN](https://github.com/HarshwardhanBhaskar/AIEN) | Event-driven transaction engine with transactional outbox (`SKIP LOCKED`), lexicographical `FOR UPDATE` locking, Redis idempotency, mTLS gRPC, and SHA-256 audit ledger | Go · gRPC · NATS JetStream · PostgreSQL · Redis |
| [attoflow-hft](https://github.com/HarshwardhanBhaskar/attoflow-hft) | Limit order book core and deterministic `.hbr` market event replay runner with price-time queue-position modeling | C++20 · Rust · TypeScript · Python |
| [JSP-Employee-Monitoring](https://github.com/HarshwardhanBhaskar/JSP-Employee-Monitoring-System) | Edge CV attendance & safety monitoring (JSPL internship) — OpenCV/DeepFace face verification (`100+` benchmarked events) and deduplicated Twilio SMS alerts | Python · OpenCV · DeepFace · Twilio |

### Links

- Portfolio: [harshwardhan-portfolio.pages.dev](https://harshwardhan-portfolio.pages.dev/)
- LinkedIn: [linkedin.com/in/harshwardhan-bhaskar-991949294](https://linkedin.com/in/harshwardhan-bhaskar-991949294)
- LeetCode: [leetcode.com/u/HarshwardhanBhaskar](https://leetcode.com/u/HarshwardhanBhaskar/) (400+ solved)
- Email: [hwbhaskar60147@gmail.com](mailto:hwbhaskar60147@gmail.com)
