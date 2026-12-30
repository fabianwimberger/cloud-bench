# Cloud Bench

[![CI](https://github.com/fabianwimberger/cloud-bench/actions/workflows/validate.yml/badge.svg)](https://github.com/fabianwimberger/cloud-bench/actions/workflows/validate.yml)
[![codecov](https://codecov.io/gh/fabianwimberger/cloud-bench/branch/main/graph/badge.svg)](https://codecov.io/gh/fabianwimberger/cloud-bench)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

CPU, memory and disk benchmarks with prices for 38 instance types at Hetzner Cloud, AWS, OVHcloud, UpCloud, Oracle Cloud, Google Cloud and Azure, for anyone picking a server.

**[Documentation](https://fabianwimberger.github.io/cloud-bench/docs/)** · [Live dashboard](https://fabianwimberger.github.io/cloud-bench/) · [Releases](https://github.com/fabianwimberger/cloud-bench/releases)

<img src="docs/assets/demo.gif" width="100%" alt="Filtering the dashboard to two providers, sorting by multi-core result, comparing two instances and opening the history of one">

> [!WARNING]
> Benchmarking a provider creates real servers on your account. If cleanup fails they keep billing.

## Quick Start

Measure your own Linux machine, no cloud account needed:

```bash
git clone https://github.com/fabianwimberger/cloud-bench.git
cd cloud-bench
sudo bash scripts/run-local-bench.sh
```

To benchmark cloud instances from GitHub Actions or your machine, follow the [Setup guide](https://fabianwimberger.github.io/cloud-bench/docs/getting-started/setup-guide/).

## How It Works

```mermaid
flowchart LR
  C[("instances.yaml<br/>types, prices")]:::store --> T[Terraform<br/>servers]
  T --> A[Ansible<br/>sysbench, fio]
  A --> P[Python<br/>score]
  P --> D([Dashboard<br/>GitHub Pages]):::out
  classDef default fill:#868d8614,stroke:#868d86
  classDef store fill:#8b74d626,stroke:#8b74d6
  classDef out fill:#8b74d666,stroke:#8b74d6
```

Every test runs 5 times and the median counts. The servers are destroyed after the run, and all results are kept for the history view.

## License

[MIT](LICENSE). Third-party components are listed under [Licenses](https://fabianwimberger.github.io/cloud-bench/docs/project/licenses/).
