---
title: "OpenTelemetry + eBPF: Instrumentação Zero-Touch Vira Commodity"
date: 2027-02-07
draft: false
tags: ["OpenTelemetry", "eBPF", "Observabilidade", "Auto-Instrumentation"]
description: "OTel venceu padronização 2026; eBPF baixa barreira (auto-instrumentação kernel-level). OTel SDK once → collector → backend swap (Prometheus/Datadog/Grafana/SigNoz). Sampling adaptativo + metric rollups controlam custo."
images: ["/images/otel-ebpf-architecture.svg", "/images/zero-touch-instrumentation.svg"]
---

## A guerra acabou: OTel venceu, eBPF democratizou

> "OpenTelemetry (OTel) won the battle for observability standardization in 2026. Vendor-specific agents become a fallback, not a starting point. The winning stack: instrument once with the OTel SDK, send data to a collector — and switch the backend (Prometheus, Datadog, Grafana, SigNoz) arbitrarily without touching application code." — Dev.to 2027

**2026**: Padronização consolidada. **2027**: Commodity + auto-instrumentação via eBPF.

---

## Por Que OTel + eBPF = Zero-Touch

```mermaid
graph LR
    subgraph Before[2025: Vendor Lock-in + Manual Instrumentation]
        B1[App code + Datadog SDK]
        B2[App code + New Relic SDK]
        B3[App code + Dynatrace SDK]
        B4[Kernel: blind (no visibility)]
        B5[Switch backend = rewrite code]
    end

    subgraph Now[2027: OTel + eBPF = Zero-Touch]
        N1[App code + OTel SDK (once)]
        N2[OTel Collector (vendor-agnostic)]
        N3[Backend: Prometheus/Datadog/Grafana/SigNoz]
        N4[eBPF: kernel-level auto-instrumentation]
        N5[Switch backend = config change only]
    end

    style Before fill:#ffebee,stroke:#c62828
    style Now fill:#e8f5e9,stroke:#2e7d32
```

---

## Arquitetura Vencedora 2027

```mermaid
graph TB
    subgraph App[Application Layer]
        A1[Your Code]
        A2[OTel SDK (Java/Go/Python/Node/.NET)]
        A3[Auto-instrumentation agents (OTel Java Agent, etc.)]
    end

    subgraph Kernel[Kernel Layer (eBPF)]
        K1[Network: TCP/TLS/HTTP/gRPC/DNS]
        K2[File System: open/read/write/latency]
        K3[Process: exec/fork/exit/cpu/mem]
        K4[Kubernetes: pod/container lifecycle]
        K5[Zero code changes — eBPF programs attach to kprobes/uprobes/tracepoints]
    end

    subgraph Collector[OTel Collector (Vendor-Agnostic)]
        C1[Receivers: OTLP, Prometheus, Jaeger, Zipkin, eBPF]
        C2[Processors: batch, memory_limiter, transform, filter, tail_sampling]
        C3[Exporters: Prometheus, OTLP, Datadog, Grafana, Loki, Tempo, SigNoz]
    end

    subgraph Backends[Observability Backends (Swap Anytime)]
        B1[Metrics: Prometheus, VictoriaMetrics, Thanos, Datadog, Grafana Cloud]
        B2[Logs: Loki, Elasticsearch, Datadog, Grafana Loki, SigNoz]
        B3[Traces: Tempo, Jaeger, Zipkin, Datadog, Grafana Tempo, SigNoz]
        B4[Profiles: Pyroscope, Grafana Pyroscope, Datadog Continuous Profiler]
    end

    App --> Collector
    Kernel --> Collector
    Collector --> Backends
    
    style App fill:#e3f2fd,stroke:#1565c0
    style Kernel fill:#f3e5f5,stroke:#6a1b9a
    style Collector fill:#fff8e1,stroke:#f57f17
    style Backends fill:#e8f5e9,stroke:#2e7d32
```

---

## eBPF: O Que Vem "De Graça" (Sem Código)

| Camada | O Que eBPF Captura | Overhead |
|--------|-------------------|----------|
| **Network** | TCP connect/accept/close, TLS handshake, HTTP/gRPC requests, DNS queries, retransmits, latency p50/p99 | < 1% CPU |
| **File System** | open/read/write/fsync latency, error codes, throughput | < 1% CPU |
| **Process** | exec/fork/exit, CPU time, memory RSS, thread count | < 0.5% CPU |
| **Kubernetes** | Pod create/delete, container start/stop, OOM kills, CPU throttling | Native (kernel) |
| **Security** | Capability usage, seccomp violations, file access anomalies | Falco/Tracee |

**Ferramentas 2027**: Cilium/Hubble (network + K8s), Tetragon (security + process), Pixie (auto-instrumentation), Odigos (eBPF → OTel), Grafana Beyla (Go/Node auto-instrumentation).

---

## OTel Collector: O Cérebro da Pipeline

```yaml
# otel-collector-config.yaml (2027 best practices)
receivers:
  otlp:
    protocols:
      grpc:
      http:
  prometheus:
    config:
      scrape_configs:
        - job_name: 'kubernetes-pods'
          kubernetes_sd_configs:
            - role: pod
  # eBPF receivers (Cilium/Tetragon/Beyla)
  cilium:
    endpoint: "unix:///var/run/cilium/hubble.sock"
  tetragon:
    endpoint: "unix:///var/run/tetragon/tetragon.sock"

processors:
  # Cost control (critical 2027)
  memory_limiter:
    check_interval: 1s
    limit_mib: 2048
    spike_limit_mib: 512
  
  batch:
    timeout: 10s
    send_batch_max_size: 1024
  
  # Adaptive sampling (tail-based)
  tail_sampling:
    decision_wait: 30s
    num_traces: 50000
    expected_new_traces_per_sec: 10000
    policy:
      - name: "error-traces"
        type: "string_attribute"
        string_attribute:
          key: "span.status"
          values: ["ERROR"]
      - name: "high-latency"
        type: "numeric_attribute"
        numeric_attribute:
          key: "duration_ms"
          condition: ">"
          value: 5000
      - name: "probabilistic"
        type: "probabilistic"
        probabilistic:
          sampling_percentage: 10
  
  # Metric rollups (reduce cardinality)
  metricstransform:
    transforms:
      - include: "http.server.duration"
        action: "update"
        operations:
          - action: "add_label"
            label: "service"
            value: "from_resource"
  
  # Filter noise
  filter:
    metrics:
      exclude:
        match_type: "regexp"
        metric_names: ["go_.*", "process_.*", "jvm_.*"]  # unless needed

exporters:
  # Primary: Prometheus (metrics) + Tempo (traces) + Loki (logs)
  prometheus:
    endpoint: "0.0.0.0:8889"
    namespace: "otel"
  otlp/tempo:
    endpoint: "tempo:4317"
    tls:
      insecure: true
  otlp/loki:
    endpoint: "loki:3100"
    tls:
      insecure: true
  
  # Secondary: Datadog (if needed) — just add exporter
  # datadog:
  #   api:
  #     key: "${DD_API_KEY}"
  #   site: "datadoghq.com"

service:
  pipelines:
    traces:
      receivers: [otlp, cilium, tetragon]
      processors: [memory_limiter, batch, tail_sampling]
      exporters: [otlp/tempo, otlp/loki]
    metrics:
      receivers: [otlp, prometheus, cilium]
      processors: [memory_limiter, batch, metricstransform, filter]
      exporters: [prometheus]
    logs:
      receivers: [otlp, cilium, tetragon]
      processors: [memory_limiter, batch]
      exporters: [otlp/loki]
```

---

## Custo: Sampling Adaptativo + Metric Rollups

```mermaid
graph LR
    subgraph Problem[Sem Controle (2025)]
        P1[100% traces ingested]
        P2[High cardinality metrics]
        P3[Bill: $$$$$/month]
        P4[Vendor lock-in]
    end

    subgraph Solution[2027: OTel Collector Control]
        S1[Tail sampling: errors 100%, latency>5s 100%, rest 10%]
        S2[Metric rollups: drop go_*/process_*/jvm_* unless needed]
        S3[Cardinality reduction: label normalization]
        S4[Bill: $ (95% menos com in-place query)]
        S5[Backend swap: config change only]
    end

    style Problem fill:#ffebee,stroke:#c62828
    style Solution fill:#e8f5e9,stroke:#2e7d32
```

**Lab 2027 (Grafana)**: 500 GB/dia → **In-place query ≈ 95% mais barato** que plataforma hospedada.

---

## Checklist de Implementação (Copy-Paste)

- [ ] **OTel SDK** em todas as linguagens (Java/Go/Python/Node/.NET/Rust)
- [ ] **Auto-instrumentation agents** (OTel Java Agent, Go `otelgin`, Python `opentelemetry-instrument`)
- [ ] **eBPF daemonsets** — Cilium/Hubble (network/K8s) + Tetragon (security) + Beyla (Go/Node auto-inst)
- [ ] **OTel Collector** centralizado (DaemonSet + Deployment) com config acima
- [ ] **Tail sampling** — errors 100%, high latency 100%, probabilistic 10%
- [ ] **Metric rollups** — drop go_*/process_*/jvm_* default; normalize labels
- [ ] **Cardinality control** — `metricstransform` + `filter` processors
- [ ] **Backend primary** — Prometheus (metrics) + Tempo (traces) + Loki (logs)
- [ ] **Backend secondary** — Datadog/Grafana Cloud/SigNoz via exporter config only
- [ ] **Swap test** — Mude backend em staging sem tocar código da aplicação
- [ ] **Cost dashboard** — Ingested bytes/day, sampling rates, cardinality, estimated bill
- [ ] **SLOs de observabilidade** — Cost/GB < target, sampling efficiency > 90%, cardinality < threshold

---

## Próximo Post: **DevSecOps para Agents: Policy-as-Code + Zero-Trust para Identidades Sintéticas** — Primeiro breach causado por agent vai catapultar tema. Credentials + spending limits não resolvem conflitos de objetivos.

---

## Monetização

- **Cilium Enterprise** — eBPF network/K8s visibility: `[seu-link-afiliado]`
- **Grafana Cloud** — OTel backend + tail sampling: `[seu-link-afiliado]`
- **SigNoz** — Open source OTel-native APM: `[seu-link-afiliado]`
- **Honeycomb** — High-cardinality observability: `[seu-link-afiliado]`
- **Apoie o blog** → [Ko-fi](https://ko-fi.com/seuusuario) | [PicPay](https://picpay.me/seuusuario)