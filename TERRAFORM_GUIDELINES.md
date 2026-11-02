# Terraform Development Guidelines

> **Status:** Draft — supersedes the earlier "Terraform Development Guidelines" wiki page.
> **Sources:** HashiCorp official Terraform docs, AWS Prescriptive Guidance ("Best Practices for Using the Terraform AWS Provider," Aug 2025), internal PDS/PDC Terraform guidelines document, and PDS/PDC conventions. Full citations at the bottom.

Terraform is mandatory for all AWS infrastructure — it documents deployments as code, makes them reproducible, and enables continuous deployment via OIDC.

Two compliance tiers apply to all PDS/PDC repos:

- **Must-Have** — required on every PR. Enforced via code review and `scripts/validate_terraform.py` (see [Enforcement](#enforcement)).
- **Should-Have** — recommended; improvement backlog, not a merge blocker.

---

## Architecture overview

| Layer | Repo | Visibility | Owns |
|---|---|---|---|
| Shared infra | `pdc-cds-infra` | Public | Cognito, CloudFront, shared security groups |
| Shared IAM | `pds-mcp-infra` | Private | Org-wide IAM roles and infra policies |
| Application | Each app repo (e.g. `registry`, `nucleus`) | Public | App-specific resources and IAM policies |
| Deployment config | `<repo>-deploy` | Private (JPL Enterprise GitHub) | Per-venue `.tfvars`, secrets, GitHub Actions wiring |

**How repos talk to each other:** `pdc-cds-infra` and app repos publish outputs to SSM under `/pds/<component>/...`. Consuming repos read from SSM. No repo reads another repo's Terraform state directly.

**Multi-environment:** `venue` (dev/test/prod) and `tenant` are variables on one module — never copy-paste a repo per environment. Deployment parameters that must stay private (ARNs, account IDs, secrets) belong in the corresponding `<repo>-deploy` private repo, not in the public repo's `.tf` files.

**Modules (`pds-tf-modules`):** All shared, reusable AWS resource modules live in `NASA-PDS/pds-tf-modules`. This is the org's approved cybersecurity baseline for resources such as S3 buckets and EC2 instances — do not create these resource types directly with raw `aws_*` resources (see P20, P21).

---

## Must-Have checklist

Check IDs use three prefixes reflecting the origin of each requirement:

| Prefix | Meaning |
|--------|---------|
| **T** | Terraform/HashiCorp code conventions — how to structure and write `.tf` files |
| **A** | AWS/infrastructure best practices — how to design and secure infrastructure |
| **P** | PDS/PDC-specific requirements — org conventions and cybersecurity mandates |

### Terraform / HashiCorp code conventions (T-series)

| ID | Requirement | Why | Reference |
|----|-------------|-----|-----------|
| T1 | `terraform/` at repo root; shared/singleton infra only in `pdc-cds-infra` | Standard module entry point; prevents duplicate singletons | HashiCorp module structure |
| T2 | `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md` all present | Standard structure every engineer expects | HashiCorp module structure |
| T3 | Provider config in `providers.tf` only; reusable modules never declare a provider block | Lets callers control provider version and config | HashiCorp provider docs |
| T4 | `modules/` kept flat (1–2 levels); no module that just wraps a single resource | Avoid abstraction for its own sake | HashiCorp module design |
| T8 | State files, real `.tfvars`, `.terraform/` in `.gitignore` | Keeps secrets and generated files out of git | HashiCorp best practices |
| T9 | `required_version` + `required_providers` with `~>` pin | Reproducible builds; blocks unexpected major bumps | HashiCorp version constraints |
| T10 | `.terraform.lock.hcl` committed for every root module | Pins provider checksums for all platforms | HashiCorp lock files |
| T11 | Every variable and output has a `type` and `description`; no silent defaults for env-specific values | Makes modules self-documenting and safe to call | HashiCorp variable docs |
| T14 | `snake_case`, singular, non-redundant resource names | Consistent, grep-friendly naming | HashiCorp style guide |
| T16 | Cross-repo module sources pinned to a tag or commit ref — never a default branch | Prevents silent breakage when upstream changes | HashiCorp module sources |

### AWS / infrastructure best practices (A-series)

| ID | Requirement | Why | Reference |
|----|-------------|-----|-----------|
| A5 | `backend.tf` (S3) on every deployable module — no local-state exceptions | Remote state enables team collaboration and CI | AWS Prescriptive Guidance |
| A7 | State locking enabled (`use_lockfile = true` or DynamoDB table wired) | Prevents concurrent apply corruption | Terraform + AWS docs |
| A12 | No hardcoded secrets, ARNs, or account IDs in committed `.tf` files — use variables or SSM | Avoids credential exposure and account coupling | AWS security best practices |
| A17 | AWS auth via assumed IAM role / OIDC only — no static long-lived keys | Static keys are a credential-leak risk | AWS IAM best practices |
| A18 | Terraform execution role follows least privilege | Limits blast radius if the role is compromised | AWS IAM best practices |

### PDS/PDC requirements (P-series)

| ID | Requirement | Why |
|----|-------------|-----|
| P6 | State bucket = `pds-<venue>-infra`, config supplied via `backend-<venue>.hcl` | One consistent naming scheme across all venues |
| P13 | Cross-component interfaces published via `/pds/<component>/...` SSM convention | Decouples repos without sharing state files |
| P15 | `default_tags` block with mandatory keys: `tenant`, `venue`, `component`, `managedby`, `cicd` — all lowercase, real values not placeholders. `managedby` must be the responsible **person's** email; a team email is acceptable only when `cicd` reflects actual GitHub automation | Required by PDS AWS Resource Tagging Strategy; drives cost allocation and compliance reporting |
| P19 | All `aws_iam_*` resources in a standalone `terraform/iam/` root module with its own state — never mixed into component resources | IAM is higher blast-radius; isolating it gates apply to privileged credentials only |
| P20 | All S3 buckets created via `pds-tf-modules//terraform/modules/s3/bucket` — never `resource "aws_s3_bucket"` directly | Enforces org cybersecurity baseline: AES-256 at rest, public-access blocks, SSL-only policy, `BucketOwnerEnforced` controls |
| P21 | All EC2 instances created via `pds-tf-modules//terraform/modules/ec2` — never `resource "aws_instance"` or `resource "aws_launch_template"` directly | Enforces org cybersecurity baseline: encrypted EBS root, MCP-approved AMI, MCP SSM/CloudWatch profile, no public IP |
| P22 | Cognito user pool users, groups, and group memberships are NOT managed in Terraform | Multiple modules contribute to one shared user pool — Terraform would cause modules to overwrite each other's contributions (see [Cognito user pool management](#cognito-user-pool-management)) |
| P23 | For every `backend-<venue>.hcl`, commit a matching `tfvars/<venue>.tfvars.example` to the public repo showing required variable names with placeholder values | Engineers cloning the repo know exactly which variables to supply; real values with secrets stay in the private `<repo>-deploy` repo or local gitignored `.tfvars` files |
| P24 | all resources name must be prefixed with `pds-` | this is to have a clear delineation between resources created for the PDS system and other System Administration resources. |
| P25 | All IAM role names must use the pattern `pds-<application>-<role-purpose>` | Enables the deployment instance to scope `iam:GetRole`, `iam:PassRole`, and related actions to a predictable prefix (e.g. `arn:aws:iam::*:role/pds-nucleus-*`) rather than granting `Resource: "*"` — see [IAM role naming](#iam-role-naming-p25) |
| P36 | Resource names, module names, and Terraform identifiers must not include NASA platform-specific names such as `mcp` or `scip` | Platform names in identifiers couple code to a specific hosting environment and become misleading if resources migrate; name things by what they do, not where they run — see [Platform-neutral naming](#platform-neutral-naming-p36) |
| P37 | No resource is publicly reachable by default: no public IPs, no public service endpoints, no `0.0.0.0/0` ingress. The bastion host is the only sanctioned entry point; any other exception is documented at the call site | A reachable-but-authenticated endpoint is still discoverable and attackable from the internet; private-by-default removes the exposure entirely — see [Private access and DNS](#private-access-and-dns-p37-p38-p39) |
| P38 | DNS records for internal hosts (EC2 instances behind the bastion, OpenSearch, other VPC-only services) live only in a Route 53 **private** hosted zone, never in a public zone | A public-zone record resolves from anywhere (`nslookup`, `dig`) and discloses the private IP and the existence of the host; a private zone only answers queries from associated VPCs — see [Private access and DNS](#private-access-and-dns-p37-p38-p39) |
| P39 | OpenSearch domains are VPC-attached (`vpc_options`), with no public endpoint; clients reach them through a custom endpoint whose name lives in the private hosted zone | A domain without `vpc_options` gets an internet-facing endpoint, and AWS cannot convert it to a VPC domain later; fine-grained access control alone still leaves it findable online. A VPC domain's AWS-generated hostname also resolves publicly (to private IPs), so clients use the private-zone name — see [Private access and DNS](#private-access-and-dns-p37-p38-p39) |

---

## Should-Have checklist

### Standard recommendations

| ID | Recommendation |
|----|----------------|
| S1 | Real CI: blocking `fmt`/`validate`, `plan` posted on PR, `apply` gated behind approval via OIDC |
| S2 | TFLint (AWS ruleset) + Checkov in CI, non-blocking to start |
| S3 | Client-side pre-commit hooks: `fmt`, `tflint`, `checkov` |
| S4 | Module README input/output tables generated with `terraform-docs` |
| S5 | `examples/` directory for any module reused by more than one consumer |
| S10 | CloudTrail logging + alerting on Terraform state buckets |
| S11 | Sentinel/Checkov policy-as-code to auto-enforce tagging, naming, locking |
| S13 | Central tags module with explicit per-resource tagging for resource types `default_tags` doesn't cover reliably (IAM policy attachments, ASG-launched EC2 instances, launch templates, ENIs, security groups) |

### PDS/PDC-specific recommendations

| ID | Recommendation |
|----|----------------|
| S6 | Rebuild `template-repo-java` / `template-repo-python` `terraform/` dirs to reflect Must-Haves |
| S7 | Retire tutorial-boilerplate stub repos; consolidate `validate*` environment duplicates |
| S8 | Tag `pds-tf-modules` modules with semver; move toward `terraform-aws-<name>` naming |
| S9 | Promote `pdc-cds-infra`'s `cloudfront/pds-main` into `pds-tf-modules` as a reusable module |
| S12 | PR template includes a Terraform reviewer checklist mirroring the validator's "not statically checked" list |

---

## Code examples

### Root module layout (T2, A5, P6, P23)

```
terraform/
├── main.tf              # resources and calls to local modules
├── variables.tf         # all inputs — typed and described
├── outputs.tf           # all outputs — described
├── versions.tf          # required_version + required_providers
├── providers.tf         # provider "aws" block (root modules only)
├── backend.tf           # empty backend "s3" {} block
├── backend-dev.hcl      # bucket/key/region — committed; never contains credentials (P6)
├── backend-test.hcl
├── backend-prod.hcl
├── README.md
├── tfvars/
│   ├── dev.tfvars.example   # committed — variable names + placeholder values (P23)
│   ├── test.tfvars.example
│   └── prod.tfvars.example
└── modules/             # local nested modules, kept flat (T4)
    └── <name>/
```

**What lives where:**

| File | Committed to public repo? | Where real values go |
|---|---|---|
| `backend-<venue>.hcl` | Yes — bucket name and state key are not credentials | n/a; nothing sensitive |
| `tfvars/<venue>.tfvars.example` | Yes — shows variable names with placeholder values | n/a; no real values |
| `tfvars/<venue>.tfvars` | No — gitignored (T8) | `<repo>-deploy` private repo |

### Variables files (P23)

Commit `.example` files that document every required variable. Engineers copy the file, fill in real values, and keep the copy in the private `<repo>-deploy` repo (or gitignore it locally).

```hcl
# tfvars/dev.tfvars.example — copy to dev.tfvars in <repo>-deploy and fill in real values
tenant         = "en"
venue          = "dev"
component_name = "registry"
managed_by     = "<your-email@jpl.nasa.gov>"
```

The `.example` file must list every variable that has no default (or whose default is intentionally wrong for the env). It must never contain real ARNs, account IDs, or secrets — those belong in the gitignored `.tfvars`.

### Backend (A5, A7, P6)

```hcl
# backend.tf — committed, no environment-specific values
terraform {
  backend "s3" {}
}
```

```hcl
# backend-dev.hcl — per venue, committed to git
bucket       = "pds-dev-infra"
key          = "registry/opensearch_serverless.tfstate"
region       = "us-west-2"
use_lockfile = true   # native S3 locking (Terraform >= 1.10)
encrypt      = true
```

```sh
terraform init -backend-config=backend-dev.hcl
```

**Why `backend-<venue>.hcl` is committed, not gitignored:** the backend block can't use variables or expressions — bucket/key/region have to come from somewhere at `init` time, and partial configuration via `-backend-config=<file>` is Terraform's documented mechanism for supplying them (see [Backend Configuration](https://developer.hashicorp.com/terraform/language/backend)). HashiCorp's warning about `-backend-config` leaking values into `.terraform/` and plan files is specifically about *credentials*:

> We recommend using environment variables to supply credentials and other sensitive data. If you use `-backend-config` or hardcode these values directly in your configuration, Terraform will include these values in both the `.terraform` subdirectory and in plan files. This can leak sensitive credentials.

A bucket name, state key, and region are not credentials — nothing in `backend-<venue>.hcl` should ever be an `access_key`, `secret_key`, `profile`, or any other auth material (that's what A17's OIDC/assumed-role requirement is for). As long as that split holds, committing `backend-<venue>.hcl` is correct: it's what makes `terraform init -backend-config=backend-<venue>.hcl` reproducible for the whole team without needing the bucket name communicated out-of-band, and it's exactly the layout P6 requires.

### Version pinning (T9, T10)

```hcl
# versions.tf — root module: pin tightly
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

```hcl
# versions.tf — reusable module: stay loose so callers control the pin
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0, < 7.0"
    }
  }
}
```

### Variables & outputs (T11)

```hcl
variable "venue" {
  type        = string
  description = "Deployment venue: dev, test, or prod."

  validation {
    condition     = contains(["dev", "test", "prod"], var.venue)
    error_message = "venue must be one of: dev, test, prod."
  }
}

variable "component_name" {
  type        = string
  description = "Component name used to build SSM parameter paths."
  # no default — callers must supply; never silently inherit a wrong value
}

output "opensearch_endpoint" {
  description = "HTTPS endpoint of the OpenSearch domain."
  value       = aws_opensearch_domain.this.endpoint
}
```

### S3 buckets — required module usage (P20)

**All S3 buckets must use the org module.** It enforces the cybersecurity baseline so you don't have to wire it up yourself:

| Control | What the module enforces |
|---|---|
| Encryption at rest | AES-256 SSE on every object (default; upgradeable to KMS) |
| Public access | All four public-access blocks enabled by default |
| Bucket policy | SSL-only by default — denies all non-HTTPS requests |
| Ownership | `BucketOwnerEnforced` — ACLs disabled |
| Access logging | Configurable; if intentionally disabled, document the reason at the call site |
| Versioning | Configurable (default: disabled) |
| Multipart cleanup | Incomplete uploads aborted after 7 days by default |

```hcl
# Required — use the org module, pinned to a released tag (T16)
module "data_bucket" {
  source = "git@github.com:NASA-PDS/pds-tf-modules.git//terraform/modules/s3/bucket?ref=v1.2.0"

  bucket_name = "pds-${var.venue}-${var.component_name}-data"

  # enable_blocks / enable_policy default to true.
  # Only set false in venues where MCP enforces these controls at a higher level.

  required_tags = {
    tenant    = var.tenant
    venue     = var.venue
    component = var.component_name
    managedby = var.managed_by
    cicd      = "iac"
  }
}

# Wrong — never declare aws_s3_bucket directly; all cybersecurity controls above will be missing
# resource "aws_s3_bucket" "data" { ... }
```

### EC2 instances — required module usage (P21)

**All EC2 instances must use the org module.** It enforces the cybersecurity baseline:

| Control | What the module enforces |
|---|---|
| Encryption at rest | EBS root volume encrypted (`encrypted = true`) |
| Approved AMI | Selects the MCP-managed Amazon Linux 2 image automatically |
| Instance profile | MCP SSM/CloudWatch instance profile by default |
| Network exposure | `associate_public_ip_address = false` by default |
| Tagging | Explicitly tags instance, EBS volume, and network interface — covering the `default_tags` gap for EC2 child resources |

```hcl
# Required — use the org module, pinned to a released tag (T16)
module "registry_worker" {
  source = "git@github.com:NASA-PDS/pds-tf-modules.git//terraform/modules/ec2?ref=v1.2.0"

  pds_resource_prefix = "pds-${var.venue}"

  ec2_instance_configs = [
    {
      instance_name   = "registry-worker"
      instance_type   = "t3.medium"
      subnet_id       = data.aws_ssm_parameter.private_subnet_id.value
      security_groups = [module.security_groups.sg_id]
      key_pair_name   = var.key_pair_name
      az              = "us-west-2a"
    }
  ]

  required_tags = {
    tenant    = var.tenant
    venue     = var.venue
    component = var.component_name
    managedby = var.managed_by
    cicd      = "iac"
  }
}

# Wrong — never declare aws_instance or aws_launch_template directly; cybersecurity controls above will be missing
# resource "aws_instance" "worker" { ... }
```

### SSM interface (A12, P13)

Public repos must never contain hardcoded ARNs or account-specific values. Use variables for inputs and SSM for cross-component outputs.

#### Where to put SSM writes: `outputs.tf`

**SSM `resource` blocks belong in `outputs.tf`, alongside the `output` blocks.** This is the canonical convention across PDS Terraform modules.

The reasoning: `aws_ssm_parameter` resources are the *published output contract* of a module — they are what other repos consume at plan time. Placing them in `outputs.tf` keeps the full answer to "what does this module publish?" in one file. Scattering SSM writes into `main.tf` or a separate `ssm-parameters.tf` splits the contract across files and makes it harder to audit the interface at a glance.

```hcl
# outputs.tf — SSM writes and output blocks together
locals {
  module_relative_path = replace(abspath(path.module), "/^.*\\/terraform\\//", "")
  ssm_prefix           = "/pds/${var.component_name}/${local.module_relative_path}"
}

resource "aws_ssm_parameter" "lambda_execution_role_arn" {
  name        = "${local.ssm_prefix}/lambda_execution_role_arn"
  type        = "String"
  value       = aws_iam_role.lambda_execution.arn
  description = "ARN of the Lambda execution role."
  tags        = local.tags
}

output "lambda_execution_role_arn" {
  value       = aws_iam_role.lambda_execution.arn
  description = "ARN of the Lambda execution role — published to ${local.ssm_prefix}/lambda_execution_role_arn"
}
```

The `output` block mirrors the SSM write: the SSM parameter is the cross-repo interface; the `output` is the same value surfaced via `terraform output` for local inspection.

#### When a dedicated `ssm-parameters.tf` is acceptable

If a module publishes a large number of SSM parameters (more than ~5–6), a dedicated `ssm-parameters.tf` is acceptable to avoid an unwieldy `outputs.tf`. In that case, `outputs.tf` should still expose the SSM *parameter names* (not the values) as outputs so callers can discover the paths:

```hcl
# ssm-parameters.tf
resource "aws_ssm_parameter" "firehose_role_arn" {
  name  = local.firehose_role_arn_ssm_parameter_name
  type  = "String"
  value = aws_iam_role.firehose.arn
  ...
}

# outputs.tf — expose the SSM path so callers can discover it
output "firehose_role_arn_ssm_parameter_name" {
  value       = aws_ssm_parameter.firehose_role_arn.name
  description = "SSM parameter name containing the Firehose execution IAM role ARN."
}
```

#### What NOT to do

Do not scatter SSM writes into `main.tf` alongside unrelated resource definitions. This makes the module's published interface invisible unless you read every file.

```hcl
# Wrong — SSM write buried in main.tf next to an EC2 instance
resource "aws_instance" "logstash" { ... }

resource "aws_ssm_parameter" "ec2_role_arn" {  # hard to find — move to outputs.tf
  name  = "/pds/web-analytics/iam/ec2_role_arn"
  ...
}
```

#### Consuming SSM from another repo

```hcl
# In a consuming repo — read from SSM, never from another repo's state
data "aws_ssm_parameter" "opensearch_endpoint" {
  name = "/pds/observability/opensearch/opensearch_endpoint"
}
```

### Naming & tagging (T14, P15)

Mandatory tags per the PDS **AWS Resource Tagging Strategy** — all keys and values lowercase:

| Tag | Accepted values | Notes |
|---|---|---|
| `tenant` | `en`, `img`, `atm`, `sbn` | Owner discipline node |
| `venue` | `pds-cds-dev`, `pds-cds-test`, `pds-cds-prod` | Full environment identifier |
| `component` | Any lowercase GitHub repo name | e.g. `registry`, `nucleus`, `dum` |
| `cicd` | `con`, `cli`, `iac`, `manual`, `cd` | `con` = console, `cli` = AWS CLI, `iac` = Terraform, `cd` = full GitHub automation |
| `managedby` | Person's email; team email only when `cicd = cd` | e.g. `jane.doe@jpl.nasa.gov`; `pds-operator@jpl.nasa.gov` only when GitHub is deploying |
| `version` | Any string (optional) | Application version |

```hcl
provider "aws" {
  region = "us-west-2"
  default_tags {
    tags = {
      tenant    = var.tenant              # e.g. "en"
      venue     = "pds-cds-${var.venue}" # full form, e.g. "pds-cds-dev"
      component = var.component_name      # matches the GitHub repo name
      managedby = var.managed_by          # person's email; team email only when cicd = GitHub automation
      cicd      = "iac"
    }
  }
}
```

#### Tag value validation

The accepted value sets below are the **single source of truth**. They appear in two places that must stay in sync:

1. The Terraform `validation` blocks in your module's `variables.tf` (enforced at `terraform plan` time)
2. `TAG_VALUE_CONSTRAINTS` at the top of `scripts/validate_terraform.py` (enforced by the org validator)

When the tagging strategy changes, update both.

**`tenant`, `venue`, `cicd` — finite value sets, validate in variables.tf:**

```hcl
variable "tenant" {
  type        = string
  description = "Owner discipline node."
  validation {
    condition     = contains(["en", "img", "atm", "sbn"], var.tenant)
    error_message = "tenant must be one of: en, img, atm, sbn."
  }
}

variable "venue" {
  type        = string
  description = "Deployment venue — used to build the full tag value pds-cds-<venue>."
  validation {
    condition     = contains(["dev", "test", "prod"], var.venue)
    error_message = "venue must be one of: dev, test, prod."
  }
}

variable "cicd" {
  type        = string
  description = "Deployment method."
  validation {
    condition     = contains(["con", "cli", "iac", "manual", "cd"], var.cicd)
    error_message = "cicd must be one of: con (console), cli, iac (Terraform), manual, cd (full automation)."
  }
}
```

**`component`, `managedby` — free-form, not value-validated:**
- `component`: any lowercase GitHub repo name; no finite set to enforce
- `managedby`: person's email or GitHub URL; format varies, no accepted list

> **Tagging gap:** `default_tags` does not tag every resource type. Known gaps: IAM policy attachments, launch templates, ENIs, security groups, and ASG-launched EC2 instances. The EC2 org module (P21) handles this for EC2 by tagging instance, volume, and network interface explicitly. For other gap resources, add explicit `tags` blocks rather than relying on `default_tags` alone (see S13).
>
> **Tag enforcement:** AWS Resource Groups Tag Policies are active in MCP Dev (reporting-only) across ~28 resource types including `s3:bucket`, `ec2:instance`, `ec2:volume`, `iam:role`, `lambda:function`, `ecs:cluster`, `ecs:service`, and others. Non-compliant resources are surfaced (not blocked) under **AWS Resource Groups → Tag Policies**. Do not add new tag keys for cost allocation without confirming they are enabled in the JPL-wide Cost Explorer allocation set.

### Module sourcing (T16)

```hcl
# Wrong — tracks whatever is on the default branch today
module "s3_bucket" {
  source = "git@github.com:NASA-PDS/pds-tf-modules.git//terraform/modules/s3/bucket"
}

# Required — pinned to a released tag
module "s3_bucket" {
  source = "git@github.com:NASA-PDS/pds-tf-modules.git//terraform/modules/s3/bucket?ref=v1.2.0"
}
```

### IAM roles and policies (P19)

#### The IAM data model

Role–policy associations span multiple components and repos. The key distinction is whether a role is **infra-scoped** (org-wide, for humans) or **application-scoped** (component-specific, for services):

```mermaid
classDiagram
    class IAMRole {
        <<abstract>>
    }

    class InfraIAMRole {
        For Cognito user groups
        For AWS Console / Kion login
    }

    class ApplicationIAMRole {
        For ECS task roles
        For Lambda execution roles
    }

    class ApplicationIAMPolicy {
        Resource-specific permissions
        Scoped to one application
    }

    class ApplicationResource {
        S3 bucket
        OpenSearch Collection
        DynamoDB table
    }

    IAMRole <|-- InfraIAMRole : Extends
    IAMRole <|-- ApplicationIAMRole : Extends
    ApplicationIAMPolicy --> ApplicationResource : allows actions on
```

#### How Terraform assembles IAM across repos

```mermaid
flowchart TD
    subgraph mcp["pds-mcp-infra (private)"]
        direction TB
        infra_roles["/terraform/iam/roles\nInfra IAM Roles\ndefined without policies"]
        infra_policies["/terraform/iam/policies/{app}\nInfra IAM Policies\ndefined and attached to infra roles"]
    end

    subgraph app["Application repo — e.g. registry, nucleus"]
        direction TB
        app_iam["/terraform/iam\nApplication IAM Policies\nattached to shared infra roles"]
    end

    subgraph resources["Application resources"]
        s3["S3 Bucket\n(via pds-tf-modules P20)"]
        os["OpenSearch Collection"]
    end

    infra_roles -->|"app repos reference\nshared role by name"| app_iam
    infra_policies -->|"attached to\ninfra roles"| infra_roles
    app_iam -->|"grants access to"| resources
```

**Rules:**
- `pds-mcp-infra` defines all **infra IAM roles** in `/terraform/iam/roles` — roles are created without policies attached.
- `pds-mcp-infra` defines and attaches **infra IAM policies** in `/terraform/iam/policies/{application name}/`.
- Application repos define **app-specific IAM policies** in their own `terraform/iam/` and attach them to the shared roles from `pds-mcp-infra`.
- No `aws_iam_*` resource is ever declared in a component's `terraform/` root — only in `terraform/iam/`.

#### Directory isolation (P19)

IAM changes are higher blast-radius than component resources. Isolating them in their own state means they can be planned and applied by a smaller, more privileged set of credentials.

```
terraform/
├── main.tf              # component resources — applied by the standard CI role
├── ...
└── iam/                 # standalone root module — own state, own apply, privileged credentials only
    ├── main.tf          # aws_iam_role, aws_iam_policy, aws_iam_role_policy_attachment
    ├── variables.tf
    ├── outputs.tf
    ├── versions.tf
    ├── backend.tf       # separate state key, e.g. <component>/iam.tfstate
    └── backend-<venue>.hcl
```

`terraform/iam/` is a full root module and must meet the complete Must-Have bar (T2, A5–A7, T9, T10, T11, P15, etc.) independently of `terraform/`. If a local module under `modules/` provisions IAM resources, it must only ever be called from `terraform/iam/`.

#### IAM role naming (P25)

All IAM roles must follow the pattern `pds-<application>-<role-purpose>`, where:

- `<application>` is the lowercase GitHub repo name (e.g. `nucleus`, `registry`, `dum`)
- `<role-purpose>` describes what the role is for (e.g. `lambda-execution`, `ecs-task`, `firehose-delivery`)

This predictable prefix is what allows the deployment instance to scope IAM read and pass actions tightly:

```json
{
  "Sid": "ReadOwnIamRolesAndPolicy",
  "Effect": "Allow",
  "Action": [
    "iam:GetRole",
    "iam:GetRolePolicy",
    "iam:ListRolePolicies",
    "iam:ListAttachedRolePolicies",
    "iam:ListInstanceProfilesForRole"
  ],
  "Resource": "arn:aws:iam::*:role/pds-nucleus-*"
},
{
  "Sid": "PassOwnRoles",
  "Effect": "Allow",
  "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::*:role/pds-nucleus-*"
}
```

Without a consistent prefix, the deployment role would need `Resource: "*"` for these actions — a significant over-grant.

```hcl
# Required — role names follow pds-<application>-<role-purpose>
resource "aws_iam_role" "lambda_execution" {
  name = "pds-nucleus-lambda-execution"
  ...
}

resource "aws_iam_role" "ecs_task" {
  name = "pds-nucleus-ecs-task"
  ...
}

# Wrong — no application prefix; breaks prefix-scoped IAM policies in the deployment role
# resource "aws_iam_role" "lambda_execution" {
#   name = "nucleus-lambda-execution"
# }

# Wrong — generic name; not scoped to one application, can't be distinguished in a wildcard resource ARN
# resource "aws_iam_role" "execution_role" {
#   name = "pds-execution-role"
# }
```

### Platform-neutral naming (P36)

Resource names, module names, and Terraform identifiers (local names, variable names, output names) must not embed NASA platform-specific infrastructure names such as `mcp` or `scip`. These names tie code to a specific hosting environment and become inaccurate or confusing if resources are ever migrated or the platform changes.

Name things by **what they do**, not **where they run**.

```hcl
# Required — names describe purpose
resource "aws_iam_instance_profile" "ssm_cloudwatch" {
  name = "pds-nucleus-ssm-cloudwatch-profile"
}

module "ec2_worker" {
  source = "git@github.com:NASA-PDS/pds-tf-modules.git//terraform/modules/ec2?ref=v1.2.0"
  ...
}

# Wrong — 'mcp' embeds a platform name in the identifier
resource "aws_iam_instance_profile" "mcp_profile" {    # ✗ identifier
  name = "pds-nucleus-mcp-ssm-cloudwatch-profile"      # ✗ resource name
}

module "mcp_ec2_worker" {   # ✗
  ...
}
```

This does not prohibit *describing* the platform in comments or documentation (e.g. "this profile satisfies the MCP SSM requirement") — only embedding it in names that appear in state, ARNs, or SSM paths.

### Private access and DNS (P37, P38, P39)

Protecting a resource with authentication or security groups is not the same as keeping it off the internet. Anything with a public IP, a public service endpoint, or a record in a public DNS zone can be found and probed by anyone. PDS resources are private by default; the only way in from outside the VPC is the bastion host.

#### Why a public hosted zone is the wrong place for internal hosts (P38)

A record in a public Route 53 hosted zone is answered to the whole internet. If `registry-worker.<zone-name>` is an `A` record pointing at a private address, anyone can run `nslookup` or `dig` against it and learn that the host exists and what its private IP is. The host is not reachable, but it is no longer hidden, and the private addressing plan is disclosed.

A **private** hosted zone is associated with one or more VPCs and answers only queries that originate inside them. From the internet the same name returns `NXDOMAIN`.

| Resource | Zone | Why |
|---|---|---|
| Bastion host (public entry point) | Public, only if it needs a stable public name (use the bastion module's `bastion_public_ip`, ideally an Elastic IP) | It is the one host that is meant to be found; its SSH ingress is limited to `allowed_ssh_cidrs` |
| EC2 instances behind the bastion | **Private** | Reached over the bastion or SSM; no reason to resolve from outside |
| OpenSearch domain | **Private** | See P39 |
| Any other VPC-only service (RDS, internal ALB, ...) | **Private** | Same reasoning |

The VPC that is associated with the private zone must have DNS support and DNS hostnames enabled, or the zone will not resolve.

```hcl
# Private hosted zone - associated with the VPC at creation
resource "aws_route53_zone" "internal" {
  name    = var.internal_zone_name
  comment = "Private zone for internal PDS hostnames"

  vpc {
    vpc_id = var.vpc_id
  }
}

# EC2 instance behind the bastion - record lives in the private zone
resource "aws_route53_record" "registry_worker" {
  zone_id = aws_route53_zone.internal.zone_id
  name    = "registry-worker.${aws_route53_zone.internal.name}"
  type    = "A"
  ttl     = 300
  records = [module.registry_worker.private_ips["registry-worker"]] # EC2 module (P21) output, keyed by instance_name
}
```

If other VPCs must resolve the same names, associate them with `aws_route53_zone_association` and add `lifecycle { ignore_changes = [vpc] }` to the `aws_route53_zone` so the two resources do not fight over the VPC list.

**When the zone is owned by another module, always look it up with `private_zone = true`.** The `aws_route53_zone` data source defaults to `private_zone = false`, so a lookup by name alone returns the *public* zone. The record is then created there and the private IP is published to the internet - and nothing in `terraform plan` looks wrong.

```hcl
# Required - explicitly select the private zone
data "aws_route53_zone" "internal" {
  name         = var.internal_zone_name
  private_zone = true
}

# Wrong - no private_zone argument: resolves the public zone, and the A record
# below then exposes the instance's private IP to anyone who queries it
# data "aws_route53_zone" "main" {
#   name = var.hosted_zone_name
# }
# resource "aws_route53_record" "worker" {
#   zone_id = data.aws_route53_zone.main.zone_id
#   records = [module.worker.private_ips["worker"]]   # private IP in a public zone
#   ...
# }
```

A record whose `records` value is a private IP (`module.*.private_ips[...]`, `aws_instance.*.private_ip`) must never target a zone whose privacy is not asserted in the same module.

#### OpenSearch (P39)

An OpenSearch domain created without `vpc_options` gets a public endpoint (`search-<domain>-<id>.<region>.es.amazonaws.com`). Access policies and fine-grained access control restrict who can *use* it, but the endpoint still answers on the internet, so it is findable and exposed to probing. Putting a Route 53 record in front of it does not change that.

A domain is public or VPC-attached for its whole life: AWS does not allow switching in either direction after creation. A domain that was created public must be **replaced** (create a new VPC domain, migrate the data with snapshots, retire the old one).

A VPC domain's endpoint (`vpc-<domain>-<id>.<region>.es.amazonaws.com`) is not reachable from outside the VPC, but AWS publishes that hostname in public DNS and it resolves to the domain's private IP addresses. Anyone can look it up. Two consequences:

- Give clients a **custom endpoint** in the private hosted zone and use only that name, so the AWS-generated hostname never appears in client configuration, SSM parameters read by other repos, or documentation.
- A CNAME in the private zone pointing at the AWS-generated hostname is not enough on its own: the domain's certificate covers the AWS hostname, so TLS hostname verification fails for the private-zone name. The domain needs a custom endpoint backed by a certificate that covers that name (ACM, or ACM Private CA). The certificate's DNS-validation record is the one item that may need a publicly resolvable zone; the endpoint's own record stays private.

```hcl
resource "aws_opensearch_domain" "this" {
  domain_name = "pds-${var.venue}-${var.component_name}"

  domain_endpoint_options {
    enforce_https                   = true
    tls_security_policy             = "Policy-Min-TLS-1-2-2019-07"
    custom_endpoint_enabled         = true
    custom_endpoint                 = "opensearch.${aws_route53_zone.internal.name}"
    custom_endpoint_certificate_arn = var.opensearch_certificate_arn
  }

  vpc_options {
    subnet_ids         = var.private_subnet_ids
    security_group_ids = [aws_security_group.opensearch.id]
  }
}

# Private zone record -> AWS-generated VPC endpoint (never a public zone)
resource "aws_route53_record" "opensearch" {
  zone_id = aws_route53_zone.internal.zone_id
  name    = "opensearch.${aws_route53_zone.internal.name}"
  type    = "CNAME"
  ttl     = 300
  records = [aws_opensearch_domain.this.endpoint]
}

# Wrong - no vpc_options: the domain gets a public endpoint
# resource "aws_opensearch_domain" "this" { ... }
```

Modules that wrap `aws_opensearch_domain` must not offer a public mode. Make `vpc_enabled` (or equivalent) a required input and reject `false` with a `validation` block, so a public domain cannot be created by flipping a variable.

The domain's security group admits traffic only from the security groups of its clients - never `0.0.0.0/0`.

#### Verifying that nothing leaks

Run the lookup from a machine **outside** the VPC (a laptop off the VPN, or a public resolver). Every internal name must fail to resolve:

```bash
INTERNAL_HOSTNAME="<internal-hostname>"
nslookup "${INTERNAL_HOSTNAME}" 8.8.8.8
```

Expected result: `NXDOMAIN` (or no answer). A returned IP address means the record is in a public zone and must be moved.

Before adding internal records to an existing hosted zone, confirm the zone is private:

```bash
ZONE_ID="<hosted-zone-id>"
aws route53 get-hosted-zone --id "${ZONE_ID}" --query 'HostedZone.Config.PrivateZone'
```

This must print `true` for any zone that holds internal hostnames.

### CI auth (A17)

```yaml
permissions:
  id-token: write   # required for OIDC
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::<account-id>:role/terraform-execution
      aws-region: us-west-2
```

---

## Cognito user pool management (P22)

**Do not manage Cognito users, user groups, or group memberships in Terraform.**

Multiple repos contribute resources to the same Cognito user pool. If any one of them managed users or groups via Terraform, it would overwrite the contributions of the others on each apply.

Instead, dedicated scripts extract user pool state to JSON and restore it to Cognito as needed. The production JSON backups live at:

```
s3://pds-prod-infra/dum_cognito/userpool_backups/
```

Refer to the "steps to upgrade the user pool" runbook for the full procedure. The current production pool is `nucleus-dum-cognito-user-pool`.

---

## Repo layout: shared infra vs. application repos

| Concern | pdc-cds-infra / pds-mcp-infra (shared) | Application repos |
|---|---|---|
| State bucket key | `pds-<venue>-infra`, prefixed by CDS component (`cognito/`, `cloudfront/`, `iam/`...) | `pds-<venue>-infra`, prefixed by app/component name |
| Owns | Singleton cross-cutting resources; org-wide IAM roles | App-specific resources and IAM policies |
| IAM | Infra roles (no policies), infra policies attached; isolated in `terraform/iam/` (P19) | App-specific policies attached to shared roles; isolated in `terraform/iam/` (P19) |
| Interface | Publishes to SSM under `/pds/<component>/...` | Reads from SSM — never reads another repo's state |
| Venue/tenant | Variables, not forked repos | Same |
| Deployment params | `pds-mcp-infra` (private) | `<repo>-deploy` private repo on JPL Enterprise GitHub |
| Change control | Highest blast radius — strictest review, blocking CI | Lower blast radius, same Must-Have bar |

---

## Enforcement

The validator alone is not enough. Use all four layers:

1. **`scripts/validate_terraform.py`** — static checks for the mechanically verifiable Must-Haves:
   - T-series: T2, T3, T8 (repo-level), T9, T10, T11, T14 (partial), T16
   - A-series: A5, A7, A12
   - P-series: P6, P15, P19, P20, P21, P23, P24
   - Should-Haves: S1–S3, S5

   Must-Have failures exit non-zero; Should-Have warnings don't (unless `--strict`). Run it in CI, pre-commit, and locally.

2. **TFLint + Checkov** (S2) — AWS-specific resource-level checks the validator doesn't attempt: security group rules, additional encryption settings, IAM policy shape.

3. **The `terraform-conventions` Claude Code skill** (in `NASA-PDS/pds-agent-skills`) — primes any AI agent authoring or reviewing Terraform in these repos with this document, and requires running the validator before marking work complete.

4. **PR reviewer checklist** (S12) — the validator reports which Must-Haves it cannot check statically (T1, T4, T14 semantics, A17 runtime auth, A18 least-privilege IAM, P13 SSM consumption, P19 credential separation, P37 public exposure, P38 private-zone DNS, P39 OpenSearch VPC attachment). These become explicit human sign-off items on every PR that touches `terraform/`.

---

## Cross-Repo Patterns

These guidelines apply to multi-module, multi-repo Terraform stacks such as the PDS o11y platform. They complement the single-module Must-Have rules above.

### P26: SSM parameter naming convention

All SSM parameters must follow the path pattern:

```
/pds/{component}/{service}/{parameter-name}
```

- `{component}` matches the GitHub repository name (e.g. `o11y-platform`, `o11y-cloudfront-batch`)
- `{service}` is the AWS service or module area (e.g. `opensearch`, `firehose`, `iam`, `ec2`, `kinesis`, `s3`)
- `{parameter-name}` uses underscores for multi-word names, consistent with Terraform identifier conventions (e.g. `opensearch_endpoint`, `ec2_role_arn`, `firehose_role_arn`)

```
/pds/o11y-platform/opensearch/opensearch_endpoint       ✓
/pds/o11y-cloudfront-batch/iam/ec2_role_arn             ✓
/pds/myrepo/opensearch/endpoint                         ✗  (missing component prefix in parameter name)
/pds/my-repo/opensearch/OpenSearchEndpoint              ✗  (mixed case — use underscores)
```

This convention is enforced by P13. It makes SSM paths predictable and grep-able across repos.

### P27: `cicd` tag default must be `"iac"`

The `cicd` variable default must always be `"iac"`, matching the org-wide `common.hcl` standard in cds-infra-deploy. The value `"terraform"` was a legacy default and is no longer in use.

```hcl
# Required
variable "cicd" {
  description = "CI/CD deployment method tag."
  type        = string
  default     = "iac"
  validation {
    condition     = contains(["con", "cli", "iac", "manual", "cd"], var.cicd)
    error_message = "cicd must be one of: con, cli, iac, manual, cd."
  }
}

# Wrong — legacy value, no longer valid as a default
variable "cicd" {
  default = "terraform"   # ✗
}
```

### P28: No personal email addresses as variable defaults

Variables like `managedby` must never carry a personal email address as a default. Use no default (forcing explicit provision) so callers must supply a real value:

```hcl
# Required — no default, caller must supply
variable "managedby" {
  description = "Managing organization or team tag (e.g. team email distribution list)."
  type        = string
}

# Wrong — personal email hardcoded in a committed file
variable "managedby" {
  default = "engineer@example.com"   # ✗
}
```

This also applies to documentation: never put personal emails, usernames, or account IDs in README files or inline comments. Use generic placeholders like `<your-profile>`, `<account-id>`, `<team-email>`.

### P29: `*_enabled` flag pattern for optional cross-module dependencies

When a module has an optional dependency on another module that may not be deployed yet, gate the SSM data source and any dependent resource creation behind a boolean flag that defaults to `false`. This lets the provider module bootstrap before its consumers exist.

```hcl
variable "consumer_enabled" {
  description = "When true, reads consumer's role ARN from SSM and adds it to the access policy. Leave false until the consumer module is deployed."
  type        = bool
  default     = false
}

data "aws_ssm_parameter" "consumer_role_arn" {
  count = var.consumer_enabled ? 1 : 0
  name  = "/pds/consumer/iam/role_arn"
}

# Guard the policy resource against an empty principal list
resource "aws_<service>_policy" "this" {
  count = length(local.access_principals) > 0 ? 1 : 0
  ...
}
```

Deployment sequence: deploy provider with flag `false` → deploy consumer → flip flag to `true` and re-apply provider (access-policy update only, no resource replacement).

### P30: SSM-decoupled IAM pattern for circular dependency breaking

When an IAM module needs ARNs for resources in a sibling module, and the sibling module needs the IAM role ARNs back, break the cycle by computing ARNs from static name locals in the IAM module rather than reading live resource attributes:

```hcl
# In iam/ — compute ARNs without referencing live resources
locals {
  kinesis_stream_name = "pds-${var.component}-kinesis"
  kinesis_stream_arn  = "arn:${data.aws_partition.current.partition}:kinesis:${var.aws_region}:${data.aws_caller_identity.current.account_id}:stream/${local.kinesis_stream_name}"
}

resource "aws_iam_policy" "firehose_kinesis" {
  policy = jsonencode({
    Statement = [{
      Action   = ["kinesis:PutRecord", "kinesis:PutRecords", "kinesis:GetRecords", "kinesis:GetShardIterator", "kinesis:DescribeStream", "kinesis:ListShards"]
      Resource = local.kinesis_stream_arn   # computed, not a live reference
    }]
  })
}
```

The IAM module can then be applied first with no knowledge of whether the sibling's resources exist yet. The sibling module reads role ARNs from SSM (published by IAM) rather than from Terraform state outputs. This also means both modules can deploy independently in CI without ordering constraints.

### P31: Terragrunt is the primary deploy path; `task LOCAL=1` is fallback only

All module deployment documentation must lead with the Terragrunt path via `cds-infra-deploy`. The `task ... LOCAL=1` pattern (repo-local gitignored tfvars) is for personal iteration only and must be presented as a secondary fallback.

```markdown
## Deploy

**Primary (Terragrunt via cds-infra-deploy):**
\```bash
terragrunt apply --working-dir $CDS_INFRA_DEPLOY_DIR/venues/<venue>/<component>/<module>
\```

**Fallback (local iteration):**
\```bash
task module:deploy VENUE=dev LOCAL=1
\```
```

Never document `task ... LOCAL=1` as the primary or only workflow — it bypasses the shared tfvars tracked in `cds-infra-deploy` and can't be reproduced by teammates.

### P32: Every deploy section must end with a smoke test

Every module's deployment documentation must include a smoke test command immediately after the apply step. The smoke test must verify SSM outputs exist, primary resources are reachable, and service health is acceptable. Do not put the smoke test in a separate document.

```markdown
### Step N: Deploy <module>
\```bash
terragrunt apply --working-dir venues/<venue>/<component>/<module>
\```
Smoke test:
\```bash
bash scripts/smoke-test.sh <venue>
\```
```

Smoke test scripts belong in `scripts/smoke-test.sh` (or `scripts/smoke-test-<qualifier>.sh` for multi-phase stacks) at the repo root.

### P33: Validation blocks on VPC/subnet/security-group inputs

Variables accepting VPC IDs, subnet IDs, and security group IDs must include validation blocks to surface misconfiguration at `terraform plan` time rather than mid-apply:

```hcl
variable "vpc_id" {
  type        = string
  description = "ID of the VPC for the resource's security group."
  validation {
    condition     = can(regex("^vpc-[0-9a-f]+$", var.vpc_id))
    error_message = "vpc_id must be a valid VPC ID beginning with vpc-."
  }
}

variable "private_subnet_ids" {
  type        = list(string)
  description = "Private subnet IDs for VPC-attached resources."
  validation {
    condition     = alltrue([for id in var.private_subnet_ids : can(regex("^subnet-[0-9a-f]+$", id))])
    error_message = "All subnet IDs must begin with subnet-."
  }
}
```

### P34: `lifecycle { ignore_changes = [tags] }` on security groups in MCP

AWS Config in MCP environments auto-applies compliance tags to security groups, causing perpetual drift in `terraform plan`. Add a lifecycle block to suppress this noise:

```hcl
resource "aws_security_group" "example" {
  name   = "pds-${var.component}-sg"
  vpc_id = var.vpc_id

  lifecycle {
    ignore_changes = [tags]
  }
}
```

This applies to any security group resource in an MCP-managed account. Without it, every `plan` will show a tag diff that neither the module nor the caller controls.

### P35: `module_ref` in cds-infra-deploy must follow the venue's promotion track

In `cds-infra-deploy`, the `module_ref` local for each venue must point at a ref appropriate to that venue's place in the promotion path:

| Venue | Allowed `module_ref` | Rationale |
|-------|----------------------|-----------|
| dev | the active feature branch during development; `"main"` once merged | Fast iteration on in-flight changes |
| test | a release candidate tag (e.g. `"v1.1.0-rc1"`), or `"main"` once the release candidate has been merged | Exercises the next release before it reaches prod |
| prod | `"main"` or a semver release tag (e.g. `"v1.0.1"`) | Only released, promoted code reaches prod; never a feature or topic branch |

Prod must never point at a feature/topic branch or a release candidate. Prefer a release tag over `"main"` for components that create IAM or WAF resources: a tag is immutable, so what was reviewed is exactly what gets applied, whereas `"main"` moves with every merge.

```hcl
# venues/prod/<component>/<component>.hcl

# Required - pinned release tag (preferred)
module_ref = "v1.0.1"

# Also allowed - the promoted default branch
module_ref = "main"

# Wrong - feature branch in prod; breaks reproducibility and pins nothing
module_ref = "retrofit/o11y-rename"  # x

# venues/test/<component>/<component>.hcl

# Required - release candidate
module_ref = "v1.1.0-rc1"

# Also allowed - after the release candidate has been merged
module_ref = "main"

# Wrong - a feature or topic branch in test
module_ref = "initial"  # x
```

---

## References

**HashiCorp**
- [Standard Module Structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
- [Style Guide](https://developer.hashicorp.com/terraform/language/style)
- [Module creation — recommended pattern](https://developer.hashicorp.com/terraform/tutorials/modules/pattern-module-creation)

**AWS**
- [Prescriptive Guidance: Best Practices for Using the Terraform AWS Provider (Aug 2025)](https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/introduction.html)
- [IAM: Confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
- [IAM: Getting started reducing permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-reduce-permissions.html)

**PDS/PDC**
- **AWS Resource Tagging Strategy** (internal, PDSEN wiki) — source of record for P15 tag keys/values
- Companion "State of Terraform" report — empirical basis for PDS convention citations
