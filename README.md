# SpendSense

> **A production-grade personal finance platform** demonstrating idempotent API design, optimistic concurrency control, refresh token rotation with reuse detection, receipt OCR auto-categorization, real-time budget alerts via SSE, anomaly detection, and IaC-driven blue-green deployment.

**Built spec-first.** Every line of code implements a contract defined in `/docs`. No vibe coding.

---

## 📁 Project Structure

```
SpendSense/
├── README.md                  ← you are here — project index
├── PLAN.md                    ← implementation roadmap (phases + acceptance criteria)
│
├── docs/                      ← SPEC DOCUMENTS (the source of truth)
│   ├── PRD.md                 ← Product Requirements — what, why, for whom
│   ├── architecture.md        ← System design — components, data flow, trade-offs
│   ├── api-spec.yaml          ← OpenAPI 3.0 — every endpoint, request, response, error
│   ├── data-model.md          ← MongoDB schemas, indexes, query patterns, consistency
│   ├── test-strategy.md       ← Test pyramid, coverage targets, CI enforcement
│   └── deployment.md          ← Terraform IaC, Docker, Jenkins CI/CD, observability
│
├── backend/                   ← Node.js + Express + TypeScript (to be implemented)
│   ├── src/
│   │   ├── config/            ← Env config, DB connection, JWT keys
│   │   ├── middleware/        ← Auth, rate limiter, error handler, metrics, validation
│   │   ├── models/            ← Mongoose schemas (User, Transaction, Category, Budget, etc.)
│   │   ├── controllers/       ← Request handlers (thin — delegates to services)
│   │   ├── services/          ← Business logic (auth, transactions, anomaly, SSE, etc.)
│   │   ├── routes/            ← Express route definitions (wired to controllers)
│   │   ├── utils/             ← Logger (pino), cursor encoder, error formatter
│   │   └── app.ts             ← Express app setup (middleware pipeline)
│   ├── tests/
│   │   ├── unit/              ← Jest — pure business logic
│   │   ├── integration/       ← Supertest + mongodb-memory-server — API endpoints
│   │   └── e2e/               ← Playwright — critical user flows
│   ├── Dockerfile             ← Multi-stage build
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/                  ← React 18 + Vite + TypeScript (to be implemented)
│   ├── src/
│   │   ├── components/        ← UI components (TransactionForm, Dashboard, ReceiptUpload)
│   │   ├── pages/             ← Page-level views (Login, Dashboard, Analytics)
│   │   ├── hooks/             ← useAuth, useSSE, useTransactions
│   │   ├── services/          ← API client (axios + interceptors)
│   │   ├── context/           ← AuthContext (token management)
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
│
├── infra/                     ← Infrastructure as Code
│   ├── terraform/             ← Terraform — VPC, EC2, ALB, S3, ECR, Route53
│   ├── prometheus/            ← Prometheus config
│   ├── docker-compose.yml     ← Local dev environment
│   └── Jenkinsfile            ← CI/CD pipeline (11 stages)
│
└── .github/                   ← PR templates, issue templates
```

---

## 📖 Spec Document Index

| Document | Purpose | Status |
|----------|---------|--------|
| [PRD.md](docs/PRD.md) | Product requirements — 7 functional areas, NFRs, success criteria, out-of-scope | ✅ Complete |
| [architecture.md](docs/architecture.md) | System design — component diagram, middleware pipeline, key patterns (idempotency, OCC, token rotation, SSE), deployment architecture, security, trade-offs | ✅ Complete |
| [api-spec.yaml](docs/api-spec.yaml) | OpenAPI 3.0 — 19 paths, 26 operations, 14 schemas, 9 reusable parameters, BearerAuth, ErrorResponse, Idempotency-Key | ✅ Complete (verified — 13/13 structural checks passed) |
| [data-model.md](docs/data-model.md) | 7 MongoDB collections, full schemas, 13 indexes, TTL strategy, cursor pagination rationale, aggregation pipelines, consistency guarantees | ✅ Complete |
| [test-strategy.md](docs/test-strategy.md) | Test pyramid (~200 unit, ~80 integration, ~15 E2E), coverage thresholds (85% unit / 80% integration), load testing (k6), security testing, CI enforcement | ✅ Complete |
| [deployment.md](docs/deployment.md) | Terraform IaC (VPC, ALB, EC2 blue-green, S3, ECR), multi-stage Dockerfile, Jenkinsfile (11 stages), Prometheus metrics, pino logging, secrets management | ✅ Complete |
| [PLAN.md](PLAN.md) | Implementation roadmap — 6 phases, step-by-step tasks, deliverables, acceptance criteria per phase | ✅ Complete |

---

## 🏗️ Engineering Highlights (What Makes This NOT a Tutorial Project)

| Feature | Pattern | Why It Impresses Reviewers |
|---------|---------|---------------------------|
| **Idempotent writes** | `Idempotency-Key` header + MongoDB TTL cache (24h) | Shows understanding of distributed systems — prevents duplicates from retries. This is how Stripe works. |
| **Optimistic concurrency** | `version` field + `409 Conflict` on mismatch | Shows understanding of concurrent edit problems — no lost updates |
| **Refresh token rotation** | Token family tracking + reuse detection → family invalidation | Shows security depth beyond "I used JWT" — detects token theft |
| **Cursor pagination** | base64-encoded `{ _id }` cursor (not offset) | Shows understanding of pagination stability under inserts |
| **Structured errors** | `{ success, error: { code, message, details, requestId } }` | Machine-readable error codes — production API pattern |
| **SSE real-time alerts** | Server-Sent Events with Last-Event-ID reconnection | HTTP-native push, simpler than WebSocket for one-way notifications |
| **Receipt OCR** | Tesseract.js (client-side WASM) → merchant + amount + category suggestion | Non-trivial integration, no external API dependency |
| **Anomaly detection** | Z-score against 8-week rolling average (z > 2 = anomalous) | Statistical thinking without needing ML infrastructure |
| **Terraform IaC** | VPC, subnets, ALB, EC2, S3, ECR, IAM, Route53 — all as code | "I wrote infrastructure" not "I clicked through AWS console" |
| **Blue-green deployment** | ALB target group switch + health check + auto-rollback | Shows deployment strategy thinking — deployment is risk management |
| **Observability** | pino structured logging + Prometheus metrics + Grafana dashboards | Shows you think about running systems, not just building them |
| **Test coverage enforced** | 85% unit / 80% integration — CI fails below threshold | Most students have zero tests. This is instant credibility. |

---

## 🔐 Security Architecture

| Threat | Mitigation |
|--------|-----------|
| Brute force | Rate limiting (5/15s per IP) + account lockout after 10 attempts |
| Token theft | Refresh token rotation + reuse detection (family invalidation) |
| XSS | CSP headers (Helmet), input sanitization, no dangerouslySetInnerHTML |
| NoSQL injection | Mongoose schema validation + sanitize-mongo-middleware |
| Sensitive data | bcrypt (cost 12), RS256 JWT, env vars, no secrets in code/images |
| Dependency vulns | npm audit + Trivy in CI, weekly dependabot |

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend | React 18 + Vite + TypeScript + Tailwind + Recharts | Type safety, fast dev, modern UI |
| Backend | Node.js 20 + Express + TypeScript | End-to-end type safety |
| Database | MongoDB 7 + Mongoose | Flexible schema, aggregation pipeline for analytics |
| Auth | JWT RS256 + bcrypt + refresh token rotation | Stateless, industry standard, done right |
| OCR | Tesseract.js | Client-side WASM, no API key, no cost |
| Real-time | Server-Sent Events (SSE) | HTTP-native, simpler than WebSocket for push |
| Testing | Jest + Supertest + Playwright | Unit + integration + E2E |
| CI/CD | Jenkins (11-stage pipeline) | Pipeline as code |
| IaC | Terraform | Cloud-agnostic, industry standard |
| Monitoring | Prometheus + Grafana | Metrics + dashboards |
| Hosting | AWS EC2 + S3 + ALB + ECR + Route53 | Demonstrates cloud competency |

---

## 🚀 Quick Start (Once Implemented)

```bash
# Clone
git clone https://github.com/sahil/spendsense.git
cd spendsense

# Copy env
cp backend/.env.example backend/.env
# Generate JWT keys
openssl genrsa -out jwt_private.pem 2048
openssl rsa -in jwt_private.pem -pubout -out jwt_public.pem

# Start everything (app + MongoDB + Prometheus + Grafana)
cd infra
docker-compose up -d

# App:    http://localhost:3000
# API:    http://localhost:3000/api/v1
# Health: http://localhost:3000/api/v1/health
# Metrics: http://localhost:3000/api/v1/metrics
# Grafana: http://localhost:3001
```

---

## 📊 Success Criteria

| Metric | Target |
|--------|--------|
| Test coverage | ≥ 80% overall (85% unit, 80% integration) |
| API p95 latency | < 200ms (reads), < 400ms (writes) |
| Duplicate transactions under retry | 0 (idempotency guarantee) |
| CI/CD pipeline stages | 11 (lint → unit → build → integration → security → docker → terraform → deploy → health → switch → E2E) |
| API endpoints in OpenAPI | 100% documented |
| Deployment strategy | Blue-green with auto-rollback |

---

## 👤 Author

**Sarvani** — B.Tech student, aiming for FAANG-level engineering. Built spec-first, test-driven, production-grade.

> *"A generic idea built with surgical engineering precision beats a novel idea built sloppily."*
"# Spendsense-Plan" 
