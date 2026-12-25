# PayFlow

A service that loads payment data from several payment providers into PostgreSQL, then checks that what was *expected* to be paid matches what *was* paid.

**Status:** in design. The problem statement is drafted; there is no code yet.

![PayFlow planned architecture](https://raw.githubusercontent.com/kashyap-r/kr-tech-docs/main/diagrams/payflow.png)

## The problem

*OrbitPay* is a fictional company that routes card payments through three payment service providers (PSPs). Its data arrives in two forms that often disagree:

- **Payment events** come through webhooks. They can repeat, arrive out of order, or turn up days or months late.
- **Settlement files** arrive daily. Each provider uses its own format and can change it without warning.

Finance has to compare the two by hand, so mistakes are found late or not at all.

## What it will do

- Store every event once, even when it is delivered several times
- Reach the correct payment status whatever order events arrive in
- Catch schema changes before bad data reaches the main tables
- Mark every payment as matched, mismatched (with a reason) or unmatched
- Check data quality automatically and send alerts

## Targets

| Measure | Target |
|---|---|
| Duplicate events stored | 0 |
| Records accounted for (loaded or quarantined) | 100% |
| Time until an event can be queried (95th percentile) | under 60 seconds |
| Payments matched automatically | at least 98% |

## Build plan

1. **AWS:** RDS PostgreSQL, S3, SQS or Kinesis, Lambda or ECS, Step Functions, CloudFormation, CloudWatch
2. **Open source:** Docker Compose, Kafka and Debezium, Airflow, Terraform, Prometheus and Grafana

Both phases share the same Python business logic. All data is synthetic, and no card numbers are stored.

## Docs

- [Problem statement](https://github.com/kashyap-r/kr-tech-docs/blob/main/projects/payflow/01-problem-statement.md)
- Next: requirements, functional design, technical design, test cases

Released under the [MIT License](LICENSE).
