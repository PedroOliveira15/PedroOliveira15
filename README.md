# Pedro Oliveira e Silva

**Senior Backend Engineer · Distributed Systems & Applied AI**<br>
Brazil (UTC−3) · [Connect on LinkedIn](https://www.linkedin.com/in/pedro-osilva/)

I build telecom services in **Java and Kotlin** with **Spring Boot**. I design REST APIs, automate deployments to **Amazon ECS**, and manage AWS infrastructure with **Terraform**.

## Case study · Kafka recovery and Spring AI incident triage

I stopped one of two Kotlin workers after Kafka acknowledged a reading and before the worker recorded that acknowledgment in PostgreSQL. The survivor published the reading again. Each of [three local crash tests](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/failover/README.md) produced **1,001 output records for 1,000 readings**. The consumer stored the event ID and updated the counter in one transaction, so each reading counted once.

**How long did new readings wait?** I sent eight new readings per second in [three local crash runs and their healthy controls](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/continuous/README.md). For the same IDs on reassigned partitions, the median p95 time from first send to PostgreSQL commit confirmation rose from **413 ms** in healthy runs to **45.06 s** after a crash. It was **411 ms** on partitions the surviving worker kept during recovery.

[Reproduce the crash](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/README.md#test-a-worker-crash) · [Run with continuous traffic](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/README.md#keep-traffic-flowing-during-recovery) · [Run incident triage](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/telemetry.md#run-both-projects)

![The Kotlin worker enriches Kafka readings over HTTP and publishes through a PostgreSQL outbox. Prometheus feeds aggregate metrics to a separate triage process. An isolated signal can reach local Qwen3 through Spring AI. Ambiguous cases go directly to an operator.](assets/kafka-triage.svg)

My [Kotlin worker](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab) exports aggregate metrics to Prometheus. A separate [Spring AI application](https://github.com/PedroOliveira15/incident-triage-evals-lab) suggests a runbook for human review. Kafka processing never waits for the model. In [six recorded windows](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/telemetry/README.md), two triggered a model call and four went straight to an operator.

<details>
<summary><strong>Engineering decisions, timing data and model evaluations</strong></summary>

| Question | Evidence from local experiments |
| --- | --- |
| [Where did the delay come from?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/adr/0002-continuous-traffic.md) | Peak lag was 106 records on a reassigned partition and at most 3 on any retained partition. When [the other worker stopped](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/continuous/README.md#what-if-the-other-worker-stops), the delay moved from P0/P1 to P2/P3. I would check partition ownership before tuning the outbox. |
| [Why track event IDs?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/adr/0001-worker-failover.md) | In one crash run, 201 other records separated the two copies. The inbox recognized the replay by ID. Its guarantee lasts while the receipt is retained. |
| [How did the publisher recover?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/recovery.md) | After a simulated SQL rollback, a retry produced a second record at the next offset. Restarting the consumer left a single increment. |
| [How much did batching help?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/benchmark.md) | In a separate burst benchmark, batching and adaptive polling cut the median p95 time to the SQL publication marker from **28.941 s to 884 ms**. Idle polls fell from 120 to 60 per minute. The polling interval can reach one second when idle. |
| [When should the model abstain?](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/evaluation.md#inspect-the-disagreements) | On 40 synthetic incident reports, Qwen3 matched 39 reference decisions and keyword rules matched 24. Qwen3 missed conflicting symptoms. The metrics integration routes overlapping signals to an operator. |

</details>

## More engineering decisions

- **Order compensation with Kafka.** When shipping rejected an order during a payment service outage, the coordinator held stock until the refund was confirmed. [Two deliveries of the refund command](https://github.com/PedroOliveira15/distributed-order-saga-lab/blob/main/docs/verification.md) produced **one refund and one stock release**.
- **Partial retries with AWS Lambda.** I use SQS message IDs to retry failed deliveries and a separate event ID for conditional writes. In [tests with DynamoDB Local](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/blob/main/docs/verification.md), **six concurrent deliveries** left **one item**. In a mixed batch, only the invalid record was flagged for retry.
- **Multi-tenant webhooks.** I scoped HMAC verification and database keys to each tenant. In [PostgreSQL integration tests](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/src/test/java/br/dev/pedro/tenantpayments/WebhookIntegrationTest.java), **six concurrent deliveries** of one event produced **one receipt and one benefit activation**. A second tenant could reuse the event ID independently.
- **Payment recovery.** After Mercado Pago’s sandbox confirmed a Pix payment, I simulated a rollback that left the order pending. A retry marked it paid. After three local webhook replays, PostgreSQL still held **one payment posting**. [Read the recovery case study](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md).
- **Telecom coverage.** My API returns `covered: false` only for a confirmed negative result. An outage, timeout, or incomplete ERP response returns **HTTP 503** so the caller can retry. [See all six HTTP examples](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/docs/http-responses.json).

## CI results

**223 tests passed across seven projects** · 161 in the Kafka worker and Spring AI case study. The linked runs include 170 JUnit tests, 42 Python tests and 11 Terraform tests with mocked providers. Seven host safety checks and live Docker scenarios are reported separately.

<details>
<summary><strong>View CI badges and verified results for each project</strong></summary>

| Project | Live CI | Test results |
| --- | --- | ---: |
| [**ECS Kafka Enrichment Lab**](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab)<br><sub>Kotlin · Spring Boot · Kafka · ECS Fargate</sub> | [![ECS Kafka CI](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml) | [92 passed](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/runs/51893229889) |
| [**Incident Triage & Evals Lab**](https://github.com/PedroOliveira15/incident-triage-evals-lab)<br><sub>Java 21 · Spring AI · Prometheus · Ollama</sub> | [![Incident Triage CI](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml) | [69 passed](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/runs/51874941513) |
| [**Distributed Order Saga Lab**](https://github.com/PedroOliveira15/distributed-order-saga-lab)<br><sub>Kotlin · Spring Boot · Kafka · PostgreSQL</sub> | [![Order Saga CI](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml) | [27 passed](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/runs/51511708146) |
| [**SQS Lambda DynamoDB Lab**](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab)<br><sub>Python · AWS Lambda · SQS · DynamoDB</sub> | [![SQS Lambda CI](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml) | [14 passed](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/runs/51493424672) |
| [**Tenant Payment Webhook Lab**](https://github.com/PedroOliveira15/tenant-payment-webhook-lab)<br><sub>Java · PostgreSQL · Testcontainers</sub> | [![Tenant Payment CI](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml) | [8 passed](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/runs/51478150451) |
| [**Pix Webhook Demo**](https://github.com/PedroOliveira15/pix-webhook-demo)<br><sub>Spring Boot · Mercado Pago · PostgreSQL</sub> | [![Pix Webhook CI](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml) | [7 passed](https://github.com/PedroOliveira15/pix-webhook-demo/actions/runs/51478140567) |
| [**ERP Coverage Lab**](https://github.com/PedroOliveira15/erp-coverage-lab)<br><sub>Java · Spring Boot · REST</sub> | [![ERP Coverage CI](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml) | [6 passed](https://github.com/PedroOliveira15/erp-coverage-lab/actions/runs/51476157374) |

Badges follow `main`. Counts link to runs checked on 26 Dec 2026 (UTC). The [triage workflow](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/.github/workflows/ci.yml) uses a stub to test the model client. I ran [Qwen3 locally](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/telemetry/live-qwen3.json).

</details>
