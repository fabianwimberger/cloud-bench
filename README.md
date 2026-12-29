# Cloud Bench

[![CI](https://github.com/fabianwimberger/cloud-bench/actions/workflows/validate.yml/badge.svg)](https://github.com/fabianwimberger/cloud-bench/actions)
[![codecov](https://codecov.io/gh/fabianwimberger/cloud-bench/branch/main/graph/badge.svg)](https://codecov.io/gh/fabianwimberger/cloud-bench)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Cloud instance benchmarking suite comparing CPU, memory, and disk performance
across providers with cost analysis. 38 instance types across Hetzner Cloud,
AWS EC2, OVHcloud, UpCloud, Oracle Cloud (OCI), Google Cloud Platform (GCP), and
Microsoft Azure. See the
[documentation](https://fabianwimberger.github.io/cloud-bench/docs/) for setup,
configuration, architecture, data formats and the runbook.

**[Live dashboard](https://fabianwimberger.github.io/cloud-bench/)** — latest
results, cost analysis and per-instance history.

## Quick Start

### Local

Compare your own machine against the official results. No cloud credentials
needed:

```bash
git clone https://github.com/fabianwimberger/cloud-bench.git
cd cloud-bench
sudo bash scripts/run-local-bench.sh
```

Runs the same sysbench/fio benchmarks and outputs a JSON file plus a terminal
summary. See
[Local benchmark](https://fabianwimberger.github.io/cloud-bench/docs/getting-started/local-benchmark/)
for details.

### Cloud

```bash
git clone https://github.com/fabianwimberger/cloud-bench.git
cd cloud-bench

# Hetzner Cloud
export HCLOUD_TOKEN="your-token"
./scripts/run-local.sh
```

Other providers use the same script with provider credentials; see
[Setup Guide](https://fabianwimberger.github.io/cloud-bench/docs/getting-started/setup-guide/)
for every provider and secret. Runs can also be started via GitHub Actions
(Actions > Run Benchmarks).

## How It Works

```mermaid
flowchart LR
    TF[Terraform<br/>provision] --> AN[Ansible<br/>sysbench, fio]
    AN --> R[Collect JSON]
    R --> TFD[Terraform<br/>destroy]
    R --> P[Process<br/>normalize, price]
    P --> D[GitHub Pages<br/>dashboard]
```

Instance types and prices come from `config/instances.yaml`; a Python step
scores the collected results for the React dashboard. See
[Configuration](https://fabianwimberger.github.io/cloud-bench/docs/guide/configuration/)
and [Architecture](https://fabianwimberger.github.io/cloud-bench/docs/guide/architecture/)
for scoring, profiles and data persistence.

## License

MIT License — see [LICENSE](LICENSE) and
[Licenses](https://fabianwimberger.github.io/cloud-bench/docs/project/licenses/).
