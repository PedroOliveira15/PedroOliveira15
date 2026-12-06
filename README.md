# Pedro Oliveira e Silva

**Backend Engineer · Java · Kotlin · Spring Boot · AWS**

Valido integrações entre APIs, ERPs e gateways de pagamento. Trabalho com testes reproduzíveis e documento o que acontece quando uma dependência falha, atrasa ou reenvia uma notificação.

I validate integrations across APIs, ERPs, and payment gateways. I use reproducible tests and document what happens when a dependency fails, times out, or delivers the same notification again.

## Projetos em destaque / Selected projects

### 1. Pix no Mercado Pago / Mercado Pago Pix

- **PT:** Pix confirmado no sandbox oficial. Após um rollback simulado, a retentativa e os reenvios locais mantiveram uma única baixa no PostgreSQL.
- **EN:** Pix payment confirmed in the official sandbox. A simulated rollback, retry, and local notification replays resulted in a single payment posting in PostgreSQL.

[Repositório / Repository](https://github.com/PedroOliveira15/pix-webhook-demo) · [Evidência do sandbox](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/mercado-pago-sandbox.md) · [English case study](https://github.com/PedroOliveira15/pix-webhook-demo/blob/main/docs/case-study-en.md)

### 2. Consulta de cobertura / ERP Coverage Lab

- **PT:** A API distingue endereço coberto, fora da cobertura e indisponibilidade do ERP simulado. Seis testes de integração cobrem também timeout, resposta incompleta e entrada inválida.
- **EN:** The API distinguishes covered addresses, out-of-coverage addresses, and simulated ERP failures. Six integration tests also cover timeouts, incomplete responses, and invalid input.

[Repositório / Repository](https://github.com/PedroOliveira15/erp-coverage-lab) · [Respostas HTTP / Captured HTTP responses](https://github.com/PedroOliveira15/erp-coverage-lab/blob/main/docs/http-responses.json)

### 3. Tenant Payment Webhook Lab

- **PT:** Protótipo de SaaS que isola dados por empresa e processa eventos sintéticos assinados. Testes concorrentes verificam que o benefício é liberado uma única vez.
- **EN:** SaaS prototype that isolates data by tenant and processes signed synthetic events. Concurrent tests verify that each benefit is activated only once.

[Repositório / Repository](https://github.com/PedroOliveira15/tenant-payment-webhook-lab) · [Evidência / Test evidence](https://github.com/PedroOliveira15/tenant-payment-webhook-lab#evid%C3%AAncia)

## Disponibilidade / Availability

Freelance por entrega e colaboração assíncrona fora das 9h às 18h de Brasília, sem plantão.

Project-based freelance work and asynchronous collaboration outside 9 a.m.–6 p.m. Brasília time (UTC−3), with no on-call duties.

[LinkedIn](https://www.linkedin.com/in/pedro-osilva/)
