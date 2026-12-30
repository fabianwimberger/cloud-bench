---
icon: lucide/calculator
---

# Cost analysis

A run creates the selected instances of a provider, benchmarks them and destroys them again.

## Per run

The cost guard's estimate for all configured instances. It assumes 20 minutes, and a full hour for Hetzner and UpCloud, which charge every started hour.

| Provider | Instances | Estimate |
|---|---|---|
| Hetzner | 8 | €0.35 |
| AWS | 6 | $0.09 |
| OVHcloud | 5 | €0.09 |
| UpCloud | 4 | €0.16 |
| OCI | 3 | $0.04 |
| GCP | 5 | $0.18 |
| Azure | 7 | $0.27 |

The `sustained` profile runs far longer than this estimate assumes.

**Run Benchmarks** checks the estimate first and blocks more than $5 or 15 instances. **Benchmark All Providers** only prints an estimate and does not block.

## Worst case

What all configured instances cost if cleanup fails and they keep running:

| Provider | Per hour | Per month |
|---|---|---|
| Hetzner | €0.3468 | €216.42 |
| AWS | $0.2763 | $198.91 |
| OVHcloud | €0.2751 | €198.07 |
| UpCloud | €0.1638 | €110.00 |
| OCI | $0.1200 | $86.40 |
| GCP | $0.5420 | $390.25 |
| Azure | $0.8082 | $581.90 |

Prices are those in `config/instances.yaml`, last updated on 7 December 2026. Storage is not included in the AWS, OCI, GCP and Azure prices.

## Safety nets

1. **Cost guard**: blocks expensive single-provider runs before they start.
2. **Budget alerts**: set one in each provider's console, see the [Setup guide](../getting-started/setup-guide.md#3-add-the-secrets-and-a-budget-alert).
3. **Automatic cleanup**: the destroy step runs even if the benchmark failed.
4. **Cleanup workflows**: all providers, manual trigger.

## Provider comparison

| Provider | Pricing | Billing granularity | Extra charges | Cheapest configured | Cleanup CLI |
|---|---|---|---|---|---|
| Hetzner | Flat hourly and monthly | Hourly | None | €5.49/mo (CX23) | hcloud |
| AWS | On-demand, per region | Per second | Egress, EBS IOPS (minimal here) | $6.91/mo (t4g.micro) | aws |
| OVHcloud | Hourly consumption | Hourly | None | €14.83/mo (D2-4) | openstack |
| UpCloud | Prepaid | Hourly | Billed while stopped | €12.00/mo (Starter 2xCPU-4GB) | none, use the console |
| OCI | Pay as you go | Per second | Egress | $25.92/mo (A2.Flex 2/4) | oci |
| GCP | On-demand | Per second | Egress | $64.19/mo (e2-standard-2) | gcloud |
| Azure | Pay as you go | Per minute | Egress | $32.83/mo (B2ls v2) | az |

Every provider also has a cleanup workflow.
