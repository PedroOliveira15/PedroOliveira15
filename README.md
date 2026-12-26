# Pedro Oliveira e Silva

**Senior Backend Engineer · Distributed Systems & Applied AI**<br>
Brazil (UTC−3) · [Connect on LinkedIn](https://www.linkedin.com/in/pedro-osilva/)

I build telecom services in **Java and Kotlin** with **Spring Boot**. I design REST APIs, automate deployments to **Amazon ECS**, and manage AWS infrastructure with **Terraform**.

## Case study · Kafka recovery and Spring AI incident triage

**Kafka accepted the same reading twice. The consumer counted it once.** I simulated a PostgreSQL rollback after Kafka acknowledged a network reading. By the next scrape, the retry had succeeded. Prometheus reported zero pending events and one failed confirmation.

My [ECS Kafka worker](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab) exposes aggregate metrics to Prometheus. A separate [Spring AI application](https://github.com/PedroOliveira15/incident-triage-evals-lab) uses them to recommend a runbook. Kafka processing never waits for the model.

![The Kotlin worker enriches Kafka readings over HTTP and publishes through a PostgreSQL outbox. Prometheus feeds aggregate metrics to a separate triage process. An isolated signal can reach local Qwen3 through Spring AI. Ambiguous cases go directly to an operator.](assets/kafka-triage.svg)

**121 tests passed** · [52 worker tests](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/runs/51874516647) · [69 triage tests](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/runs/51874941513) · [Run locally](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/telemetry.md#run-both-projects) · [Inspect the six decisions](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/telemetry/README.md)

| What I tested | What happened |
| --- | --- |
| [Recovery after a rollback](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/recovery.md) | The test consumer recognized the same `eventId` at offsets **35 and 36**. After a restart and replay, the counter still showed **one reading**. |
| [Six metric windows](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/telemetry/qwen3.json) | A quarantine spike and an HTTP timeout triggered **two model calls**. Qwen3 and rules agreed on both runbooks. **Four windows** went straight to human review, including the failed confirmation. |
| [Live triage](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/telemetry/live-qwen3.json) | In a separate local run, Qwen3 suggested `DEAD_LETTER` in **5.124 s** through Spring AI and Ollama. Once the sample expired, the same input went to review without another model call. |
| [Burst latency](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/benchmark.md) | Batching and adaptive polling cut the median p95 delivery time from **28.941 s to 884 ms** over three local bursts per configuration. Idle polls fell from **120 to 60 per minute**. The first event after a lull can wait up to a second. |

**Model evaluation.** In a separate [test with 40 synthetic incident reports](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/evaluation.md#inspect-the-disagreements), Qwen3 matched **39 of 40** reference decisions and keyword rules matched **24 of 40**. Qwen3 missed a case with conflicting symptoms. The metrics pipeline sends such cases directly to an operator.

## CI results

**183 tests passed across seven projects** as of 26 Dec 2026 (UTC), including the 121 above. The total covers 156 JUnit tests, 16 Python tests, and 11 Terraform tests with a mocked AWS provider. Badges track `main`.

The [integrated CI workflow](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/.github/workflows/ci.yml) tests the Spring AI client with a stub and applies deterministic rules to fresh Prometheus data. I ran Qwen3 locally.

| Project | Live CI | Test results |
| --- | --- | ---: |
| [**ECS Kafka Enrichment Lab**](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab)<br><sub>Kotlin · Spring Boot · Kafka · ECS Fargate</sub> | [![ECS Kafka CI](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml) | [52 passed](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/runs/51874516647) |
| [**Incident Triage & Evals Lab**](https://github.com/PedroOliveira15/incident-triage-evals-lab)<br><sub>Java 21 · Spring AI · Prometheus · Ollama</sub> | [![Incident Triage CI](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml) | [69 passed](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/runs/51874941513) |
| [**Distributed Order Saga Lab**](https://github.com/PedroOliveira15/distributed-order-saga-lab)<br><sub>Kotlin · Spring Boot · Kafka · PostgreSQL</sub> | [![Order Saga CI](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml) | [27 passed](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/runs/51511708146) |
| [**SQS Lambda DynamoDB Lab**](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab)<br><sub>Python · AWS Lambda · SQS · DynamoDB</sub> | [![SQS Lambda CI](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml) | [14 passed](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/runs/51493424672) |
| [**Tenant Payment Webhook Lab**](https://github.com/PedroOliveira15/tenant-payment-webhook-lab)<br><sub>Java · PostgreSQL · Testcontainers</sub> | [![Tenant Payment CI](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml) | [8 passed](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/runs/51478150451) |
| [**Pix Webhook Demo**](https://github.com/PedroOliveira15/pix-webhook-demo)<br><sub>Spring Boot · Mercado Pago · PostgreSQL</sub> | [![Pix Webhook CI](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml) | [7 passed](https://github.com/PedroOliveira15/pix-webhook-demo/actions/runs/51478140567) |
| [**ERP Coverage Lab**](https://github.com/PedroOliveira15/erp-coverage-lab)<br><sub>Java · Spring Boot · REST</sub> | [![ERP Coverage CI](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml) | [6 passed](https://github.com/PedroOliveira15/erp-coverage-lab/actions/runs/51476157374) |

## More engineering decisions

- **Order compensation with Kafka.** When shipping rejected an order during a payment service outage, the coordinator held stock until the refund was confirmed. [Two deliveries of the refund command](https://github.com/PedroOliveira15/distributed-order-saga-lab/blob/main/docs/verification.md) produced **one refund and one stock release**.
- **Partial retries with AWS Lambda.** I use SQS message IDs to retry failed deliveries and a separate event ID for conditional writes. In [tests with DynamoDB Local](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/blob/main/docs/verification.md), **six concurrent deliveries** left **one item**. In a mixed batch, only the invalid record was flagged for retry.
- **Multi-tenant webhooks.** I scoped HMAC verification and database keys to each tenant. In [PostgreSQL integration tests](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/src/test/java/br/dev/pedro/tenantpayments/WebhookIntegrationTest.java), **six concurrent deliveries** of one event produced **one receipt and one benefit activation**. A second tenant could reuse the event ID independently.
- **Payment recovery.** After Mercado Pago’s sandbox confirmed a Pix payment, I simulated a rollback that left the order pending. A retry marked it paid. After three local webhook replays, PostgreSQL still held **one payment posting**. [Read the recovery case study](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md).
- **Telecom coverage.** My API returns `covered: false` only for a confirmed negative result. An outage, timeout, or incomplete ERP response returns **HTTP 503** so the caller can retry. [See all six HTTP examples](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/docs/http-responses.json).

---

**Freelance projects** · I work asynchronously outside 09:00–18:00 Brasília time (UTC−3), with no on-call shifts.
