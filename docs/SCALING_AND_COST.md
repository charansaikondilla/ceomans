# Fryyday — Scaling, Cost & AWS Playbook

Companion to `FRYYDAY_PRD.md` (§8, §11, §13). The PRD says *what* we build; this says *how it grows
without a rewrite, how to keep the bill small, and how to connect AWS*.
All cost figures are **estimates in USD/month, ap-south-1 (Mumbai)** — verify with the AWS Pricing
Calculator before committing budget.

---

## 1. Recommended tech stack (and why it scales)

| Layer | Choice | Why it is right for scale + cost + few bugs |
|---|---|---|
| Mobile | **React Native + Expo SDK 54, TypeScript strict**, expo-router | One codebase for iOS + Android. OTA updates (`eas update`) fix JS bugs in minutes. |
| Server state | TanStack Query + Zustand | Caching and retries are built in, so fewer requests hit your servers. |
| Contracts | **`packages/contracts` (Zod)** shared by app and API | The main "no errors" tool. Client/server drift fails `pnpm typecheck` in CI, not in production. |
| API | **NestJS 11 on Fastify** | Modular. Fastify handles roughly 2x Express throughput per vCPU, which means fewer paid servers. |
| DB | **PostgreSQL 16 + PostGIS** (RDS) | One database does relational data, geo queries and the credit ledger. No separate geo service to pay for. |
| ORM | Prisma + `$queryRaw` for PostGIS | Typed queries, with raw SQL only for spatial work. |
| Cache / realtime | **Valkey** (ElastiCache) + Socket.IO Redis adapter | Valkey is ~20% cheaper than Redis on AWS. The adapter lets chat scale across many API tasks. |
| Jobs | BullMQ (worker service) | Push, expiry and reconciliation run off the request path. |
| Auth | **Cognito** | Free up to 50k MAU. No auth service to run. |
| Compute | **ECS Fargate** | Chat needs warm, connection-holding processes. Lambda does not fit. |
| IaC | **AWS CDK (TypeScript)** | The whole cloud is one `cdk deploy`. Staging is a true copy of prod. |
| CI/CD | GitHub Actions to ECR to ECS (circuit-breaker rollback) | A bad deploy rolls itself back. |
| Observability | Sentry + CloudWatch + X-Ray | You see errors before users report them. |

**Decision:** do not split into microservices. Run a **modular monolith** (API + worker from the same
codebase). It is the cheapest option to run and the easiest to keep bug-free. Split a module out only
when a metric below says so.

---

## 2. Growth stages — scale by metric, never by hope

| Stage | Users (DAU) | Infra | ≈ $/mo | Move to next stage when |
|---|---|---|---|---|
| **S0 — Launch** | 0–500 | 1 Fargate task (0.25 vCPU), RDS t4g.micro **single-AZ**, 1 Valkey node, no CloudFront | **~95** | API CPU > 60% for a week, or you want 99.9% uptime |
| **S1 — Neighbourhood** | 500–5k | 2 API tasks (0.5 vCPU), RDS t4g.small **Multi-AZ**, worker ×1, CloudFront | **~260** | p99 > 400 ms, or RDS CPU > 70% |
| **S2 — City** | 5k–50k | API autoscale 2–10, **RDS read replica**, Valkey ×2 (Multi-AZ), worker ×2 | **~700–1,200** | Read replica lag, or feed query > 80 ms |
| **S3 — Multi-city** | 50k–500k | Bigger RDS (r6g) or **Aurora PostgreSQL**, chat split into its own Fargate service, partition `messages` by month, geo-sharding by city | **~3–6k** | A single city exceeds one DB's write capacity |

Rules that make this possible without a rewrite:
1. **Stateless API.** All state lives in Postgres or Valkey, so more tasks means more capacity.
2. **Fan-out via the Redis adapter.** Chat works the same across 2 tasks or 20.
3. **Every list endpoint is cursor-paginated.** There is no offset pagination to fall over later.
4. **Read/write split from day one** in the data layer (one connection string today, two later).
5. **Cities are a first-class column** (`city_id`), so geo-sharding later is a partition change, not a schema rewrite.
6. **Idempotency keys on every write** (credits, joins, payments), so retries are safe at any scale.

---

## 3. Cost cutting — in order of impact

1. **No NAT Gateway.** Use VPC endpoints (S3 gateway is free). This saves ~$32/mo plus data charges, roughly a third of the bill at S0.
2. **Graviton (ARM) everywhere:** Fargate ARM64 and `t4g`/`r6g` DB classes are ~20% cheaper for the same performance.
3. **Single-AZ dev/staging; Multi-AZ only in prod.** Stop staging at night (scheduled `desiredCount=0`) to save ~60% of its compute.
4. **Fargate Spot for the worker** (~70% off). Jobs are retried, so interruptions are safe. Keep the API on regular Fargate.
5. **Compute Savings Plan (1-year)** once the baseline is stable, for an extra ~20–30%.
6. **CloudFront + immutable image URLs.** Resize on upload (one thumbnail, one full size), so S3 egress and storage stay small.
7. **Cache the feed per geo-cell** in Valkey for 15–30 s. A hot neighbourhood then costs one DB query instead of thousands.
8. **SMS is the cost that scales with growth.** Rate-limit OTP per phone and per device, and use a cheap Indian provider (MSG91) behind an `OtpTransport` interface. Alert if delivery drops under 95%.
9. **Rekognition only after phone + profile checks pass**, so liveness checks aren't spent on bots.
10. **Log hygiene:** 14-day CloudWatch retention, with sampled debug logs. Logs often become the 3rd-largest bill.
11. **AWS Budgets alarms at 50% / 80% / 100%** of the monthly target, emailed to you from day one.
12. **Free tiers:** Cognito (50k MAU), S3 gateway endpoint, CloudWatch basics, and the Sentry free tier at the start.

---

## 4. "No errors" — what actually prevents them

Full strategy is PRD §11. The short version, each layer catching what the previous one missed:

1. TypeScript `strict` + `noUncheckedIndexedAccess`; ESLint with `no-floating-promises`.
2. Shared Zod contracts: one definition, used by app **and** server.
3. Runtime validation at every boundary (API in, API out, env vars at boot).
4. Database constraints (FKs, CHECKs, unique indexes). The DB refuses bad data even if the code has a bug.
5. Tests: unit, integration (Testcontainers), and the **I1–I5 safety-invariant e2e tests**, all blocking in CI.
6. Runtime resilience: error boundaries, retries with backoff, circuit breaker, offline queue.
7. Definition of Done: no merge without types, tests, a11y check and a Sentry-clean staging soak.

Honest caveat: no system has *zero* errors. The goal is that errors are **caught before users see
them, small when they escape, and rolled back automatically**. Sentry plus the ECS circuit breaker
do the last two.

---

## 5. Connect to Amazon AWS — step by step

**Do this yourself (it needs your credentials and billing; I can't and shouldn't hold them):**

1. **Create the AWS account** at aws.amazon.com. Enable **MFA on the root user**, then stop using root.
2. **Set a budget first:** Billing, then Budgets, then create a monthly cost budget (e.g. $100) with email alerts.
3. **Create an admin user via IAM Identity Center (SSO)**, not long-lived access keys.
4. **Install tools:** AWS CLI v2, Node 20+, pnpm, Docker.
5. **Log in locally:**
   ```bash
   aws configure sso            # follow the prompts; region = ap-south-1
   aws sts get-caller-identity  # prints your account ID if it worked
   ```
6. **Bootstrap CDK once:**
   ```bash
   cd infra/cdk
   pnpm cdk bootstrap aws://<ACCOUNT_ID>/ap-south-1
   ```
7. **Connect GitHub to AWS without storing keys:** create an IAM role trusted by GitHub's OIDC provider and
   put its ARN in the repo secrets (`AWS_ROLE_ARN`). GitHub Actions then deploys with short-lived credentials.
8. **Create secrets** in Secrets Manager (DB password, SMS key, Sentry DSN). Never commit them.
9. Deploy dev first: `pnpm cdk deploy FryydayDev`. Then staging, then prod behind a manual approval.

**Things with long lead times — start now, in parallel:**
- **TRAI DLT registration** for Indian SMS (1–3 weeks). Without it OTPs don't deliver.
- **Apple Developer enrolment** (1–2 weeks) and Google Play ($25 once).

---

## 6. What is and isn't built

| | Status |
|---|---|
| Specification (PRD v2.0) | Done |
| This scaling/cost/AWS playbook | Done |
| `infra/cdk`, `apps/*`, `packages/*` | **Not started** — M0 in PRD §16 |
| AWS account connected | **Needs you** (section 5) |

**Next build step (M0):** scaffold the pnpm + Turborepo monorepo, the `contracts` package, the CDK skeleton
and a green CI pipeline. That is the foundation every later "no errors" and "scale" guarantee rests on.
