# YAMLess Run Report — pos-elera-sales-compliance

**Date:** 2026-12-02  
**Repo:** krogertechnology/pos-elera-sales-compliance  
**Target:** `aks`  
**YAMLess pipeline:** 7-stage (Static Analyzer → Runtime Enricher → Migration Risk Evaluator → LLM Gap-Filler → Golden Profile Resolver → Terraform Renderer → Validator)  
**Output:** `outputs/pos-elera-20261202/infra/`

---

## Run Output

| Artifact | Count |
|---|---|
| Terraform files | 38 |
| Kubernetes manifests | 8 |
| Secrets catalogued | 39 |
| Migration warnings | 4 |

---

## App Profile

| Field | Value |
|---|---|
| Runtime | Java 25 |
| Shape | `http-service` |
| Port | 8080 |
| Health check | `/actuator/health` |
| Memory limit | 1152Mi |
| Memory request | 256Mi |
| Database | MongoDB |
| Cache | Redis |
| Queue | Yes (RabbitMQ → Service Bus) |
| Kafka | No |
| Spring Cloud Config | Detected |
| Workers | None |

---

## Cost Estimate

| Environment | Monthly (low) | Monthly (high) |
|---|---|---|
| Dev | $170 | $245 |
| Staging | $392 | $542 |
| **Production** | **$1,217** | **$1,867** |
| **Annual (prod)** | **$14,604** | **$22,404** |

### Production breakdown

| Resource | Low | High | Note |
|---|---|---|---|
| AKS Cluster | $600 | $600 | |
| Key Vault | $15 | $15 | |
| Cosmos DB (MongoDB) | $200 | $800 | serverless/autoscale |
| Redis Cache | $370 | $370 | P1 |
| Service Bus | $32 | $82 | Standard |

> The $600 AKS cluster cost is not incremental for Kroger's existing shared cluster. Actual incremental production cost: **$617–$1,267/mo**.

---

## Migration Warnings

### 1. RabbitMQ → Azure Service Bus: AMQP protocol gap
AMQP 0-9-1 vs AMQP 1.0. The app uses `amq.rabbitmq.reply-to` (direct reply-to / `RabbitTemplate.convertSendAndReceive`). This pattern is not supported on Service Bus. Apache Camel routes must be migrated to correlation-ID reply patterns before go-live.

**Severity:** Blocker  
**Files affected:** `CamelConfiguration.java`, `RabbitMqMessageBrokerConfiguration.java`

---

### 2. MongoDB → Cosmos DB for MongoDB: aggregation pipeline gaps
Cosmos DB for MongoDB does not fully support `$graphLookup`, `$facet`, and some `$text` operators. All aggregation queries must be validated against Cosmos DB before go-live.

**Severity:** High — validate before cutover  
**Action:** Run the integration test suite against a Cosmos DB endpoint

---

### 3. Spring Cloud Config: no native Azure equivalent
`spring-cloud-starter-config` detected in `pom.xml`. `CLOUD_CONFIG_URL` is in the secret inventory. Azure has no native Spring Cloud Config Server equivalent — the config server (`pos-elera-cloud-config`) must be reachable at pod start or the app will fail to initialise non-optional configs.

**Severity:** High  
**Options:**
- Keep the config server running in the same AKS namespace (simplest)
- Replace with Azure App Configuration + Spring Cloud Azure Config integration
- Use an init container to verify config server availability before the main container starts

---

### 4. High secret count (39)
39 env vars mapped to Key Vault. Several are configuration values, not secrets:
- `SWAGGER_CONFIG_URL`, `SWAGGER_URL` — static paths
- `AUTH_TIMEOUT_CONNECTION`, `AUTH_TIMEOUT_READ` — numeric timeouts
- `PINGFED_DISCOVERY_URL`, `PING_AUTH_JWK_SET_URI` — public OIDC endpoints

**Recommendation:** Trim non-sensitive entries from the SecretProviderClass. Target ~25–28 genuine secrets.

---

## What Changed vs Previous Run (2026-11-10)

| Area | Previous | This run |
|---|---|---|
| Health check path | `/health` (incorrect) | `/actuator/health` (correct) |
| Memory limit | Not detected (512Mi default) | 1152Mi (read from Helm values) |
| Cosmos DB | Not detected (generic MongoDB) | Cosmos DB (MongoDB) with serverless/autoscale cost range |
| Spring Cloud Config | Not detected | Detected — warning raised |
| Migration warnings | None generated | 4 warnings (RabbitMQ, MongoDB, Spring Cloud Config, secret count) |
| Terraform files | 35 | 38 (+3 from Cosmos DB module) |
| Cost (prod monthly) | $1,017–$1,067 | $1,217–$1,867 (Cosmos DB range added) |
| Secret count | 42 | 39 (Grafana + Swagger entries removed) |

---

## Remaining Gaps

| Gap | Detail |
|---|---|
| JMX port 12345 | Not in K8s Service — Prometheus scraping will miss JVM metrics |
| Min replicas | Still 1 (governance P-05 violation fires) — set to 2 for production |
| Terraform scope | Full greenfield cluster generated; for Kroger's existing AKS only `k8s/` manifests are actionable |

---

## Generated Files

```
outputs/pos-elera-20261202/infra/
├── profile.json
├── k8s/
│   ├── deployment.yaml
│   ├── hpa.yaml
│   ├── ingress.yaml
│   ├── namespace.yaml
│   ├── network-policy.yaml
│   ├── secret-provider-class.yaml
│   ├── service-account.yaml
│   └── service.yaml
└── terraform/
    ├── governance.tf
    ├── main.tf
    ├── modules/
    │   ├── aks_cluster/
    │   ├── aks_workload_identity/
    │   ├── cosmos_db/
    │   ├── keyvault/
    │   ├── redis/
    │   ├── servicebus/
    │   └── vnet/
    ├── outputs.tf
    ├── providers.tf
    ├── terraform.tfvars.example
    └── variables.tf
```
