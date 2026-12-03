# STRIDE Threat Model — pos-elera-sales-compliance

**Target platform:** aks  
**Residual risk:** 🔴 High  
**Threats analysed:** 30 &nbsp;·&nbsp; Mitigated: 8 &nbsp;·&nbsp; Partial: 14 &nbsp;·&nbsp; Open: 8

---

## Data Flow Diagram

```mermaid
graph LR
  EXT["👤 External Users"]
  ING["Ingress / Load Balancer
(TLS terminated)"]
  APP["pos-elera-sales-compliance
(Pod / Task)"]
  IAM["Azure AD
(Workload Identity)"]
  KV[("Key Vault
(CSI driver)")]
  EXT -->|"HTTPS :443"| ING
  ING -->|"HTTP :8080"| APP
  APP <-->|"OIDC / STS"| IAM
  APP -->|"Secret fetch"| KV
  DB[("Cosmos DB
for MongoDB")]
  APP -->|"TLS / RBAC"| DB
  CACHE[("Redis Cache
(Private)")]
  APP -->|"TLS :6380"| CACHE
  QUEUE["Service Bus
(AMQP 1.0)"]
  APP -->|"AMQP / RBAC"| QUEUE
```

---

## Threat Catalogue

| ID | Component | STRIDE | Status | Description |
|----|-----------|--------|--------|-------------|
| T-01 | Web Service | Spoofing | ✅ Mitigated | Caller impersonates a trusted service or user to invoke the API. |
| T-02 | Web Service | Tampering | ✅ Mitigated | HTTP request payload tampered in transit between client and service. |
| T-03 | Web Service | Repudiation | ⚠️ Partial | Service denies having processed a request — no audit trail to refute the claim. |
| T-04 | Web Service | Information Disclosure | 🔴 Open | Sensitive data returned in API responses to callers lacking authorisation. |
| T-05 | Web Service | Denial of Service | ⚠️ Partial | HTTP flood or sustained resource exhaustion shuts down the service. |
| T-06 | Web Service | Elevation of Privilege | ⚠️ Partial | Attacker escapes the container and gains node or cluster-level privileges. |
| T-07 | External Ingress | Spoofing | 🔴 Open | DNS hijacking redirects external traffic to a malicious endpoint. |
| T-08 | External Ingress | Tampering | ✅ Mitigated | Man-in-the-middle intercepts and modifies requests between client and ingress. |
| T-09 | External Ingress | Denial of Service | 🔴 Open | DDoS attack saturates ingress bandwidth or exhausts the connection table. |
| T-10 | External Ingress | Information Disclosure | 🔴 Open | Sensitive data exposed in URL paths, query parameters, or access logs. |
| T-11 | MongoDB (Cosmos DB) | Spoofing | ✅ Mitigated | Stolen database credentials used to authenticate directly to the DB endpoint. |
| T-12 | MongoDB (Cosmos DB) | Tampering | 🔴 Open | SQL/NoSQL injection modifies or deletes data via unsanitised application input. |
| T-13 | MongoDB (Cosmos DB) | Repudiation | ⚠️ Partial | Data modification cannot be attributed to a specific actor after the fact. |
| T-14 | MongoDB (Cosmos DB) | Information Disclosure | ✅ Mitigated | Database contents exposed via unencrypted connection or storage media. |
| T-15 | MongoDB (Cosmos DB) | Denial of Service | ⚠️ Partial | Connection pool exhaustion or runaway queries make the DB unavailable. |
| T-16 | MongoDB (Cosmos DB) | Elevation of Privilege | ⚠️ Partial | Application role has excessive DB privileges — full DBA or schema-owner access. |
| T-17 | Redis Cache | Spoofing | ✅ Mitigated | Unauthorised client connects to Redis and reads or modifies cached data. |
| T-18 | Redis Cache | Tampering | 🔴 Open | Cache poisoning: attacker injects malicious values the application trusts unconditionally. |
| T-19 | Redis Cache | Information Disclosure | ⚠️ Partial | Sensitive data cached in plaintext and read by another consumer of the same Redis instance. |
| T-20 | Redis Cache | Denial of Service | ⚠️ Partial | Cache flood or large-value insertion exhausts Redis memory, evicting critical entries. |
| T-21 | Service Bus | Spoofing | ✅ Mitigated | Unauthorised publisher sends messages that the consumer processes as trusted input. |
| T-22 | Service Bus | Tampering | ⚠️ Partial | Message payload tampered between producer and consumer without detection. |
| T-23 | Service Bus | Repudiation | 🔴 Open | Message origin cannot be proven — producer denies having sent a message. |
| T-24 | Service Bus | Information Disclosure | 🔴 Open | Sensitive payload visible to queue-infrastructure operators or via log export. |
| T-25 | Service Bus | Denial of Service | ⚠️ Partial | Queue flooding with poison messages causes consumer backlog, retries, or crash. |
| T-26 | Secrets Management | Information Disclosure | ⚠️ Partial | Secret value logged or echoed in application stdout or error responses. |
| T-27 | Secrets Management | Tampering | ✅ Mitigated | Key Vault / Secrets Manager access policy allows unauthorised rotation or deletion. |
| T-28 | Secrets Management | Elevation of Privilege | ⚠️ Partial | Application reads secrets it does not need, expanding the blast radius on compromise. |
| T-29 | AKS Control Plane | Spoofing | ⚠️ Partial | Unauthorised access to the Kubernetes API server allows cluster-wide privilege escalation. |
| T-30 | AKS Control Plane | Information Disclosure | ⚠️ Partial | K8s etcd contents readable by cluster admin, exposing all namespace secrets. |

---

## Mitigation Detail

### Web Service

**T-01 · Spoofing** &nbsp; ✅ Mitigated

*Threat:* Caller impersonates a trusted service or user to invoke the API.

*Mitigation:* YAMLess generates Workload Identity (UAMI + K8s service-account annotation) — no static credentials exist to steal. NetworkPolicy restricts inter-pod access to labelled sources only.

**T-02 · Tampering** &nbsp; ✅ Mitigated

*Threat:* HTTP request payload tampered in transit between client and service.

*Mitigation:* TLS enforced end-to-end in Ingress module. In-transit encryption is mandatory and cannot be disabled without modifying the static module.

**T-03 · Repudiation** &nbsp; ⚠️ Partial

*Threat:* Service denies having processed a request — no audit trail to refute the claim.

*Mitigation:* governance.tf enables platform-level audit logging. Application-level structured request logging (correlation IDs, actor, action, outcome) must be implemented in code.

**T-04 · Information Disclosure** &nbsp; 🔴 Open

*Threat:* Sensitive data returned in API responses to callers lacking authorisation.

*Mitigation:* NetworkPolicy restricts inter-pod access. Application-level authorisation (claims validation, RBAC checks) must be implemented — YAMLess does not generate app auth.

**T-05 · Denial of Service** &nbsp; ⚠️ Partial

*Threat:* HTTP flood or sustained resource exhaustion shuts down the service.

*Mitigation:* HPA auto-scales to absorb load spikes. No WAF or rate-limiting is generated — Azure Front Door or APIM with rate-limit policy must be configured separately.

**T-06 · Elevation of Privilege** &nbsp; ⚠️ Partial

*Threat:* Attacker escapes the container and gains node or cluster-level privileges.

*Mitigation:* checkov enforces non-root containers. No privileged:true or hostPID/hostNetwork in generated manifests. Pod Security Admission is not yet enforced at cluster level.

### External Ingress

**T-07 · Spoofing** &nbsp; 🔴 Open

*Threat:* DNS hijacking redirects external traffic to a malicious endpoint.

*Mitigation:* TLS certificate validation is enforced. DNS management and certificate rotation are operational responsibilities outside YAMLess scope.

**T-08 · Tampering** &nbsp; ✅ Mitigated

*Threat:* Man-in-the-middle intercepts and modifies requests between client and ingress.

*Mitigation:* TLS 1.2+ enforced in the Ingress module — plaintext connections rejected.

**T-09 · Denial of Service** &nbsp; 🔴 Open

*Threat:* DDoS attack saturates ingress bandwidth or exhausts the connection table.

*Mitigation:* No Azure DDoS Protection plan or WAF is generated. Enable Azure DDoS Network Protection and configure Azure Front Door WAF policy separately.

**T-10 · Information Disclosure** &nbsp; 🔴 Open

*Threat:* Sensitive data exposed in URL paths, query parameters, or access logs.

*Mitigation:* Application design concern — avoid sensitive data in URLs. Log scrubbing must be implemented in application code.

### MongoDB (Cosmos DB)

**T-11 · Spoofing** &nbsp; ✅ Mitigated

*Threat:* Stolen database credentials used to authenticate directly to the DB endpoint.

*Mitigation:* Connection string stored in Key Vault / Secrets Manager, mounted via CSI driver. Workload Identity (UAMI + K8s service-account annotation) used for access — no password in env vars or manifests.

**T-12 · Tampering** &nbsp; 🔴 Open

*Threat:* SQL/NoSQL injection modifies or deletes data via unsanitised application input.

*Mitigation:* Application code must use parameterised queries or ODM validation. YAMLess does not generate application-layer protections.

**T-13 · Repudiation** &nbsp; ⚠️ Partial

*Threat:* Data modification cannot be attributed to a specific actor after the fact.

*Mitigation:* Automated backups enabled in module. Application-level audit columns (created_by, updated_by, changed_at) must be implemented in the schema.

**T-14 · Information Disclosure** &nbsp; ✅ Mitigated

*Threat:* Database contents exposed via unencrypted connection or storage media.

*Mitigation:* Encryption at rest enforced (Azure: TDE; AWS: storage encryption). TLS in transit enforced (ssl_enforcement_enabled = true / require_secure_transport = ON).

**T-15 · Denial of Service** &nbsp; ⚠️ Partial

*Threat:* Connection pool exhaustion or runaway queries make the DB unavailable.

*Mitigation:* Automated backups and point-in-time restore enabled in module. Connection pooling (PgBouncer, ProxySQL) and query timeouts must be configured in application code.

**T-16 · Elevation of Privilege** &nbsp; ⚠️ Partial

*Threat:* Application role has excessive DB privileges — full DBA or schema-owner access.

*Mitigation:* Module grants least-privilege app role. Confirm the application DB user is not db_owner / superuser and cannot modify schema in production.

### Redis Cache

**T-17 · Spoofing** &nbsp; ✅ Mitigated

*Threat:* Unauthorised client connects to Redis and reads or modifies cached data.

*Mitigation:* Redis deployed in a private subnet with no public endpoint. Azure RBAC / AUTH token enabled in module.

**T-18 · Tampering** &nbsp; 🔴 Open

*Threat:* Cache poisoning: attacker injects malicious values the application trusts unconditionally.

*Mitigation:* Application must validate data retrieved from cache before use. Consider integrity tokens (HMAC) for security-sensitive cache entries.

**T-19 · Information Disclosure** &nbsp; ⚠️ Partial

*Threat:* Sensitive data cached in plaintext and read by another consumer of the same Redis instance.

*Mitigation:* TLS in-transit enforced in module. Avoid caching secrets or PII without application-level encryption; use separate Redis databases or namespaces per service.

**T-20 · Denial of Service** &nbsp; ⚠️ Partial

*Threat:* Cache flood or large-value insertion exhausts Redis memory, evicting critical entries.

*Mitigation:* maxmemory-policy configured in module. Application should set appropriate TTLs and enforce maximum value sizes.

### Service Bus

**T-21 · Spoofing** &nbsp; ✅ Mitigated

*Threat:* Unauthorised publisher sends messages that the consumer processes as trusted input.

*Mitigation:* Azure RBAC / SQS resource policy restricts publish rights to known managed identities. Module enforces least-privilege sender / receiver roles.

**T-22 · Tampering** &nbsp; ⚠️ Partial

*Threat:* Message payload tampered between producer and consumer without detection.

*Mitigation:* TLS enforced in transit. No end-to-end message signing is generated — implement HMAC or digital signature in application code for compliance-critical payloads.

**T-23 · Repudiation** &nbsp; 🔴 Open

*Threat:* Message origin cannot be proven — producer denies having sent a message.

*Mitigation:* No message-level signing is generated. Add correlation IDs and application-level audit events for flows that require non-repudiation.

**T-24 · Information Disclosure** &nbsp; 🔴 Open

*Threat:* Sensitive payload visible to queue-infrastructure operators or via log export.

*Mitigation:* Messages are encrypted in transit. Payload-level encryption must be applied in application code for sensitive data (PII, payment card data).

**T-25 · Denial of Service** &nbsp; ⚠️ Partial

*Threat:* Queue flooding with poison messages causes consumer backlog, retries, or crash.

*Mitigation:* Dead-letter queue (DLQ) configured in module with max-delivery-count. Application must implement poison-message detection and circuit-breaking.

### Secrets Management

**T-26 · Information Disclosure** &nbsp; ⚠️ Partial

*Threat:* Secret value logged or echoed in application stdout or error responses.

*Mitigation:* CSI Secret Provider Class mounts secrets as files or env vars at pod start — values never appear in deployment manifests. Application must avoid logging secret values.

**T-27 · Tampering** &nbsp; ✅ Mitigated

*Threat:* Key Vault / Secrets Manager access policy allows unauthorised rotation or deletion.

*Mitigation:* Module grants only Get/List Secret operations to the workload identity. Administrative operations (create, delete, rotate) require a separate privileged identity.

**T-28 · Elevation of Privilege** &nbsp; ⚠️ Partial

*Threat:* Application reads secrets it does not need, expanding the blast radius on compromise.

*Mitigation:* CSI driver mounts only the specific secrets listed in SecretProviderClass. Review the mounted secrets list and remove any the application does not use.

### AKS Control Plane

**T-29 · Spoofing** &nbsp; ⚠️ Partial

*Threat:* Unauthorised access to the Kubernetes API server allows cluster-wide privilege escalation.

*Mitigation:* AKS module enables RBAC and disables anonymous API access. API server authorised IP ranges must be configured for production clusters.

**T-30 · Information Disclosure** &nbsp; ⚠️ Partial

*Threat:* K8s etcd contents readable by cluster admin, exposing all namespace secrets.

*Mitigation:* YAMLess uses CSI Secret Provider Class — no K8s Secrets containing sensitive values are created. Etcd encryption-at-rest is an AKS cluster configuration outside YAMLess scope.

---

*Generated by YAMLess threat model — https://github.com/zafar-ahmed-kr/YAMLess*