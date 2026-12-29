---
icon: lucide/shield
---

# Security

The repository's [SECURITY.md](https://github.com/fabianwimberger/cloud-bench/blob/main/SECURITY.md)
is the authoritative policy. Only the latest release on `main` is actively
supported with security updates. Report vulnerabilities privately as described
there, not in a public issue.

## Benchmark infrastructure

- Fresh Ed25519 SSH key generated per run, never reused
- Firewall, security group or NSG allows SSH from the runner IP only; OVHcloud
  does not support security groups, so it relies on SSH key auth only
- Auto-cleanup via `if: always()` — infrastructure is destroyed even if
  benchmarks fail
- The Verify Cleanup step confirms resources are gone via provider APIs after
  destroy
- Provider secrets are passed via `TF_VAR_` environment variables, never on the
  command line
- Orphan cleanup workflows are the safety net, with manual triggers for all
  providers
- Dedicated project, IAM user, OpenStack user, compartment or service principal
  is recommended for isolation
