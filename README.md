# Pedro Oliveira e Silva

**Senior Backend Engineer · Distributed Systems & Applied AI**<br>
Brazil (UTC−3) · [Connect on LinkedIn](https://www.linkedin.com/in/pedro-osilva/)

I build backend services and REST APIs in **Java and Kotlin** with **Spring Boot**. My work spans telecom systems, deployment automation, and containerized services on **Amazon ECS**. I use **Terraform** to manage AWS infrastructure. I also evaluate how reliably language models route incidents to the right runbook.

## Selected projects

**67 tests passed** across four Java 21 projects on **24 Dec 2026 (UTC)**, with no failures, errors, or skipped tests. The badges track `main`. Each test count links to the run behind that result.

| Project | Live CI | Test results |
| --- | --- | ---: |
| [Incident Triage & Evals Lab](https://github.com/PedroOliveira15/incident-triage-evals-lab) | [![Incident Triage CI](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml) | [46 passed](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/runs/51478162394) |
| [Tenant Payment Webhook Lab](https://github.com/PedroOliveira15/tenant-payment-webhook-lab) | [![Tenant Payment CI](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml) | [8 passed](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/runs/51478150451) |
| [Pix Webhook Demo](https://github.com/PedroOliveira15/pix-webhook-demo) | [![Pix Webhook CI](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml) | [7 passed](https://github.com/PedroOliveira15/pix-webhook-demo/actions/runs/51478140567) |
| [ERP Coverage Lab](https://github.com/PedroOliveira15/erp-coverage-lab) | [![ERP Coverage CI](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml) | [6 passed](https://github.com/PedroOliveira15/erp-coverage-lab/actions/runs/51476157374) |

## Engineering decisions

- **Incident triage with Spring AI.** I evaluated two local models with Ollama on 40 synthetic incidents. Qwen3 4B matched **39 of 40** reference decisions. Keyword rules matched **24 of 40**. [The missed case](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/evaluation.md#inspect-the-disagreements) had conflicting signals. The model chose a database runbook when the operator needed more evidence.
- **Multi-tenant webhooks.** I scoped HMAC verification and database keys to each tenant. In [PostgreSQL integration tests](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/src/test/java/br/dev/pedro/tenantpayments/WebhookIntegrationTest.java), **six concurrent deliveries** of one event produced **one receipt and one benefit activation**. A second tenant could reuse the event ID independently.
- **Payment recovery.** After Mercado Pago’s sandbox confirmed a Pix payment, I simulated a rollback that left the order pending. A retry marked it paid. After three local webhook replays, PostgreSQL still held **one payment posting**. [Read the recovery case study](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md).
- **Telecom coverage.** My API returns `covered: false` only for a confirmed negative result. An outage, timeout, or incomplete ERP response returns **HTTP 503** so the caller can retry. [See all six HTTP examples](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/docs/http-responses.json).

---

**Freelance projects** · I work asynchronously outside 09:00–18:00 Brasília time (UTC−3), with no on-call shifts.
