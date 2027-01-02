---
title: "Governança de AI Agents: Identidade Própria, Não Emprestada do Criador"
date: 2027-01-25
draft: false
tags: ["AI Governance", "Agent Identity", "Zero Trust", "DevSecOps 2027"]
description: "Digital IT News 2027: 'Parem de deixar agents usarem identidade do dev'. Auditorias indistinguíveis = shadow IT em velocidade de máquina. SPIFFE, OPA, system-of-record logging, approval gates por risk tier."
images: ["/images/agent-identity-governance.svg", "/images/agent-audit-trail.svg"]
---

## O alerta: identidade emprestada = shadow IT em velocidade de máquina

> "If an agent operates with my permissions, what happens when I leave? If it grants the wrong access, does the audit log say I did it? An agent's actions shouldn't be indistinguishable from its creator's." — Digital IT News 2027

**Forbes Tech Council 2027**: O primeiro breach público causado por um AI agent vai catapultar governança de agents para prioridade #1 de todo platform team. Quem começar *agora* com identidades próprias, policy engines e audit trails imutáveis sai na frente.

---

## Por Que Identidade Própria É Inegociável

```mermaid
graph LR
    subgraph Bad[❌ Identidade Emprestada (Anti-pattern 2026)]
        B1[Dev: alice@company.com]
        B2[Agent usa token da Alice]
        B3[Audit Log: "alice@company.com restartou pod"]
        B4[Alice sai da empresa → token revogado]
        B5[Agent para de funcionar OU age como "ghost"]
        B6[Quem fez o que? IMPOSSÍVEL SABER]
    end

    subgraph Good[✅ Identidade Própria (Padrão 2027)]
        G1[Agent: sre-agent-payment-prod]
        G2[SPIFFE ID: spiffe://cluster.local/ns/sre-system/sa/sre-agent-payment-prod]
        G3[Named Owner: team-platform @company.com]
        G4[Lifecycle: create → rotate → revoke (independente do dev)]
        G5[Audit Log: "sre-agent-payment-prod restartou pod (job=resize-hpa)"]
        G6[Rastreabilidade TOTAL + Accountability]
    end

    style Bad fill:#ffebee,stroke:#c62828
    style Good fill:#e8f5e9,stroke:#2e7d32
```

---

## Arquitetura de Identidade de Agent 2027

```mermaid
graph TB
    subgraph Identity[Agent Identity Stack]
        I1[SPIFFE/SPIRE<br/>Workload Identity]
        I2[cert-manager<br/>X.509 Rotation]
        I3[OIDC Provider<br/>(Keycloak/Dex/Cloud IAM)]
        I6[Agent Registry<br/>(CRD: AgentIdentity)]
    end

    subgraph Policy[Policy & Authorization]
        P1[OPA/Gatekeeper<br/>Admission Control]
        P2[Kyverno<br/>Validating/Mutating Policies]
        P3[CEL Expressions<br/>K8s 1.30+ Native]
        P4[Risk Tier Engine<br/>Low/Med/High/Critical]
    end

    subgraph Audit[Audit & Accountability]
        A1[System-of-Record<br/>Immutable Log (Cloud Audit/OTel)]
        A2[Decision Log<br/>What/Why/Confidence/Alternatives]
        A3[Rollback Verification<br/>Pre-action validation]
        A4[Approval Gates<br/>Human-in-loop por risk tier]
    end

    Identity --> Policy
    Policy --> Audit
    
    style Identity fill:#e3f2fd,stroke:#1565c0
    style Policy fill:#f3e5f5,stroke:#6a1b9a
    style Audit fill:#e8f5e9,stroke:#2e7d32
```

---

## Componentes Obrigatórios (Checklist 2027)

| Componente | Implementação | Critério de Aceite |
|------------|---------------|-------------------|
| **Agent Identity** | SPIFFE ID único por agent + workload | `spiffe://cluster.local/ns/sre-system/sa/sre-agent-<name>-<env>` |
| **Named Owner** | Team/individual responsável no Agent Registry | CRD `AgentIdentity.spec.owner: "team-platform@company.com"` |
| **Lifecycle** | Create → Rotate (24h) → Revoke (independente do dev) | cert-manager + SPIRE rotation automática |
| **Scoped Permissions** | Por *job* (resize, patch, restart, drain), não blanket | OPA policy: `agent_job == "resize-hpa" && namespace == "prod"` |
| **System-of-Record** | Log imutável de TODAS as ações (incluindo leituras) | Cloud Audit Logs / OTel + SigNoz / Loki (immutable) |
| **Decision Log** | What saw + What considered + Why acted + Confidence | Structured JSON em audit log |
| **Approval Gates** | Por risk tier: auto/low/med/high/critical | Backstage plugin / custom admission webhook |
| **Rollback Externo** | Validado ANTES da ação, executado FORA do agent | Argo Rollouts / Flagger / custom controller |

---

## Exemplo: AgentIdentity CRD + OPA Policy

```yaml
# AgentIdentity CRD (custom resource)
apiVersion: sre.example.com/v1
kind: AgentIdentity
metadata:
  name: sre-agent-payment-prod
  namespace: sre-system
spec:
  displayName: "SRE Agent - Payment Service Production"
  spiffeId: "spiffe://cluster.local/ns/sre-system/sa/sre-agent-payment-prod"
  owner:
    team: "platform-engineering"
    email: "platform@company.com"
    slack: "#platform-oncall"
  lifecycle:
    certRotation: "24h"
    maxAge: "30d"
    revokeOnOwnerChange: true
  permissions:
  - job: "resize-hpa"
    resources: ["deployments/scale"]
    namespaces: ["payment-prod"]
    riskTier: "low"
    maxReplicas: 50
  - job: "restart-pod"
    resources: ["pods"]
    namespaces: ["payment-prod"]
    riskTier: "low"
    labelSelector: "app=payment-api,!database"
  - job: "apply-config-patch"
    resources: ["configmaps", "secrets"]
    namespaces: ["payment-prod"]
    riskTier: "medium"
    requiresApproval: true
    approvers: ["platform-lead@company.com"]
  audit:
    logLevel: "full"  # all reads + writes
    retention: "7y"
    immutable: true
```

```rego
# OPA Policy: agent-permissions.rego
package sre.agent.authorization

default allow = false

# Allow only if agent identity matches and job is permitted
allow {
    input.agent.spiffe_id == agent_spiffe
    input.request.job == job
    job_permitted[agent_spiffe][job]
    namespace_permitted[agent_spiffe][input.request.namespace]
    risk_tier_ok[input.request.risk_tier]
}

# Agent -> permitted jobs mapping
job_permitted["spiffe://cluster.local/ns/sre-system/sa/sre-agent-payment-prod"] = {
    "resize-hpa",
    "restart-pod",
    "apply-config-patch"
}

# Namespace permissions
namespace_permitted["spiffe://cluster.local/ns/sre-system/sa/sre-agent-payment-prod"] = {
    "payment-prod"
}

# Risk tier validation
risk_tier_ok["low"] = true
risk_tier_ok["medium"] {
    input.request.approval_token != ""
    input.request.approver in approvers[input.request.job]
}
risk_tier_ok["high"] = false  # never auto-approved
risk_tier_ok["critical"] = false
```

---

## Conflito de Objetivos: Cost Agent vs Reliability Agent

> "Consider a conflict between a cost agent reducing spare capacity and a reliability agent adding it back to protect latency. Each can satisfy its own objective while triggering the other repeatedly." — Forbes Tech Council 2027

```mermaid
sequenceDiagram
    participant CA as Cost Agent<br/>(identity: sre-agent-cost-optimizer)
    participant RA as Reliability Agent<br/>(identity: sre-agent-reliability)
    participant CP as Control Plane<br/>(OPA + Shared State)
    participant SM as Service Mesh<br/>(Cilium/Hubble)

    CA->>CP: Request: scale down deployment (job=resize-hpa, save $)
    CP->>CP: Check Shared State: error_budget=60%, latency_p99=normal
    CP->>CA: APPROVED (low risk, budget healthy)
    CA->>SM: Execute scale down
    SM->>SM: Replicas 20 → 10
    
    RA->>CP: Detect: latency_p99 ↑ 300%, error_budget burn ↑
    CP->>CP: Conflict Resolution: reliability > cost when budget < 50%
    CP->>CA: DENY further cost actions (budget critical)
    CP->>RA: AUTO-APPROVE scale up (pre-authorized, job=resize-hpa)
    RA->>SM: Execute scale up
    SM->>SM: Replicas 10 → 25
    
    CP->>Audit: Log conflict, resolution, agents involved, outcome
```

**Solução 2027**: *Shared Service Health View* + *Dependency Map* + *Conflict Resolution Rules* no Control Plane (não nos agents).

---

## Ferramentas 2027 para Governança de Agents

| Camada | Ferramentas | Status 2027 |
|--------|-------------|-------------|
| **Workload Identity** | SPIFFE/SPIRE, cert-manager, ISTIO mTLS, AWS IAM Roles for SA, GCP Workload Identity | Production-ready |
| **Agent Registry** | Custom CRD (Kubebuilder), Backstage Software Catalog, Port, Cortex | Emerging standard |
| **Policy Engine** | OPA/Gatekeeper, Kyverno, CEL (K8s 1.30+), ValidatingAdmissionPolicy | Production-ready |
| **Audit Trail** | Cloud Audit Logs, OpenTelemetry + SigNoz/Loki (immutable), Falco | Production-ready |
| **Approval Gates** | Backstage plugins, custom admission webhooks, Argo CD notifications | Custom/early |
| **Conflict Resolution** | Custom Control Plane, Keptn, custom operators | Early adoption |

---

## O Que Acontece No Primeiro Breach Causado por Agent

1. **Investigação**: Audit log mostra ação indistinguível do dev criador
2. **Responsabilidade**: "Foi o dev ou o agent?" → impossível provar
3. **Regulador**: "Onde está a trilha de auditoria do sistema autônomo?"
4. **Consequência**: Multa + reputação + obrigatoriedade de identidades separadas
5. **Pressão**: Todo board exige governança de agents *agora*

**Não seja a empresa do caso de estudo. Implemente identidade própria HOJE.**

---

## Checklist de Implementação (Copy-Paste)

- [ ] **SPIFFE/SPIRE** deployado no cluster (ou cloud equivalent)
- [ ] **AgentIdentity CRD** criado + controller (Kubebuilder)
- [ ] **Cert-manager** configurado para rotação 24h de agent certs
- [ ] **OPA/Gatekeeper** policies por agent + job + namespace + risk tier
- [ ] **System-of-record logging**: Cloud Audit Logs + OTel immutable
- [ ] **Decision log schema**: what/why/confidence/alternatives/rollback-path
- [ ] **Approval gates**: Backstage plugin ou custom webhook por risk tier
- [ ] **Rollback externo**: Argo Rollouts/Flagger validado pré-ação
- [ ] **Conflict resolution**: Shared state + priority rules (reliability > cost)
- [ ] **Agent SLOs**: precision ≥95%, abstention ≤5%, audit completeness 100%

---

## Próximo Post: **SLOs para AI Agents: Reliability Vira Métrica de Promoção de Autonomia** — error budget para agents, abstention calibrada, e como Grafana mede output quality 63%, tracing 53%, hallucination 42%.

---

## Monetização

- **SPIFFE/SPIRE** — Open source (sem afiliado, mas essencial)
- **OPA/Gatekeeper** — Open source (sem afiliado)
- **SigNoz** — Observabilidade + audit trail imutável: `[seu-link-afiliado]`
- **Backstage** — Software catalog + agent registry: `[seu-link-afiliado]`
- **Apoie o blog** → [Ko-fi](https://ko-fi.com/seuusuario) | [PicPay](https://picpay.me/seuusuario)