---
icon: lucide/network
---

# How it works

GitHub Actions creates the servers, Ansible benchmarks them, Python scores the results and GitHub Pages shows them.

## Pipeline

```mermaid
flowchart TB
  C[("instances.yaml<br/>types and prices")]:::store --> T[Terraform<br/>create servers]
  T --> A[Ansible<br/>sysbench, fio]
  A --> P[Python<br/>score and price]
  P --> B[("benchmark-data<br/>branch, all runs")]:::store
  B --> M[Merge<br/>all runs]
  M --> D([Dashboard<br/>GitHub Pages]):::out
  classDef store fill:#8b74d626,stroke:#8b74d6
  classDef out fill:#8b74d666,stroke:#8b74d6
```

`config/instances.yaml` is the single source of truth for instance types and prices. All runs are kept on the `benchmark-data` branch, see [Data format](data-format.md).

## Life of a run

```mermaid
sequenceDiagram
  participant G as Actions
  participant C as Cloud
  participant S as Servers
  G->>C: provision
  C->>S: create
  G->>S: run benchmarks
  S-->>G: result files
  G->>C: destroy
  G->>C: verify cleanup
```

**Provision.** Terraform creates one server per selected instance type, with a new SSH key and SSH access limited to the runner's IP (OVHcloud has no firewall rules).

**Benchmark and collect.** Ansible runs each test 5 times, keeps the median and fetches one JSON file per server.

**Destroy.** `terraform destroy` runs in a step with `if: always()`, so it is attempted even if the benchmark failed.

**Verify.** For Hetzner and AWS the workflow asks the provider whether servers are left. For the other five it checks that none remain in the Terraform state.

**Store.** A single-provider run (**Run Benchmarks**) commits the results before it destroys the servers. **Benchmark All Providers** commits them after all providers have been cleaned up.

## Terraform modules

| Module in `terraform/modules/` | Creates |
|---|---|
| `hetzner` | Servers, SSH keys, firewalls |
| `aws` | EC2 instances, security groups, key pairs |
| `ovhcloud` | OpenStack instances, key pairs (no security groups) |
| `upcloud` | Cloud Servers with their plan storage, firewall rules |
| `oci` | Instances, VCN, subnets, security lists |
| `gcp` | Compute Engine instances, firewall rules |
| `azure` | VMs, resource groups, network security groups, public IPs |

## Python steps

| Script in `scripts/` | Does |
|---|---|
| `process_results.py` | Normalizes and scores one run; writes JSON, CSV and Markdown |
| `update_manifest.py` | Adds the run to `manifest.json` |
| `merge_summaries.py` | Merges providers and averages metrics over all runs |
| `build_history.py` | Builds the history per instance |

The dashboard is React, Vite and Chart.js.

## Benchmarks

| Component | Command |
|---|---|
| CPU, single thread | `sysbench cpu --cpu-max-prime=20000 --threads=1` |
| CPU, all threads | `sysbench cpu --cpu-max-prime=20000 --threads=<nproc>` |
| Memory read | `sysbench memory --memory-oper=read --memory-total-size=1G` |
| Memory write | `sysbench memory --memory-oper=write --memory-total-size=1G` |
| Disk IOPS | `fio --rw=randread --bs=4k --iodepth=32 --direct=1 --runtime=20` |

All runs use Ubuntu 24.04. Each test runs 5 times and the median is used.

## Scoring

Scores run from 0 to 100, relative to the best result across all instances.

```
CPU score     = (single core + multi core) / 2
Overall score = CPU * 0.40 + memory * 0.35 + disk * 0.25
Value         = overall score / monthly price in USD
```

The dashboard's value column leaves disk out by default: it divides the mean of single-core, multi-core and memory scores by the monthly price. The **Value formula** filter switches to the overall score with disk.

Raw metrics (CPU events, memory throughput, disk IOPS) are averaged over all `standard` runs of an instance before scoring, to reduce the noise of single runs. When providers are merged, scores are rescaled against the best result of all of them.

## Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `benchmark.yml` | Manual | One provider: provision, benchmark, process, clean up, deploy |
| `benchmark-all.yml` | Manual | All providers in parallel, then store and deploy |
| `cost-guard.yml` | Called | Cost estimate; blocks more than $5 or 15 instances |
| `validate.yml` | Push, PR, manual | CI: Terraform, Ansible, Python (ruff, mypy, pytest), frontend, Trivy |
| `pr-check.yml` | PR | Terraform format, init, validate, plan |
| `docs.yml` | PR, push to main, manual | Build the docs; on main deploy dashboard and docs |
| `deploy-ui.yml` | Manual | Rebuild and deploy dashboard and docs |
| `update-pricing.yml` | Manual | Fetch current prices and ECB exchange rates |
| `cleanup-<provider>.yml` | Manual | Remove [leftover servers](../help/runbook.md#resources-are-still-running) |

The safeguards around these runs are listed under [Security](../project/security.md).
