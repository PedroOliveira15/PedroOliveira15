# Pedro Oliveira e Silva

**Senior Backend Engineer · Distributed Systems & Applied AI**<br>
Brazil (UTC−3) · [Connect on LinkedIn](https://www.linkedin.com/in/pedro-osilva/)

I build telecom services in **Java and Kotlin** with **Spring Boot**. I design REST APIs, automate deployments to **Amazon ECS**, and manage AWS infrastructure with **Terraform**.

## Case study · Kafka recovery and Spring AI triage

In [four local tests](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/partitions/README.md), I stopped one of two Kotlin workers consuming four Kafka partitions. **Prometheus flagged only the two stalled partitions 10.367–15.043 seconds after each exit.** Four healthy runs and two three-second pauses triggered no stall alerts.

- **Detection.** I built a [read-only observer](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/src/test/kotlin/dev/pedro/network/PartitionObserver.kt) to find partitions where new records keep arriving while committed offsets stay flat.
- **Recovery.** Stopping the publisher between Kafka’s acknowledgment and the PostgreSQL update caused a replay. A transactional inbox counted **each of 721 readings once** despite 722 output records.
- **Triage.** My [Java policy](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/src/main/java/dev/pedro/triage/PartitionTriage.java) verified the offsets and sent a fixed symptom to local Qwen3 through Spring AI in [two of seven windows](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/partitions/README.md#what-the-seven-window-replay-proves). Rules and Qwen3 recommended the same backlog checklist for human review.

[Reproduce the experiment](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/partitions/README.md#generate-a-fresh-case) · [Read the architecture decision](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/adr/0003-partition-progress.md) · [Run the Spring AI evaluation](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/partitions/README.md#run-qwen3-locally)

[![First two local crashes. After worker A exited, both alerts fired for P0 and P1 after 10.367 s. After worker B exited, alerts fired for P2 and P3 after 14.927 s. The other partitions kept up.](assets/kafka-partition-stalls.svg)](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/partitions/README.md#results-from-the-first-complete-series)

*The chart shows the first two crashes. In [two repeat runs](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/partitions/README.md#repeat-with-stricter-checks), alerts fired after 11.739 s and 15.043 s. All ten runs ended with zero lag.*

<details>
<summary><strong>Why I measured partition progress and how I tested recovery</strong></summary>

In an [earlier experiment with continuous traffic](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/continuous/README.md), all six runs ended with zero lag. For the same IDs on reassigned partitions, the median p95 time from first send to PostgreSQL commit confirmation rose from **413 ms to 45.062 s** after a crash. On partitions the survivor kept, it was **411 ms**. A reading waiting for a consumer has no outbox row to inspect yet.

| Question | Evidence from local experiments |
| --- | --- |
| [What triggers the alert?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/monitoring/partitions/rules.yml) | Across three samples five seconds apart, the log end must advance twice, the committed offset must stay flat and the final lag must reach ten records. A long batch can still trigger the rule. |
| [What if the other worker stops?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/continuous/README.md#what-if-the-other-worker-stops) | The delay moved from P0/P1 to P2/P3. I would check input ownership and offsets before tuning outbox polling. |
| [Why track event IDs?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/failover/README.md) | A separate test produced 1,001 output records for 1,000 readings. In one run, 201 other records separated the two copies. The inbox recognized the replay by ID while the receipt was retained. |
| [How did the publisher recover?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/recovery.md) | After a simulated SQL rollback, a retry produced a second record at the next offset. Restarting the consumer left a single increment. |
| [How much did batching help?](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/benchmark.md) | In a burst benchmark, batching and adaptive polling cut the median p95 time to the SQL publication marker from **28.941 s to 884 ms**. Idle polls fell from 120 to 60 per minute. |

</details>

<details>
<summary><strong>How worker metrics reach Spring AI and when the model should abstain</strong></summary>

In a separate [worker metrics experiment](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/telemetry.md#run-both-projects), Prometheus collected application counters. The [Java policy](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/telemetry/README.md) routed two of six windows to the model. The four others bypassed inference. Kafka processing never waited for the model.

![A Kotlin worker enriches network readings over HTTP and publishes through a PostgreSQL outbox. Prometheus collects worker metrics for a separate Java triage process. A recent, isolated symptom can reach local Qwen3 through Spring AI. An operator reviews the recommendation.](assets/kafka-triage.svg)

On [40 synthetic incident reports](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/evaluation.md#inspect-the-disagreements), Qwen3 matched 39 reference decisions and keyword rules matched 24. Qwen3 missed conflicting symptoms. I route overlapping signals to an operator.

</details>

## More engineering decisions

- **Order compensation with Kafka.** When shipping rejected an order during a payment service outage, the coordinator held stock until the refund was confirmed. [Two deliveries of the refund command](https://github.com/PedroOliveira15/distributed-order-saga-lab/blob/main/docs/verification.md) produced **one refund and one stock release**.
- **Partial retries with AWS Lambda.** I use SQS message IDs to retry failed deliveries and a separate event ID for conditional writes. In [tests with DynamoDB Local](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/blob/main/docs/verification.md), **six concurrent deliveries** left **one item**. In a mixed batch, only the invalid record was flagged for retry.
- **Multi-tenant webhooks.** I scoped HMAC verification and database keys to each tenant. In [PostgreSQL integration tests](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/src/test/java/br/dev/pedro/tenantpayments/WebhookIntegrationTest.java), **six concurrent deliveries** of one event produced **one receipt and one benefit activation**. A second tenant could reuse the event ID independently.
- **Payment recovery.** After Mercado Pago’s sandbox confirmed a Pix payment, I simulated a rollback that left the order pending. A retry marked it paid. After three local webhook replays, PostgreSQL still held **one payment posting**. [Read the recovery case study](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md).
- **Telecom coverage.** My API returns `covered: false` only for a confirmed negative result. An outage, timeout, or incomplete ERP response returns **HTTP 503** so the caller can retry. [See all six HTTP examples](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/docs/http-responses.json).

## CI results

**268 tests passed across seven projects**, including 206 in the Kafka and Spring AI case study. The linked runs cover 196 JUnit tests, 61 Python tests and 11 Terraform tests with mocked providers. Live Docker scenarios, Prometheus rule checks and seven host safety checks are separate.

<details>
<summary><strong>View CI badges and verified results for each project</strong></summary>

| Project | Live CI | Test results |
| --- | --- | ---: |
| [**ECS Kafka Enrichment Lab**](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab)<br><sub>Kotlin · Spring Boot · Kafka · ECS Fargate · Grafana</sub> | [![ECS Kafka CI](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml) | [121 passed](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/runs/51902943910) |
| [**Incident Triage & Evals Lab**](https://github.com/PedroOliveira15/incident-triage-evals-lab)<br><sub>Java 21 · Spring AI · Prometheus · Ollama</sub> | [![Incident Triage CI](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml) | [85 passed](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/runs/51903334388) |
| [**Distributed Order Saga Lab**](https://github.com/PedroOliveira15/distributed-order-saga-lab)<br><sub>Kotlin · Spring Boot · Kafka · PostgreSQL</sub> | [![Order Saga CI](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml) | [27 passed](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/runs/51511708146) |
| [**SQS Lambda DynamoDB Lab**](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab)<br><sub>Python · AWS Lambda · SQS · DynamoDB</sub> | [![SQS Lambda CI](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml) | [14 passed](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/runs/51493424672) |
| [**Tenant Payment Webhook Lab**](https://github.com/PedroOliveira15/tenant-payment-webhook-lab)<br><sub>Java · PostgreSQL · Testcontainers</sub> | [![Tenant Payment CI](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml) | [8 passed](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/runs/51478150451) |
| [**Pix Webhook Demo**](https://github.com/PedroOliveira15/pix-webhook-demo)<br><sub>Spring Boot · Mercado Pago · PostgreSQL</sub> | [![Pix Webhook CI](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml) | [7 passed](https://github.com/PedroOliveira15/pix-webhook-demo/actions/runs/51478140567) |
| [**ERP Coverage Lab**](https://github.com/PedroOliveira15/erp-coverage-lab)<br><sub>Java · Spring Boot · REST</sub> | [![ERP Coverage CI](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml) | [6 passed](https://github.com/PedroOliveira15/erp-coverage-lab/actions/runs/51476157374) |

Badges follow `main`. Counts link to runs checked on 27 Dec 2026 (UTC). The [triage workflow](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/.github/workflows/ci.yml) uses a stub to test the model client. I ran [Qwen3 locally](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/partitions/README.md#two-live-inputs).

</details>
