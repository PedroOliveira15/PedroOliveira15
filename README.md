# Pedro Oliveira e Silva

**Senior Backend Engineer · Distributed Systems & Applied AI**<br>
Brazil (UTC−3) · [Connect on LinkedIn](https://www.linkedin.com/in/pedro-osilva/)

I build telecom services and REST APIs in **Java and Kotlin** with **Spring Boot**. I automate deployments to **Amazon ECS** and manage AWS infrastructure with **Terraform**.

[Kafka rollback](#which-kafka-consumer-is-safe-to-restore) · [Spring AI triage](#where-did-the-delay-start) · [Concurrent payments](#can-a-slow-payment-delay-another-checkout) · [More projects](#other-engineering-decisions)

## Which Kafka consumer is safe to restore?

In my first local [Kafka rollback test](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab), **all 480 readings produced one database effect each**. I stalled one of two workers under continuous traffic. The 37 readings that took more than five seconds all came from that worker’s partitions.

The original consumer rejected a new timestamp field. Even after I disabled the field at the producer, some records in Kafka still contained it. I rolled back to a consumer that could read both formats and traced `roll-0171` from partition 2, offset 45, to its PostgreSQL receipt.

[Follow that event](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/rollout/README.md#follow-one-retained-reading) · [Read the design decision](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/adr/0004-compatible-rollout.md) · [See why I rejected a later run](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/rollout/README.md#how-we-ruled-out-a-pre-existing-delay) · [Reproduce locally](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/rollout/README.md#reproduce-the-study)

## Where did the delay start?

All six runs of a separate experiment ended with zero lag. During recovery, the [median p95 time to commit on reassigned partitions](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/continuous/README.md) rose from 413 ms in healthy runs to 45 seconds after a crash. I built a read-only observer to catch a stall while it was happening.

Across [four local crashes](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/partitions/README.md), Prometheus identified only the two affected partitions within 16 seconds of each exit. Four controls and two short pauses raised no stall alerts.

**Did the model change the decision?** In the [Incident Triage Lab](https://github.com/PedroOliveira15/incident-triage-evals-lab), my Java policy checked partition offsets and sent a fixed symptom description to local Qwen3 through Spring AI in [two of seven observation windows](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/partitions/README.md#what-the-seven-window-replay-proves). Qwen3 and the rules recommended the same checklist both times. I kept inference optional and left the decision with an operator.

<details>
<summary>Inspect the alert timeline, the architecture and the model evaluation</summary>

[![First two local crashes. After worker A exited, both alerts fired for P0 and P1 after 10.367 s. After worker B exited, alerts fired for P2 and P3 after 14.927 s. The other partitions kept up.](assets/kafka-partition-stalls.svg)](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/partitions/README.md#results-from-the-first-complete-series)

*The chart shows the first two crashes. In [two repeat runs](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/docs/partitions/README.md#repeat-with-stricter-checks), alerts fired after 11.739 s and 15.043 s. All ten runs ended with zero lag.*

![A Kotlin worker enriches network readings over HTTP and publishes through a PostgreSQL outbox. Prometheus collects worker metrics for a separate Java triage process. A recent, isolated symptom can reach local Qwen3 through Spring AI. An operator reviews the recommendation.](assets/kafka-triage.svg)

[Observer code](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/blob/main/src/test/kotlin/dev/pedro/network/PartitionObserver.kt) · [Triage policy](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/src/main/java/dev/pedro/triage/PartitionTriage.java) · [40 synthetic reports](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/evaluation.md#inspect-the-disagreements) · [Try Qwen3 locally](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/partitions/README.md#run-qwen3-locally)

</details>

## Can a slow payment delay another checkout?

In my [Java and PostgreSQL lab](https://github.com/PedroOliveira15/tenant-payment-webhook-lab), I paused one benefit activation. A second order at the same store waited. I locked each payment separately and used a unique key per merchant and event to prevent two orders from claiming one webhook. With both instances upgraded, the independent order committed while the first was still paused.

I added 60 ms to 64 activations in each delayed run. For the other 448 orders at that store, the median p95 fell from **161.7 to 23.2 ms** across four local pairs. A repeat measured **310.7 to 54.6 ms**. The controls varied, so I used the paused transaction to verify the change in behavior. Reverting one instance brought back the wait. All 90 replays across the upgrade and rollback were recognized as duplicates.

[Inspect both series and the controls](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/docs/concurrency/README.md) · [Read the locking decision](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/docs/adr/0001-payment-concurrency.md) · [Run it locally](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/blob/main/README.md#two-jvms-and-a-real-upgrade)

## Other engineering decisions

- **Order compensation.** [Two deliveries of a refund command](https://github.com/PedroOliveira15/distributed-order-saga-lab/blob/main/docs/verification.md) led to one refund. The coordinator released stock only after confirmation.
- **AWS Lambda and SQS.** In [DynamoDB Local tests](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/blob/main/docs/verification.md), six concurrent deliveries left one item. The function flagged only the failed record for retry in a mixed batch.
- **Payment recovery.** [Mercado Pago confirmed a Pix payment in its sandbox](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md). A local retry and three webhook replays left one payment posting.
- **Telecom APIs.** [Six HTTP examples](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/docs/http-responses.json) distinguish lack of coverage from an ERP outage, timeout or incomplete response.

<details>
<summary>Seven projects · 343 tests passed · 27 Dec 2026 (UTC)</summary>

The seven linked runs passed **343 tests** across the portfolio, including **255** in the Kafka and Spring AI projects. The total covers 232 JUnit tests, 100 Python tests and 11 Terraform tests with mocked providers. That count excludes live Docker scenarios, Prometheus rule checks and seven host safety checks.

| Project | Live CI | Test results |
| --- | --- | ---: |
| [**ECS Kafka Enrichment Lab**](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab)<br><sub>Kotlin · Spring Boot · Kafka · ECS Fargate · Grafana</sub> | [![ECS Kafka CI](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/workflows/verify.yml) | [170 passed](https://github.com/PedroOliveira15/ecs-kafka-enrichment-lab/actions/runs/52182239304) |
| [**Incident Triage & Evals Lab**](https://github.com/PedroOliveira15/incident-triage-evals-lab)<br><sub>Java 21 · Spring AI · Prometheus · Ollama</sub> | [![Incident Triage CI](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/workflows/ci.yml) | [85 passed](https://github.com/PedroOliveira15/incident-triage-evals-lab/actions/runs/51903334388) |
| [**Distributed Order Saga Lab**](https://github.com/PedroOliveira15/distributed-order-saga-lab)<br><sub>Kotlin · Spring Boot · Kafka · PostgreSQL</sub> | [![Order Saga CI](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/workflows/verify.yml) | [27 passed](https://github.com/PedroOliveira15/distributed-order-saga-lab/actions/runs/51511708146) |
| [**SQS Lambda DynamoDB Lab**](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab)<br><sub>Python · AWS Lambda · SQS · DynamoDB</sub> | [![SQS Lambda CI](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/workflows/verify.yml) | [14 passed](https://github.com/PedroOliveira15/sqs-lambda-dynamodb-lab/actions/runs/51493424672) |
| [**Tenant Payment Webhook Lab**](https://github.com/PedroOliveira15/tenant-payment-webhook-lab)<br><sub>Java 21 · Spring Boot · PostgreSQL · Testcontainers</sub> | [![Tenant Payment CI](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/workflows/ci.yml) | [34 passed](https://github.com/PedroOliveira15/tenant-payment-webhook-lab/actions/runs/52189133169) |
| [**Pix Webhook Demo**](https://github.com/PedroOliveira15/pix-webhook-demo)<br><sub>Spring Boot · Mercado Pago · PostgreSQL</sub> | [![Pix Webhook CI](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/pix-webhook-demo/actions/workflows/verify.yml) | [7 passed](https://github.com/PedroOliveira15/pix-webhook-demo/actions/runs/51478140567) |
| [**ERP Coverage Lab**](https://github.com/PedroOliveira15/erp-coverage-lab)<br><sub>Java · Spring Boot · REST</sub> | [![ERP Coverage CI](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml/badge.svg?branch=main&event=push)](https://github.com/PedroOliveira15/erp-coverage-lab/actions/workflows/verify.yml) | [6 passed](https://github.com/PedroOliveira15/erp-coverage-lab/actions/runs/51476157374) |

Badges follow `main`. The counts above refer to the linked runs. The [Spring AI workflow](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/.github/workflows/ci.yml) uses a stub for the model client. I ran [Qwen3 locally](https://github.com/PedroOliveira15/incident-triage-evals-lab/blob/main/docs/partitions/README.md#two-live-inputs).

</details>
