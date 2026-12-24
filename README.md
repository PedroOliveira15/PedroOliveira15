# Pedro Oliveira e Silva

**Senior Backend Engineer · Distributed Systems & Applied AI**<br>
Brazil (UTC−3) · [Connect on LinkedIn](https://www.linkedin.com/in/pedro-osilva/)

I build REST APIs and distributed services in **Java and Kotlin** using **Spring Boot**. My experience spans telecom systems, deployment automation, and containerized applications on **AWS (Amazon ECS)**. I also evaluate local language models for incident triage.

## Selected projects

### [Incident Triage & Evals Lab](https://github.com/PedroOliveira15/incident-triage-evals-lab)

I used Spring AI and Ollama to compare two local LLMs with a keyword baseline. On 40 synthetic incidents, **Qwen3 4B matched 39 expected decisions** and the baseline matched 24. In [the one case it missed](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/evaluation.md#inspect-the-disagreements), the model chose a database runbook when two conflicting alerts called for human review.

### [Tenant Payment Webhook Lab](https://github.com/PedroOliveira15/tenant-payment-webhook-lab)

I built an idempotent webhook handler with per-tenant HMAC verification. In [PostgreSQL tests with Testcontainers](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/src/test/java/br/dev/pedro/tenantpayments/WebhookIntegrationTest.java), **six concurrent deliveries produced one receipt and one benefit activation**. Two tenants could reuse the same event ID independently.

### [Pix Webhook Demo](https://github.com/PedroOliveira15/pix-webhook-demo)

Mercado Pago’s official sandbox confirmed a Pix instant payment, but a simulated rollback left the order pending. A retry marked it paid. After three local webhook replays, PostgreSQL still contained **one payment posting**. [Read the case study](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md).

### [ERP Coverage Lab](https://github.com/PedroOliveira15/erp-coverage-lab)

I built a telecom coverage API that returns `covered: false` only when the simulated ERP confirms an address is outside the service area. An outage, timeout, or incomplete response yields **HTTP 503**. [Explore the six integration tests](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/src/test/java/com/pedrooliveira/coverage/CoverageIntegrationTest.java).

---

**Freelance projects** · I work asynchronously outside 09:00–18:00 Brasília time (UTC−3), with no on-call shifts.
