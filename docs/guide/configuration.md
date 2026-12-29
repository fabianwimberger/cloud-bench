---
icon: lucide/settings
---

# Configuration

All instance types, specs, and pricing are defined in `config/instances.yaml`. This is the single source of truth — Terraform, Ansible, scoring, and the frontend all read from it dynamically.

## File Structure

```yaml
providers:
  <provider>:
    currency: EUR|USD           # Native currency for this provider
    default_region: <region_id>
    regions:
      <region_id>:
        name: "Human Readable Name"
    instances:
      - id: <instance_id>        # Must match the cloud provider's flavor/type ID
        name: "Display Name"
        arch: X86|ARM64
        tenancy: shared|dedicated
        vcpu: <number>
        ram_gb: <number>
        disk_gb: <number>
        pricing:
          hourly: <price>         # In provider's native currency
          monthly: <price>

exchange_rates:
  eur_to_usd: 1.1555            # Updated by pricing workflow
  usd_to_eur: 0.8654
  last_updated: '2026-03-20'
  source: Frankfurter API (ECB data)
```

## Current Providers

| Provider | Currency | Default Region | Instances |
|----------|----------|---------------|-----------|
| Hetzner  | EUR | fsn1 (Falkenstein) | 8 (cx23, cx33, cax11, cax21, cpx22, cpx32, ccx13, ccx23) |
| AWS      | USD | eu-central-1 (Frankfurt) | 6 (t3.micro, t3.small, t4g.micro, t4g.small, c7i-flex.large, m7i-flex.large) |
| OVHcloud | EUR | DE1 (Frankfurt) | 5 (d2-4, b3-8, c3-4, c3-8, r3-16) |
| UpCloud  | EUR | de-fra1 (Frankfurt) | 4 (STARTER-2xCPU-4GB, STARTER-4xCPU-8GB, PREMIUM-2xCPU-4GB, PREMIUM-4xCPU-8GB) |
| OCI      | USD | eu-frankfurt-1 (Frankfurt) | 3 (e5-flex-1-4, std3-flex-1-4, a2-flex-2-4) |
| GCP      | USD | europe-west3 (Frankfurt) | 5 (e2-standard-2, n2-standard-2, n2d-standard-2, t2d-standard-2, c4a-standard-2) |
| Azure    | USD | northeurope (Dublin) | 7 (Standard_B2ls_v2, Standard_B2s_v2, Standard_D2as_v7, Standard_D4as_v7, Standard_E2as_v7, Standard_D2ps_v6, Standard_D4ps_v6) |

## Tenancy

`tenancy` records how the provider sells the vCPU, since a score from a shared-core
budget tier and one from a dedicated-core plan are not the same thing:

- `shared` — oversubscribed vCPUs (Hetzner CX/CPX/CAX, AWS burstable and flex,
  GCP E2, Azure B-series, UpCloud, whose plan pages promise no CPU tenancy)
- `dedicated` — guaranteed cores (Hetzner CCX, OCI flex shapes, GCP N2/N2D/T2D/C4A,
  Azure D/E-series, OVHcloud B3/C3/D2/R3, the families it calls "dedicated resources")

It travels into the published summary as `specs.tenancy`, where the dashboard shows
it beside the architecture and filters on it. Set it from the provider's own
documentation; when a provider changes the model, change the value in the config.
A provider whose published summary predates the field shows `unknown` until its
next benchmark run rewrites it.

Sources: OVHcloud sells every family except Discovery as "dedicated resources with
guaranteed availability" (ovhcloud.com/en/public-cloud/virtual-instances); OCI calls
only its burstable shapes oversubscribed, and an OCPU is one physical core; UpCloud
documents no CPU tenancy model on its plan pages. Keep these notes here:
`update_pricing.py` rewrites `config/instances.yaml` and drops YAML comments.

## Adding Instances

Add entries to the `instances` list. No code changes needed — everything picks them up automatically.

```yaml
# Hetzner example
- id: cx23
  name: CX23
  arch: X86
  tenancy: shared
  vcpu: 2
  ram_gb: 4
  disk_gb: 40
  pricing:
    hourly: 0.0048
    monthly: 2.99

# AWS example
- id: t3.small
  name: t3.small
  arch: X86
  tenancy: shared
  vcpu: 2
  ram_gb: 2
  disk_gb: 20
  pricing:
    hourly: 0.024
    monthly: 17.28

# OVHcloud example
- id: d2-4
  name: D2-4
  arch: X86
  tenancy: shared
  vcpu: 2
  ram_gb: 4
  disk_gb: 50
  pricing:
    hourly: 0.0198
    monthly: 14.26
```

The `id` must match the provider's instance type/flavor name exactly (e.g. `cx23`, `t3.micro`, `d2-4`).

## Adding Regions

Add to the `regions` map. Use the provider's region code as the key.

```yaml
# Hetzner (fsn1, nbg1, hel1, ash, hil)
regions:
  fsn1:
    name: Falkenstein

# AWS
regions:
  eu-central-1:
    name: Frankfurt

# OVHcloud
regions:
  DE1:
    name: Frankfurt
```

## Adding Providers

1. Add the provider config to `instances.yaml` with `currency`, `default_region`, `regions`, and `instances`
2. Create a Terraform module at `terraform/modules/<provider>/`
3. Update the `cloud_provider` validation in `terraform/variables.tf`
4. Add the provider's credentials to GitHub Secrets
5. Add a cleanup workflow for orphaned resources

## Pricing Updates

Pricing is updated automatically by the `update-pricing` workflow, which fetches live prices from each provider's API and exchange rates from the ECB.

```bash
# Update all providers
python scripts/update_pricing.py --provider all

# Update a specific provider
python scripts/update_pricing.py --provider aws

# Dry run (no changes written)
python scripts/update_pricing.py --provider all --dry-run
```

APIs used:
- **Hetzner**: `api.hetzner.cloud/v1/pricing` (public, no auth)
- **AWS**: `api.pricing.us-east-1.amazonaws.com` (requires AWS credentials)
- **OVHcloud**: `api.ovh.com/v1/order/catalog/public/cloud` (public, no auth)
- **UpCloud**: `api.upcloud.com/1.3/price` (requires `UPCLOUD_USERNAME` and `UPCLOUD_PASSWORD`; skipped without them)
- **OCI**: `apex.oracle.com/pricing` (public, no auth, via APEX API)
- **GCP**: Cloud Billing API (requires GCP credentials with `billing.resourceCosts.get`)
- **Azure**: `prices.azure.com/api/retail/prices` (public, no auth)
- **Exchange rates**: Frankfurter API (ECB data)

## Benchmark Profiles

The playbook runs one of two profiles, picked with `BENCH_PROFILE` (default `standard`):

| Profile | CPU | Disk | Cost | Feeds |
|---------|-----|------|------|-------|
| `standard` | fixed workload (`--cpu-max-prime=20000`), 5 runs, median | `fio` 20 s | baseline | published scores |
| `sustained` | timed 360 s run, so throttling and burst credits show up | `fio` 360 s | ~15x runtime | per-instance history only |

Only `standard` runs are averaged into the published dashboard scores: a sustained
measurement describes steady state, a standard one describes burst, and blending
them would describe neither. `merge_summaries.py` skips non-standard profiles and
logs it. Sustained runs still appear as points in the history view, marked
`sustained` in the tooltip, which is where the same instance across odd hours can
be compared.

```bash
# single provider, longer run, history only
gh workflow run benchmark.yml -f provider=hetzner -f instances=all -f profile=sustained

# all providers
gh workflow run benchmark-all.yml -f profile=sustained
```

Because the sustained profile multiplies runtime, run it off-peak and on a
handful of instance types rather than the whole catalogue.

## Validation

```bash
# YAML syntax
python -c "import yaml; yaml.safe_load(open('config/instances.yaml'))"

# Terraform
cd terraform && terraform init && terraform validate
```

The `validate.yml` CI workflow checks config validity on every push and PR.
