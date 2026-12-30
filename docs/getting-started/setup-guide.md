---
icon: lucide/cloud
---

# Setup guide

Run benchmarks on your own provider accounts, either from GitHub Actions or from your machine.

You need a GitHub account and an account with at least one of: Hetzner Cloud, AWS, OVHcloud, UpCloud, Oracle Cloud (OCI), Google Cloud Platform (GCP), Microsoft Azure.

!!! warning "This creates billed resources"

    A run creates real servers. Set the budget alert in step 3 before the first run, and check the provider console if a run fails.

## 1. Get your own copy

Fork the repository on GitHub. Secrets, workflows and results belong to your copy.

To publish the dashboard from your fork, set **Settings > Pages > Source** to **GitHub Actions**.

## 2. Prepare the provider account

Do the console steps for your provider and note the values for the secrets.

=== "Hetzner"

    1. In the [Hetzner Console](https://console.hetzner.cloud/), create a new project (for example `cloud-bench`). It isolates costs and makes cleanup easy.
    2. In the project, open **Security > API Tokens > Generate API Token** with **Read & Write** access.

    | Secret | Value |
    |---|---|
    | `HCLOUD_TOKEN` | The API token |

    Default region: `fsn1` (Falkenstein).

=== "AWS"

    1. In AWS IAM, create a user (for example `cloud-bench`) with programmatic access.
    2. Attach a policy that allows:
        - `ec2:*` (scoped to `cloud-bench` tagged resources if desired)
        - `pricing:GetProducts` (for automated pricing updates)

    | Secret | Value |
    |---|---|
    | `AWS_ACCESS_KEY_ID` | Access key of the IAM user |
    | `AWS_SECRET_ACCESS_KEY` | Its secret key |

    Default region: `eu-central-1` (Frankfurt).

=== "OVHcloud"

    1. In the [OVHcloud Control Panel](https://www.ovh.com/manager/), open **Public Cloud > Project Management > Users & Roles** and create a user with the appropriate rights.
    2. Download the OpenStack RC file, or note the username, password and project ID.

    | Secret | Value |
    |---|---|
    | `OVH_OPENSTACK_USERNAME` | OpenStack username (format `user-xxxxx`) |
    | `OVH_OPENSTACK_PASSWORD` | Its password |
    | `OVH_CLOUD_PROJECT_ID` | **Public Cloud > Project Settings** |

    Default region: `DE1` (Frankfurt).

    !!! warning "No security groups"

        OVHcloud uses the OpenStack API without security groups here. Instances are protected by SSH key authentication only.

=== "UpCloud"

    1. In the [UpCloud Control Panel](https://hub.upcloud.com/), open **People** and create a subaccount with **API connections** allowed. The main account works too, but a subaccount keeps the benchmark credentials separate.
    2. Make sure the account is billed in EUR, because the price list comes in the account currency.

    | Secret | Value |
    |---|---|
    | `UPCLOUD_USERNAME` | API user |
    | `UPCLOUD_PASSWORD` | Its password |

    The same two secrets let the pricing update read UpCloud's price list.

    Default region: `de-fra1` (Frankfurt).

    Starter and Premium plans are billed per hour whether the server is running or stopped, so a run costs a full hour per server.

=== "OCI"

    1. Sign up at [cloud.oracle.com](https://cloud.oracle.com/). New accounts get an Always Free tier plus $300 in credits for 30 days.
    2. **Identity & Security > Compartments > Create Compartment**: name `cloud-bench`, description "Cloud benchmark resources". Note the **compartment OCID**.
    3. **Identity & Security > Users > Create User**: name `cloud-bench`, description "Cloud-bench automation user".
    4. **Identity & Security > Groups > Create Group**: name `cloud-bench-group`, and add the `cloud-bench` user.
    5. **Identity & Security > Policies > Create Policy**, in the root compartment, name `cloud-bench-policy`, one statement per line:

        ```
        Allow group cloud-bench-group to manage virtual-network-family in compartment cloud-bench
        Allow group cloud-bench-group to manage instance-family in compartment cloud-bench
        Allow group cloud-bench-group to read app-catalog-listing in compartment cloud-bench
        Allow group cloud-bench-group to use image-family in compartment cloud-bench
        ```

    6. **Identity & Security > Users > cloud-bench > API keys > Add API key**: choose "Generate API key pair", download the private key (`.pem`) and note the **fingerprint**.

    | Secret | Where to find it |
    |---|---|
    | `OCI_TENANCY_OCID` | Profile > Tenancy, copy the OCID |
    | `OCI_USER_OCID` | Identity > Users > cloud-bench, copy the OCID |
    | `OCI_FINGERPRINT` | Shown after adding the API key (`aa:bb:cc:...`) |
    | `OCI_PRIVATE_KEY` | Content of the `.pem` file, including BEGIN/END lines |
    | `OCI_COMPARTMENT_ID` | Identity > Compartments > cloud-bench, copy the OCID |

    Default region: `eu-frankfurt-1` (Frankfurt).

    ??? info "What the policy allows"

        VCN, subnet, security list and gateway (`virtual-network-family`), compute instances (`instance-family`) and the Ubuntu image lookup (`image-family`, `app-catalog-listing`), all limited to the `cloud-bench` compartment.

=== "GCP"

    1. In the [Google Cloud Console](https://console.cloud.google.com/), create a new project (for example `cloud-bench`). It isolates resources and billing.
    2. In **APIs & Services > Library**, enable **Compute Engine API** and **Cloud Billing API** (for automated pricing updates).
    3. **IAM & Admin > Service Accounts > Create Service Account**: name `cloud-bench`, description "Cloud benchmark automation". Grant:
        - **Compute Admin** (creates instances and firewall rules)
        - **Compute Viewer** (read-only access to compute resources)
        - **Billing Account Viewer** (pricing data)
    4. **IAM & Admin > Service Accounts > cloud-bench > Keys > Add Key > Create New Key**: choose JSON and download the file.

    | Secret | Where to find it |
    |---|---|
    | `GCP_PROJECT_ID` | Project selector: the project ID, not the name |
    | `GCP_CREDENTIALS` | The entire JSON content of the key file |

    Default region: `europe-west3` (Frankfurt).

=== "Azure"

    1. In the [Azure Portal](https://portal.azure.com/), a dedicated subscription makes cost tracking and cleanup easier. No resource group is needed: Terraform creates its own for each run.
    2. Create a service principal. The password is shown only once.

        ```bash
        az ad sp create-for-rbac --name cloud-bench \
          --role Contributor \
          --scopes /subscriptions/<YOUR_SUBSCRIPTION_ID>
        ```

    | Secret | Where to find it |
    |---|---|
    | `AZURE_SUBSCRIPTION_ID` | Azure Portal > Subscriptions |
    | `AZURE_CLIENT_ID` | `appId` in the command output |
    | `AZURE_CLIENT_SECRET` | `password` in the command output |
    | `AZURE_TENANT_ID` | `tenant` in the command output |

    Default region: `northeurope` (Dublin).

    !!! warning "Core quota"

        **Run Benchmarks** stops if the selected instances need more than 4 regional cores. All seven configured types need 18. Pick fewer instances, or raise your Azure quota and set the repository variable `AZURE_MAX_REGIONAL_CORES`.

## 3. Add the secrets and a budget alert

In your fork, open **Settings > Secrets and variables > Actions** and add the secrets from step 2.

Then set a budget alert at the provider:

| Provider | Where | Suggested limit |
|---|---|---|
| Hetzner | Hetzner Console billing alert | €10 |
| AWS | AWS Budgets, cost budget | $10 |
| OVHcloud | OVHcloud Control Panel budget alert | €10 |
| UpCloud | Prepaid: only the account credit can be spent | €10 |
| OCI | **Billing & Cost Management > Budgets** | $10 |
| GCP | **Billing > Budgets & alerts** | $10 |
| Azure | **Cost Management + Billing > Budgets** | $10 |

## 4. Run

Open **Actions > Run Benchmarks > Run workflow** and choose the provider. Leave the region empty to use the default shown in step 2.

| Input | Meaning |
|---|---|
| `instances` | `all`, or comma-separated instance IDs |
| `default_region` | Region for all instances, empty for the default |
| `instance_regions` | JSON per instance, for example `{"cx23":"nbg1"}` |
| `skip_cost_guard` | Skips the cost check. Not recommended |
| `profile` | `standard` (published scores) or `sustained` ([longer runs](../guide/configuration.md#benchmark-profiles)) |

**Actions > Benchmark All Providers** runs all seven at once. It prints a cost estimate but does not block an expensive run.

A successful run ends with the cleanup job passing its **Verify Cleanup** step.

## Run from your machine

The same pipeline without GitHub Actions. To benchmark the machine you are on instead, see [Local benchmark](local-benchmark.md).

You need Terraform 1.10 or newer, Ansible, Python 3 and [uv](https://docs.astral.sh/uv/), inside a clone of the repository.

=== "Hetzner"

    ```bash
    export HCLOUD_TOKEN="your-token"
    ./scripts/run-local.sh
    ```

=== "AWS"

    ```bash
    export AWS_ACCESS_KEY_ID="your-key"
    export AWS_SECRET_ACCESS_KEY="your-secret"
    PROVIDER=aws ./scripts/run-local.sh
    ```

=== "OVHcloud"

    ```bash
    export OVH_OPENSTACK_USERNAME="user-xxxxx"
    export OVH_OPENSTACK_PASSWORD="your-password"
    export OVH_CLOUD_PROJECT_ID="your-project-id"
    PROVIDER=ovhcloud ./scripts/run-local.sh
    ```

=== "UpCloud"

    ```bash
    export UPCLOUD_USERNAME="your-api-user"
    export UPCLOUD_PASSWORD="your-password"
    PROVIDER=upcloud ./scripts/run-local.sh
    ```

=== "OCI"

    ```bash
    export OCI_TENANCY_OCID="ocid1.tenancy.oc1..xxx"
    export OCI_USER_OCID="ocid1.user.oc1..xxx"
    export OCI_FINGERPRINT="aa:bb:cc:..."
    export OCI_PRIVATE_KEY="$(cat ~/.oci/oci_api_key.pem)"
    export OCI_COMPARTMENT_ID="ocid1.compartment.oc1..xxx"
    PROVIDER=oci ./scripts/run-local.sh
    ```

=== "GCP"

    ```bash
    export GCP_PROJECT_ID="your-project-id"
    export GCP_CREDENTIALS="$(cat /path/to/service-account-key.json)"
    PROVIDER=gcp ./scripts/run-local.sh
    ```

=== "Azure"

    ```bash
    export AZURE_SUBSCRIPTION_ID="your-subscription-id"
    export AZURE_CLIENT_ID="your-client-id"
    export AZURE_CLIENT_SECRET="your-client-secret"
    export AZURE_TENANT_ID="your-tenant-id"
    PROVIDER=azure ./scripts/run-local.sh
    ```

The script detects your public IP for the firewall (or takes `ALLOWED_SSH_IPS`), provisions, benchmarks, processes the results into `frontend/public/data/` and asks whether to destroy the servers. It uses `~/.ssh/id_ed25519`, or `SSH_KEY_PATH`, and creates that key if it is missing. `REGION` overrides the default region.

!!! warning "A stopped script leaves servers running"

    If the script fails or you interrupt it before the destroy question, nothing is removed. Destroy the resources yourself, see the [Runbook](../help/runbook.md#resources-are-still-running).

## Check your Terraform setup

A plan shows what would be created, without creating it. Each provider has its own directory under `terraform/providers/`. The plan reads `~/.ssh/id_ed25519.pub`, and `203.0.113.1/32` is a placeholder for your IP.

=== "Hetzner"

    ```bash
    export TF_VAR_hcloud_token="$HCLOUD_TOKEN"
    cd terraform/providers/hetzner
    terraform init
    terraform plan -var="run_id=test" -var='allowed_ssh_ips=["203.0.113.1/32"]'
    ```

=== "AWS"

    ```bash
    export TF_VAR_aws_access_key_id="$AWS_ACCESS_KEY_ID"
    export TF_VAR_aws_secret_access_key="$AWS_SECRET_ACCESS_KEY"
    cd terraform/providers/aws
    terraform init
    terraform plan -var="run_id=test" -var='allowed_ssh_ips=["203.0.113.1/32"]'
    ```

=== "OVHcloud"

    ```bash
    export TF_VAR_ovh_openstack_username="$OVH_OPENSTACK_USERNAME"
    export TF_VAR_ovh_openstack_password="$OVH_OPENSTACK_PASSWORD"
    export TF_VAR_ovh_cloud_project_id="$OVH_CLOUD_PROJECT_ID"
    cd terraform/providers/ovhcloud
    terraform init
    terraform plan -var="run_id=test" -var='allowed_ssh_ips=["203.0.113.1/32"]'
    ```

=== "UpCloud"

    ```bash
    export TF_VAR_upcloud_username="$UPCLOUD_USERNAME"
    export TF_VAR_upcloud_password="$UPCLOUD_PASSWORD"
    cd terraform/providers/upcloud
    terraform init
    terraform plan -var="run_id=test" -var='allowed_ssh_ips=["203.0.113.1/32"]'
    ```

=== "OCI"

    ```bash
    export TF_VAR_oci_tenancy_ocid="$OCI_TENANCY_OCID"
    export TF_VAR_oci_user_ocid="$OCI_USER_OCID"
    export TF_VAR_oci_fingerprint="$OCI_FINGERPRINT"
    export TF_VAR_oci_private_key="$OCI_PRIVATE_KEY"
    export TF_VAR_oci_compartment_id="$OCI_COMPARTMENT_ID"
    cd terraform/providers/oci
    terraform init
    terraform plan -var="run_id=test" -var='allowed_ssh_ips=["203.0.113.1/32"]'
    ```

=== "GCP"

    ```bash
    export TF_VAR_gcp_project_id="$GCP_PROJECT_ID"
    export TF_VAR_gcp_credentials="$GCP_CREDENTIALS"
    cd terraform/providers/gcp
    terraform init
    terraform plan -var="run_id=test" -var='allowed_ssh_ips=["203.0.113.1/32"]'
    ```

=== "Azure"

    ```bash
    export TF_VAR_azure_subscription_id="$AZURE_SUBSCRIPTION_ID"
    export TF_VAR_azure_client_id="$AZURE_CLIENT_ID"
    export TF_VAR_azure_client_secret="$AZURE_CLIENT_SECRET"
    export TF_VAR_azure_tenant_id="$AZURE_TENANT_ID"
    cd terraform/providers/azure
    terraform init
    terraform plan -var="run_id=test" -var='allowed_ssh_ips=["203.0.113.1/32"]'
    ```

Problems are covered in the [Runbook](../help/runbook.md).
