# Exam Topics Deep Dive — All 8 Domains

This file covers every testable objective for the HCTA0-004 exam. Domains are ordered 1-8 and coverage depth is proportional to exam weight. Domain 4 (Configuration) receives the most extensive treatment.

---

## Domain 1: Infrastructure as Code (~8%)

### Domain Overview
This domain tests your conceptual understanding of IaC — what it is, why it matters, and how Terraform fits into multi-cloud strategies. Questions here are conceptual, not hands-on. Do not underestimate this domain; the questions test precise understanding of terminology and tradeoffs.

### Key Concepts

**1a — What IaC Is**
- IaC is the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes or interactive configuration tools.
- Declarative vs. imperative approaches:
  - **Declarative** (Terraform, CloudFormation): You describe the desired end state. The tool determines the steps to reach it.
  - **Imperative** (Ansible playbooks, scripts): You describe the exact steps to execute in order.
- Terraform is **declarative** — you write what you want, not how to build it.
- IaC files are treated as source code: version-controlled, reviewed, tested, and audited.
- Idempotency: applying the same configuration multiple times produces the same result without side effects.

**1b — Advantages of IaC Patterns**
- **Consistency and repeatability** — eliminates configuration drift between environments.
- **Version control** — infrastructure changes are tracked in Git with full audit history.
- **Collaboration** — teams review infrastructure changes via pull requests just like application code.
- **Automation** — IaC integrates into CI/CD pipelines for automated provisioning.
- **Speed** — spinning up environments takes minutes instead of days of manual work.
- **Cost visibility** — infrastructure is codified, making it easier to audit and estimate costs.
- **Disaster recovery** — entire environments can be rebuilt from code.
- **Self-documenting** — the code IS the documentation of your infrastructure.

**1c — Multi-cloud, Hybrid Cloud, Service-Agnostic Benefits**
- Terraform uses a **provider-based architecture** — the same workflow works across AWS, Azure, GCP, on-premises, and SaaS platforms.
- "Write once, deploy anywhere" is not quite true — resource schemas differ per provider — but the **workflow** (init, plan, apply) is identical.
- **Hybrid cloud**: Terraform can manage both on-premises (VMware vSphere) and public cloud resources in a single configuration.
- **Service-agnostic**: Terraform can manage DNS (Cloudflare), monitoring (Datadog), databases (MongoDB Atlas), Kubernetes clusters, and more — not just compute/network/storage.
- Key benefit for the exam: Terraform prevents **vendor lock-in at the workflow level** (not at the resource definition level).

### Hands-On Focus Areas
- Be able to articulate the difference between Terraform and configuration management tools (Ansible, Chef, Puppet).
- Know that Terraform handles provisioning (creating infrastructure) while CM tools handle configuration (installing software on existing infrastructure).
- Understand day 0 (provisioning) vs day 1+ (configuration/management).

### Tricky Areas
- Terraform is **not** agentless in the way Ansible is agentless for configuration — Terraform does not SSH into servers. It talks to provider APIs. The exam may try to confuse these concepts.
- IaC does NOT eliminate the need for testing — it enables testing.
- Declarative does not mean "no logic" — Terraform has conditionals, loops, and functions.

### Sample Questions

**Q1.** Which of the following is a primary advantage of Infrastructure as Code?
- A) It eliminates the need for cloud provider accounts
- B) It ensures infrastructure configurations are reproducible and version-controlled
- C) It replaces the need for networking knowledge
- D) It automatically reduces cloud spending

**Answer: B.** IaC makes configurations reproducible and trackable in version control. A is false (you still need accounts). C is false (you still need networking knowledge to write correct configs). D is false (IaC does not inherently reduce cost — it makes cost more visible).

**Q2.** Terraform is best described as:
- A) An imperative configuration management tool
- B) A declarative infrastructure provisioning tool
- C) A CI/CD pipeline orchestrator
- D) A cloud-native monitoring platform

**Answer: B.** Terraform is declarative (you define desired state) and focused on provisioning infrastructure.

**Q3.** True or False: Terraform can only manage resources in public cloud environments.

**Answer: False.** Terraform supports on-premises providers (VMware vSphere, Proxmox), SaaS providers (GitHub, PagerDuty, Datadog), Kubernetes, and more.

---

## Domain 2: Terraform Fundamentals (~12%)

### Domain Overview
This domain tests your understanding of providers and state — the two pillars of Terraform's architecture. You must know how providers are discovered, downloaded, versioned, and configured, and how state connects your configuration to real-world resources.

### Key Concepts

**2a — Install and Version Terraform Providers**
- Providers are distributed as separate binaries, not bundled with Terraform.
- The `required_providers` block inside `terraform {}` declares which providers a configuration needs:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

- **Source address format**: `<NAMESPACE>/<TYPE>` — e.g., `hashicorp/aws`, `hashicorp/azurerm`, `kreuzwerker/docker`.
- **Version constraints**:
  - `= 5.0.0` — exact version
  - `>= 5.0.0` — minimum version
  - `~> 5.0` — allows `5.x` but not `6.0` (pessimistic constraint operator)
  - `~> 5.0.0` — allows `5.0.x` but not `5.1.0`
  - `>= 5.0, < 6.0` — range constraint
- The `~>` operator is the most commonly tested version constraint.
- `terraform init` downloads providers to `.terraform/providers/`.
- The `.terraform.lock.hcl` file records the exact provider versions and hashes selected. This file should be committed to version control.

**2b — How Terraform Uses Providers**
- Providers are plugins that Terraform uses to interact with APIs (cloud providers, SaaS services, etc.).
- Each provider exposes **resource types** and **data source types**.
- Terraform downloads the provider binary during `init` and communicates with it via gRPC.
- The provider handles authentication, API calls, error handling, and translating HCL into API requests.
- Providers are responsible for CRUD operations on resources.
- There are three tiers:
  - **Official** — owned and maintained by HashiCorp (e.g., `hashicorp/aws`)
  - **Partner** — owned by a technology partner, reviewed by HashiCorp (e.g., `mongodb/mongodbatlas`)
  - **Community** — published by individuals or organizations, not reviewed by HashiCorp

**2c — Configuration with Multiple Providers**
- A single Terraform configuration can use multiple providers simultaneously:

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "google" {
  project = "my-project"
  region  = "us-central1"
}
```

- **Alias** allows multiple configurations of the SAME provider:

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_instance" "west_server" {
  provider = aws.west
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
}
```

- Without `provider = aws.west`, the resource uses the default (non-aliased) provider configuration.
- The `provider` meta-argument selects which provider configuration a resource uses.

**2d — How Terraform Uses and Manages State**
- State is a JSON file (`terraform.tfstate`) that maps your configuration to real-world resources.
- State stores resource IDs, attributes, metadata, and dependency information.
- Purpose of state:
  - **Mapping** — links `aws_instance.web` to a real EC2 instance ID.
  - **Performance** — caches attribute values so Terraform does not have to query every resource on every plan.
  - **Dependency tracking** — determines the order to create, update, or destroy resources.
- State contains **sensitive data** (database passwords, private keys if stored as resource attributes). Treat it as a secret.
- State is refreshed during `plan` and `apply` by default. Use `-refresh=false` to skip.
- `terraform.tfstate.backup` is the previous state file, created automatically.

### Hands-On Focus Areas
- Run `terraform init` and examine the `.terraform/` directory structure.
- Inspect `.terraform.lock.hcl` and understand what each field means.
- Create a configuration that uses two different providers.
- Create a configuration that uses `alias` for multi-region deployment.
- Open `terraform.tfstate` in a text editor and identify the resource mappings.

### Tricky Areas
- `~> 5.0` allows `5.9.9` but NOT `6.0.0`. `~> 5.0.0` allows `5.0.9` but NOT `5.1.0`. The exam WILL test this distinction.
- `.terraform.lock.hcl` should be committed to version control. The `.terraform/` directory should NOT.
- If you delete `.terraform.lock.hcl` and re-run `init`, Terraform may select a different provider version (within your constraint range).
- State refresh happens automatically — you do not need to run a separate command.
- `terraform refresh` as a standalone command is deprecated in favor of `terraform apply -refresh-only`.

### Sample Questions

**Q1.** What does the version constraint `~> 3.1` allow?
- A) Only version 3.1.0
- B) Any version >= 3.1 and < 4.0
- C) Any version >= 3.1 and < 3.2
- D) Any version >= 3.0 and < 4.0

**Answer: B.** The `~>` operator allows the rightmost version component to increment. `~> 3.1` means `>= 3.1, < 4.0`.

**Q2.** Which file should be committed to version control?
- A) `.terraform/` directory
- B) `terraform.tfstate`
- C) `.terraform.lock.hcl`
- D) `terraform.tfstate.backup`

**Answer: C.** The lock file ensures consistent provider versions across the team. State files should not be in version control (they contain secrets and cause merge conflicts). The `.terraform/` directory contains downloaded binaries.

**Q3.** How do you configure Terraform to use the same provider with different configurations (e.g., two AWS regions)?
- A) Create two separate Terraform configurations
- B) Use the `alias` meta-argument in the provider block
- C) Pass the region as a variable to the resource
- D) Use the `for_each` meta-argument on the provider

**Answer: B.** Provider aliases allow multiple configurations of the same provider. You reference a specific alias with `provider = aws.alias_name` on the resource.

---

## Domain 3: Core Terraform Workflow (~18%)

### Domain Overview
This is the "how you use Terraform day-to-day" domain. It covers the write-plan-apply cycle and each CLI command in detail. Expect questions about command behavior, flags, output interpretation, and the order of operations.

### Key Concepts

**3a — The Terraform Workflow**
- The core workflow is: **Write -> Plan -> Apply**
- In team settings with HCP Terraform: **Write -> Commit/PR -> Plan (in CI) -> Review -> Apply (after approval)**
- `plan` is non-destructive — it only reads state and provider APIs to calculate a diff.
- `apply` executes the changes. By default, it runs a plan first and asks for confirmation.
- `destroy` is a special case of `apply` that removes all resources.

**3b — Initialize a Working Directory (`terraform init`)**
- Must be run before any other Terraform command on a new or cloned configuration.
- What `init` does:
  1. Downloads and installs providers listed in `required_providers`.
  2. Downloads modules referenced by `source` in `module` blocks.
  3. Initializes the backend (local or remote).
  4. Creates the `.terraform/` directory and `.terraform.lock.hcl`.
- Key flags:
  - `-upgrade` — updates providers/modules to the latest version within constraints (ignores lock file).
  - `-backend-config=<file>` — provides backend configuration from a file.
  - `-migrate-state` — migrates state from one backend to another.
  - `-reconfigure` — discards any existing backend configuration and reinitializes.
- `init` is idempotent — safe to run multiple times.
- `init` does NOT validate configuration syntax.

**3c — Validate a Configuration (`terraform validate`)**
- Checks configuration for syntactic and semantic correctness.
- Does NOT access any remote services, state, or provider APIs.
- Does NOT check that resource arguments will produce a valid API call — only that the HCL is structurally correct.
- Requires `terraform init` to have been run first (needs provider schemas to validate resource attributes).
- Returns machine-readable JSON output with `-json` flag.
- Common errors caught: missing required arguments, incorrect attribute types, invalid references.
- Common errors NOT caught: invalid AMI ID, wrong region name, IAM permission issues (those surface during `plan` or `apply`).

**3d — Generate and Review Execution Plan (`terraform plan`)**
- Compares desired state (configuration) with current state (state file + real-world refresh).
- Outputs a human-readable diff showing creates (+), destroys (-), and updates (~).
- Does NOT modify any infrastructure.
- Key flags:
  - `-out=<file>` — saves the plan to a binary file for later `apply`.
  - `-destroy` — generates a plan to destroy all resources (same as `terraform plan -destroy`).
  - `-refresh=false` — skip state refresh (use cached state).
  - `-target=<resource>` — plan only for a specific resource (use sparingly).
  - `-var='key=value'` — set a variable.
  - `-var-file=<file>` — load variables from a file.
- Plan output symbols:
  - `+` create
  - `-` destroy
  - `~` update in-place
  - `-/+` destroy and recreate (forces replacement)
  - `<=` read (data source)

**3e — Apply Changes (`terraform apply`)**
- Executes the planned changes against real infrastructure.
- Without a saved plan file, `apply` runs a plan first and prompts for confirmation.
- With a saved plan file (`terraform apply tfplan`), it applies exactly that plan without prompting.
- `-auto-approve` skips the confirmation prompt. Commonly used in CI/CD pipelines.
- Apply executes operations in dependency order — resources depended upon are created first.
- If an apply fails partway through, the state file reflects the partial state. Running `apply` again will attempt to converge to the desired state.
- `-replace=<resource>` forces recreation of a specific resource (replaces deprecated `terraform taint`).
- `-refresh-only` updates the state file to match real infrastructure without making changes (replaces deprecated `terraform refresh`).

**3f — Destroy Infrastructure (`terraform destroy`)**
- Removes all resources managed by the current configuration.
- Equivalent to `terraform apply -destroy`.
- Prompts for confirmation unless `-auto-approve` is used.
- Destroys in reverse dependency order — resources that depend on others are destroyed first.
- `-target=<resource>` destroys only a specific resource and its dependents.
- After destroy, the state file still exists but contains no resources.

**3g — Apply Formatting and Style (`terraform fmt`)**
- Rewrites Terraform configuration files to a canonical format.
- Standardizes indentation (2 spaces), alignment of `=` signs, and ordering.
- `-check` — returns a non-zero exit code if files need formatting (useful in CI).
- `-diff` — shows what would change.
- `-recursive` — formats files in subdirectories too.
- Does NOT change the meaning of any configuration — purely cosmetic.
- Does NOT validate correctness — a syntactically invalid file may still be formatted.

### Hands-On Focus Areas
- Run the full workflow: `init` -> `plan` -> `apply` -> `destroy`.
- Use `terraform plan -out=tfplan` and then `terraform apply tfplan`.
- Introduce a syntax error and observe what `validate` catches vs what `plan` catches.
- Use `terraform fmt -check` in a pre-commit hook scenario.
- Apply with `-replace` to force resource recreation.
- Apply with `-refresh-only` to reconcile drift.

### Tricky Areas
- `terraform validate` requires `init` to have been run — it needs provider schemas. Without init, validate will fail.
- `terraform plan` does access remote APIs (to refresh state). `terraform validate` does NOT.
- A saved plan file is opaque binary — you cannot edit it or read it as text.
- `terraform apply` without a saved plan re-runs the plan. The applied changes may differ from a previously viewed plan if infrastructure changed in between.
- `terraform fmt` does NOT sort blocks or reorder arguments — it only fixes whitespace and alignment.
- `terraform taint` is deprecated. Use `terraform apply -replace=<resource>` instead.
- `terraform refresh` is deprecated. Use `terraform apply -refresh-only` instead.

### Sample Questions

**Q1.** Which command must be run before `terraform validate` can succeed?
- A) `terraform plan`
- B) `terraform apply`
- C) `terraform init`
- D) `terraform fmt`

**Answer: C.** `validate` requires provider schemas, which are only available after `init` downloads the providers.

**Q2.** What does the `-/+` symbol in a `terraform plan` output indicate?
- A) The resource will be updated in place
- B) The resource will be destroyed and recreated
- C) The resource will be imported
- D) The resource has been tainted

**Answer: B.** `-/+` means the resource must be destroyed and recreated because a change was made to a "forces replacement" argument (like `ami` on an EC2 instance).

**Q3.** Which command should replace `terraform taint` in Terraform 1.12?
- A) `terraform state rm`
- B) `terraform apply -replace=<resource>`
- C) `terraform destroy -target=<resource>`
- D) `terraform import`

**Answer: B.** `terraform apply -replace` forces recreation of a resource. `taint` is deprecated.

---

## Domain 4: Terraform Configuration (~25%)

### Domain Overview
This is the heaviest domain on the exam. It covers the full breadth of HCL: resources, data sources, variables, outputs, types, expressions, functions, dependencies, validation, and secrets. Master this domain thoroughly — it determines your pass/fail outcome.

### Key Concepts

**4a — Resource and Data Blocks**

Resources create and manage infrastructure:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

Data sources read existing infrastructure or external information:

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]  # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

Key differences:
- `resource` blocks create, update, and destroy infrastructure (full CRUD).
- `data` blocks only READ — they query existing resources or compute values.
- Resource reference: `aws_instance.web.id`
- Data source reference: `data.aws_ami.ubuntu.id` — note the `data.` prefix.
- Data sources are refreshed on every plan/apply.

**4b — Resource Attributes and Cross-Resource References**

Terraform automatically creates implicit dependencies when one resource references another's attributes:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "web" {
  vpc_id     = aws_vpc.main.id          # implicit dependency
  cidr_block = "10.0.1.0/24"
}
```

- Terraform builds a dependency graph and executes operations in the correct order.
- You can reference any exported attribute of a resource.
- `self` refers to the current resource within provisioner or connection blocks.
- Splat expressions: `aws_instance.web[*].id` returns a list of IDs when using `count`.

**4c — Variables and Outputs**

**Input Variables:**

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
  sensitive   = false
  nullable    = false

  validation {
    condition     = contains(["t3.micro", "t3.small", "t3.medium"], var.instance_type)
    error_message = "Instance type must be t3.micro, t3.small, or t3.medium."
  }
}
```

Variable precedence (highest to lowest):
1. `-var` flag or `-var-file` flag on the command line
2. `*.auto.tfvars` or `*.auto.tfvars.json` (alphabetical order)
3. `terraform.tfvars` or `terraform.tfvars.json`
4. `TF_VAR_<name>` environment variables
5. Variable `default` value
6. Interactive prompt (if no default and not provided)

**Outputs:**

```hcl
output "instance_ip" {
  description = "Public IP of the web server"
  value       = aws_instance.web.public_ip
  sensitive   = true
}
```

- Outputs are displayed after `apply` (unless `sensitive = true`).
- Outputs are stored in state and available to other configurations via `terraform_remote_state` data source or module outputs.
- `terraform output` displays all outputs. `terraform output instance_ip` displays one.
- `terraform output -json` returns machine-readable JSON.

**4d — Complex Types**

```hcl
# List
variable "availability_zones" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b"]
}

# Map
variable "instance_tags" {
  type = map(string)
  default = {
    Environment = "dev"
    Team        = "platform"
  }
}

# Object
variable "server_config" {
  type = object({
    name          = string
    instance_type = string
    disk_size     = number
    public        = bool
  })
}

# Tuple
variable "mixed_list" {
  type    = tuple([string, number, bool])
  default = ["hello", 42, true]
}

# Set
variable "unique_ports" {
  type    = set(number)
  default = [80, 443, 8080]
}
```

- `list` — ordered, same type, allows duplicates. Accessed by index: `var.azs[0]`.
- `map` — key-value pairs, same value type. Accessed by key: `var.tags["Environment"]`.
- `object` — like a map but each attribute can have a different type. Structural type.
- `tuple` — like a list but each element can have a different type. Structural type.
- `set` — unordered, same type, no duplicates.
- `any` — Terraform infers the type from the value.
- `optional()` modifier in object attributes (Terraform 1.3+): marks attributes as optional with default values.

**4e — Expressions and Functions**

Key expressions:
- **Conditional**: `condition ? true_value : false_value`
- **For**: `[for s in var.list : upper(s)]` — transforms a list
- **For with filtering**: `[for s in var.list : s if s != ""]`
- **For to map**: `{for s in var.list : s => upper(s)}`
- **Splat**: `aws_instance.web[*].id` — shorthand for `[for i in aws_instance.web : i.id]`
- **Dynamic blocks**:

```hcl
resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.from_port
      to_port     = ingress.value.to_port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
    }
  }
}
```

Key functions to know:
- **String**: `format()`, `join()`, `split()`, `replace()`, `trim()`, `lower()`, `upper()`, `substr()`
- **Collection**: `length()`, `lookup()`, `merge()`, `concat()`, `flatten()`, `keys()`, `values()`, `contains()`, `distinct()`, `element()`, `index()`, `zipmap()`, `toset()`, `tolist()`, `tomap()`
- **Numeric**: `min()`, `max()`, `ceil()`, `floor()`, `abs()`
- **Filesystem**: `file()`, `filebase64()`, `templatefile()`, `fileexists()`
- **Encoding**: `jsonencode()`, `jsondecode()`, `base64encode()`, `base64decode()`, `yamlencode()`, `yamldecode()`
- **IP/Network**: `cidrsubnet()`, `cidrhost()`
- **Type conversion**: `tostring()`, `tonumber()`, `tobool()`, `tolist()`, `toset()`, `tomap()`
- **Date**: `timestamp()`, `formatdate()`

`count` vs `for_each`:
- `count` — creates N identical copies. Reference: `aws_instance.web[0]`. Index-based, fragile to reordering.
- `for_each` — iterates over a map or set. Reference: `aws_instance.web["key"]`. Key-based, stable.
- Prefer `for_each` over `count` for production use — adding/removing items does not shift indices.

**4f — Resource Dependencies (`depends_on`) — NEW IN 004**

Implicit dependencies (preferred):
```hcl
resource "aws_instance" "web" {
  subnet_id = aws_subnet.main.id   # implicit dependency on aws_subnet.main
}
```

Explicit dependencies with `depends_on` (when implicit is not possible):
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"

  depends_on = [aws_iam_role_policy_attachment.web_policy]
}
```

- Use `depends_on` ONLY when there is no attribute reference that creates an implicit dependency.
- Common use case: an EC2 instance needs an IAM policy to be attached before it can function, but there is no direct attribute reference between them.
- `depends_on` accepts a list of resources or modules.
- `depends_on` affects both creation AND destruction order.

**Lifecycle meta-arguments** (tested alongside `depends_on`):

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true    # create replacement before destroying old
    prevent_destroy       = true    # terraform will error if destroy is planned
    ignore_changes        = [tags]  # ignore changes to tags attribute
    replace_triggered_by  = [aws_ami.example.id]  # recreate when this changes
  }
}
```

- `create_before_destroy` — creates the new resource before destroying the old one. Critical for zero-downtime deployments.
- `prevent_destroy` — causes Terraform to error if a plan would destroy this resource. Safety net for databases and stateful resources.
- `ignore_changes` — tells Terraform to ignore changes to specified attributes (useful when an external process modifies tags).
- `replace_triggered_by` — forces replacement when a referenced attribute changes.

**4g — Custom Validation Conditions — NEW IN 004**

Variable validation:
```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

Preconditions and postconditions (on resources and data sources):
```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = data.aws_ami.ubuntu.architecture == "x86_64"
      error_message = "The selected AMI must be x86_64 architecture."
    }

    postcondition {
      condition     = self.public_ip != ""
      error_message = "The instance must have a public IP address."
    }
  }
}
```

- **Preconditions** are checked BEFORE the resource is created or updated. They validate assumptions about inputs and data sources.
- **Postconditions** are checked AFTER the resource is created or updated. They validate the result. Use `self` to reference the current resource.
- Variable `validation` blocks can only reference the variable itself (`var.<name>`).
- Multiple validation blocks are allowed on a single variable — all must pass.

**Ephemeral values and write-only arguments — NEW IN 004:**
- `ephemeral` variables are not stored in state. They exist only for the duration of the plan/apply.
- Write-only arguments on resources accept values during apply but do not persist them in state (e.g., an initial admin password that should not be stored).
- These features reduce secret sprawl in state files.

```hcl
variable "db_password" {
  type      = string
  sensitive = true
  ephemeral = true
}
```

**4h — Sensitive Data and Secrets Management**

- Mark variables as `sensitive = true` — Terraform redacts them from CLI output.
- Mark outputs as `sensitive = true` — suppresses display.
- Sensitive values are still stored in state in plaintext. Use encrypted remote state backends.
- Vault integration:

```hcl
data "vault_generic_secret" "db" {
  path = "secret/data/database"
}

resource "aws_db_instance" "main" {
  password = data.vault_generic_secret.db.data["password"]
}
```

- Never hardcode secrets in `.tf` files.
- Never commit `terraform.tfstate` to version control.
- Use environment variables (`TF_VAR_db_password`) or Vault for secrets in CI/CD.

### Hands-On Focus Areas
- Create a configuration with both `resource` and `data` blocks referencing each other.
- Write variables with all complex types and access their elements.
- Use `for_each` with a map to create multiple resources.
- Write a `dynamic` block for security group rules.
- Add `depends_on`, `create_before_destroy`, and `prevent_destroy` to resources.
- Write `precondition` and `postcondition` blocks.
- Write variable `validation` blocks with custom error messages.
- Use `templatefile()` to generate a user data script.
- Use `cidrsubnet()` to calculate subnet CIDR blocks.

### Tricky Areas
- `count` creates resources indexed by number. Removing item at index 0 shifts ALL other resources, causing unnecessary recreation. `for_each` avoids this.
- `data` sources are READ during the planning phase. If the data source depends on a resource being created in the same apply, Terraform defers the read until apply time.
- Variable validation `condition` can only reference the variable being validated — not other variables or resources.
- `precondition` errors halt the operation BEFORE any changes. `postcondition` errors occur AFTER the resource is created (the resource exists but Terraform reports failure).
- `sensitive = true` on a variable does NOT encrypt it in state — it only redacts console output.
- `ignore_changes = all` ignores ALL attribute changes — Terraform will never update the resource after initial creation.
- `depends_on` on a module means ALL resources in that module depend on the listed resources.

### Sample Questions

**Q1.** Which of the following correctly references an attribute from a data source?
- A) `aws_ami.ubuntu.id`
- B) `data.aws_ami.ubuntu.id`
- C) `source.aws_ami.ubuntu.id`
- D) `var.aws_ami.ubuntu.id`

**Answer: B.** Data source references use the `data.` prefix.

**Q2.** Given the following configuration, what happens if Terraform needs to replace the instance?

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

- A) Terraform destroys the old instance, then creates a new one
- B) Terraform creates a new instance first, then destroys the old one
- C) Terraform updates the instance in place
- D) Terraform errors because create_before_destroy is not valid

**Answer: B.** `create_before_destroy = true` ensures the replacement is created before the old resource is removed, minimizing downtime.

**Q3.** What is the variable precedence order in Terraform from highest to lowest? (Choose the correct order)
- A) default -> environment variable -> terraform.tfvars -> CLI flag
- B) CLI flag -> auto.tfvars -> terraform.tfvars -> environment variable -> default
- C) terraform.tfvars -> CLI flag -> environment variable -> default
- D) environment variable -> terraform.tfvars -> auto.tfvars -> CLI flag -> default

**Answer: B.** CLI flags (`-var`, `-var-file`) have the highest precedence, followed by `*.auto.tfvars`, then `terraform.tfvars`, then `TF_VAR_*` environment variables, and finally the `default` value.

---

## Domain 5: Terraform Modules (~12%)

### Domain Overview
Modules are reusable packages of Terraform configuration. This domain tests your understanding of module structure, sources, variable scoping, versioning, and how to consume modules from registries.

### Key Concepts

**5a — How Terraform Sources Modules**

Module sources Terraform supports:
- **Local paths**: `source = "./modules/vpc"` — relative or absolute path
- **Terraform Registry**: `source = "hashicorp/consul/aws"` — format: `<NAMESPACE>/<NAME>/<PROVIDER>`
- **GitHub**: `source = "github.com/hashicorp/example"` — HTTPS by default
- **Bitbucket**: `source = "bitbucket.org/hashicorp/example"`
- **Generic Git**: `source = "git::https://example.com/module.git"` — with `?ref=v1.0.0` for versioning
- **S3 bucket**: `source = "s3::https://s3-eu-west-1.amazonaws.com/bucket/module.zip"`
- **GCS bucket**: `source = "gcs::https://www.googleapis.com/storage/v1/modules/module.zip"`
- **HTTP URLs**: `source = "https://example.com/module.zip"`

The root module is the working directory where you run Terraform commands. Every Terraform configuration has exactly one root module.

Child modules are modules called by the root module or by other child modules:
```hcl
module "vpc" {
  source = "./modules/vpc"

  cidr_block = "10.0.0.0/16"
  name       = "production"
}
```

- `terraform init` downloads remote modules to `.terraform/modules/`.
- `terraform get` downloads modules without initializing providers or backend.

**5b — Variable Scope Within Modules**

- Variables declared inside a module are scoped to that module.
- A parent module passes values to a child module via module arguments:

```hcl
# In root module
module "web" {
  source        = "./modules/web"
  instance_type = "t3.micro"     # passes value to child module's variable
}
```

```hcl
# In modules/web/variables.tf
variable "instance_type" {
  type = string
}
```

- A child module cannot access the parent module's variables directly.
- A child module exposes values to its parent via `output` blocks:

```hcl
# In modules/web/outputs.tf
output "instance_id" {
  value = aws_instance.web.id
}
```

```hcl
# In root module — accessing child output
resource "aws_eip" "web" {
  instance = module.web.instance_id    # module.<NAME>.<OUTPUT>
}
```

- Outputs from a child module are accessed as `module.<MODULE_NAME>.<OUTPUT_NAME>`.
- There is NO global scope — all data flow between modules is explicit.

**5c — Use Modules in Configuration**

Standard module structure:
```
modules/
  web/
    main.tf          # resource definitions
    variables.tf     # input variables
    outputs.tf       # output values
    providers.tf     # required_providers (optional)
    README.md        # documentation (optional)
```

Using a module with `count` or `for_each`:
```hcl
module "server" {
  source   = "./modules/server"
  for_each = toset(["web", "api", "worker"])

  name          = each.key
  instance_type = "t3.micro"
}
```

- Reference: `module.server["web"].instance_id`

**5d — Manage Module Versions**

For registry modules, use the `version` argument:
```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  # module arguments...
}
```

- `version` only works with modules from a Terraform registry. For Git sources, use `?ref=`.
- Version constraints follow the same syntax as provider version constraints: `=`, `>=`, `~>`, etc.
- Pin module versions in production to avoid unexpected changes.
- `terraform init -upgrade` updates modules to the latest version within constraints.
- The lock file does NOT track module versions (only provider versions).

### Hands-On Focus Areas
- Create a reusable module with inputs and outputs.
- Call the module from a root configuration.
- Use the same module with different inputs via `for_each`.
- Consume a module from the public Terraform Registry.
- Pin a module version and observe what happens when you change the constraint and re-run `init -upgrade`.

### Tricky Areas
- `version` is ONLY for registry modules — using `version` with a local or Git source causes an error.
- For Git sources, pin with `?ref=v1.0.0` — omitting `ref` uses the default branch (dangerous).
- Module outputs are NOT automatically exposed — you must define `output` blocks explicitly.
- `terraform get` only downloads modules — it does NOT initialize providers or backend. `terraform init` does both.
- Providers can be passed into modules explicitly (but this is advanced and rarely tested).
- Module `source` cannot be a variable or expression — it must be a literal string.

### Sample Questions

**Q1.** How does a parent module access a value from a child module?
- A) `var.<module_name>.<variable_name>`
- B) `module.<module_name>.<output_name>`
- C) `data.<module_name>.<attribute>`
- D) `resource.<module_name>.<attribute>`

**Answer: B.** Child module values are accessed through the module's declared outputs: `module.<NAME>.<OUTPUT>`.

**Q2.** Which module source supports the `version` argument?
- A) Local path (`./modules/vpc`)
- B) GitHub (`github.com/hashicorp/example`)
- C) Terraform Registry (`terraform-aws-modules/vpc/aws`)
- D) Generic Git (`git::https://example.com/module.git`)

**Answer: C.** The `version` argument is only valid for modules sourced from a Terraform registry. Git sources use `?ref=` for version pinning.

**Q3.** True or False: A child module can directly access variables defined in the root module without them being passed as arguments.

**Answer: False.** Terraform modules have strict variable scoping. All values must be explicitly passed from parent to child via module arguments. There is no global variable scope.

---

## Domain 6: Terraform State Management (~12%)

### Domain Overview
State is the mechanism that lets Terraform know what it manages. This domain covers backends, locking, remote state, and the new declarative state refactoring features (`moved`/`removed` blocks). State mismanagement is the #1 source of Terraform disasters in production.

### Key Concepts

**6a — The Local Backend**
- By default, Terraform stores state in a file called `terraform.tfstate` in the working directory.
- The local backend is the default — no configuration required.
- Local state works for single-developer workflows but has critical limitations:
  - No locking (concurrent runs can corrupt state)
  - No encryption at rest (secrets in state are plaintext on disk)
  - No shared access (team members cannot collaborate)
  - No automatic backup beyond `terraform.tfstate.backup`

**6b — State Locking**
- State locking prevents concurrent operations from corrupting the state file.
- When a Terraform operation begins, it acquires a lock. When it finishes, it releases the lock.
- If another operation is in progress, Terraform waits or errors out.
- Not all backends support locking:
  - **Supports locking**: S3 (with DynamoDB), GCS, AzureRM, Consul, HCP Terraform
  - **Local backend**: supports locking via filesystem locks (limited to single machine)
- `-lock=false` disables locking (dangerous — use only for debugging).
- `terraform force-unlock <LOCK_ID>` manually releases a stuck lock.
- Locking is automatic — you do not need to enable it if the backend supports it.

**6c — Configure Remote State**

Backend configuration in `terraform` block:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"   # enables locking
    encrypt        = true                # server-side encryption
  }
}
```

- Backend configuration is set during `terraform init` and cannot contain variables or expressions.
- To change backends, update the configuration and run `terraform init -migrate-state`.
- Partial configuration: store sensitive backend values in a separate file:

```bash
terraform init -backend-config=backend.hcl
```

- **`terraform_remote_state` data source** — reads outputs from another configuration's state:

```hcl
data "terraform_remote_state" "vpc" {
  backend = "s3"
  config = {
    bucket = "my-terraform-state"
    key    = "network/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_instance" "web" {
  subnet_id = data.terraform_remote_state.vpc.outputs.subnet_id
}
```

**6d — Resource Drift and State Management (`moved`/`removed` blocks) — NEW IN 004**

**`moved` block** — declarative state refactoring:

```hcl
# Rename a resource
moved {
  from = aws_instance.web
  to   = aws_instance.application
}

# Move a resource into a module
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.main
}

# Refactor count to for_each
moved {
  from = aws_instance.web[0]
  to   = aws_instance.web["primary"]
}
```

- `moved` blocks tell Terraform that a resource has been renamed or reorganized — update state without destroying and recreating.
- Replaces the imperative `terraform state mv` command with a declarative approach.
- `moved` blocks should remain in configuration temporarily until the team has applied them, then can be removed.

**`removed` block** — stop managing a resource without destroying it:

```hcl
removed {
  from = aws_instance.legacy

  lifecycle {
    destroy = false    # do NOT destroy the real infrastructure
  }
}
```

- `removed` tells Terraform to forget a resource from state without destroying it in the real world.
- Replaces the imperative `terraform state rm` command.
- With `destroy = true` (default), Terraform destroys the resource AND removes it from state.
- With `destroy = false`, the resource continues to exist but Terraform no longer manages it.

**Resource drift detection:**
- Drift occurs when real infrastructure changes outside of Terraform (manual console changes, other tools).
- `terraform plan` detects drift by refreshing state from the provider API.
- `terraform apply -refresh-only` updates state to match reality without making changes.
- Drift manifests as unexpected changes in the plan output.

### Hands-On Focus Areas
- Configure an S3 backend with DynamoDB locking.
- Migrate from local state to remote state using `terraform init -migrate-state`.
- Use `terraform_remote_state` to share outputs between configurations.
- Write a `moved` block to rename a resource and verify no destruction occurs.
- Write a `removed` block with `destroy = false` to unmanage a resource.
- Introduce drift (manually change a resource attribute in the console) and observe plan output.
- Run `terraform apply -refresh-only` to reconcile drift.

### Tricky Areas
- Backend configuration cannot contain variables, locals, or expressions — only literal values or partial configuration via `-backend-config`.
- Changing any backend setting requires `terraform init` to be re-run.
- `terraform_remote_state` can only read outputs, not individual resource attributes from another state.
- `moved` blocks cause a plan that shows "move" operations, not "create" + "destroy".
- A `moved` block with an incorrect `from` address that does not exist in state is silently ignored (not an error).
- `terraform state mv` is the imperative equivalent of `moved` but is a manual operation that modifies state directly — riskier than declarative `moved` blocks.
- `terraform force-unlock` requires the lock ID — you cannot force-unlock without it.

### Sample Questions

**Q1.** Which backend feature prevents two team members from running `terraform apply` simultaneously?
- A) State encryption
- B) State locking
- C) State versioning
- D) State refresh

**Answer: B.** State locking prevents concurrent modifications. One operation acquires the lock; the other must wait.

**Q2.** What is the purpose of a `moved` block?
- A) To import existing infrastructure into Terraform state
- B) To rename or reorganize resources in state without destroying them
- C) To move state from local to remote backend
- D) To transfer resources between cloud providers

**Answer: B.** `moved` blocks declaratively tell Terraform that a resource has been renamed or moved (e.g., into a module), so it updates state without destroying and recreating.

**Q3.** A team wants to stop managing an existing S3 bucket with Terraform but keep the bucket intact. Which approach is correct?

- A) Run `terraform destroy -target=aws_s3_bucket.data`
- B) Delete the resource block from the configuration
- C) Add a `removed` block with `destroy = false`
- D) Run `terraform apply -refresh-only`

**Answer: C.** A `removed` block with `destroy = false` removes the resource from Terraform state without destroying the actual infrastructure. Option A would destroy the bucket. Option B without a `removed` block would also destroy it. Option D only refreshes state.

---

## Domain 7: Maintain Infrastructure (~5%)

### Domain Overview
This small but important domain covers importing existing resources, inspecting state via CLI, and debugging with verbose logging. The questions are typically straightforward if you have hands-on experience.

### Key Concepts

**7a — Import Existing Infrastructure**

CLI import (traditional):
```bash
terraform import aws_instance.web i-1234567890abcdef0
```

- You must write the resource block in configuration FIRST (Terraform does not generate it).
- `import` adds the resource to state but does not create configuration.
- After importing, run `terraform plan` to see differences between your written config and the actual resource. Adjust config until plan shows no changes.

Import block (declarative, Terraform 1.5+):
```hcl
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}
```

- The `import` block is declarative — it lives in your `.tf` files.
- Run `terraform plan` to preview the import; `terraform apply` executes it.
- `terraform plan -generate-config-out=generated.tf` can auto-generate the resource configuration for imported resources.
- The `import` block can be removed after the resource is successfully imported and the configuration matches.

**7b — CLI State Inspection**

- `terraform state list` — lists all resources in state.
- `terraform state show <resource>` — shows attributes of a specific resource.
- `terraform show` — shows the full state or a saved plan file in human-readable format.
- `terraform show -json` — machine-readable JSON output.
- `terraform output` — shows all output values.
- `terraform output <name>` — shows a specific output.
- `terraform state pull` — outputs the full state as JSON (useful for debugging).
- `terraform console` — interactive REPL for evaluating expressions.

**7c — Verbose Logging (`TF_LOG`)**

```bash
export TF_LOG=TRACE       # most verbose
export TF_LOG=DEBUG
export TF_LOG=INFO
export TF_LOG=WARN
export TF_LOG=ERROR       # least verbose
```

- `TF_LOG` is an environment variable. Set it before running Terraform.
- `TF_LOG_PATH` — writes logs to a file instead of stderr:

```bash
export TF_LOG=TRACE
export TF_LOG_PATH="terraform.log"
```

- `TF_LOG_CORE` — logs only Terraform core (not providers).
- `TF_LOG_PROVIDER` — logs only provider operations.
- Unset with `unset TF_LOG` or `export TF_LOG=`.
- Use `TRACE` for full debugging output when diagnosing issues.

### Hands-On Focus Areas
- Import an existing resource using both the CLI command and the `import` block.
- Run `terraform state list` and `terraform state show` on a non-trivial configuration.
- Set `TF_LOG=TRACE` and observe the output during a plan.
- Use `terraform console` to test expressions.

### Tricky Areas
- `terraform import` does NOT generate configuration — you must write the resource block before importing.
- `terraform plan -generate-config-out` DOES generate config but only for resources being imported via `import` blocks.
- `TF_LOG` must be set to an exact level name — arbitrary strings are treated as `TRACE` (not an error, but unexpected behavior).
- `terraform state show` requires the full resource address including module path (e.g., `module.web.aws_instance.main`).
- `terraform console` loads state — it can evaluate resource attributes from existing state.

### Sample Questions

**Q1.** After running `terraform import`, what must you do to ensure the resource is fully managed?
- A) Run `terraform apply` to create the resource
- B) Write the resource configuration and adjust it until `terraform plan` shows no changes
- C) Run `terraform refresh` to sync the state
- D) Nothing — import handles everything automatically

**Answer: B.** `terraform import` only adds the resource to state. You must write (or generate) the matching configuration and iterate until the plan is clean.

**Q2.** Which environment variable directs Terraform log output to a file?
- A) `TF_LOG`
- B) `TF_LOG_PATH`
- C) `TF_LOG_FILE`
- D) `TF_OUTPUT`

**Answer: B.** `TF_LOG_PATH` specifies the file path for log output. `TF_LOG` sets the log level.

---

## Domain 8: HCP Terraform (~8%)

### Domain Overview
HCP Terraform (formerly Terraform Cloud) is HashiCorp's managed service for Terraform. This domain tests your understanding of its features for collaboration, governance, workspace organization, and integration. You do NOT need deep HCP Terraform administration experience — but you must understand its features and how it differs from open-source Terraform.

### Key Concepts

**8a — Use HCP Terraform to Create Infrastructure**
- HCP Terraform provides a managed execution environment — Terraform runs on HashiCorp's infrastructure, not your laptop.
- Execution modes:
  - **Remote execution** (default) — plan and apply run on HCP Terraform workers.
  - **Local execution** — plan and apply run locally; HCP Terraform stores state only.
  - **Agent execution** — runs on self-hosted agents within your network (for private infrastructure).
- State is stored in HCP Terraform, encrypted at rest, and versioned automatically.
- Variables are managed in the HCP Terraform UI or API — supports both Terraform variables and environment variables.
- Sensitive variables are write-only — once set, they cannot be read, only overwritten.

**8b — Collaboration and Governance Features**
- **Remote state sharing** — workspaces can share outputs with other workspaces (no need for `terraform_remote_state` data source on S3).
- **VCS integration** — connect to GitHub, GitLab, Bitbucket, or Azure DevOps. PRs trigger speculative plans.
- **Run triggers** — a successful apply in workspace A automatically triggers a run in workspace B.
- **Policy as Code (Sentinel/OPA)** — enforce governance rules before apply:
  - Sentinel is HashiCorp's proprietary policy language.
  - OPA (Open Policy Agent) is the open-source alternative.
  - Policies can enforce tagging standards, restrict instance types, require encryption, etc.
- **Cost estimation** — estimates monthly cost of planned changes before apply.
- **Private registry** — host private modules and providers for your organization.
- **Team management** — RBAC (Role-Based Access Control) with granular permissions at workspace and project levels.
- **SSO/SAML** — enterprise-tier SSO integration.
- **Audit logging** — track who did what and when.

**8c — Workspaces and Projects — NEW IN 004**

**Workspaces:**
- A workspace is the primary unit of organization in HCP Terraform.
- Each workspace has its own state, variables, and run history.
- Common patterns:
  - One workspace per environment: `app-dev`, `app-staging`, `app-prod`
  - One workspace per component: `network-prod`, `compute-prod`, `database-prod`
- HCP Terraform workspaces are NOT the same as CLI workspaces (`terraform workspace`).
  - CLI workspaces share the same configuration and switch between state files locally.
  - HCP Terraform workspaces are fully independent configurations with their own variables, state, and permissions.

**Projects (NEW):**
- Projects are a grouping mechanism above workspaces.
- A project contains multiple workspaces.
- Permissions can be set at the project level, applying to all workspaces within it.
- Use cases: group workspaces by team, application, or business unit.
- Example structure:
  ```
  Organization
    Project: "Platform Team"
      Workspace: platform-network-dev
      Workspace: platform-network-prod
      Workspace: platform-compute-dev
      Workspace: platform-compute-prod
    Project: "Application Team"
      Workspace: app-api-dev
      Workspace: app-api-prod
      Workspace: app-frontend-dev
      Workspace: app-frontend-prod
  ```

**8d — HCP Terraform Integration**

Configure HCP Terraform in configuration:

```hcl
terraform {
  cloud {
    organization = "my-org"

    workspaces {
      name = "my-workspace"
    }
  }
}
```

Or use workspace tags for dynamic matching:
```hcl
terraform {
  cloud {
    organization = "my-org"

    workspaces {
      tags = ["app:web", "env:prod"]
    }
  }
}
```

- The `cloud` block replaces the legacy `backend "remote"` configuration.
- `terraform login` authenticates to HCP Terraform and stores the token in `~/.terraform.d/credentials.tfrc.json`.
- After configuring the `cloud` block, run `terraform init` to initialize the HCP Terraform backend.
- The `-auto-approve` flag works with HCP Terraform for automated pipelines.

**Free tier vs paid tiers:**
- **Free**: up to 500 managed resources, remote state, remote runs, basic team management.
- **Standard**: unlimited resources, team management, Sentinel policies, SSO.
- **Plus**: audit logging, drift detection, continuous validation, self-hosted agents.

### Hands-On Focus Areas
- Create a free HCP Terraform account at https://app.terraform.io.
- Create an organization, project, and workspace.
- Configure a local Terraform config with the `cloud` block and run `terraform init` + `terraform apply`.
- Set variables (both Terraform and environment variables) in the HCP Terraform UI.
- Connect a VCS repository and observe speculative plans on PRs.
- Share state outputs between workspaces.

### Tricky Areas
- HCP Terraform workspaces and CLI workspaces are fundamentally different concepts. The exam WILL test this distinction.
- The `cloud` block and `backend` block are mutually exclusive — you cannot use both.
- `terraform login` stores the API token locally. CI/CD systems typically set the `TF_TOKEN_app_terraform_io` environment variable instead.
- Remote execution means your local machine does NOT need cloud provider credentials — the credentials are configured in the HCP Terraform workspace.
- Speculative plans (triggered by PRs) are plan-only — they never auto-apply.
- Projects are an organizational feature — they do not affect Terraform execution behavior.
- Sentinel policies are checked between plan and apply — a policy failure blocks the apply.

### Sample Questions

**Q1.** What is the relationship between projects and workspaces in HCP Terraform?
- A) A workspace contains multiple projects
- B) Projects and workspaces are the same thing
- C) A project contains multiple workspaces
- D) Projects replace workspaces in the latest version

**Answer: C.** Projects are a grouping mechanism that contain multiple workspaces, enabling project-level permissions and organization.

**Q2.** How does an HCP Terraform workspace differ from a CLI workspace created with `terraform workspace`?
- A) They are identical in functionality
- B) CLI workspaces have their own variables; HCP workspaces do not
- C) HCP workspaces are fully independent with separate state, variables, and permissions; CLI workspaces share the same configuration
- D) HCP workspaces can only be used with AWS

**Answer: C.** HCP Terraform workspaces are fully independent units. CLI workspaces share the same configuration directory and just switch state files.

**Q3.** Which block should you use in Terraform 1.12 to configure HCP Terraform integration?
- A) `backend "remote"`
- B) `backend "s3"`
- C) `cloud`
- D) `provider "hcp"`

**Answer: C.** The `cloud` block (inside `terraform {}`) is the current way to configure HCP Terraform. `backend "remote"` is the legacy approach and still works but is not recommended for new configurations.

---

## Quick Reference: NEW in 004 Topics

| Topic | Objective | What to Know |
|---|---|---|
| `depends_on` | 4f | Explicit dependencies, when implicit is not enough, affects creation AND destruction order |
| `create_before_destroy` | 4f | Lifecycle meta-argument, creates replacement before destroying old resource |
| Custom validation | 4g | `validation` on variables, `precondition`/`postcondition` on resources and data sources |
| Ephemeral values | 4g/4h | Variables with `ephemeral = true` not stored in state; write-only resource arguments |
| `moved` blocks | 6d | Declarative rename/reorganize without destroy; replaces `terraform state mv` |
| `removed` blocks | 6d | Declarative unmanage; `destroy = false` keeps infrastructure; replaces `terraform state rm` |
| HCP Terraform projects | 8c | Organizational grouping above workspaces; project-level permissions |
| `cloud` block | 8d | Replaces `backend "remote"`; workspace tags for dynamic matching |

---

*Last updated: 2026-03-18 | Aligned with Terraform 1.12 and HCTA0-004 exam objectives*
