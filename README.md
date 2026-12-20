<h1 align="center">Hi, I'm Lovjyot Singh</h1>

<p align="center">
  <b>Software engineer who builds full-stack systems that stay correct under load.</b><br>
  Java · Spring Boot · Python · FastAPI · React · TypeScript · Node.js
</p>

<p align="center">
  <a href="https://lovjyotsingh.github.io"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://lovjyotsingh.github.io/Lovjyot_Singh_Resume.pdf"><b>Resume</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/lovjyotsingh"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:lovjyotsinghofficial@gmail.com"><b>Email</b></a>
</p>

B.Tech in Computer Science from USICT, GGSIPU (2026), based in Faridabad, Delhi NCR. Open to full-time software engineering roles and available to join immediately.

## Highlights

- **500 of 500 seats sold, 0 oversold** when 10,000 concurrent buyers, each with a JWT, hit [Surge](https://github.com/LovjyotSingh/Surge) through nginx and the API gateway
- **1,240 automated tests** in Surge, with CodeQL, OSV, Trivy and Dependabot in CI, and a Jenkins pipeline that smoke-tests every build on a throwaway Kubernetes cluster
- **5 live apps** on Vercel, each with its full source here
- **200+ DSA problems** solved, with solutions in [Leetcode](https://github.com/LovjyotSingh/Leetcode)

## Featured projects

### [Surge](https://github.com/LovjyotSingh/Surge) · flash-sale ticket booking on Java microservices

When a sale opens, thousands of people try to book a few hundred seats in the same second. Surge sells every seat exactly once.

- **Never oversells.** Atomic Redis Lua seat holds, optimistic locking and a MySQL unique constraint. In the load test, 10,000 buyers raced for 500 seats: 500 sold, 0 oversold, 0 seat mismatches.
- **8 Spring Boot services** on Java 25 virtual threads, behind Spring Cloud Gateway with RS256 JWT and token-bucket rate limits, plus Eureka, Config Server and Resilience4j circuit breakers and bulkheads.
- **Event-driven.** A Kafka transactional outbox and audit log, RabbitMQ ticket jobs with a dead-letter queue, Elasticsearch fuzzy and geo search, and signed QR-code PDF tickets sent by email.
- **Hardened.** TLS 1.2/1.3 at nginx, file-based secrets, per-service credentials and a gateway-signed identity token that every service verifies.
- **Observable.** Prometheus metrics, Grafana dashboards, OpenTelemetry traces in Zipkin and JSON logs in Kibana, with alerts sent by email.
- **Runs on Kubernetes.** The same platform on kind with Kustomize, restricted Pod Security, 20 network policies and a CPU autoscaler. A Jenkins pipeline runs the tests, scans the images with Trivy and deploys every build to a throwaway cluster for a smoke test.

`Java 25` `Spring Boot 4` `Spring Cloud` `Kafka` `RabbitMQ` `Redis` `MySQL` `Elasticsearch` `React` `Docker` `Kubernetes` `Jenkins` `Prometheus` `Grafana`

### [OfferForge AI](https://github.com/LovjyotSingh/OfferForge-AI) · [live](https://offer-forge-ai.vercel.app) · AI mock interviews

- **Real interview loops.** 7 roles at 3 levels, each round split into the sections a real panel uses (DSA, system design, OOP, behavioral) and graded on 4-criterion rubrics.
- **Scores you can trust.** Gemini or OpenRouter output is validated against the rubric, so a score is never invented. Model fallbacks and a built-in question bank keep interviews running when the AI is down.
- **Secure and race-safe.** Atomic MongoDB updates stop double grading. Sessions are JWTs in httpOnly cookies with token versioning, plus bcrypt, strict CORS and CSP, MongoDB-backed rate limits and hashed, attempt-capped email OTPs.

`React` `Vite` `Node.js` `Express` `MongoDB` `Gemini`

### [SyncFlow](https://github.com/LovjyotSingh/SyncFlow) · [live](https://syncflow-sss.vercel.app) · real-time collaborative editor

- **Multiplayer without WebSockets.** A Notion-style block editor with live cursors that runs entirely on Vercel. A custom Yjs provider syncs over HTTP every 350 ms while people type.
- **No lost edits.** One Postgres transaction per sync round trip, a 3-second settle window for slow concurrent commits and race-safe snapshot compaction, tested against an in-memory Postgres.
- **Secure accounts.** bcrypt, revocable sessions in httpOnly cookies, hashed email codes, CSRF origin checks, strict CSP and HSTS, and rate limits shared across serverless instances.

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `Yjs` `Vitest`

### [Hooklens](https://github.com/LovjyotSingh/Hooklens) · [live](https://hooklens-black.vercel.app) · webhook inspector in Python

- **Catch, verify, replay.** Point GitHub, Stripe or Slack at a Hooklens URL and watch each request arrive in real time, then check its signature or resend it to your own server.
- **Async FastAPI on serverless Postgres.** Async SQLAlchemy and Alembic on Neon, with rate limits held in Postgres behind advisory locks so they hold across every function instance.
- **SSRF-safe replay.** Every DNS answer for the target must be a public address, the connection is pinned to the checked IP with the original Host and SNI, and redirects are never followed.
- **Secure and tested.** Constant-time GitHub, Stripe, Slack and Shopify signature checks, dashboard tokens stored only as SHA-256 hashes, a 1 MB streaming body cap and a strict CSP. 83 pytest tests run against a real Postgres in CI.

`Python 3.13` `FastAPI` `SQLAlchemy` `PostgreSQL` `Alembic` `pytest` `React 19` `TypeScript`

### More

- **[Payloom](https://github.com/LovjyotSingh/payloom)** · [live](https://payloom-three.vercel.app) · Payment pages built from JSON configs, rendered by 25 accessible React components with idempotent submits. 120 tests, 0 axe violations, and no UI, form or state library.
- **[Gridline](https://github.com/LovjyotSingh/Gridline)** · [live](https://gridline-pearl.vercel.app) · A spreadsheet engine from scratch, with a virtualized 10,000-row grid, a Pratt formula parser and dependency-graph recalculation.

## Tech stack

| | |
|:--|:--|
| **Languages** | Java, TypeScript, JavaScript, SQL, C++, Python |
| **Backend** | Spring Boot, Spring Cloud, FastAPI, SQLAlchemy, Node.js, Express, REST APIs, microservices |
| **Frontend** | React, Next.js, Vite, Tailwind CSS |
| **Data and messaging** | MySQL, PostgreSQL, MongoDB, Redis, Elasticsearch, Kafka, RabbitMQ |
| **DevOps and testing** | Docker, Kubernetes, Jenkins, GitHub Actions, Prometheus, Grafana, Vercel, JUnit 5, Testcontainers, pytest, Vitest |

## Contact

Email me at **lovjyotsinghofficial@gmail.com**, or find me on [LinkedIn](https://www.linkedin.com/in/lovjyotsingh). Working examples of SyncFlow, OfferForge AI, Gridline and Hooklens run right on my [portfolio](https://lovjyotsingh.github.io).

---

All my projects are © 2026 Lovjyot Singh, all rights reserved. Each repository's LICENSE has the terms. Please ask before reusing any of them.
