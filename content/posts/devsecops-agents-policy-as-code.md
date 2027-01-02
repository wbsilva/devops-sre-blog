---
title: "DevSecOps para Agents: Policy-as-Code + Zero-Trust para Identidades Sintéticas"
date: 2027-02-10
draft: false
tags: ["DevSecOps", "AI Agents", "Policy as Code", "Zero Trust", "Agent Identity"]
description: "Forbes 2027: primeiro breach causado por agent vai catapultar tema. Credentials + spending limits não resolvem conflitos de objetivos. Agent permissions por job, shared service health view, conflict resolution."
images: ["/images/devsecops-agents.svg", "/images/agent-conflict-resolution.svg"]
---

## O alerta: breach por AI agent é questão de tempo

> "In 2027, companies need to stop letting agents borrow their creators' identities. If an agent operates with my permissions, what happens when I leave? If it grants the wrong access, does the audit log say I did it? An agent's actions shouldn't be indistinguishable from its creator's." — Digital IT News 2027

**Forbes Tech Council 2027**: O primeiro breach público causado por um AI agent vai catapultar governança de agents para prioridade #1. Quem implementar *agora* policy-as-code, zero-trust para identidades sintéticas e conflict resolution sai na frente.

---

## Por Que Credentials + Spending Limits Não Bastam

```mermaid
graph LR
    subgraph Insufficient[❌ Insuficiente 2026]
        I1[Agent usa credenciais do dev]
        I2[Spending limit: $1000/mês]
        I3[Conflito: Cost Agent vs Reliability Agent]
        I4[Ambos dentro do limite, ambos "certos"]
        I5[Resultado: loop infinito scale up/down]
    end

    subgraph Required[✅ Necessário 2027]
        R1[Agent Identity própria (SPIFFE)]
        R2[Permissions por JOB (não blanket)]
        R3[Shared Service Health View]
        R4[Dependency Map + Conflict Resolution]
        R5[Policy-as-Code (OPA/Kyverno/CEL)]
    end

    style Insufficient fill:#ffebee,stroke:#c62828
    style Required fill:#e8f5e9,stroke:#2e7d32
```

---

## Arquitetura DevSecOps para Agents 2027

```mermaid
graph TB
    subgraph Identity[Agent Identity & Zero Trust]
        I1[SPIFFE/SPIRE Workload Identity]
        I2[AgentIdentity CRD (name, owner, lifecycle)]
        I3[cert-manager rotation 24h]
        I4[OIDC + mTLS (ISTIO/Linkerd)]
        I5[Named Owner + Slack/Email]
    end

    subgraph Policy[Policy-as-Code (Guardrails)]
        P1[OPA/Gatekeeper Admission Control]
        P2[Kyverno Validating/Mutating Policies]
        P3[CEL Expressions (K8s 1.30+ Native)]
        P4[Risk Tier Engine: Low/Med/High/Critical]
        P5[Approval Gates: auto/approval/2-person]
    end

    subgraph Conflict[Conflict Resolution Engine]
        C1[Shared Service Health View]
        C2[Live Dependency Map (eBPF/Cilium)]
        C3[Change Log Integration (GitOps)]
        C4[Priority Rules: reliability > cost > performance]
        C5[Agent-to-Agent Communication Protocol]
    end

    subgraph Audit[Audit & Accountability]
        A1[System-of-Record Immutable Log]
        A2[Decision Log: what/why/confidence/alternatives]
        A3[Rollback Verification (pre-action)]
        A4[Approval Trail (human-in-loop)]
        A5[Compliance Reports (SOC2, ISO27001)]
    end

    Identity --> Policy
    Policy --> Conflict
    Conflict --> Audit
    
    style Identity fill:#e3f2fd,stroke:#1565c0
    style Policy fill:#f3e5f5,stroke:#6a1b9a
    style Conflict fill:#fff3e0,stroke:#ef6c00
    style Audit fill:#e8f5e9,stroke:#2e7d32
```

---

## Permissões Por Job (Não Blanket Access)

```yaml
# Exemplo: AgentPermissions CRD
apiVersion: security.sre.example.com/v1
kind: AgentPermissions
metadata:
  name: sre-agent-payment-prod
  namespace: sre-system
spec:
  agentRef:
    name: sre-agent-payment-prod
    namespace: sre-system
  permissions:
    - job: "resize-hpa"
      description: "Scale HPA replicas within limits"
      resources:
        - apiGroups: ["autoscaling"]
          resources: ["horizontalpodautoscalers"]
          verbs: ["patch", "update"]
      namespaces: ["payment-prod", "payment-staging"]
      constraints:
        minReplicas: 3
        maxReplicas: 50
      riskTier: "low"
      autoApproved: true
      gate: "pre-authorized-low-risk"
    
    - job: "restart-pod"
      description: "Restart stateless pods (not databases)"
      resources:
        - apiGroups: [""]
          resources: ["pods"]
          verbs: ["delete"]
      namespaces: ["payment-prod"]
      constraints:
        labelSelector: "app!=database,app!=stateful"
        maxPerHour: 10
      riskTier: "low"
      autoApproved: true
    
    - job: "apply-config-patch"
      description: "Patch ConfigMaps/Secrets (non-sensitive)"
      resources:
        - apiGroups: [""]
          resources: ["configmaps", "secrets"]
          verbs: ["patch", "update"]
      namespaces: ["payment-prod"]
      constraints:
        forbiddenKeys: ["password", "token", "key", "cert"]
        maxPerDay: 5
      riskTier: "medium"
      requiresApproval: true
      approvers: ["platform-lead@company.com"]
      gate: "approval-required"
    
    - job: "drain-node"
      description: "Drain node for maintenance"
      resources:
        - apiGroups: [""]
          resources: ["nodes"]
          verbs: ["patch", "update"]
      namespaces: ["*"]
      constraints:
        excludeCriticalNodes: true
        maxPerWeek: 2
      riskTier: "high"
      requiresApproval: true
      approvers: ["oncall-platform@company.com", "manager-platform@company.com"]
      gate: "two-person-rule"
```

---

## Conflict Resolution: Cost Agent vs Reliability Agent

> "Consider a conflict between a cost agent reducing spare capacity and a reliability agent adding it back to protect latency. Each can satisfy its own objective while triggering the other repeatedly." — Forbes Tech Council 2027

```mermaid
sequenceDiagram
    participant CA as Cost Agent<br/>(sre-agent-cost-optimizer)
    participant RA as Reliability Agent<br/>(sre-agent-reliability)
    participant CRE as Conflict Resolution Engine
    participant SHV as Shared Health View
    participant DM as Dependency Map
    participant CL as Change Log
    participant K8s as Kubernetes API
    
    CA->>CRE: Request: scale down deployment (job=resize-hpa, save $)
    CRE->>SHV: Query: error_budget, latency_p99, saturation
    CRE->>DM: Query: deployment dependencies
    CRE->>CL: Query: recent changes (last 30min)
    SHV-->>CRE: error_budget=60%, latency=normal, saturation=35%
    DM-->>CRE: deployment → db-primary, redis, message-queue
    CL-->>CRE: no recent deploys
    CRE->>CRE: EVALUATE: budget healthy, no deploys, low risk
    CRE->>CA: APPROVED (low risk, budget healthy)
    CA->>K8s: Execute scale down (replicas 20→10)
    
    Note over RA: LATENCY SPIKE DETECTED (t+2min)
    
    RA->>CRE: Detect: latency_p99 ↑ 300%, error_budget burn ↑
    CRE->>SHV: Query: error_budget=35%, latency=critical
    CRE->>CRE: CONFLICT: Cost Agent action caused reliability degradation
    CRE->>CRE: RESOLUTION RULE: reliability > cost when budget < 50%
    CRE->>CA: DENY further cost actions (budget critical)
    CRE->>RA: AUTO-APPROVE scale up (pre-authorized, job=resize-hpa)
    RA->>K8s: Execute scale up (replicas 10→25)
    CRE->>Audit: Log conflict, resolution, agents, outcome
```

---

## Policy-as-Code: OPA + Kyverno + CEL (2027 Stack)

| Camada | Ferramenta | Uso 2027 |
|--------|------------|----------|
| **Admission Control** | OPA/Gatekeeper | Real-time deny/allow na API server |
| **Validating/Mutating** | Kyverno | Policy-as-code declarativo, mutação de recursos |
| **Native K8s** | CEL (K8s 1.30+) | ValidatingAdmissionPolicy — sem webhook externo |
| **Agent Permissions** | Custom CRD + OPA | Per-job, per-namespace, risk-tier |
| **Conflict Resolution** | Custom Controller | Shared state + priority rules |
| **Audit** | Cloud Audit Logs + OTel | Immutable, queryable |

```rego
# OPA Policy: agent-job-permissions.rego
package sre.agent.authorization

import future.keywords.in

default allow = false

# Allow if all conditions met
allow {
    # 1. Valid agent identity
    valid_agent_identity
    
    # 2. Job permitted for this agent
    job_permitted
    
    # 3. Namespace permitted
    namespace_permitted
    
    # 4. Risk tier authorization satisfied
    risk_tier_authorized
    
    # 5. Constraints satisfied (replica limits, label selectors, etc.)
    constraints_satisfied
}

valid_agent_identity {
    input.agent.spiffe_id in permitted_agents
}

job_permitted {
    input.request.job in permitted_jobs[input.agent.spiffe_id]
}

namespace_permitted {
    input.request.namespace in permitted_namespaces[input.agent.spiffe_id][input.request.job]
}

risk_tier_authorized {
    input.request.risk_tier == "low"
    input.request.auto_approved == true
}

risk_tier_authorized {
    input.request.risk_tier == "medium"
    input.request.approval_token != ""
    input.request.approver in approvers[input.request.job]
}

risk_tier_authorized {
    input.request.risk_tier == "high"
    input.request.approval_token != ""
    count(input.request.approvers) >= 2
    all(a in input.request.approvers { a in approvers[input.request.job] })
}

risk_tier_authorized = false {
    input.request.risk_tier == "critical"
}

# Constraints validation (example: replica limits)
constraints_satisfied {
    input.request.job == "resize-hpa"
    input.request.new_replicas >= input.constraints.minReplicas
    input.request.new_replicas <= input.constraints.maxReplicas
}

# Permitted agents (from AgentIdentity CRDs)
permitted_agents = {
    "spiffe://cluster.local/ns/sre-system/sa/sre-agent-payment-prod",
    "spiffe://cluster.local/ns/sre-system/sa/sre-agent-cost-optimizer",
    "spiffe://cluster.local/ns/sre-system/sa/sre-agent-reliability"
}

permitted_jobs["spiffe://cluster.local/ns/sre-system/sa/sre-agent-payment-prod"] = {
    "resize-hpa", "restart-pod", "apply-config-patch"
}

permitted_jobs["spiffe://cluster.local/ns/sre-system/sa/sre-agent-cost-optimizer"] = {
    "resize-hpa", "stop-environment", "resize-pvc"
}

permitted_jobs["spiffe://cluster.local/ns/sre-system/sa/sre-agent-reliability"] = {
    "resize-hpa", "restart-pod", "failover-database", "drain-node"
}
```

---

## Ferramentas 2027 para DevSecOps de Agents

| Camada | Ferramentas | Status |
|--------|-------------|--------|
| **Workload Identity** | SPIFFE/SPIRE, cert-manager, ISTIO mTLS, AWS IAM Roles for SA | Production-ready |
| **Agent Registry** | Custom CRD (Kubebuilder), Backstage Software Catalog, Port, Cortex | Emerging |
| **Policy Engine** | OPA/Gatekeeper, Kyverno, CEL (K8s 1.30+), ValidatingAdmissionPolicy | Production-ready |
| **Conflict Resolution** | Custom Controller, Keptn, Argo Events | Early adoption |
| **Audit Trail** | Cloud Audit Logs, OpenTelemetry + SigNoz/Loki (immutable), Falco | Production-ready |
| **Approval Gates** | Backstage plugins, custom admission webhooks, Argo CD notifications | Custom |

---

## Checklist de Implementação

- [ ] **SPIFFE/SPIRE** deployado (ou cloud equivalent) para agent identities
- [ ] **AgentIdentity CRD** + controller para registry
- [ ] **AgentPermissions CRD** por agent + job + namespace + risk tier
- [ ] **OPA/Gatekeeper** policies para admission control
- [ ] **Kyverno** para mutating/validating policies declarativas
- [ ] **CEL ValidatingAdmissionPolicy** (K8s 1.30+) para native validation
- [ ] **Conflict Resolution Engine** custom controller com shared state
- [ ] **Priority Rules** codificados: reliability > cost > performance
- [ ] **System-of-Record Audit Log** imutável (Cloud Audit + OTel immutable)
- [ ] **Decision Log Schema** obrigatório: what/why/confidence/alternatives/rollback
- [ ] **Approval Gates** por risk tier (auto/approval/2-person)
- [ ] **Rollback Externo Validado** pré-ação (Argo Rollouts/Flagger)

---

## Próximo Post: **Caos Programático 2027: Failure Domain Modeling + Automação no CI/CD** — Gartner: resilience engineering maduro; reproducible experiments + automated canaries.

---

## Monetização

- **OPA/Gatekeeper** — Open source (sem afiliado, mas essencial)
- **Kyverno** — Open source (sem afiliado)
- **SPIFFE/SPIRE** — Open source (sem afiliado)
- **SigNoz** — Audit trail imutável + OTel: `[seu-link-afiliado]`
- **Cilium Enterprise** — Dependency map + eBPF: `[seu-link-afiliado]`
- **Apoie o blog** → [Ko-fi](https://ko-fi.com/seuusuario) | [PicPay](https://picpay.me/seuusuario)