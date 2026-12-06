# Terraform Interview Cheatsheet (Senior DevOps, Multi-Cloud)

This sheet covers advanced Terraform for a Senior DevOps interview. It focuses on reusable modules, state management and one codebase for many providers. The examples use Amazon Web Services (AWS), Google Cloud Platform (GCP), Cloudflare and Hetzner. Each section starts with a short explanation, then gives the details. Hard terms are in the glossary at the end.

Terraform is an Infrastructure as Code (IaC) tool. You write the desired infrastructure in HashiCorp Configuration Language (HCL). Terraform compares it with the real world and makes the changes.

## Contents

1. [Core workflow](#1-core-workflow)
2. [Providers and multi-provider setups](#2-providers-and-multi-provider-setups)
3. [Language basics: resources, data, variables, outputs, locals](#3-language-basics-resources-data-variables-outputs-locals)
4. [count, for_each and dynamic blocks](#4-count-for_each-and-dynamic-blocks)
5. [Lifecycle and conditions](#5-lifecycle-and-conditions)
6. [Refactoring: moved, import, removed](#6-refactoring-moved-import-removed)
7. [Module design](#7-module-design)
8. [Remote state, locking and secrets](#8-remote-state-locking-and-secrets)
9. [State surgery and drift](#9-state-surgery-and-drift)
10. [Environments: workspaces, directories, Terragrunt](#10-environments-workspaces-directories-terragrunt)
11. [CI/CD and policy as code](#11-cicd-and-policy-as-code)
12. [Testing](#12-testing)
13. [Terraform vs OpenTofu](#13-terraform-vs-opentofu)
14. [Troubleshooting](#14-troubleshooting)
15. [Interview questions](#15-interview-questions)
16. [Glossary](#16-glossary)

---

## 1. Core workflow

Terraform reads the code, the state and the real infrastructure. Then it builds a plan of changes. You review the plan before Terraform applies it.

Flow: `write → init → plan → review → apply`.

| Command | What it does |
|---|---|
| `terraform init` | Downloads providers and modules. Configures the backend. Writes `.terraform.lock.hcl`. |
| `terraform validate` | Checks syntax and types. It does not call cloud APIs. |
| `terraform fmt -recursive` | Formats all files to the standard style. |
| `terraform plan -out=tfplan` | Refreshes state, compares it with the code, saves the plan to a file. |
| `terraform apply tfplan` | Applies exactly the saved plan. Nothing more. |
| `terraform destroy` | Deletes everything in this state. |
| `terraform graph \| dot -Tsvg > graph.svg` | Draws the dependency graph. |
| `terraform show -json tfplan` | Prints the saved plan as JSON, the input for policy tools. |
| `terraform init -upgrade` | Upgrades providers to the newest version that the constraints permit. |
| `terraform plan -refresh-only` | Shows drift only. It replaces the deprecated `terraform refresh`. |
| `terraform console` | Opens a shell to test expressions and functions. |

### How a plan works
- Terraform builds a **Directed Acyclic Graph (DAG)** of resources from references. It runs independent nodes in parallel (default `-parallelism=10`).
- A reference such as `aws_vpc.main.id` creates an implicit dependency. Use `depends_on` only for hidden dependencies, for example an Identity and Access Management (IAM) policy that a resource needs at runtime.
- Plan symbols: `+` create, `-` destroy, `~` update in place, `-/+` replace (destroy then create), `+/-` replace with create first, `<=` read a data source.
- A value that is "known after apply" is not known at plan time. You cannot use it as a `for_each` key or a `count` value.

### Dependency lock file
- `.terraform.lock.hcl` records the exact provider versions and checksums. **Commit it to Git.**
- `required_providers` sets the allowed range. The lock file selects one version in that range.
- Add every Continuous Integration (CI) platform with `terraform providers lock -platform=...`. Otherwise `init` fails on a different OS or CPU.

---

## 2. Providers and multi-provider setups

A provider is a plugin that talks to one API (AWS, GCP, Cloudflare, Hetzner). One root module can use many providers. Aliases let you use the same provider with different regions or accounts.

### One config, four clouds

```hcl
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws        = { source = "hashicorp/aws", version = "~> 6.0" }
    google     = { source = "hashicorp/google", version = "~> 7.0" }
    cloudflare = { source = "cloudflare/cloudflare", version = "~> 5.0" }
    hcloud     = { source = "hetznercloud/hcloud", version = "~> 1.0" }
  }
}

provider "aws" {
  region = "eu-west-1"
  default_tags {
    tags = { "managed-by" = "terraform" }
  }
}

provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1" # CloudFront certificates must be in us-east-1
}

provider "aws" {
  alias  = "prod"
  region = "eu-west-1"
  assume_role {
    role_arn = "arn:aws:iam::111111111111:role/terraform"
  }
}

provider "google" {
  project = "acme-data-prod"
  region  = "europe-west1"
}

provider "cloudflare" {} # reads CLOUDFLARE_API_TOKEN
provider "hcloud" {}     # reads HCLOUD_TOKEN
```

### Cross-provider wiring
Outputs of one provider's resource can feed another provider's resource. Here a Cloudflare Domain Name System (DNS) record points to a Hetzner server.

```hcl
resource "hcloud_server" "api" {
  name        = "api-1"
  server_type = var.hcloud_server_type
  image       = "ubuntu-24.04"
  location    = "fsn1"
}

resource "cloudflare_dns_record" "api" {
  zone_id = var.cloudflare_zone_id
  name    = "api.example.com"
  type    = "A"
  content = hcloud_server.api.ipv4_address
  ttl     = 1 # 1 = automatic
  proxied = true
}

resource "aws_acm_certificate" "cdn" {
  provider          = aws.us_east_1
  domain_name       = "cdn.example.com"
  validation_method = "DNS"
}
```

### Multi-region and multi-account patterns

| Need | Pattern |
|---|---|
| Second AWS region | Provider alias, or the per-resource `region` argument (AWS provider 6.0 and later). |
| Second AWS account | Provider alias with `assume_role`. One alias per account. The per-resource `region` does not help here. |
| Many GCP projects | Set `project` on each resource, or use one alias per project. |
| Same module in many regions | Call the module once per region and pass a different alias in `providers = {}`. |
| Dynamic list of regions | OpenTofu 1.9 and later supports `for_each` on provider blocks (each needs an alias). |

### Providers and modules
- Put `provider` blocks **only in root modules**. A child module that has its own provider block cannot use `count`/`for_each` and is hard to remove.
- A child module declares what it needs in `required_providers`. Use `configuration_aliases` for extra aliases.
- The root passes providers with the `providers` map.

```hcl
# modules/edge/versions.tf
terraform {
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      configuration_aliases = [aws.us_east_1]
    }
  }
}

# root main.tf
module "edge" {
  source = "./modules/edge"
  providers = {
    aws           = aws
    aws.us_east_1 = aws.us_east_1
  }
}
```

### Provider notes for this stack
- **AWS**: use `default_tags` for cost allocation tags. Pin the major version, because a major release has breaking changes.
- **GCP**: enable APIs with `google_project_service`. Use `google-beta` only for beta features.
- **Cloudflare**: v5 of the provider renamed many resources (for example `cloudflare_record` became `cloudflare_dns_record`, `value` became `content`). Cloudflare gives the `tf-migrate` tool for the upgrade.
- **Hetzner**: the `hetznercloud/hcloud` provider covers servers, networks, firewalls, load balancers and volumes.
- **Authentication**: AWS and GCP accept short-lived OpenID Connect (OIDC) credentials. Cloudflare and Hetzner need scoped API tokens (section 11).

---

## 3. Language basics: resources, data, variables, outputs, locals

These blocks are the main parts of every configuration. A clear contract of variables and outputs makes a module easy to reuse.

| Block | Purpose |
|---|---|
| `resource` | Terraform creates, updates and deletes this object. It is in state. |
| `data` | Terraform only reads an existing object (an Amazon Machine Image (AMI), a DNS zone, a Virtual Private Cloud (VPC) that another team owns). |
| `variable` | An input. Set it with `-var`, `*.tfvars`, `TF_VAR_name` or a module argument. |
| `output` | An exported value. Other modules or `terraform_remote_state` read it. |
| `locals` | A named expression inside one module. Use it to remove repetition. |
| `ephemeral` | A value that Terraform uses during the run but never writes to state or plan (Terraform 1.10 and later). |

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment."
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging or prod."
  }
}

locals {
  name_prefix = "${var.project}-${var.environment}"
  common_tags = { project = var.project, env = var.environment }
}
```

- Types: `string`, `number`, `bool`, `list(...)`, `set(...)`, `map(...)`, `object({...})`, `tuple([...])`, `any`.
- `optional(type, default)` lets callers skip object attributes.
- `sensitive = true` hides a value in plan output. **It does not encrypt the value in state.**
- `nullable = false` stops a `null` value. With a default, `null` falls back to the default. Without one, Terraform rejects it.
- Variable precedence (last wins): defaults, `terraform.tfvars`, `*.auto.tfvars`, `-var-file`, `-var`. Environment variables `TF_VAR_*` come before the files.

---

## 4. count, for_each and dynamic blocks

These meta-arguments create many copies of a resource or module. The choice changes the address in state, so it is hard to change later.

| | `count` | `for_each` |
|---|---|---|
| Input | A number | A map or a set of strings |
| Address | `aws_iam_user.u[0]` | `aws_iam_user.u["alice"]` |
| Remove a middle item | Later items shift index, so Terraform replaces them | Only that key is destroyed |
| Best use | On/off switch (`0` or `1`), identical copies | Named, different items |
| Plan-time rule | The number must be known at plan | The keys must be known at plan |

```hcl
# count: index-addressed. Remove "b" and "c" shifts to index 1 -> destroy/recreate.
resource "aws_iam_user" "by_count" {
  count = length(var.users) # ["a", "b", "c"]
  name  = var.users[count.index]
}

# for_each: key-addressed. Remove "b" and only "b" is destroyed.
resource "aws_iam_user" "by_key" {
  for_each = toset(var.users)
  name     = each.key
}
```

**The index-shift problem**: with `count`, a list change moves objects to new addresses. Terraform destroys and recreates them. For databases or DNS records this causes an outage. Use `for_each` with stable keys. To migrate, add `moved` blocks from `[0]` to `["key"]` (section 6).

### dynamic blocks
A `dynamic` block generates repeated nested blocks (for example `ingress` rules). Use it for input-driven lists. Do not use it to hide simple, static config.

```hcl
resource "aws_security_group" "web" {
  name   = "web"
  vpc_id = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

Useful expressions:
- `for` expressions: `[for s in var.list : upper(s)]` and `{ for k, v in var.map : k => v if v.enabled }`.
- `merge()`, `lookup()`, `try()`, `coalesce()`.
- `flatten()` turns nested maps into a flat `for_each` map.

---

## 5. Lifecycle and conditions

The `lifecycle` block changes how Terraform replaces or protects one resource. Conditions stop a bad plan before it reaches production.

| Argument | What it does | Typical use |
|---|---|---|
| `create_before_destroy` | Creates the replacement first, then deletes the old object | Launch templates, certificates, zero-downtime swaps. Names must be unique (`name_prefix`). |
| `prevent_destroy` | Fails any plan that destroys the resource | Production databases, state buckets, Key Management Service (KMS) keys. It does not help if you delete the block from code. |
| `ignore_changes` | Ignores drift on the listed attributes | Autoscaler-managed `desired_count`, tags that another tool sets. |
| `replace_triggered_by` | Replaces the resource when another resource or attribute changes | Recreate instances when a launch template or config changes. |
| `precondition` / `postcondition` | Checks assumptions before or after a change | "The AMI must be for x86_64", "the bucket must have versioning". |

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.app.id
  instance_type = var.instance_type

  lifecycle {
    create_before_destroy = true
    replace_triggered_by  = [aws_launch_template.app.latest_version]
    precondition {
      condition     = data.aws_ami.app.architecture == "x86_64"
      error_message = "The AMI must be x86_64."
    }
  }
}
```

- A `check` block runs an assertion after each plan and apply (for example an HTTP health check). A failure gives a warning, not an error.
- `-replace=ADDRESS` forces one replacement. It replaces the old `terraform taint`.

---

## 6. Refactoring: moved, import, removed

These blocks change state through code, so the change goes through review and the normal plan. Use them instead of manual `state` commands where possible.

| Block | What it does | Old command |
|---|---|---|
| `moved` | Changes a resource address without destroy/create | `terraform state mv` |
| `import` | Adopts an existing object into state | `terraform import` |
| `removed` | Removes an object from state, with or without destroy (Terraform 1.7 and later) | `terraform state rm` |

```hcl
moved {
  from = aws_iam_user.by_count[0]
  to   = aws_iam_user.by_key["alice"]
}

import {
  to = aws_s3_bucket.legacy
  id = "legacy-bucket-name"
}

removed {
  from = aws_instance.old
  lifecycle {
    destroy = false
  }
}
```

- `terraform plan -generate-config-out=generated.tf` writes HCL for `import` targets. Clean it up before you commit.
- `import` blocks accept `for_each` (Terraform 1.7 and later). Use it to adopt many objects at once.
- Config generation does not work with `for_each` imports. Write the resource block yourself, or generate one instance as a template.
- Keep `moved` blocks in a module for a few releases. Callers on old versions need them to upgrade without replacement.

---

## 7. Module design

A module is a directory of `.tf` files with inputs and outputs. Good modules give teams one tested way to build a thing. Bad modules add layers that nobody understands.

### Module types
- **Root module**: the directory where you run `terraform`. It has the backend, the providers and one state.
- **Child module**: called with a `module` block. It has no backend and no provider blocks.
- **Composition**: a root module (or a thin "stack" module) calls small modules and connects their outputs to inputs.

### The contract
- **Inputs**: few, typed, with `description` and `validation`. Give safe defaults (encryption on, public access off).
- **Outputs**: IDs, Amazon Resource Names (ARNs), endpoints that callers need. Output the whole object only when needed.
- **Versions**: `required_version` and `required_providers` with a minimum, not an exact pin. The root pins exact versions.
- **Files**: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`, `examples/`, `tests/`.

### Sources and versioning

```hcl
module "vpc" {
  source  = "app.terraform.io/acme/vpc/aws" # private registry
  version = "~> 2.1"
  cidr    = "10.10.0.0/16"
}

module "eks" {
  source = "git::https://github.com/acme/tf-modules.git//eks-cluster?ref=v2.3.1"
}
```

- Use Semantic Versioning (SemVer). A breaking input or output change needs a new major version.
- Pin Git sources to a tag (`?ref=v2.3.1`), never to a branch.
- Public registry modules (for example `terraform-aws-modules`) save time. Read the code and pin the version.
- Generate docs with `terraform-docs`. Run `tflint` and `terraform test` in the module CI.

### When NOT to make a module
- The module only wraps one resource and passes every argument through.
- Only one caller uses it, and no second caller is planned.
- Callers need so many flags that the module becomes a second, worse API.
- The abstraction hides important differences between clouds. A "universal VM" module for AWS, GCP and Hetzner usually fails. Share conventions (naming, tags/labels, outputs) instead.

### Repo layout per environment

```text
infra/
├── modules/                  # reusable, versioned, no provider blocks
│   ├── vpc/
│   ├── eks-cluster/
│   └── cf-zone/
└── live/
    ├── aws/
    │   ├── prod/network/     # one root module = one state
    │   ├── prod/eks/
    │   └── staging/network/
    ├── gcp/prod/bigquery/
    ├── cloudflare/zones/
    └── hetzner/prod/
```

- Split state by **blast radius** and **change rate**: network, cluster, data, apps, DNS. A small state plans faster and a bad apply breaks less.
- Keep environments in separate directories, separate state and, for AWS, separate accounts.
- Use the same practices in all clouds: naming scheme, tag and label keys, CI pipeline, policy checks and module layout.

---

## 8. Remote state, locking and secrets

State maps each resource address to a real object ID and its attributes. Remote state lets a team share it. Locking stops two applies from changing the same state at the same time.

### S3 backend (AWS)

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tfstate-prod"
    key          = "network/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true # S3-native lock (Terraform >= 1.10)
  }
}
```

| Lock method | Status |
|---|---|
| `use_lockfile = true` | S3-native lock file next to the state. Experimental in 1.10, the recommended method from 1.11. |
| `dynamodb_table` | DynamoDB lock table. Deprecated since 1.11. Removal is planned for a future minor version. Check the docs for your version. |
| Both together | Permitted, to migrate safely from DynamoDB to the lock file. |

State bucket settings: versioning on, server-side encryption with KMS (SSE-KMS), public access blocked, a strict bucket policy, access logs. Keep it in a separate account if possible.

### GCS backend (GCP)

```hcl
terraform {
  backend "gcs" {
    bucket = "acme-tfstate-prod"
    prefix = "data-platform"
  }
}
```

- Google Cloud Storage (GCS) locks natively. You do not need an extra table.
- Turn on object versioning. Use a customer-managed encryption key if policy requires it.
- Cloudflare and Hetzner resources need a backend too. Keep their state in the S3 or GCS backend you already use.

### Backend tips
- Use a partial config: `terraform init -backend-config=env/prod.s3.tfbackend`. Backend blocks cannot use variables.
- `terraform init -migrate-state` moves state to a new backend. `-reconfigure` ignores the old one.
- HCP Terraform (HashiCorp Cloud Platform Terraform, formerly Terraform Cloud) stores and locks state for you. Other TACOS (Terraform Automation and Collaboration Software, section 11) do the same.

### Reading other states

- `data "terraform_remote_state"` reads the outputs of another state (for example `outputs.private_subnet_ids`).
- `terraform_remote_state` needs read access to the **whole** state file, including secrets in it.
- A safer option: read the real object with a data source (`data "aws_vpc"` by tag), or publish values to AWS Systems Manager (SSM) Parameter Store.

### Secrets in state
State stores every attribute in plain text, including `sensitive` values and generated passwords. Treat the state file as a secret.

- Restrict IAM access to the state bucket. Encrypt it with KMS. Turn on access logs.
- Do not output secrets. Do not put secrets in `*.tfvars` in Git.
- Let the cloud own the secret. For example, Amazon RDS (Relational Database Service) `manage_master_user_password = true` keeps the password in Secrets Manager.
- Use ephemeral resources and write-only arguments (`*_wo`, Terraform 1.11 and later). The value goes to the API but never into state.

```hcl
ephemeral "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/db/master"
}

resource "aws_db_instance" "main" {
  # ...
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db.secret_string
  password_wo_version = 1 # increase to rotate
}
```

- OpenTofu 1.7 and later can encrypt state on the client side. Terraform relies on encryption in the backend.

---

## 9. State surgery and drift

Sometimes state and reality disagree. Fix it with plan-based blocks first (section 6). Use these commands only when you must, and back up state before.

```bash
terraform state list
terraform state show 'aws_iam_user.by_key["alice"]'
terraform state mv aws_s3_bucket.logs module.logging.aws_s3_bucket.this
terraform state rm aws_instance.old            # forget, do not destroy
terraform import aws_s3_bucket.legacy legacy-bucket-name
terraform plan -replace='aws_instance.app'     # force recreate (replaces taint)
terraform state pull > backup.tfstate
terraform force-unlock <LOCK_ID>
terraform plan -refresh-only                   # show drift only
terraform apply -refresh-only                  # accept drift into state
terraform plan -detailed-exitcode              # 0 = no changes, 1 = error, 2 = changes
```

### Safe surgery checklist
1. Stop CI applies for this state.
2. Run `terraform state pull > backup.tfstate`.
3. Make the change.
4. Run `terraform plan`. It must show **no changes** (or only the expected change).
5. Record what you did in the Pull Request (PR) or the incident ticket.

### Drift detection
Drift is a difference between state and the real infrastructure. It usually comes from manual console changes or other tools.

- Run `terraform plan -detailed-exitcode` on a schedule (for example nightly) for each state. Exit code `2` means drift. Send an alert.
- Then decide: revert the manual change (`apply`), or accept it (`apply -refresh-only`, then update the code).
- Remove the cause: read-only console access in production, and all changes through the pipeline.

---

## 10. Environments: workspaces, directories, Terragrunt

You need the same infrastructure in dev, staging and prod with small differences. Pick a pattern that keeps environments isolated and the differences visible.

| | CLI workspaces | Directory per environment |
|---|---|---|
| State | One backend, one state per workspace | One backend config per directory |
| Differences | `terraform.workspace` in code, `-var-file` | Different `tfvars` or module arguments per directory |
| Isolation | Same backend and same credentials | Separate backend, account and role possible |
| Risk | Apply to the wrong workspace by mistake | More files to maintain |
| Good for | Short-lived copies (feature branches, tests) | Long-lived environments (dev, staging, prod) |

- HashiCorp itself does not recommend CLI workspaces for strong environment isolation. HCP Terraform "workspaces" are a different concept: one workspace equals one state with its own settings.

### Terragrunt or not
Terragrunt is a thin wrapper around Terraform/OpenTofu. It generates backend and provider config and runs many root modules in dependency order.

| Use Terragrunt when | Avoid it when |
|---|---|
| Many accounts, regions and states with the same layout | A few states that plain Terraform handles well |
| You want DRY (Don't Repeat Yourself) backend and provider blocks | The team does not know it, and nobody will own it |
| You need ordered runs across states (`dependency` blocks) | You already use a TACOS that handles stacks and dependencies |

Plain-Terraform alternatives: a small wrapper script, `-backend-config` files, and the CI matrix.

---

## 11. CI/CD and policy as code

Terraform must run from a Continuous Integration and Continuous Delivery (CI/CD) pipeline, not from laptops. The pipeline gives review, audit and one set of credentials.

### Standard flow
1. Open a PR. CI runs `fmt -check`, `validate`, `tflint`, security scans and `plan`.
2. CI posts the plan summary to the PR. A human reviews the plan, not only the code.
3. After merge, CI applies **the saved plan file** from the same commit. If state changed, re-plan and approve again.
4. Production applies need a manual approval gate (for example a GitHub environment with required reviewers).

### Tools

| Tool | Notes |
|---|---|
| **Atlantis** | Self-hosted. PR comments `atlantis plan` / `atlantis apply`. Locks a directory per PR. |
| **TACOS** (Terraform Automation and Collaboration Software) | HCP Terraform, Terraform Enterprise, Spacelift, env0, Scalr. Managed state, runs, policies, drift detection. |
| **GitHub Actions / GitLab CI** | Plain pipeline. You build locking per directory, plan comments and approvals yourself. |

### Authentication with OIDC
OpenID Connect (OIDC) lets the CI job get short-lived cloud credentials. No long-lived keys sit in CI secrets.

```yaml
permissions:
  id-token: write # needed for OIDC
  contents: read
jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111111111111:role/tf-plan
          aws-region: eu-west-1
      - uses: hashicorp/setup-terraform@v3
      - run: terraform init -input=false
      - run: terraform plan -input=false -lock-timeout=5m -out=tfplan
```

- **AWS**: an IAM role trusts the CI OIDC provider. Limit the `sub` claim to the repo and branch or environment.
- **GCP**: Workload Identity Federation maps the CI token to a service account (`google-github-actions/auth`).
- Use two roles: a read-only **plan** role for PRs and a write **apply** role only for the main branch.
- Cloudflare and Hetzner providers authenticate with API tokens. Store scoped tokens in the CI secret store or Vault and rotate them.

### Policy as code and scanners

| Tool | What it checks |
|---|---|
| **OPA / Conftest** | Open Policy Agent (OPA) rules in Rego. Conftest runs them on `plan.json`. |
| **Sentinel** | HashiCorp policy language. Runs in HCP Terraform and Terraform Enterprise (paid tiers). |
| **Checkov** | Many built-in security rules. Scans HCL and plan JSON. |
| **Trivy** (`trivy config`) | Misconfiguration scanner. tfsec is deprecated and its checks now live in Trivy. |
| **tflint** | Linter. Finds invalid instance types, unused declarations and naming problems. Has provider rulesets. |
| **Infracost** | Shows the monthly cost change of a plan in the PR. Useful for FinOps reviews. |

Examples of policies: no public S3 buckets, encryption on, required tags/labels, allowed regions, no `0.0.0.0/0` on SSH, deletion protection on production databases.

---

## 12. Testing

Terraform tests catch errors before they reach a real environment. Use cheap checks on every commit and real deployments less often.

| Level | Tool | Cost |
|---|---|---|
| Static | `terraform fmt -check`, `terraform validate`, `tflint`, Trivy, Checkov | Seconds, no cloud |
| Unit | `terraform test` with `command = plan` and mock providers | Seconds, no cloud |
| Integration | `terraform test` with `command = apply`, or Terratest (Go) | Minutes, real resources, then destroy |
| Runtime | `check` blocks, scheduled drift plans | Continuous |

```hcl
# tests/bucket.tftest.hcl
mock_provider "aws" {}

variables {
  environment = "dev"
}

run "bucket_name_has_prefix" {
  command = plan

  assert {
    condition     = startswith(aws_s3_bucket.logs.bucket, "acme-dev-")
    error_message = "Bucket name must start with the environment prefix."
  }
}
```

- `terraform test` finds `*.tftest.hcl` files in the module root and in `tests/`.
- An `apply` test creates real resources and destroys them at the end. Run it in a sandbox account.
- Mock providers (Terraform 1.7 and later) return fake values, so plan tests need no credentials.

---

## 13. Terraform vs OpenTofu

The license change in 2023 split the tool into two projects. Interviewers often ask which one to choose and why.

| | Terraform | OpenTofu |
|---|---|---|
| Owner | HashiCorp (an IBM company since February 2025) | Linux Foundation; Cloud Native Computing Foundation (CNCF) sandbox project since 2025 |
| License | Business Source License (BSL) 1.1 from version 1.6. 1.5.x was the last Mozilla Public License (MPL) 2.0 release. | MPL 2.0 (open source) |
| Compatibility | Reference implementation | Fork of 1.5.x. Mostly compatible HCL, state and providers. |
| Own features | HCP Terraform integration, Stacks, Sentinel | Client-side state encryption (1.7), `for_each` on provider blocks (1.9) |

- The BSL restricts products that compete with HashiCorp. Internal use for your own infrastructure is permitted.
- Migration is usually simple at first: replace the binary and run `tofu init`. Gaps grow over time, so test before you switch.
- Choose on facts: license policy of the company, the TACOS you use, and the features you need.

---

## 14. Troubleshooting

Most problems come from locks, versions, unknown values or dependency cycles. Turn on logs first if the error is not clear.

- Set `TF_LOG=DEBUG` (levels: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`). Set `TF_LOG_PATH=./tf.log` to write to a file.
- Set `TF_LOG_CORE` or `TF_LOG_PROVIDER` to log only Terraform core or only providers.

| Symptom | Likely cause | Fix |
|---|---|---|
| `Error acquiring the state lock` | Another run is active, or a run crashed | Check CI for a running job. If none, run `terraform force-unlock <LOCK_ID>`. |
| `Inconsistent dependency lock file` | Lock file and `required_providers` disagree | Run `terraform init -upgrade`. Commit the new lock file. |
| `no available releases match the given constraints` | Two modules require incompatible provider versions | Run `terraform providers`. Relax the constraint in a module. |
| `Cycle: ...` | Two resources reference each other | Use `terraform graph`. Split inline rules into separate resources (for example `aws_vpc_security_group_ingress_rule`). Check `create_before_destroy` chains. |
| `Invalid for_each argument` / "known only after apply" | Keys depend on a value created in the same run | Use static keys from variables. Or apply in two steps with `-target` (as an exception only). |
| Plan always shows the same change | Provider normalizes a value, or another system changes it | Fix the value in code to the normalized form, or use `ignore_changes`. |
| Resources replaced after a list change | `count` index shift | Move to `for_each` with `moved` blocks. |
| API rate limit / throttling | Too many parallel calls | Lower `-parallelism`. Split the state. |
| `Error: Unsupported attribute` after upgrade | A major provider version changed the schema | Read the upgrade guide. Pin the old major version until you migrate. |

---

## 15. Interview questions

**1. How do you structure Terraform for AWS, GCP, Cloudflare and Hetzner in one company?**
One `modules/` area and one `live/` tree per cloud and environment. Each root module has its own state, sized by blast radius. All clouds share naming, tags/labels, CI, policy checks and the module layout. I do not build a "universal" cross-cloud module, because the clouds are too different.

**2. `count` or `for_each`? When does the choice hurt?**
`count` addresses items by index. Removing a middle item shifts later items, and Terraform replaces them. `for_each` uses stable keys. I use `count` only as a `0`/`1` switch. To migrate, I add `moved` blocks so nothing is recreated.

**3. How do you design a reusable module?**
Small scope, typed inputs with validation, safe defaults, useful outputs, no provider blocks. Versioned with SemVer tags, documented with `terraform-docs`, tested with `terraform test`. Trade-off: more flags make it more flexible but harder to change, so I prefer a few opinionated options.

**4. Your state lock is stuck in the middle of a production incident. What do you do?**
First I confirm that no run is active (CI jobs, colleagues). A forced unlock during a live apply can corrupt state. Then I run `terraform force-unlock <LOCK_ID>`, back up state with `state pull`, and run a plan to check the result.

**5. How do you move from DynamoDB locking to S3-native locking?**
Upgrade Terraform to a version that supports `use_lockfile`. Set `use_lockfile = true` together with `dynamodb_table` for one release cycle, then remove `dynamodb_table`. Run `terraform init -reconfigure` in each root. The state file itself does not move.

**6. Someone changed a security group in the console. How do you find and handle it?**
A scheduled `plan -detailed-exitcode` reports exit code `2`. I check whether the change was an emergency fix. If it is valid, I add it to code and run `apply -refresh-only`. If not, I apply to revert it. Then I reduce console write access.

**7. How do you keep secrets out of state?**
State always contains resource attributes, so I protect it: KMS encryption, strict IAM, access logs. I let the cloud generate and hold secrets (RDS managed password in AWS Secrets Manager). With Terraform 1.11 and later, I use ephemeral resources and write-only arguments, so the value never enters state.

**8. Workspaces or directories for environments?**
Directories for long-lived environments. They give separate backends, accounts and credentials, and the differences are visible in code. CLI workspaces share one backend and one set of credentials, so a mistake can hit prod. I use workspaces only for short-lived copies.

**9. Describe a safe CI/CD flow for Terraform.**
Plan on every PR with a read-only OIDC role, post the plan, run policy checks. After review and merge, apply the saved plan with a separate apply role and a manual gate for prod. Lock per directory so two PRs cannot apply the same state. Atlantis or a TACOS gives this with less custom code.

**10. How do you adopt 200 manually created Cloudflare DNS records?**
I generate config for one record with `plan -generate-config-out` to get the shape. Then I write a `for_each` resource over a map and one `import` block with the same `for_each`. I apply and confirm a plan with no changes. Then I lock down manual edits in the Cloudflare dashboard.

**11. Terraform or OpenTofu for a new platform?**
Both work for internal use. OpenTofu gives an open-source license, state encryption and provider `for_each`. Terraform gives HCP Terraform, Sentinel and the newest HashiCorp features. I decide on company license policy, the TACOS we use and the features we need, then test both in CI.

**12. A plan wants to replace a production database. What do you check?**
Which attribute forces replacement (`# forces replacement` in the plan). Often it is a provider upgrade, a name change or a `count` shift. I stop the apply and fix the cause with `moved`, `ignore_changes` or a code change. `prevent_destroy` on the database stops such an apply.

---

## 16. Glossary

- **Blast radius**: how much infrastructure one bad change can break. Smaller states give a smaller blast radius.
- **Backend**: where Terraform stores state and how it locks it (S3, GCS, HCP Terraform).
- **BSL (Business Source License)**: a source-available license. It limits use in competing products.
- **CNCF (Cloud Native Computing Foundation)**: the Linux Foundation group that hosts Kubernetes, Prometheus and OpenTofu.
- **Child module / root module**: a root module is where you run Terraform. A child module is called from it.
- **DAG (Directed Acyclic Graph)**: the dependency graph that Terraform builds. It has no cycles.
- **Data source**: a read-only lookup of an object that Terraform does not manage.
- **Drift**: a difference between state and the real infrastructure.
- **Ephemeral resource / value**: a value used during a run but never stored in plan or state.
- **HCL (HashiCorp Configuration Language)**: the language of `.tf` files.
- **IaC (Infrastructure as Code)**: managing infrastructure through versioned code instead of manual changes.
- **KMS (Key Management Service)**: the cloud service that holds encryption keys.
- **Lock file**: `.terraform.lock.hcl`. It pins exact provider versions and checksums.
- **MPL (Mozilla Public License)**: an open-source license. Terraform used it before version 1.6.
- **OIDC (OpenID Connect)**: an identity protocol. CI uses it to get short-lived cloud credentials.
- **OPA (Open Policy Agent)**: a general policy engine. Policies are written in Rego.
- **Provider**: a plugin that turns HCL resources into API calls for one platform.
- **Provider alias**: a second configuration of the same provider (another region or account).
- **State**: the file that maps resource addresses to real object IDs and attributes.
- **TACOS (Terraform Automation and Collaboration Software)**: platforms that run Terraform for teams.
- **Terragrunt**: a wrapper that generates backend and provider config and runs many root modules.
- **Workspace**: a named state for one configuration. In HCP Terraform, a workspace is one state with its own settings.
- **Write-only argument**: a resource argument (`*_wo`) that Terraform sends to the API but does not save in state.
