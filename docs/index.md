---
icon: lucide/house
---

# Cloud Bench

Cloud instance benchmarking suite comparing CPU, memory, and disk performance
across providers with cost analysis. 38 instance types across Hetzner Cloud,
AWS EC2, OVHcloud, UpCloud, Oracle Cloud (OCI), Google Cloud Platform (GCP), and
Microsoft Azure.

**[Live dashboard](https://fabianwimberger.github.io/cloud-bench/)** — latest
results, cost analysis, and per-instance history.

## Background

A €20 instance can mean very different things between providers. This runs the
same sysbench and fio suite on each, tracks cost per benchmark point, and
publishes the results to GitHub Pages. Infrastructure is provisioned and torn
down via Terraform and Ansible so runs stay reproducible.

## Features

- **Multi-provider** — Hetzner Cloud, AWS EC2, OVHcloud, UpCloud, OCI, GCP, Azure (38 instance types)
- **Standardized benchmarks** — CPU (sysbench), Memory (sysbench), Disk I/O (fio)
- **Two profiles** — `standard` for the published scores, `sustained` (360 s CPU and disk) to expose throttling and shared-core effects in the history view
- **Metric averaging** — scores based on all historical runs, not just the latest
- **Cost analysis** — performance per dollar with EUR/USD toggle
- **Interactive dashboard** — filtering, comparison, tabbed performance charts grouped by vCPU count, per-instance history charts
- **Automated pricing** — live pricing from provider APIs + ECB exchange rates
- **Cost guards** — pre-run estimation blocks expensive configurations ($5 / 15 instance limit)
- **Local benchmarking** — standalone script for users to compare their own hardware

## How it works

```mermaid
flowchart LR
    TF[Terraform<br/>provision] --> AN[Ansible<br/>sysbench, fio]
    AN --> R[Collect JSON]
    R --> TFD[Terraform<br/>destroy]
    R --> P[Process<br/>normalize, price]
    P --> D[GitHub Pages<br/>dashboard]
```

Instance types and prices come from `config/instances.yaml`; a Python step
scores the collected results for the React dashboard.

**Methodology:**

- 5 runs per test, median value used for consistency
- Scores normalized 0-100 per category
- Weights: CPU 40%, Memory 35%, Disk 25%
- Raw metrics averaged across all historical runs per instance
- Cost-efficiency calculated from monthly price and composite score
- All benchmarks run on Ubuntu 24.04 in EU (Frankfurt) regions

## Documentation

- [Setup Guide](getting-started/setup-guide.md) — credentials and first run
- [Local Benchmark](getting-started/local-benchmark.md) — run benchmarks on your own machine
- [Configuration](guide/configuration.md) — instances, regions, providers
- [Architecture](guide/architecture.md) — system design and scoring
- [Data Format](guide/data-format.md) — JSON schemas
- [Cost Analysis](guide/cost-analysis.md) — per-run costs and safety nets
- [Runbook](help/runbook.md) — troubleshooting
- [Contributing](project/contributing.md)
- [Security](project/security.md)
- [Licenses](project/licenses.md)
