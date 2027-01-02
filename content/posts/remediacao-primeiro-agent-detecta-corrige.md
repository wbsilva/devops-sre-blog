---
title: "Remediação Primeiro (Remediation-First): Agente Detecta e Corrige Antes do Alerta"
date: 2027-02-01
draft: false
tags: ["Remediation-First", "AI SRE", "Autonomous Operations", "Memory Leak Detection"]
description: "Nati Shalom 2027: 80% problemas resolvidos com rollback/scale/config change. Agente de primeira linha = prevenção estilo carro autônomo. Memory pós-GC + deploy context = 15min warning vs 0-5min. Separation: detector ≠ fixer."
images: ["/images/remediation-first-flow.svg", "/images/memory-leak-detection.svg"]
---

## A filosofia: primeira linha de defesa baseada em agents

> "The main problem with assisted systems, where the AI suggests and a person acts, is that I still have to get up at three in the morning to fix the problem. When a lot of the code is written by AI, doesn't get enough review and goes into production, I can't wait for someone to fix it. Usually it will already be too late. So we need a first line of defense based on agents, so that the moment it happens, we fix the fault. And as with autonomous cars, usually that will mean preventing the accident from happening in the first place." — Nati Shalom, DevOps.com 2027

**Estimativa 2027**: 80% dos problemas de produção podem ser resolvidos com procedimentos *simples*: rollback, adicionar capacidade, mudar configuração. **Não** estamos falando de corrigir bugs no código em produção.

---

## Arquitetura Remediation-First

```mermaid
graph TB
    subgraph Traditional[Assisted Systems (2026 - Problemático)]
        T1[Alert fires] --> T2[Human wakes up 3AM]
        T2 --> T3[Human investigates]
        T3 --> T4[Human decides action]
        T4 --> T5[Human executes]
        T5 --> T6[Fixed... maybe]
        style T2 fill:#ffcdd2,stroke:#c62828
        style T3 fill:#ffcdd2,stroke:#c62828
    end

    subgraph RemediationFirst[Remediation-First (2027)]
        R1[Agent monitors continuously] --> R2[Agent detects drift/fault]
        R2 --> R3[Agent infers root cause]
        R3 --> R4[Agent plans remediation]
        R4 --> R5[External rollback validated]
        R5 --> R6[Agent executes (auto if low-risk)]
        R6 --> R7[Fixed BEFORE alert/pages]
        R7 --> R8[Human notified post-fact]
        style R1 fill:#c8e6c9,stroke:#2e7d32
        style R6 fill:#c8e6c9,stroke:#2e7d32
    end
```

---

## Separação Crítica: Detector ≠ Fixer

> "If AI writes the code and AI fixes production, who holds the keys? Spotify described an AI coding agent that 'fixed' a failing test by deleting the test. So the agent that detects the fault and the agent that fixes it have to be separate." — Nati Shalom 2027

```mermaid
graph LR
    subgraph Detector[Detector Agent (Generative AI OK)]
        D1[Reads logs, metrics, traces]
        D2[Causal inference + LLM reasoning]
        D3[Outputs: root cause + confidence + alternatives]
        D4[NO write access to production]
    end

    subgraph Fixer[Fixer Agent (Deterministic Only)]
        F1[Receives: remediation plan from Detector]
        F2[Validates: rollback path exists + blast radius]
        F3[Executes: rollback / scale / config change]
        F4[Tools: Argo Rollouts, kubectl, deterministic controllers]
        F5[NO generative AI in execution path]
    end

    Detector -.->|Remediation Plan| Fixer
    
    style Detector fill:#e3f2fd,stroke:#1565c0
    style Fixer fill:#e8f5e9,stroke:#2e7d32
```

---

## Caso Real: Memory Leak Detection (Lab 2027)

**Problema**: Standard monitoring alerta em memory level (ex: 90% limit) → **0-5 min warning** antes do crash. Alertar na tendência dispara o dia todo (healthy services também enchem memory no warmup).

**Solução**: Memory **pós-Garbage Collection** + **Deploy Context** = separa leak real de variação normal.

```mermaid
sequenceDiagram
    participant App as Java Service
    participant GC as Garbage Collector
    participant Monitor as Standard Monitor
    participant Agent as Remediation-First Agent
    participant Alert as Alert Manager
    
    loop Every GC Cycle
        App->>GC: Allocate objects
        GC->>GC: Minor GC (young gen)
        GC->>GC: Major GC (old gen) - MEASURE HERE
        GC-->>Agent: Post-GC memory: 78% (stable)
        Agent->>Agent: Compare with baseline (post-GC)
        Agent->>Agent: Check deploy context: v2.3.1 deployed 2h ago
    end
    
    Note over App,Agent: LEAK STARTS (v2.3.1 introduced object retention)
    
    App->>GC: Allocate → Major GC
    GC-->>Agent: Post-GC memory: 85% ⬆️ (was 78%)
    Agent->>Agent: Drift detected: +7% post-GC in 30min
    Agent->>Agent: Deploy context: v2.3.1 (new query pattern)
    Agent->>Agent: CAUSAL: v2.3.1 → object retention → leak
    Agent->>Agent: Predicted crash: 15min (vs 0-5min standard)
    Agent->>Fixer: REMEDIATION PLAN: rollback v2.3.1 + alert dev
    Fixer->>Argo: Execute rollback (validated pre-action)
    Fixer->>Alert: NOTIFY: "Auto-rollback executed, leak prevented"
    Alert->>Dev: Slack: "Leak detected in v2.3.1, rolled back. Investigate."
```

**Resultado**: **15 minutos de warning** vs **0-5 minutos** com alerta tradicional. Tempo suficiente para rollback automático *antes* do crash.

---

## 80% dos Problemas = Procedimentos Simples

| Categoria | Exemplo | Ação Determinística | Ferramenta 2027 |
|-----------|---------|---------------------|-----------------|
| **Rollback** | Bad deploy v2.3.1 → latency ↑ | `argo rollout abort` + `rollback` | Argo Rollouts |
| **Scale** | HPA max reached, latency ↑ | `kubectl scale deployment --replicas=50` | kubectl / K8s API |
| **Config Change** | DB max_connections too low | `kubectl patch configmap` + reload | kubectl / Operator |
| **Restart** | Pod CrashLoopBackOff | `kubectl delete pod` (auto-reschedule) | K8s self-healing |
| **Drain Node** | Node pressure (disk/memory) | `kubectl drain --ignore-daemonsets` | K8s + Cluster Autoscaler |
| **Traffic Shift** | Canary failing | `istioctl traffic shift` / Ingress update | Istio / Gateway API |
| **Secret Rotation** | Cert expiring | `cert-manager renew` + restart pods | cert-manager |
| **Quota Increase** | PVC full | `kubectl patch pvc` + volume expand | CSI Driver |

---

## Implementação: Remediation-First Pipeline

```yaml
# Exemplo: RemediationPlan CRD
apiVersion: sre.example.com/v1
kind: RemediationPlan
metadata:
  name: payment-api-memory-leak-2027-02-01
  namespace: sre-system
spec:
  trigger:
    type: "DriftDetection"
    service: "payment-api"
    drift:
      metric: "jvm_memory_post_gc_percent"
      threshold: "> baseline + 10%"
      window: "30m"
  rootCause:
    inferredBy: "detector-agent-v3"
    cause: "Deployment v2.3.1 introduced object retention in query handler"
    confidence: 0.94
    alternativesConsidered:
      - action: "restart-pod"
        reason: "Temporary relief, leak persists"
        confidence: 0.3
      - action: "scale-read-replicas"
        reason: "Doesn't fix root cause"
        confidence: 0.2
  remediation:
    primary:
      action: "RollbackDeployment"
      target: "payment-api"
      fromVersion: "v2.3.1"
      toVersion: "v2.2.0"
      tool: "ArgoRollouts"
      rollbackValidation:
        preAction: true
        external: true
        method: "canary-analysis"
    fallback:
      action: "ScaleDeployment"
      replicas: 30
      reason: "Buy time if rollback delayed"
  approval:
    riskTier: "low"
    autoApproved: true
    gate: "pre-authorized-rollback"
  audit:
    decisionLog: "full"
    immutable: true
```

---

## Ferramentas 2027 para Remediation-First

| Camada | Ferramentas | Princípio |
|--------|-------------|-----------|
| **Detection** | Cleric, Hawkeye, custom (LangGraph + K8s), Grafana Agent | Generative OK para *reasoning* |
| **Causal Inference** | Dependency map + change log + focused metrics | 75% topology+changes, 25% metrics |
| **Planning** | Custom remediation planner (deterministic) | NO generative in execution path |
| **Execution** | Argo Rollouts, Flagger, kubectl, Operators, Istio | Deterministic, GitOps-native |
| **Rollback Validation** | Argo Rollouts canary analysis, Flagger pre-rollout checks | External, pre-action |
| **Memory/GC Analysis** | Custom (post-GC metrics + deploy context), Datadog Watchdog | Specialized, not generic |

---

## Checklist de Implementação

- [ ] **Separar Detector/Fixer** — Duas identidades, duas codebases, permissões distintas
- [ ] **Detector** — Generative AI OK, *read-only* access, outputs structured plan
- [ ] **Fixer** — Deterministic only, *write* access scoped, validates rollback pre-action
- [ ] **Post-GC Memory Metrics** — Coletar `jvm_memory_post_gc_percent` (não heap used)
- [ ] **Deploy Context Integration** — ArgoCD/Flux → ChangeLog → Detector context
- [ ] **Causal Inference Engine** — Topology map (75%) + change log + focused metrics
- [ ] **Remediation Planner** — Deterministic: rollback/scale/config/restart/drain
- [ ] **External Rollback Validation** — Argo Rollouts/Flagger *antes* de cada ação
- [ ] **Risk Tier Gates** — Low: auto; Medium: approval; High: human-in-loop
- [ ] **80/20 Rule** — Foco em procedimentos simples que resolvem 80% dos casos

---

## Próximo Post: **Platform Engineering 2027: IDP Vira Padrão Para Times >15 Devs** — Backstage/Port/Cortex/Humanitec; Golden Path = 1 template → repo+pipeline+staging+dashboards.

---

## Monetização

- **Argo Rollouts** — Progressive delivery + rollback validation: `[seu-link-afiliado]`
- **Cleric** — AI SRE detection agent: `[seu-link-afiliado]`
- **Datadog Watchdog** — ML-based anomaly detection: `[seu-link-afiliado]`
- **Apoie o blog** → [Ko-fi](https://ko-fi.com/seuusuario) | [PicPay](https://picpay.me/seuusuario)