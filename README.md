# Pedro Oliveira e Silva

**Senior Backend Engineer · Distributed Systems & Applied AI**<br>
Brazil (UTC−3) · [Connect on LinkedIn](https://www.linkedin.com/in/pedro-osilva/)

I build **Java and Kotlin** services with **Spring Boot** for telecom systems. My work includes REST APIs, deployment automation, and containerized services on **Amazon ECS**. I use **Terraform** to manage AWS infrastructure. My projects explore reliable event processing with **Kafka** and incident triage with **Spring AI**.

## Selected projects

**103 tests passed** across six projects on **24 Dec 2026 (UTC)**. That includes 92 application tests and 11 Terraform tests with a mocked AWS provider. The badges track `main`. Each count links to the run that produced it.

| Project | Live CI | Test results |
| --- | --- | ---: |
| [**ECS Kafka Enrichment Lab**](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab)<br><sub>Kotlin · Spring Boot · Kafka · ECS Fargate</sub> | [![ECS Kafka CI](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml) | [22 passed](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/runs/51493116673) |
| [**Incident Triage & Evals Lab**](https://github.com/PedroOliveira15/incident-triage-evals-lab)<br><sub>Java 21 · Spring AI · Ollama</sub> | [![Incident Triage CI](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml) | [46 passed](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/runs/51478162394) |
| [**SQS Lambda DynamoDB Lab**](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab)<br><sub>Python · AWS Lambda · SQS · DynamoDB</sub> | [![SQS Lambda CI](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml) | [14 passed](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/runs/51493424672) |
| [**Tenant Payment Webhook Lab**](https://github.com/PedroOliveira15/tenant-payment-webhook-lab)<br><sub>Java · PostgreSQL · Testcontainers</sub> | [![Tenant Payment CI](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml) | [8 passed](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/runs/51478150451) |
| [**Pix Webhook Demo**](https://github.com/PedroOliveira15/pix-webhook-demo)<br><sub>Spring Boot · Mercado Pago · PostgreSQL</sub> | [![Pix Webhook CI](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml) | [7 passed](https://github.com/PedroOliveira15/pix-webhook-demo/actions/runs/51478140567) |
| [**ERP Coverage Lab**](https://github.com/PedroOliveira15/erp-coverage-lab)<br><sub>Java · Spring Boot · REST</sub> | [![ERP Coverage CI](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml) | [6 passed](https://github.com/PedroOliveira15/erp-coverage-lab/actions/runs/51476157374) |

## Engineering decisions

- **Kafka processing with Kotlin.** My worker retried a failed HTTP lookup and saved the enriched reading and its outbox entry in one PostgreSQL transaction. In a [test with three Kafka messages](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/verification.md), it published **one enriched event**, ignored a duplicate, and routed a conflict to a separate topic.
- **Incident triage with Spring AI.** I evaluated two local models with Ollama on 40 synthetic incidents. Qwen3 4B matched **39 of 40** reference decisions. Keyword rules matched **24 of 40**. [The missed case](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/evaluation.md#inspect-the-disagreements) had conflicting signals. The model chose a database runbook when the operator needed more evidence.
- **Partial retries with AWS Lambda.** I use SQS message IDs to retry failed deliveries and a separate event ID for conditional writes. In [tests with DynamoDB Local](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/blob/main/docs/verification.md), **six concurrent deliveries** left **one item**. In a mixed batch, only the invalid record was flagged for retry.
- **Multi-tenant webhooks.** I scoped HMAC verification and database keys to each tenant. In [PostgreSQL integration tests](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/src/test/java/br/dev/pedro/tenantpayments/WebhookIntegrationTest.java), **six concurrent deliveries** of one event produced **one receipt and one benefit activation**. A second tenant could reuse the event ID independently.
- **Payment recovery.** After Mercado Pago’s sandbox confirmed a Pix payment, I simulated a rollback that left the order pending. A retry marked it paid. After three local webhook replays, PostgreSQL still held **one payment posting**. [Read the recovery case study](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md).
- **Telecom coverage.** My API returns `covered: false` only for a confirmed negative result. An outage, timeout, or incomplete ERP response returns **HTTP 503** so the caller can retry. [See all six HTTP examples](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/docs/http-responses.json).

---

**Freelance projects** · I work asynchronously outside 09:00–18:00 Brasília time (UTC−3), with no on-call shifts.
