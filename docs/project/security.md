---
icon: lucide/shield
---

# Security

The repository's [SECURITY.md](https://github.com/fabianwimberger/cloud-bench/blob/main/SECURITY.md) is the authoritative policy. Only the latest release on `main` gets security updates. Report vulnerabilities privately as described there, not in a public issue.

## Benchmark infrastructure

- The workflows generate a new Ed25519 SSH key for every run. `run-local.sh` uses your own `~/.ssh/id_ed25519`.
- Firewall, security group or NSG allows SSH from the runner IP only. OVHcloud has no security groups and relies on SSH key authentication.
- Cleanup runs with `if: always()`, so infrastructure is destroyed even if benchmarks fail.
- The **Verify Cleanup** step asks the Hetzner and AWS APIs whether servers are left. For the other providers it checks the Terraform state.
- Provider secrets reach Terraform as `TF_VAR_` environment variables, not on the command line.
- Cleanup workflows for every provider are the safety net, triggered by hand.
- Use a dedicated project, IAM user, OpenStack user, compartment or service principal for isolation.
