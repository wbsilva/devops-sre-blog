---
title: "AI Agents em Produção: O Fim do Human-in-the-Loop para Reparos de Baixo Risco"
date: 2027-01-15
draft: false
tags: ["AI Agents", "Autonomous Operations", "SRE 2027", "Governança"]
description: "Gartner prevê 50% das orgs usando AI agents em IT ops até 2030. Em 2027, a aprovação humana para reparos rotineiros vira gargalo. Veja taxonomia de autonomia, guardrails obrigatórios e como implementar rollback externo."
images: ["/images/ai-agents-autonomy-levels.svg"]
---

## O problema: aprovação humana não escala

Com AI-assisted development gerando **volume de mudanças sem precedentes**, exigir aprovação humana para *todo* reparo de produção alonga MTTR e anula o benefício da automação. Segundo a **Gartner 2027**, até 2030 **50% das organizações** usarão AI agents com mínima intervenção humana em operações de TI (era ~0% em 2026).

> "Engineering organizations are likely to begin removing mandatory human approval from well-defined, low-risk production repairs." — Forbes Tech Council, 2026

---

## Taxonomia de Autonomia (Google SRE Safety Trifecta)

```mermaid
graph TD
    A[Level 0: Human Only] --> B[Level 1: AI Suggests<br/>Human Approves]
    B --> C[Level 2: AI Executes<br/>Low-Risk Only]
    C --> D[Level 3: AI Executes<br/>Medium-Risk + Rollback]
    D --> E[Level 4: AI Operates<br/>Full Autonomy + Error Budget]
    E --> F[Level 5: Self-Governing<br/>Continuous Learning]

    style A fill:#ffebee,stroke:#c62828
    style B fill:#fff3e0,stroke:#ef6c00
    style C fill:#e8f5e9,stroke:#2e7d32
    style D fill:#e3f2fd,stroke:#1565c0
    style E fill:#f3e5f5,stroke:#6a1b9a
    style F fill:#eceff1,stroke:#455a64
```

**Quatro coisas precisam ser verdade antes de desligar o human-in-the-loop** (Rootly, 2026):

1. **Senso calibrado de "não saber"** — agent abstém-se em falhas novas (confidence score calibrado: 90% = acerta 90% das vezes)
2. **Raio de impacto como controle de primeira classe** — restart pod stateless ≠ failover DB; permissões por ação/ambiente/janela
3. **Garantia de rollback externa** — undo path *não* depende do agent que errou
4. **Auditoria pós-fato** — registro do que o agent viu, considerou, rejeitou e por que agiu

---

## Guardrails Obrigatórios para 2027

| Camada | Implementação | Ferramentas 2027 |
|--------|---------------|------------------|
| **Identidade** | Agent tem identity própria (não emprestada do dev), named owner, lifecycle | SPIFFE/SPIRE, OIDC, AWS IAM Roles for Service Accounts |
| **Escopo** | Permissões por *job* (resize, patch, stop env), não blanket access | OPA/Gatekeeper, Kyverno, CEL policies |
| **Auditoria** | System-of-record logging imutável | Cloud Audit Logs, OpenTelemetry + SigNoz, Falco |
| **Rollback** | Externo, automático, verificado *antes* da ação | Argo Rollouts, Flagger, custom controllers |
| **Aprovação** | Gates por risk tier (auto/low/medium/high/critical) | Backstage plugins, custom admission controllers |

```yaml
# Exemplo: AgentIdentity + Policy (OPA/Rego)
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: sre-agent-low-risk
spec:
  selector:
    matchLabels:
      app: sre-agent
  rules:
  - to:
    - operation:
        methods: ["PATCH"]
        paths: ["/api/v1/namespaces/*/pods/*/scale"]
    when:
    - key: request.auth.claims[agent_job]
      values: ["resize-stateless"]
```

---

## Conflito de Objetivos: Cost Agent vs Reliability Agent

> "Consider a conflict between a cost agent reducing spare capacity and a reliability agent adding it back to protect latency. Each can satisfy its own objective while triggering the other repeatedly." — Forbes Tech Council

**Solução 2027:** *Shared Service Health View* + *Dependency Map* + *Conflict Resolution Rules*

```mermaid
sequenceDiagram
    participant CA as Cost Agent
    participant RA as Reliability Agent
    participant SM as Service Mesh / Control Plane
    CA->>SM: Request: scale down deployment (save $)
    RA->>SM: Detect: latency p99 ↑, error budget burn ↑
    SM->>SM: Conflict Resolution Engine evaluates
    alt Error Budget > 50%
        SM->>CA: Approve scale down
    else Error Budget < 50%
        SM->>CA: Deny + Alert Reliability Agent
        SM->>RA: Auto-scale up (pre-authorized)
    end
```

---

## Checklist de Implementação (Copy-Paste)

- [ ] **Inventário de ações** — Liste todo reparo rotineiro (restart pod, resize HPA, apply patch, rotate cert, drain node)
- [ ] **Classificação de risco** — Low/Medium/High/Critical por blast radius + reversibilidade
- [ ] **Agent Identity** — Crie ServiceAccount + SPIFFE ID + OIDC token para cada agent
- [ ] **Policy-as-Code** — OPA/Kyverno rules por agent+job+environment
- [ ] **Rollback Externo** — Argo Rollouts/Flagger configurado *fora* do agent
- [ ] **Audit Trail** — OpenTelemetry traces + logs imutáveis (SigNoz/Loki/Grafana)
- [ ] **Error Budget para Agents** — SLO: precision ≥ 95%, abstention rate ≤ 5%, rollback success ≥ 99%
- [ ] **Runbook de Exceção** — O que fazer quando agent abstém ou rollback falha

---

## Ferramentas 2027 (Landscape Atualizado)

| Categoria | Ferramentas | Nota |
|-----------|-------------|------|
| **Agent Framework** | Komodor, Rootly, Cleric, Hawkeye, custom (LangGraph + Kubernetes client) | Komodor tem "AI SRE" em produção |
| **Policy/Guardrails** | OPA/Gatekeeper, Kyverno, CEL, ValidatingAdmissionPolicy (K8s 1.30+) | Native K8s preferred |
| **Observabilidade p/ Agents** | Grafana Cloud (Agent), SigNoz, Honeycomb, Datadog Watchdog | "Zero pane of glass" |
| **Rollback/Progressive Delivery** | Argo Rollouts, Flagger, Flux Image Automation | GitOps-native |
| **Agent Identity** | SPIFFE/SPIRE, cert-manager, ISTIO mTLS | Zero-trust baseline |

---

## Próximos Passos para Seu Time

1. **Piloto**: Escolha *um* reparo low-risk (ex.: restart pod crashloopbackoff em staging)
2. **Métricas baseline**: MTTR atual, % aprovações automáticas, falsos positivos
3. **Implemente guardrails** (identidade + policy + rollback + audit)
4. **Meça**: Agent SLOs (precision, recall, abstention, rollback success)
5. **Expanda** gradualmente por risk tier

---

## Monetização (Affiliate Links)

- **Komodor** — AI SRE platform: `[seu-link-afiliado]`
- **Grafana Cloud** — Observabilidade para agents: `[seu-link-afiliado]`
- **Argo Rollouts** — Progressive delivery open source (sem afiliado, mas citado)
- **Apoie o blog** → [Ko-fi](https://ko-fi.com/seuusuario) | [PicPay](https://picpay.me/seuusuario)

---

*Próximo post: **SRE Autônomo Nativo em Kubernetes: Por Que Agents Genéricos Falham** — dependency maps, straggler detection e o caso dos 6/6 acertos no lab.*