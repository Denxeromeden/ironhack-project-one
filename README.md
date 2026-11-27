# Multi-Stack Voting Application on AWS

A containerized voting application deployed across two AWS Availability Zones. Terraform provisions the AWS infrastructure and generates the Ansible inventory; Ansible connects to private EC2 instances through AWS Systems Manager Session Manager and deploys the services with Docker Compose.

The main infrastructure component is a two-node PostgreSQL cluster managed by Patroni. A three-member etcd quorum coordinates the cluster, and HAProxy routes database writes to the current primary. The voting application provides a workload for exercising the infrastructure.

## Architecture

```mermaid
flowchart TD
    USER[Users] --> DNS[Route 53]
    DNS --> ALB["Internet-facing ALB<br/>HTTPS / ACM"]
    ALB -->|/result and /result/*| RESULT[Node.js result app]
    ALB -->|all other paths| VOTE[Flask vote app]

    VOTE -->|same-AZ| REDIS[(Redis queue)]
    REDIS --> WORKER[.NET worker]
    WORKER -->|PostgreSQL writes| HAP[HAProxy]
    HAP -->|current Patroni primary| PG[(PostgreSQL<br/>2 nodes across AZs)]
    RESULT -->|same-AZ read| PG
    PG <-->|DCS / quorum| ETCD[(etcd<br/>2 DB nodes + HAProxy host)]

    TF[Terraform] --> AWS[AWS VPC · subnets · EC2 · ALB · NAT · IAM]
    TF --> INV[ansible/inventory.ini]
    INV --> ANS[Ansible]
    ANS -->|SSH through SSM Session Manager| EC2[Private EC2 instances]
```

* The VPC spans two Availability Zones by default. Each AZ has frontend, backend and database subnets; the ALB uses public subnets. A regional NAT Gateway provides outbound access from private subnets.
* Frontend and backend instances, both PostgreSQL nodes and the HAProxy host have no public IP addresses.
* The internet-facing ALB terminates HTTPS with an ACM certificate. HTTP is redirected to HTTPS; `/result` and `/result/*` go to the result service, while all other application paths go to the vote service.
* Each frontend connects to the Redis and PostgreSQL host in its own AZ (to reduce cross-AZ costs). The .NET worker consumes votes from Redis and sends database writes through HAProxy.
* Patroni manages two PostgreSQL nodes across AZs. The two database hosts and the HAProxy host form the three-member etcd quorum.
* Terraform creates the EC2 key pair, attaches an SSM-managed instance role and writes the generated Ansible inventory. Ansible uses the inventory's EC2 instance IDs to open SSM sessions; no direct public SSH access is required.

## Services

|Component|Implementation|Responsibility|
|-|-|-|
|Vote|Python 3.12 / Flask / Gunicorn|Accepts votes and pushes them to Redis|
|Redis|Redis 8.8.3|Queues votes; uses AOF and a Docker volume for persistence|
|Worker|.NET 10|Consumes queued votes and writes them to PostgreSQL|
|PostgreSQL|PostgreSQL 18.6 / Patroni 4.1.5|Stores votes and manages the two-node HA cluster|
|etcd|etcd 3.5.17|Provides Patroni's distributed configuration store and quorum|
|HAProxy|HAProxy 3.4.4|Routes database write connections to the current Patroni primary|
|Result|Node.js 26 / Express / Socket.IO|Reads vote totals and broadcasts updates to connected clients|

The result service polls PostgreSQL and publishes updated counts to connected clients. It reads from the database node in its own AZ; writes from the worker go through HAProxy.

## Prerequisites

* An AWS account and AWS CLI credentials with permission to provision the required VPC, EC2, IAM, ALB, Route 53, ACM and S3 resources, and to start SSM sessions to the instances.
* Terraform CLI compatible with `~> 1.7` and the AWS provider constraint `~> 6.0`.
* An existing public Route 53 hosted zone for the application domain. Terraform requests and validates an ACM certificate and creates the application DNS record; it does not create the hosted zone.
* An Ansible control machine with Ansible, the AWS CLI and the AWS Systems Manager Session Manager plugin.
* The `community.docker` Ansible collection. The playbooks use its `docker_compose_v2` module.

Install the collection:

```bash
ansible-galaxy collection install community.docker
```

The EC2 instances receive an instance profile with `AmazonSSMManagedInstanceCore`. The Ansible controller needs AWS credentials that can start SSM sessions, and the instances must be online and managed by Systems Manager.

## Deploy to AWS

### 1. Configure Terraform inputs

Create `terraform/terraform.tfvars` (it is ignored by Git). Set the domain to a name covered by an existing public Route 53 hosted zone:

```hcl
aws_region   = "us-east-1"
unique_id    = "<globally-unique-suffix>"
env_tag      = "dev"
ssh_key_name = "keyname"
ssh_key_path = "<local-directory-for-generated-key>/"
app_url      = "vote.example.com"
zone_name    = "example.com"
```

`ssh_key_path` must be a writable local directory and should end with a path separator. Terraform writes the generated private key as `<ssh_key_path><ssh_key_name>.pem`. Make sure this is the same key file configured for Ansible in the next section. The default AMI is Amazon Linux 2023 ARM64 and the default EC2 instance types are `t4g.small` (ARM64 tends to be cheaper, make sure to size the instances appropriately to avoid intermittent failures on setup or when running); change the instance types or AZs in `terraform.tfvars` when required. By default Terraform selects two available AZs in the configured region.

### 2. Create the Terraform state bucket

The `terraformbackend` stack creates the S3 bucket used for the main `terraform/` stack's remote state. This bootstrap stack uses local Terraform state. This bucket is for Terraform state only; Ansible does not use an S3 file-transfer bucket.

Use the same region and unique suffix as the main stack:

```bash
terraform -chdir=terraformbackend init
terraform -chdir=terraformbackend plan \
  -var="aws_region=us-east-1" \
  -var="unique_id=<same-unique-suffix>" \
  -out=backend.tfplan
terraform -chdir=terraformbackend apply backend.tfplan
```

The bucket is named `terraform-state-bucket-<unique_id>` and must be globally unique in S3. Keep the local state file for this bootstrap stack safe.

### 3. Provision the AWS infrastructure

Initialize the main stack with the bucket created above, then review and apply the plan:

```bash
STATE_BUCKET="$(terraform -chdir=terraformbackend output -raw bucket-name)"

terraform -chdir=terraform init \
  -backend-config="bucket=${STATE_BUCKET}" \
  -backend-config="key=ironhack-project-one/terraform.tfstate" \
  -backend-config="region=us-east-1" \
  -backend-config="encrypt=true" \
  -backend-config="use_lockfile=true"

terraform -chdir=terraform plan -out=infra.tfplan
terraform -chdir=terraform apply infra.tfplan
```

Terraform creates the VPC and subnet layout, regional NAT Gateway, EC2 instances, security groups, ALB, ACM certificate, Route 53 record, IAM instance profile and EC2 key pair. It also generates `ansible/inventory.ini` from the created instances. The inventory includes the `frontend`, `backend`, `database`, `ha_proxy` and `etcd` groups, and uses EC2 instance IDs as `ansible_host` values for SSM access.

The Route 53 hosted zone named by `zone_name` must already exist and be authoritative for `app_url`. Certificate issuance waits for DNS validation. Review Terraform plans before applying; the ALB, NAT Gateway and EC2 instances incur AWS charges while running.

### 4. Configure Ansible and SSM access

Terraform generates the inventory; Ansible does not discover instances through an inventory plugin. The `ansible/ansible.cfg` file points to `./inventory.ini`, which is generated during Terraform apply and is ignored by Git.

Create `ansible/group_vars/all.yml` locally. The `group_vars/` directory is ignored by Git. The connection settings below use Ansible's SSH transport with an AWS Systems Manager Session Manager `ProxyCommand`:

```yaml
# SSH access through AWS Systems Manager Session Manager
ansible_ssh_private_key_file: "~/.ssh/<ec2-key-name>.pem"
ansible_python_interpreter: /usr/bin/python3
ansible_user: ec2-user
ansible_ssh_common_args: >-
  -o StrictHostKeyChecking=no
  -o ProxyCommand="aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p'"

# Application configuration
redis_port: 6379
pg_port: 5432
pg_user: postgres
pg_pass: "{{ vault_pg_pass }}"
pg_db: postgres
pg_replication_pass: "{{ vault_pg_replication_pass }}"
result_port: 80
```

`ansible_ssh_private_key_file` must point to the private key generated by Terraform (or to the matching key configured in Terraform). The `ProxyCommand` starts an SSM `AWS-StartSSHSession` session to the EC2 instance ID supplied as `%h`; the SSH connection is carried inside that tunnel. This is **not** the `amazon.aws.aws_ssm` Ansible connection plugin. There is no direct inbound SSH connection from the controller, no public SSH endpoint, and no S3 bucket for Ansible transfers. The local AWS CLI and Session Manager plugin are used to establish the tunnel.

The database and replication passwords are supplied through Ansible Vault. Generate an encrypted value for each variable:

```bash
ansible-vault encrypt_string --name 'vault_pg_pass'
ansible-vault encrypt_string --name 'vault_pg_replication_pass'
```

Enter each password when prompted and finish the input with `Ctrl-D`. Paste each complete YAML block produced by the command into the local `ansible/group_vars/all.yml` file, alongside the variables above. Use the same Vault password to encrypt both values, keep that Vault password separate from the repository, and do not store plaintext credentials in Git. Add `--ask-vault-pass` to each `ansible-playbook` command below so Ansible can decrypt the variables.

The sample values above reflect the current development configuration. Replace the database and replication passwords for any deployment beyond a disposable demo. `StrictHostKeyChecking=no` is also a convenience setting, not a recommended production host-verification policy.

Run the playbooks from the `ansible/` directory. Deploy in this order:

```bash
cd ansible

# Install Docker Engine and its Compose/Buildx plugins on all EC2 hosts
ansible-playbook main.yml --ask-vault-pass

# Start the three-member etcd quorum
ansible-playbook etcd.yml --ask-vault-pass

# Deploy and validate the Patroni PostgreSQL nodes
ansible-playbook database.yml --ask-vault-pass

# Configure and validate the HAProxy PostgreSQL write endpoint
ansible-playbook haproxy.yml --ask-vault-pass

# Deploy Redis and the .NET vote worker on backend hosts
ansible-playbook backend.yml --ask-vault-pass

# Deploy the vote and result web applications on frontend hosts
ansible-playbook frontend.yml --ask-vault-pass
```

`etcd.yml` defaults `etcd_initial_cluster_state` to `new` for the first cluster bootstrap. For subsequent runs against the existing etcd cluster, pass `-e etcd_initial_cluster_state=existing`. The database playbook deploys PostgreSQL nodes one at a time, checks Patroni readiness and cluster membership, and does not delete or reinitialize existing PostgreSQL volumes.

## Access the application

After the ALB targets are healthy and the Route 53 record has propagated:

* Vote: `https://<app_url>/` or `https://<app_url>/vote`
* Results: `https://<app_url>/result`

The ALB redirects HTTP to HTTPS. It sends `/result` and `/result/*` to the Node.js service and other application paths to the Flask vote service.

## Repository layout

|Path|Contents|
|-|-|
|`terraformbackend/`|S3 bucket bootstrap for the main Terraform remote state; this stack itself uses local state|
|`terraform/`|VPC, subnets, EC2, security groups, ALB, ACM, Route 53, IAM, generated SSH key and Ansible inventory|
|`terraform/templates/`|Terraform template used to generate the Ansible inventory|
|`ansible/`|Docker setup and deployment playbooks for etcd, Patroni, HAProxy, backend and frontend roles|
|`ansible/templates/`|Environment files, Patroni configuration and HAProxy configuration templates|
|`ansible/group_vars/`|Local Ansible variables; ignored by Git and created by the operator|
|`compose.*.yml`|Per-role Docker Compose definitions copied to EC2 hosts by Ansible|
|`vote/`|Flask voting application, templates, static assets and Dockerfile|
|`worker/`|.NET vote consumer and Dockerfile|
|`result/`|Node.js result application, web assets and Dockerfile|
|`healthchecks/`|Redis and PostgreSQL-related container health checks|
|`Dockerfile.patroni`|Custom PostgreSQL image with Patroni installed|

The Compose files are per-host deployment definitions used by Ansible; there is no root Compose file that starts the complete multi-AZ topology locally. The main deployment path is Terraform followed by Ansible.

## Main limitations

This is an infrastructure and automation learning project, not a production-ready voting platform. The following limitations are conscious scope decisions:

* **Security is not comprehensively addressed.** The project includes basic network separation, TLS at the ALB and SSM-based instance access, but it is not a full security-hardened design. The example database credentials and disabled SSH host-key verification must be revisited before production use. Terraform also generates the EC2 SSH key with `tls_private_key`, so its private material is stored in Terraform state; protect the state and generated key files accordingly.
* **Database replication and read consistency are limited.** Patroni uses asynchronous streaming replication; synchronous replication is not configured. A failover can therefore lose transactions that have not reached the standby. The result service reads directly from the PostgreSQL node in its own AZ, without an alternate read endpoint. Replica lag can also delay the visibility of recently submitted votes.
* **The database write endpoint has a single point of failure.** All worker writes go through one HAProxy EC2 instance. If that host becomes unavailable, the worker's PostgreSQL write path is blocked even if the PostgreSQL nodes remain healthy.
* **Database backups are not configured.** PostgreSQL data is persisted in Docker volumes on EC2 storage, but the project does not provision an automated database backup or restore process. Replication is not a substitute for backups.
* **Application capacity is fixed.** The ALB distributes traffic across the provisioned frontend instances, but there is no EC2 Auto Scaling group or automatic application scaling. Terraform creates a fixed set of hosts based on the configured AZs and instance types.
* **The application is intentionally simple and not performance-optimized.** It is a small workload for demonstrating service communication, container deployment and database availability, not an optimized or load-tested application.
