<a href="https://lovjyotsingh.github.io/"><img src="./art/workstation.svg" width="100%" alt="Lovjyot Singh — Software Engineer. Open my interactive portfolio."></a>

<p align="center">
  <a href="https://lovjyotsingh.github.io/">Portfolio</a> · <a href="https://lovjyotsingh.github.io/Lovjyot_Singh_Resume.pdf">Resume</a> · <a href="https://www.linkedin.com/in/lovjyotsingh">LinkedIn</a> · <a href="mailto:lovjyotsinghofficial@gmail.com">Email</a>
</p>

I’m Lovjyot, a software engineer in Delhi NCR. I build web apps where timing matters. Who gets the last ticket when two buyers click at once? What happens when two teammates edit the same page offline?

<p align="center"><strong>Pick a disk to try a demo</strong></p>

<!-- Keep the disk links adjacent so inline whitespace never wraps the last disk on phones. -->
<p align="center">
  <a href="https://lovjyotsingh.github.io/#surge-demo"><img src="./art/surge.svg" width="16%" alt="Surge — watch the booking flow and explore the load test"></a><a href="https://lovjyotsingh.github.io/#hooklens-demo"><img src="./art/hooklens.svg" width="16%" alt="Hooklens — inspect a webhook"></a><a href="https://lovjyotsingh.github.io/#syncflow-demo"><img src="./art/syncflow.svg" width="16%" alt="SyncFlow — try editing offline"></a><a href="https://lovjyotsingh.github.io/#gridline-demo"><img src="./art/gridline.svg" width="16%" alt="Gridline — edit a spreadsheet"></a><a href="https://lovjyotsingh.github.io/#offerforge-demo"><img src="./art/offerforge.svg" width="16%" alt="OfferForge AI — see how an interview answer is scored"></a><a href="https://lovjyotsingh.github.io/#payloom-demo"><img src="./art/payloom.svg" width="16%" alt="Payloom — preview a wallet payment and retry"></a>
</p>

## Inside the projects

**[Surge](https://github.com/LovjyotSingh/Surge)** · Ticket booking<br>
In a [local load test](https://github.com/LovjyotSingh/Surge#result), **10,000 simulated users** competed for **500 seats**. All 500 sold with **zero double bookings**. A Redis script holds the selected seats together for five minutes. A MySQL unique constraint prevents a second sale.

<details>
<summary>How a booking moves through Surge</summary>

1. A fan chooses seats on the 3D venue map. The [Redis script](https://github.com/LovjyotSingh/Surge/blob/main/booking-service/src/main/resources/redis/hold.lua) reserves the entire selection or leaves it untouched.
2. The booking service confirms the sale in MySQL. A transactional outbox records the event in the same transaction so Kafka can deliver it even if publishing has to retry.
3. RabbitMQ queues the ticket job. A worker generates a PDF with a signed QR code and emails it to the buyer.

I built the services in Java and Spring Boot, with a React frontend. Jenkins runs the tests and smoke-tests a deployment on a temporary Kubernetes cluster. [Architecture notes](https://github.com/LovjyotSingh/Surge/blob/main/docs/DESIGN.md) · [30-second walkthrough](https://lovjyotsingh.github.io/#surge-demo)

</details>

**[Hooklens](https://github.com/LovjyotSingh/Hooklens)** · Webhook inspector · [30-second walkthrough](https://lovjyotsingh.github.io/#hooklens-demo) · [Live app](https://hooklens-black.vercel.app/)<br>
Capture a request, check its signature and replay it against your server. I used Python, FastAPI and PostgreSQL to keep rate limits consistent across serverless instances.

**[SyncFlow](https://github.com/LovjyotSingh/SyncFlow)** · Collaborative editor · [30-second walkthrough](https://lovjyotsingh.github.io/#syncflow-demo) · [Live app](https://syncflow-sss.vercel.app/)<br>
Go offline, edit a shared page, then reconnect. I built a Yjs provider that merges changes over HTTP, so collaborators can keep writing through a dropped connection.

**[Gridline](https://github.com/LovjyotSingh/Gridline)** · Spreadsheet engine · [30-second walkthrough](https://lovjyotsingh.github.io/#gridline-demo) · [Live app](https://gridline-pearl.vercel.app/)<br>
I wrote a formula parser and a dependency graph for a 10,000-row grid. Change one value and only the formulas that depend on it recalculate.

**[OfferForge AI](https://github.com/LovjyotSingh/OfferForge-AI)** · Mock interviews · [30-second walkthrough](https://lovjyotsingh.github.io/#offerforge-demo) · [Live app](https://offer-forge-ai.vercel.app/)<br>
Practice an interview for your role and compare answers against a scoring rubric. The Node.js backend checks the model’s output and uses an atomic MongoDB update to prevent double grading.

**[Payloom](https://github.com/LovjyotSingh/Payloom)** · Payment pages · [30-second walkthrough](https://lovjyotsingh.github.io/#payloom-demo) · [Live app](https://payloom-three.vercel.app/)<br>
A JSON config defines the wallet form and its validation rules. The mock API reuses the original result when a successful request is retried with the same key.

<details>
<summary>More work, tools and background</summary>

- **[Algorithms](https://github.com/LovjyotSingh/Leetcode)** · 200+ problems solved.
- **Languages** · Java, TypeScript, JavaScript, Python, SQL and C++.
- **Web** · React, Next.js, Spring Boot, Spring Cloud, FastAPI, SQLAlchemy, Node.js and Express.
- **Data and messaging** · MySQL, PostgreSQL, MongoDB, Redis, Elasticsearch, Kafka and RabbitMQ.
- **Delivery and testing** · Docker, Kubernetes, Jenkins, GitHub Actions, Prometheus, Grafana, JUnit, Testcontainers, pytest and Vitest.
- **Education** · B.Tech in Computer Science and Engineering, USICT, GGSIPU, 2022–2026.

</details>

---

I’m open to **full-time software engineering roles** and available to start immediately. [Get in touch](mailto:lovjyotsinghofficial@gmail.com).

<sub>© 2026 Lovjyot Singh. All rights reserved. See each repository’s license and ask before reusing my work.</sub>
