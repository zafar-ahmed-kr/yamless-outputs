# YAMLess: Generating Infrastructure from Code

### Case Study — pos-elera-sales-compliance

---

## What is YAMLess?

YAMLess is an **Infrastructure from Code (IFC)** tool. Given a code repository, it produces a complete, policy-validated Terraform workspace — with no configuration files, no schema to fill in, and no IaC expertise required from the developer.

The pipeline has seven stages:

```
Repo on disk
    │
    ▼
┌──────────────────────────┐
│  1. Static Analyzer      │  Reads Dockerfile, pom.xml, .env, Helm values,
│                          │  Spring Boot YAML, source code refs.
│                          │  Produces AppProfile with confidence scores.
└───────────┬──────────────┘
            │
            ▼
┌──────────────────────────┐
│  2. Runtime Enricher     │  Language-specific metadata: Spring Cloud Config,
│                          │  JMX port, management port (Java).
└───────────┬──────────────┘
            │
            ▼
┌──────────────────────────┐
│  3. Migration Risk       │  Static (source_tech, target_cloud) lookup.
│     Evaluator            │  AMQP gaps, aggregation limits, no-native-equiv.
└───────────┬──────────────┘
            │  fires when any field is low/medium confidence
            ▼
┌──────────────────────────┐
│  4. LLM Gap-Filler       │  Claude reads relevant source files; fills gaps
│                          │  via structured tool use — no free-form parsing.
└───────────┬──────────────┘
            │
            ▼
┌──────────────────────────┐
│  5. Golden Resolver      │  Loads golden-profiles/<resource>.json — per-env
│                          │  sizing standards and governance gates.
└───────────┬──────────────┘
            │
            ▼
┌──────────────────────────┐
│  6. Renderer             │  Jinja2 root templates + static Terraform modules
│                          │  → ready-to-apply workspace + K8s manifests.
└───────────┬──────────────┘
            │  optional
            ▼
┌──────────────────────────┐
│  7. Validator            │  checkov policy-as-code. Security posture enforced
│                          │  by static module files — LLM cannot affect it.
└──────────────────────────┘
```

---

## Run Metadata

| Field | Value |
|---|---|
| Date | 2026-12-03 |
| Target | `aks` |
| Environment | `production` |
| Terraform files | 38 |
| Kubernetes manifests | 8 |
| Secrets catalogued | 39 |
| Migration warnings | 4 |

---

## App Profile

| Field | Detected Value | Confidence |
|---|---|---|
| Runtime | `java` | high |
| Runtime version | `25` | high |
| Shape | `http-service` | high |
| Port | `not detected` | high |
| Health check | `/actuator/health` | high |
| Memory limit | `1152Mi` | high |
| Memory request | `256Mi` | high |
| Database | `mongodb` | high |
| Cache (Redis) | `yes` | high |
| Queue | `yes (RabbitMQ → Service Bus)` | — |
| Kafka | `no` | — |
| Storage | `no` | — |
| Spring Cloud Config | `yes` | — |
| Secrets detected | 39 | high |
| Min replicas | 1 | — |
| Max replicas | 10 | — |
| Scale trigger | `http` | — |
| Ingress | external: `true`, port `8080` | — |

---

## Output Generated

**38 .tf files, 8 K8s manifests written.**

```
pos-elera-sales-compliance-aks-infra-v5/
├── profile.json
├── pos-elera-sales-compliance-yamless-report.md
├── pos-elera-sales-compliance-yamless-report.html
└── pos-elera-sales-compliance-yamless-report.pdf
├── terraform/
│   ├── governance.tf
│   ├── main.tf
│   ├── outputs.tf
│   ├── providers.tf
│   ├── variables.tf
│   └── modules/├── aks_cluster/
│   └── modules/├── aks_workload_identity/
│   └── modules/├── cosmos/
│   └── modules/├── event_hubs/
│   └── modules/├── keyvault/
│   └── modules/├── mysql/
│   └── modules/├── postgres/
│   └── modules/├── redis/
│   └── modules/├── servicebus/
│   └── modules/├── storage/
│   └── modules/└── vnet/
└── k8s/
    ├── deployment.yaml
    ├── hpa.yaml
    ├── ingress.yaml
    ├── namespace.yaml
    ├── network-policy.yaml
    ├── secret-provider-class.yaml
    ├── service-account.yaml
    ├── service.yaml
```


---

## Cost Estimate

| Environment | Monthly (low) | Monthly (high) | Annual (low) | Annual (high) |
|---|---|---|---|---|
| Dev | $170 | $245 | $2,040 | $2,940 |
| Staging | $392 | $542 | $4,704 | $6,504 |
| **Production** | **$1,217** | **$1,867** | **$14,604** | **$22,404** |

### Production Breakdown

| Resource | Monthly (low) | Monthly (high) | Note |
|---|---|---|---|
| AKS Cluster | $600 | $600 | — |
| Key Vault | $15 | $15 | — |
| Cosmos DB (MongoDB) | $200 | $800 | serverless/autoscale |
| Redis Cache | $370 | $370 | P1 |
| Service Bus | $32 | $82 | Standard |
| **Total** | **$1,217** | **$1,867** | |

> AKS cluster cost shown above assumes a dedicated cluster. For shared clusters the incremental cost excludes the cluster line item.


---

## Secrets Detected (39)

| Group | Count | Key examples |
|---|---|---|
| Ping Identity / OIDC | 18 | `AUTHORIZATION_OAUTH2_REDIRECT_URI`, `AUTHORIZATION_PING_BASE_ENDPOINT`, `AUTHORIZATION_PING_PASSWORD`, `PINGFED_CLIENT_SECRET` |
| MongoDB | 2 | `MONGODB_URI`, `SPRING_DATA_MONGODB_URI` |
| RabbitMQ / AMQP | 3 | `AMQP_BROKER_PASSWORD`, `MQ_PASSWORD`, `SPRING_RABBITMQ_PASSWORD` |
| Redis | 2 | `REDIS_HOST`, `REDIS_KEY` |
| Database (generic) | 1 | `DB_URI` |
| Spring Cloud / Config | 1 | `CLOUD_CONFIG_URL` |
| Kount fraud | 2 | `KOUNT_API_KEY`, `KOUNT_BASE_URL` |
| ELERA POS | 3 | `ELERA_BASE_URL`, `ELERA_REDIRECT_URI`, `ELERA_SERVICE_ACCOUNT_PASSWORD` |
| Compliance APIs | 2 | `COMPLIANCE_BASE_URL`, `COM_KROGER_POS_COMPLIANCELOGGINGAPI_ENDPOINT` |
| External services | 2 | `EXTERNAL_SERVICES_LOADER_CATALOG_BASE_URL`, `LOADER_CATALOG_BASE_URL` |
| Other | 3 | `AUTH_TIMEOUT_CONNECTION`, `AUTH_TIMEOUT_READ`, `CIS_RSA_PUBLIC_KEY` |

---

## Migration Warnings

### 1. High secret count (39) detected

High secret count (39) detected. Review whether all env vars need to be in Key Vault — consider grouping with a secrets manager pattern or filtering observability vars.

### 2. RabbitMQ → Azure Service Bus

RabbitMQ → Azure Service Bus: AMQP 0-9-1 vs AMQP 1.0 protocol gap. Direct reply-to (amq.rabbitmq.reply-to / RabbitTemplate.convertSendAndReceive) is not supported on Service Bus — migrate to correlation-ID reply patterns before go-live.

### 3. MongoDB → Cosmos DB for MongoDB

MongoDB → Cosmos DB for MongoDB: aggregation pipeline coverage is incomplete for some operators ($graphLookup, $facet, some $text features). Validate all aggregation queries against Cosmos DB before go-live.

### 4. Spring Cloud Config detected (spring-cloud-starter-config / CLOUD_CONFIG_URL)

Spring Cloud Config detected (spring-cloud-starter-config / CLOUD_CONFIG_URL). Azure has no native equivalent — the config server must be reachable at pod start. Consider an init container or Azure App Configuration as a migration path.


---

## Remaining Gaps

| Gap | Detail | Impact |
|---|---|---|
| Min replicas < 2 | Currently 1 — governance P-05 violation | Production availability risk; set `min_replicas: 2` |
| Spring Cloud Config — no Azure native equivalent | Config server must be reachable at pod start or app will fail to init | Pod crash-loop on startup if config server is unavailable |
| MongoDB → Cosmos DB module | `database: mongodb` detected; no Cosmos DB for MongoDB Terraform module yet | App will need manual wiring to a managed MongoDB store |

---

## Summary

YAMLess analyzed **pos-elera-sales-compliance** (`java 25`, `http-service`) and produced **38 Terraform files** and **8 Kubernetes manifests** targeting `aks`. Detected backing services: mongodb, Redis, Service Bus. 
**4 migration warning(s)** raised — review and resolve before go-live. 
Estimated production cost: **$1,217–$1,867/month** ($14,604–$22,404/year).

---

*Generated by [YAMLess](https://github.com/zafar-ahmed-kr/YAMLess) · 2026-12-03*
