---
title: "SLOs para AI Agents: Reliability Vira Métrica de Promoção de Autonomia"
date: 2027-01-28
draft: false
tags: ["SLO", "AI Agents", "Error Budget", "Autonomy Levels"]
description: "Grafana 2027: 'AI earns autonomy through explainability and validation'. Error budget para agents define quando autonomia expande ou contrai. Métricas: output quality 63%, tracing 53%, hallucination 42%. Abstention calibrada é o gate #1."
images: ["/images/agent-slo-dashboard.svg", "/images/autonomy-promotion-flow.svg"]
---

## A mudança: SLOs não são mais só para serviços — são para agents

> "Trust is a measurement, not a vibe. We don't call a service reliable because one request succeeded, and we shouldn't call an agent reliable because one run looked good. Put agents under the same discipline: define what good looks like, measure performance over time, watch for drift, and set an error budget. When the agent stays within it, autonomy can expand; when it burns through it, a human comes back into the loop." — Sean Porter, Grafana Labs 2027

**Grafana Observability Survey 2027**: 77% practitioners veem valor em ação autônoma de AI; 95% dizem que explainability e proven accuracy são requisitos de compra *iguais* (45% cada).

---

## Por Que Agents Precisam de SLOs Próprios

```mermaid
graph LR
    subgraph Old[Serviços Tradicionais]
        O1[SLI: latency, error, throughput]
        O2[SLO: p99 < 200ms, error < 0.1%]
        O3[Error Budget: 1%/month]
        O4[Burn → freeze deploy]
    end

    subgraph New[AI Agents 2027]
        N1[SLI: precision, recall, abstention, hallucination]
        N2[SLO: precision ≥95%, abstention ≤5%]
        N3[Error Budget: autonomy tokens/month]
        N4[Burn → reduce autonomy level]
    end

    style Old fill:#e3f2fd,stroke:#1565c0
    style New fill:#f3e5f5,stroke:#6a1b9a
```

---

## SLIs para AI Agents (O que Medir)

| SLI | Definição | Target 2027 | Por que importa |
|-----|-----------|-------------|-----------------|
| **Precision** | % de ações corretas / total ações executadas | ≥ 95% | Ações erradas = incidentes |
| **Recall** | % de falhas detectadas / total falhas reais | ≥ 90% | Falhas não detectadas = downtime |
| **Abstention Rate** | % de vezes que agent diz "não sei" / total decisões | ≤ 5% (calibrado) | Abstention não calibrada = falso conforto |
| **Hallucination Rate** | % de ações baseadas em info inventada / total | < 1% | Alucinação em prod = catastrófico |
| **Explainability Score** | % de decisões com reasoning completo + sources | 100% | Auditoria + confiança humana |
| **Rollback Success** | % de rollbacks externos bem-sucedidos / tentativas | ≥ 99% | Safety net obrigatório |
| **Time-to-Mitigate** | P95 tempo da detecção à remediação completa | < 5 min | MTTR agent-driven |
| **Audit Completeness** | % de ações com decision log completo | 100% | Compliance + debugging |

---

## Error Budget para Agents: Autonomia como Moeda

```mermaid
graph TD
    A[Agent Error Budget<br/>Ex: 100 autonomy tokens/month] --> B{Token Gasto?}
    B -->|Precision < 95%| C[-10 tokens<br/>Ação incorreta]
    B -->|Abstention não calibrada| D[-15 tokens<br/>Falhou em dizer "não sei"] 
    B -->|Hallucination detectada| E[-50 tokens<br/>Violação crítica]
    B -->|Rollback falhou| F[-20 tokens<br/>Safety net quebrado]
    B -->|Audit incompleto| G[-5 tokens<br/>Rastreabilidade perdida]
    
    C --> H[Budget Remaining]
    D --> H
    E --> H
    F --> H
    G --> H
    
    H -->|≥ 80 tokens| I[Autonomy Level Mantido/Expandido]
    H -->|50-79 tokens| J[Autonomy Level CONGELADO<br/>Human-in-loop para medium+]
    H -->|< 50 tokens| K[Autonomy Level REDUZIDO<br/>Apenas low-risk auto-approved]
    H -->|0 tokens| L[Autonomy REVOGADA<br/>Full human-in-loop + investigação]
    
    style I fill:#e8f5e9,stroke:#2e7d32
    style J fill:#fff3e0,stroke:#ef6c00
    style K fill:#ffebee,stroke:#c62828
    style L fill:#fce4ec,stroke:#ad1457
```

---

## Níveis de Autonomia Google SRE (Mapeados para Error Budget)

| Nível | Descrição | Error Budget Mínimo | Ações Permitidas |
|-------|-----------|---------------------|------------------|
| **L0** | Human Only | N/A | Nenhuma auto |
| **L1** | AI Suggests → Human Approves | 50 tokens | Sugestões apenas |
| **L2** | AI Executes Low-Risk | 60 tokens | Restart pod, scale HPA (limits) |
| **L3** | AI Executes Medium + Rollback | 75 tokens | Config patch, drain node (w/ rollback) |
| **L4** | Full Autonomy + Error Budget | 90 tokens | Todas low/medium + error budget governance |
| **L5** | Self-Governing | 100 tokens | Continuous learning + self-calibration |

---

## Métricas Que Grafana Mede (2027 Survey)

```mermaid
pie title "O que Practitioners Monitoram em LLM-Powered Features (Grafana 2027)"
    "Output Quality" : 63
    "Tracing" : 53
    "Hallucination Rate" : 42
    "Latency" : 38
    "Cost/Token" : 31
    "Abstention Rate" : 28
    "Explainability" : 25
```

**Insight**: Output quality (63%) e tracing (53%) lideram — *não* apenas latency/cost. Hallucination rate (42%) já é top-3.

---

## Abstention Calibrada: O Gate #1

> "The single most important capability is abstention: an agent that recognizes an unfamiliar failure and escalates rather than guessing. Confidence scores are a start, but a score is only useful if it is calibrated, meaning that the things labeled 90% are right 90% of the time." — Rootly 2027

```python
# Pseudocode: Calibrated Abstention Check
class CalibratedAbstention:
    def __init__(self):
        self.calibration_data = self.load_historical_calibration()
    
    def should_abstain(self, prediction, confidence, context):
        # 1. Check if confidence is calibrated for this failure type
        calibrated_confidence = self.calibrate(confidence, context.failure_type)
        
        # 2. Abstention threshold varies by risk tier
        thresholds = {
            "low": 0.70,      # 70% confidence for low-risk
            "medium": 0.85,   # 85% for medium
            "high": 0.95,     # 95% for high
            "critical": 0.99  # 99% for critical
        }
        
        threshold = thresholds[context.risk_tier]
        
        if calibrated_confidence < threshold:
            return AbstentionDecision(
                abstain=True,
                reason=f"Calibrated confidence {calibrated_confidence:.2f} < threshold {threshold}",
                escalation_target=context.oncall_rotation
            )
        
        return AbstentionDecision(abstain=False)
    
    def calibrate(self, raw_confidence, failure_type):
        # Use historical data: when model said 90%, was it right 90%?
        calibration_curve = self.calibration_data[failure_type]
        return calibration_curve.map(raw_confidence)
```

---

## Dashboard de SLOs para Agents (Exemplo Grafana)

```yaml
# agent-slo-dashboard.json (Grafana)
panels:
  - title: "Agent Precision (30d rolling)"
    type: "timeseries"
    targets:
      - expr: 'sum(rate(agent_actions_correct_total[30d])) / sum(rate(agent_actions_total[30d]))'
    thresholds: [0.95, 0.90, 0.80]
    
  - title: "Abstention Rate vs Calibration"
    type: "xy-scatter"
    targets:
      - expr: 'agent_abstention_rate_by_failure_type'
      - expr: 'agent_calibration_curve'
    
  - title: "Autonomy Tokens Remaining"
    type: "gauge"
    targets:
      - expr: 'agent_error_budget_tokens_remaining'
    thresholds: [80, 50, 0]
    
  - title: "Hallucination Detection Rate"
    type: "timeseries"
    targets:
      - expr: 'rate(agent_hallucinations_detected_total[1h])'
    alert: "> 0.01/hr = page"
    
  - title: "Rollback Success Rate"
    type: "stat"
    targets:
      - expr: 'sum(rate(agent_rollback_success_total[7d])) / sum(rate(agent_rollback_attempts_total[7d]))'
    threshold: 0.99
    
  - title: "Time-to-Mitigate P95"
    type: "heatmap"
    targets:
      - expr: 'histogram_quantile(0.95, rate(agent_mitigation_duration_bucket[1h]))'
```

---

## Promoção/Rebaixamento de Autonomia (Automático)

```mermaid
sequenceDiagram
    participant SLO as SLO Evaluator<br/>(Cron: every 1h)
    participant Budget as Error Budget Tracker
    participant Control as Autonomy Controller
    participant Agent as SRE Agent
    participant Human as On-call Human
    
    loop Every Hour
        SLO->>Budget: Evaluate SLIs (precision, abstention, hallucination)
        Budget->>Budget: Calculate tokens spent/remaining
        Budget->>Control: Report autonomy level change?
        alt Tokens ≥ 80 & current < L4
            Control->>Agent: PROMOTE to next level
            Control->>Human: Notify: "Agent promoted to L3"
        else Tokens < 50 & current > L1
            Control->>Agent: DEMOTE to lower level
            Control->>Human: PAGE: "Agent demoted to L1 - investigate"
        else Tokens = 0
            Control->>Agent: REVOKE autonomy (L0)
            Control->>Human: INCIDENT: "Agent autonomy revoked"
        end
    end
```

---

## Checklist de Implementação

- [ ] **Definir SLIs** para cada agent (precision, recall, abstention, hallucination, explainability, rollback, TTM)
- [ ] **Calibrar abstention** com histórico de incidentes (confidence scoring calibrado)
- [ ] **Implementar error budget** em "autonomy tokens" por agent/mês
- [ ] **Mapear níveis de autonomia** (L0-L5) para thresholds de budget
- [ ] **Dashboard Grafana/SigNoz** com painéis acima
- [ ] **Alertas**: hallucination > 0, abstention não calibrada, budget < 50%
- [ ] **Automação de promoção/rebaixamento** via controller
- [ ] **SLOs de explainability**: 100% decisões com reasoning + sources
- [ ] **Rollback validation** pré-ação (external, automated, verified)
- [ ] **Revisão mensal**: agent SLO review + calibration update

---

## Próximo Post: **Remediação Primeiro (Remediation-First): Agente Detecta e Corrige Antes do Alerta** — 80% problemas resolvidos com rollback/scale/config; memory pós-GC + deploy context = 15min warning vs 0-5min.

---

## Monetização

- **Grafana Cloud** — Agent SLOs + explainability: `[seu-link-afiliado]`
- **SigNoz** — Agent tracing + hallucination detection: `[seu-link-afiliado]`
- **Rootly** — Incident management + calibrated abstention: `[seu-link-afiliado]`
- **Apoie o blog** → [Ko-fi](https://ko-fi.com/seuusuario) | [PicPay](https://picpay.me/seuusuario)