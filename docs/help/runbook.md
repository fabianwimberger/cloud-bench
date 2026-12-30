---
icon: lucide/life-buoy
---

# Runbook

## Resources are still running

A workflow failed and servers still show in the provider console.

Run the provider's cleanup workflow (**Actions > Cleanup … Orphans**). It removes servers older than 2 hours; the UpCloud one removes **all** benchmark servers, so do not run it during a benchmark.

The workflows remove servers (on Azure the whole resource group). Check the console for leftover keys, firewalls and networks.

By hand:

=== "Hetzner"

    ```bash
    export HCLOUD_TOKEN="your-token"

    # List cloud-bench servers
    hcloud server list | grep cloud-bench

    # Delete all cloud-bench servers
    hcloud server list -o json | jq -r '.[] | select(.name | contains("cloud-bench")) | .id' \
      | xargs -I {} hcloud server delete {}
    ```

=== "AWS"

    ```bash
    export AWS_DEFAULT_REGION=eu-central-1

    # List cloud-bench instances
    aws ec2 describe-instances --filters "Name=tag:project,Values=cloud-bench" \
      --query 'Reservations[].Instances[].[InstanceId,State.Name,Tags[?Key==`Name`].Value|[0]]' --output table

    # Terminate all cloud-bench instances
    aws ec2 describe-instances --filters "Name=tag:project,Values=cloud-bench" "Name=instance-state-name,Values=running" \
      --query 'Reservations[].Instances[].InstanceId' --output text \
      | xargs aws ec2 terminate-instances --instance-ids
    ```

=== "OVHcloud"

    ```bash
    # Using OpenStack CLI
    export OS_AUTH_URL=https://auth.cloud.ovh.net/v3
    export OS_USERNAME="user-xxxxx"
    export OS_PASSWORD="your-password"
    export OS_PROJECT_ID="your-project-id"
    export OS_REGION_NAME=DE1

    # List cloud-bench instances
    openstack server list | grep cloud-bench

    # Delete all cloud-bench instances
    openstack server list -f value -c ID -c Name | grep cloud-bench | awk '{print $1}' \
      | xargs -I {} openstack server delete {}
    ```

=== "UpCloud"

    Run the **Cleanup UpCloud Orphans** workflow, or open **Control Panel > Servers**, then stop and delete the `cloud-bench-upcloud-*` servers together with their storage.

=== "OCI"

    ```bash
    # Using OCI CLI
    export OCI_TENANCY_OCID="ocid1.tenancy.oc1..xxx"
    export OCI_USER_OCID="ocid1.user.oc1..xxx"
    export OCI_FINGERPRINT="aa:bb:cc:..."
    export OCI_PRIVATE_KEY="$(cat ~/.oci/oci_api_key.pem)"
    export OCI_COMPARTMENT_ID="ocid1.compartment.oc1..xxx"
    export OCI_REGION="eu-frankfurt-1"

    # List cloud-bench instances
    oci compute instance list --compartment-id $OCI_COMPARTMENT_ID \
      --lifecycle-state RUNNING --query "data[?contains(\"display-name\", 'cloud-bench')].{Name:\"display-name\", ID:id}" --output table

    # Terminate all cloud-bench instances (run for each ID)
    oci compute instance terminate --instance-id <INSTANCE_OCID> --force
    ```

=== "GCP"

    ```bash
    export GCP_PROJECT_ID="your-project-id"

    # List cloud-bench instances
    gcloud compute instances list --filter="labels.project=cloud-bench" \
      --format="table(name,zone,status)" --project="$GCP_PROJECT_ID"

    # Delete all cloud-bench instances (per zone)
    gcloud compute instances delete <INSTANCE_NAME> --zone=<ZONE> \
      --project="$GCP_PROJECT_ID" --quiet
    ```

=== "Azure"

    ```bash
    az login --service-principal \
      -u "$AZURE_CLIENT_ID" -p "$AZURE_CLIENT_SECRET" \
      --tenant "$AZURE_TENANT_ID"

    # List cloud-bench resource groups
    az group list --tag project=cloud-bench --query "[].name" --output tsv

    # Delete a specific resource group (contains all run resources)
    az group delete --name <RESOURCE_GROUP_NAME> --yes --no-wait
    ```

After a local run, `terraform destroy` in `terraform/providers/<provider>/` also works. Export the same `TF_VAR_` values as for the [Terraform check](../getting-started/setup-guide.md#check-your-terraform-setup) and pass `-var='allowed_ssh_ips=["203.0.113.1/32"]'`.

## "Failed to connect to the host via ssh"

Causes:

1. The runner IP changed during the run.
2. The firewall is not updated yet.
3. The instance is still booting (OVHcloud and OCI can take longer).

Re-run the workflow. The allowed IP is set again for each run, and the benchmark job adds a changed runner IP to the firewall. OVHcloud has no security groups, so failures there are usually boot timing.

## "Error acquiring the state lock"

Also applies to unexpected `terraform plan` output.

```bash
cd terraform/providers/<provider>
rm -f terraform.tfstate.lock.info
terraform init
```

!!! warning "Deleting state"

    Only if the state is beyond repair: remove the resources by hand first, then `rm terraform.tfstate`. Terraform no longer knows about anything you leave behind.

## "Estimated cost exceeds limit"

The cost guard blocked the run. The limits are $5 per run and 15 instances.

1. Run fewer instances with the `instances` input.
2. Or set `skip_cost_guard` (not recommended).

## The dashboard shows "Something Went Wrong"

1. Open the browser console (F12) for details.
2. Check that `benchmark-data.json` exists in `frontend/public/data/`.
3. Check the JSON: `cat frontend/public/data/benchmark-data.json | jq .`

Re-run the deploy step, or run `merge_summaries.py` and `build_history.py` by hand.

## The dashboard shows old prices

Run **Actions > Update Pricing** and merge its pull request, or run:

```bash
python scripts/update_pricing.py --provider all
```

The script needs `HCLOUD_TOKEN`, see [Pricing updates](../guide/configuration.md#pricing-updates).

## I need to stop everything now

Cancel running workflows in the **Actions** tab, then check each provider you use:

| Provider | Where | Delete |
|---|---|---|
| Hetzner | Hetzner Console | `cloud-bench-*` servers, SSH keys, firewalls |
| AWS | EC2 Console, `eu-central-1` | `cloud-bench` tagged instances, security groups, key pairs |
| OVHcloud | Horizon Dashboard, `DE1` | `cloud-bench-*` instances and key pairs |
| UpCloud | Control Panel > Servers | `cloud-bench-upcloud-*` servers, with their storage |
| OCI | Compute > Instances | `cloud-bench-*` instances in your compartment, VCNs, security lists |
| GCP | Compute Engine > VM instances | `cloud-bench-*` instances and firewall rules |
| Azure | Resource groups | all `cloud-bench-azure-*` groups |

## Preventing problems

- Wait for the cleanup job to finish (green check).
- Start one **Run Benchmarks** at a time. A second one cancels the run in progress.
- Set [budget alerts](../getting-started/setup-guide.md#3-add-the-secrets-and-a-budget-alert).
- Keep prices current, or the value column is off.
