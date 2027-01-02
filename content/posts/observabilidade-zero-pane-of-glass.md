---
title: "Observabilidade 'Zero Pane of Glass': Agents Não Usam Dashboards"
date: 2027-01-22
draft: false
tags: ["Observabilidade", "AI Agents", "Zero Pane of Glass", "Drift Detection"]
description: "Grafana Labs 2027: agents fazem queries focadas em tempo real, não pulam entre dashboards. Custo 95% menor com in-place query. Drift detection: healthy snapshot vs now. Topology map vivo + change log = 75% do peso do root-cause."
images: ["/images/zero-pane-of-glass.svg", "/images/drift-detection-flow.svg"]
---

## A mudança de paradigma: observabilidade *para* agents, não *para* humanos

> "In 2027 we'll see the trend reverse. The autonomous system becomes the main thing, and observability becomes a feature inside it." — Nati Shalom, DevOps.com 2027

**Grafana Labs 2027**: "Agents read data differently than people — focused, real-time queries around a specific fault, not dashboard hopping. I call it *zero pane of glass*."

---

## Como Humans vs Agents Consomem Observabilidade

```mermaid
graph LR
    subgraph Human[Human SRE - Dashboard Hopping]
        H1[Open Dashboard 1: Overview]
        H2[Click → Dashboard 2: Service Latency]
        H3[Click → Dashboard 3: Error Rate]
        H4[Click → Dashboard 4: Logs]
        H5[Click → Dashboard 5: Traces]
        H6[Correlate mentally...]
        H7[Time: 15-30 min]
    end

    subgraph Agent[AI Agent - Zero Pane of Glass]
        A1[Query: topology.map + change.log]
        A2[Query: drift.detection(healthy, now)]
        A3[Query: focused.metrics(fault.window)]
        A4[Correlate causally...]
        A5[Time: <30 seconds]
    end

    style Human fill:#fff3e0,stroke:#ef6c00
    style Agent fill:#e8f5e9,stroke:#2e7d32
```

---

## Drift Detection: A Pergunta Que Importa

> "The main question SREs, and now agents, have to answer is: **what changed?** In our words, that's the drift: what the system looked like when it was healthy, compared with its state now." — Nati Shalom

```mermaid
sequenceDiagram
    participant Agent as Deep SRE Agent
    participant Topology as Live Topology Map
    participant Changes as Change Log (GitOps)
    participant Metrics as Metrics/Logs (In-Place)
    participant Alert as Alert Manager

    Alert->>Agent: Alert: latency p99 > 500ms (service: payment-api)
    Agent->>Topology: GET topology(service=payment-api, depth=3)
    Topology-->>Agent: payment-api → db-primary → redis-cache → message-queue
    Agent->>Changes: GET changes(since=healthy-baseline, services=[payment-api, db, redis, mq])
    Changes-->>Agent: 3 changes: 1) db config max_connections 100→200 2) redis maxmemory-policy changed 3) new deployment payment-api v2.3.1
    Agent->>Metrics: QUERY focused(latency, errors, saturation, window=last-15m, services=changed)
    Metrics-->>Agent: latency spike correlates with db config change (t-12min)
    Agent->>Agent: CAUSAL INFERENCE: db max_connections ↑ → connection pool exhaustion → latency ↑
    Agent->>Agent: REMEDIATION PLAN: revert db config + scale db read replicas
    Agent->>Alert: RESOLVED (auto-remediated)
```

---

## Arquitetura: In-Place Query vs Centralizado

```mermaid
graph TB
    subgraph Old[Arquitetura Tradicional (Centralizada)]
        O1[Apps/Infra] --> O2[Agents/Collectors]
        O2 --> O3[Central Pipeline<br/>(Kafka/Fluentd/OTel Collector)]
        O3 --> O4[Central Storage<br/>(Datadog/Grafana Cloud/Splunk)]
        O4 --> O5[Dashboards + Alerts]
        O5 --> O6[Human Analysis]
        O6 -.->|Cost: $/GB ingested| O7[Bill: $$$$$]
    end

    subgraph New[Zero Pane of Glass (Distribuída)]
        N1[Apps/Infra] --> N2[OTel SDK + eBPF]
        N2 --> N3[Local Query Engine<br/>(In-Place: Loki/Parquet/ClickHouse)]
        N3 --> N4[Agent Query API<br/>(Focused, Real-time)]
        N4 --> N5[AI Agent Reasoning]
        N5 --> N6[Auto-Remediation]
        N6 -.->|Cost: 95% menos| N7[Bill: $]
    end

    style Old fill:#ffebee,stroke:#c62828
    style New fill:#e8f5e9,stroke:#2e7d32
```

**Custo Real (Lab 2027)**: 500 GB/dia → **In-place query ≈ 95% mais barato** que plataforma hospedada.

---

## O Que Agents Realmente Precisam (Não São Dashboards)

| Necessidade Humana | Necessidade do Agent | Implementação 2027 |
|-------------------|---------------------|-------------------|
| Visão geral (overview) | **Topology Map Vivo** | Cilium/Hubble (eBPF) + K8s API watch |
| Correlação mental | **Drift Detection** | Healthy baseline snapshot vs now (vector DB) |
| Drill-down manual | **Focused Queries** | In-place query: Loki/ClickHouse/Parquet + OTel |
| Alertas baseados em threshold | **Causal Inference** | Change log + topology + metrics = root cause |
| Dashboards por persona | **Zero Pane of Glass** | Agent API: `GET /drift?service=X&window=15m` |

---

## Implementação: Componentes do Zero Pane of Glass

```yaml
# Exemplo: AgentObservabilityConfig (CRD)
apiVersion: observability.sre.example.com/v1
kind: AgentObservabilityConfig
metadata:
  name: payment-api-agent-obs
  namespace: sre-system
spec:
  service: payment-api
  topologyDepth: 3
  healthyBaseline:
    window: "24h"
    percentile: "p50"
    excludeDeployWindows: true
  driftDetection:
    enabled: true
    sensitivity: "high"
    metrics: [latency_p99, error_rate, saturation, throughput]
    topologyWeight: 0.75    # 75% peso
    metricsWeight: 0.25     # 25% peso
  queryEngine:
    type: "in-place"
    backend: "clickhouse"   # ou loki, parquet files
    retention: "30d"
    sampling:
      adaptive: true
      targetTracesPerSecond: 1000
  agentAPI:
    endpoint: "http://sre-agent:8080/observe"
    auth: "spiffe://cluster.local/ns/sre-system/sa/sre-agent"
```

---

## Ferramentas 2027 para Zero Pane of Glass

| Camada | Ferramentas | Diferencial 2027 |
|--------|-------------|------------------|
| **Topology (eBPF)** | Cilium/Hubble, Kentik Kube, Calico Enterprise, custom K8s watchers | Zero-instrumentation, real-time |
| **Change Log** | Argo CD Notifications, Flux Image Automation, Keptn, GitOps webhook | Git = source of truth |
| **Drift Detection** | Custom (vector DB + topology), Grafana Drift (beta), Cleric | Healthy baseline vs now |
| **In-Place Query** | ClickHouse, Loki (local), Apache Parquet + DataFusion, Trino | No central ingestion cost |
| **Agent Reasoning** | LangGraph + K8s client, Cleric, Hawkeye, custom | Small model + graph = cheap |
| **Cost Control** | Adaptive sampling, metric rollups, trace tail-sampling | 95% cost reduction |

---

## Métricas de Sucesso para Observabilidade 2027

| Métrica | Target 2027 | Por que importa |
|---------|-------------|-----------------|
| **Time-to-Drift-Detection** | < 30s | Agent speed |
| **Query Cost per Investigation** | < $0.01 | 95% cost reduction |
| **Topology Map Freshness** | < 5s | Real-time accuracy |
| **Change Log Coverage** | 100% GitOps changes | No blind spots |
| **False Positive Rate (Agent)** | < 2% | Trust in autonomy |
| **Human Dashboard Count** | → 0 (para incidents) | Zero pane of glass |

---

## Checklist de Migração

- [ ] **Inventário de dashboards** — Quantos? Quem usa? Para quê?
- [ ] **Topology Map** — Implemente Cilium/Hubble ou equivalente eBPF
- [ ] **Change Log Unificado** — ArgoCD/Flux → webhook → ChangeLog DB
- [ ] **Healthy Baseline** — Snapshot automático (p50, 24h, exclui deploy windows)
- [ ] **Drift Detection Engine** — Vector DB (pgvector, Pinecone, Weaviate) + topology graph
- [ ] **In-Place Query Backend** — ClickHouse local / Loki / Parquet files
- [ ] **Agent API** — `GET /drift?service=X&window=15m` retorna root cause + confidence
- [ ] **Sampling Adaptativo** — Head/tail sampling + metric rollups
- [ ] **SLOs de Observabilidade** — Cost/investigation, time-to-detection, false positive rate
- [ ] **Desligue dashboards de incident** — Migrate runbooks para agent API

---

## Próximo Post: **Governança de AI Agents: Identidade Própria, Não Emprestada do Criador** — SPIFFE, OPA, audit trails e por que o primeiro breach causado por agent vai mudar tudo.

---

## Monetização

- **Cilium Enterprise** — eBPF topology + Hubble: `[seu-link-afiliado]`
- **ClickHouse Cloud** — In-place query engine: `[seu-link-afiliado]`
- **Grafana Cloud** — Drift detection (beta) + Agent API: `[seu-link-afiliado]`
- **Apoie o blog** → [Ko-fi](https://ko-fi.com/seuusuario) | [PicPay](https://picpay.me/seuusuario)