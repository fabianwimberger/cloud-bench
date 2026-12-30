---
icon: lucide/file-text
---

# Data format

Results are stored on the `benchmark-data` branch and served to the dashboard as static JSON.

```
data/                                    # On benchmark-data branch
├── manifest.json                        # Index of all runs (schema v3.0)
└── runs/
    └── <timestamp>-<provider>-<region>/
        ├── raw/                         # Raw benchmark JSON per instance
        ├── summary.json                 # Scored summary (schema v2.0)
        └── detail.json                  # Full metrics (schema v2.0)

frontend/public/data/                    # Built during deploy
├── benchmark-data.json                  # Merged cross-provider view (schema v2.0)
├── history.json                         # Per-instance history (schema v3.0)
└── manifest.json                        # Copy of manifest
```

## Per-run summary (v2.0)

About 5 KB per run, one provider, used as input for merging. Here `value` is the CPU score per monthly price.

```json
{
  "schema_version": "2.0",
  "metadata": {
    "generated_at": "2026-03-21T18:37:52Z",
    "profile": "standard",
    "run_count": 5,
    "currency": "EUR",
    "provider": "hetzner",
    "region": "fsn1",
    "exchange_rates": { "usd_to_eur": 0.8654, "eur_to_usd": 1.1555 }
  },
  "summary": {
    "labels": ["CX23", "CPX22", "CAX11"],
    "instances": [
      {
        "id": "CX23",
        "name": "CX23",
        "scores": {
          "single_core": 21.2,
          "multi_core": 21.0,
          "memory": 50.3,
          "disk": 77.9,
          "overall": 40.5,
          "overall_no_disk": 34.7
        },
        "metrics": {
          "cpu_single_events": 876.43,
          "cpu_multi_events": 1721.55,
          "memory_mib_per_sec": 14892.30,
          "disk_iops": 19306.27
        },
        "pricing": { "hourly": 0.0048, "monthly": 2.99 },
        "value": 7.06,
        "value_no_disk": 11.6,
        "specs": { "vcpu": 2, "ram_gb": 4, "disk_gb": 40, "arch": "X86", "tenancy": "shared" }
      }
    ],
    "charts": {
      "single_core": [21.2, 100, 77.5],
      "multi_core": [21.0, 100, 77.4],
      "memory": [50.3, 100, 51.1],
      "disk": [77.9, 100, 88.1],
      "value": [7.06, 5.13, 12.93]
    }
  }
}
```

## Per-run detail (v2.0)

Full data including raw metrics and system info.

```json
{
  "schema_version": "2.0",
  "metadata": { "...": "same as summary" },
  "instances": [
    {
      "id": "CX23",
      "scores": { "...": "same as summary" },
      "pricing": { "...": "same as summary" },
      "specs": { "...": "same as summary" },
      "metrics": {
        "cpu_single_raw": 876.43,
        "cpu_multi_raw": 1721.55,
        "mem_read_raw": 8521.41,
        "mem_write_raw": 6370.89,
        "mem_throughput_raw": 14892.30,
        "disk_iops_raw": 19306.27
      },
      "provider_attributes": {
        "arch": "x86_64",
        "os": "Ubuntu 24.04",
        "kernel": "6.8.0-90-generic",
        "vcpu": 2,
        "memory_mb": 3961
      }
    }
  ]
}
```

## Merged benchmark data (v2.0)

Cross-provider view built by `merge_summaries.py`. This is what the dashboard loads.

- Raw metrics are **averaged** across all historical runs per instance
- Scores are **rescaled** against the global maximum across all providers
- Prices stay in the **native currency** of each instance (`currency` field); `value` is calculated from the price in USD

```json
{
  "schema_version": "2.0",
  "metadata": {
    "generated_at": "2026-03-21T19:00:00Z",
    "run_count": 19,
    "providers": ["hetzner", "aws", "ovhcloud"],
    "exchange_rates": { "usd_to_eur": 0.8654, "eur_to_usd": 1.1555 },
    "benchmark_profile": "standard"
  },
  "summary": {
    "labels": ["CX23", "t3.micro", "D2-4", "..."],
    "instances": [
      {
        "id": "CX23",
        "provider": "hetzner",
        "region": "fsn1",
        "scores": { "single_core": 21.2, "multi_core": 21.0, "memory": 50.3, "disk": 77.9, "overall": 40.5 },
        "metrics": { "cpu_single_events": 876.43, "cpu_multi_events": 1721.55, "memory_mib_per_sec": 14892.30, "disk_iops": 19306.27 },
        "pricing": { "hourly": 0.0048, "monthly": 2.99 },
        "currency": "EUR",
        "value": 11.7,
        "specs": { "vcpu": 2, "ram_gb": 4, "disk_gb": 40, "arch": "X86", "tenancy": "shared" }
      }
    ]
  }
}
```

## Manifest (v3.0)

Index of all runs. Stored on the `benchmark-data` branch.

```json
{
  "schema_version": "3.0",
  "runs": [
    {
      "id": "2026-03-21T18:37:52-hetzner-fsn1",
      "timestamp": "2026-03-21T18:37:52",
      "provider": "hetzner",
      "region": "fsn1",
      "instances": ["CX23", "CX33", "CAX11"],
      "files": {
        "summary": "data/runs/2026-03-21T18:37:52-hetzner-fsn1/summary.json",
        "detail": "data/runs/2026-03-21T18:37:52-hetzner-fsn1/detail.json"
      }
    }
  ],
  "instance_index": {
    "CX23": ["2026-03-21T18:37:52-hetzner-fsn1"],
    "CX33": ["2026-03-21T18:37:52-hetzner-fsn1"]
  }
}
```

## History (v3.0)

History per instance for the dashboard's history view, built by `build_history.py`.

```json
{
  "schema_version": "3.0",
  "generated_at": "2026-03-21T19:00:00Z",
  "instances": {
    "CX23": {
      "provider": "hetzner",
      "specs": { "vcpu": 2, "ram_gb": 4, "arch": "X86", "tenancy": "shared" },
      "runs": [
        {
          "timestamp": "2026-03-21T17:11:43",
          "region": "fsn1",
          "profile": "standard",
          "scores": { "single_core": 21.2, "multi_core": 21.0, "memory": 50.3, "disk": 77.9, "overall": 40.5 },
          "metrics": { "cpu_single_raw": 876.43, "cpu_multi_raw": 1721.55, "mem_throughput_raw": 14892.30, "disk_iops_raw": 19306.27 },
          "pricing": { "hourly": 0.0048, "monthly": 2.99 }
        }
      ]
    }
  }
}
```

## `profile`

`standard` or `sustained`; absent means `standard` (runs recorded before profiles existed). Written by the playbook, carried into per-run metadata, history entries and the published summary. `merge_summaries.py` averages only `standard` runs, so a sustained measurement never lands in the comparison table.

## `provider_attributes`

Free-form field for provider details such as architecture, OS or kernel.

## Currency

Prices are stored in the provider's own currency: EUR for Hetzner, OVHcloud and UpCloud, USD for AWS, OCI, GCP and Azure. ECB exchange rates are included in the metadata, and the dashboard converts for display.
