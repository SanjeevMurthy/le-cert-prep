# Mock Exam 1 — HashiCorp Terraform Associate 004

Full-length practice exam simulating real exam conditions.

**Instructions:**
- Set a timer for **60 minutes**
- Answer all 57 questions before checking the answer key
- Do NOT look at the answer key section until you have finished
- Mark questions you are unsure about and revisit them if time permits
- There is no penalty for guessing — answer every question

**Question Distribution:**
- Domain 1 (IaC): 5 questions
- Domain 2 (Fundamentals): 7 questions
- Domain 3 (Workflow): 10 questions
- Domain 4 (Configuration): 14 questions
- Domain 5 (Modules): 7 questions
- Domain 6 (State): 7 questions
- Domain 7 (Maintenance): 3 questions
- Domain 8 (HCP Terraform): 4 questions

---

# EXAM QUESTIONS

## Question 1
Which of the following BEST describes Infrastructure as Code?

- A) A graphical dashboard for monitoring cloud infrastructure
- B) The practice of managing infrastructure through machine-readable definition files
- C) A cloud provider's API for creating resources programmatically
- D) A method of manually documenting infrastructure configurations

## Question 2
True or False: Terraform is an imperative infrastructure provisioning tool.

- A) True
- B) False

## Question 3
What is a key benefit of using IaC for disaster recovery?

- A) IaC automatically detects disasters and triggers recovery
- B) IaC eliminates the possibility of infrastructure failure
- C) Entire environments can be rebuilt from code stored in version control
- D) IaC replicates data across regions automatically

## Question 4
Which of the following describes Terraform's approach to multi-cloud deployments?

- A) Terraform automatically translates resource definitions between cloud providers
- B) Terraform provides a consistent workflow across providers through its plugin-based architecture
- C) Terraform requires separate installations for each cloud provider
- D) Terraform only supports AWS and Azure for multi-cloud

## Question 5
Which TWO are advantages of using IaC compared to manual infrastructure management? (Choose 2)

- A) Changes can be peer-reviewed through version control workflows
- B) Infrastructure configurations are guaranteed to be error-free
- C) Environments can be consistently reproduced from the same code
- D) IaC eliminates the need for access control and security policies
- E) IaC removes the requirement for cloud provider knowledge

## Question 6
What is the format of a Terraform provider source address?

- A) `<PROVIDER>/<VERSION>`
- B) `<NAMESPACE>/<TYPE>`
- C) `<TYPE>/<NAMESPACE>/<PROVIDER>`
- D) `<REGISTRY>/<PROVIDER>`

## Question 7
Which version of the AWS provider would `~> 4.5.0` allow?

- A) 4.6.0
- B) 5.0.0
- C) 4.5.3
- D) 4.4.9

## Question 8
What command downloads and installs Terraform providers?

- A) `terraform download`
- B) `terraform providers`
- C) `terraform init`
- D) `terraform get`

## Question 9
Where are downloaded provider plugins stored?

- A) `~/.terraform/plugins/`
- B) `.terraform/providers/`
- C) `/usr/local/terraform/providers/`
- D) `terraform.tfstate`

## Question 10
How do you configure multiple instances of the same provider in a single configuration?

- A) Use the `count` meta-argument on the provider block
- B) Use the `for_each` meta-argument on the provider block
- C) Use the `alias` meta-argument on the provider block
- D) Create separate `.tf` files for each provider instance

## Question 11
What is stored in the Terraform state file?

- A) The Terraform configuration source code
- B) A mapping between resource configurations and real-world resource identifiers
- C) The provider plugin binaries
- D) CI/CD pipeline definitions

## Question 12
Which provider tier indicates the provider is maintained by HashiCorp?

- A) Community
- B) Partner
- C) Official
- D) Enterprise

## Question 13
What is the first command you should run when working with a new Terraform configuration?

- A) `terraform plan`
- B) `terraform validate`
- C) `terraform apply`
- D) `terraform init`

## Question 14
Which of the following does `terraform init` perform? (Choose 2)

- A) Downloads required provider plugins
- B) Validates HCL syntax
- C) Downloads referenced modules
- D) Creates cloud resources
- E) Generates an execution plan

## Question 15
True or False: `terraform validate` makes API calls to verify that resource configurations will succeed.

- A) True
- B) False

## Question 16
What does the `~` symbol mean in `terraform plan` output?

- A) The resource will be created
- B) The resource will be destroyed
- C) The resource will be updated in-place
- D) The resource is unchanged

## Question 17
What happens when you run `terraform apply` without a saved plan file?

- A) Terraform applies changes immediately without any plan
- B) Terraform generates a plan, displays it, and prompts for confirmation
- C) Terraform errors out and requires a saved plan file
- D) Terraform only shows the plan but does not apply

## Question 18
What is the purpose of `terraform plan -out=tfplan`?

- A) To export the plan as a human-readable text file
- B) To save the plan as a binary file that can be applied later with exact fidelity
- C) To create a backup of the state file
- D) To generate documentation of planned changes

## Question 19
In what order does `terraform destroy` remove resources?

- A) Alphabetical order by resource name
- B) Random order
- C) Reverse dependency order — dependents are destroyed before their dependencies
- D) The order they appear in the configuration file

## Question 20
Which `terraform fmt` flag is useful in a CI pipeline to check if files are properly formatted without modifying them?

- A) `-recursive`
- B) `-check`
- C) `-diff`
- D) `-write`

## Question 21
Which command replaces the deprecated `terraform refresh`?

- A) `terraform plan -refresh=true`
- B) `terraform apply -refresh-only`
- C) `terraform state refresh`
- D) `terraform init -refresh`

## Question 22
True or False: `terraform validate` can run successfully without first running `terraform init`.

- A) True
- B) False

## Question 23
What is the correct syntax for a Terraform data source?

- A)
```hcl
source "aws_ami" "ubuntu" {
  most_recent = true
}
```

- B)
```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
}
```

- C)
```hcl
read "aws_ami" "ubuntu" {
  most_recent = true
}
```

- D)
```hcl
lookup "aws_ami" "ubuntu" {
  most_recent = true
}
```

## Question 24
Given the following resources, what implicit dependency exists?

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "web" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

- A) `aws_vpc.main` depends on `aws_subnet.web`
- B) `aws_subnet.web` depends on `aws_vpc.main`
- C) There is no dependency between the resources
- D) Both resources depend on each other (circular)

## Question 25
Which of the following variable types represents an ordered collection of values of the same type?

- A) `map(string)`
- B) `set(string)`
- C) `list(string)`
- D) `object({name = string})`

## Question 26
How are Terraform output values displayed?

- A) Only in the state file, never on the command line
- B) After `terraform apply` completes (unless marked sensitive) and via `terraform output`
- C) Only through `terraform show`
- D) Outputs are only available to other modules, never displayed

## Question 27
What does the following expression return?

```hcl
lookup({env = "prod", region = "us-east-1"}, "team", "unknown")
```

- A) `"prod"`
- B) `"us-east-1"`
- C) `"unknown"`
- D) An error

## Question 28
When using `count`, how do you reference the third instance of a resource?

- A) `aws_instance.web.2`
- B) `aws_instance.web[2]`
- C) `aws_instance.web[3]`
- D) `aws_instance.web["2"]`

## Question 29
What does `for_each` iterate over?

- A) Only lists
- B) Only maps
- C) Maps or sets
- D) Any Terraform value

## Question 30
When should you use `depends_on` explicitly?

- A) On every resource for clarity
- B) When a dependency exists but cannot be expressed through resource attribute references
- C) Only when using the `count` meta-argument
- D) When deploying to multiple regions

## Question 31
What does the following lifecycle configuration accomplish?

```hcl
lifecycle {
  prevent_destroy = true
}
```

- A) Prevents the resource from being modified
- B) Causes Terraform to error if a plan would destroy the resource
- C) Makes the resource immune to `terraform destroy`
- D) Prevents other resources from depending on this resource

## Question 32
What is the correct syntax for a precondition on a resource?

- A)
```hcl
resource "aws_instance" "web" {
  precondition {
    condition     = var.ami != ""
    error_message = "AMI must not be empty."
  }
}
```

- B)
```hcl
resource "aws_instance" "web" {
  lifecycle {
    precondition {
      condition     = var.ami != ""
      error_message = "AMI must not be empty."
    }
  }
}
```

- C)
```hcl
resource "aws_instance" "web" {
  validation {
    condition     = var.ami != ""
    error_message = "AMI must not be empty."
  }
}
```

- D)
```hcl
precondition "aws_instance" "web" {
  condition     = var.ami != ""
  error_message = "AMI must not be empty."
}
```

## Question 33
A variable has `sensitive = true`. Which statement is correct?

- A) The variable's value is encrypted in the state file
- B) The variable's value is redacted from CLI output but still stored in plaintext in state
- C) The variable cannot be passed via command-line flags
- D) The variable is never stored anywhere

## Question 34
Which function converts a Terraform map to a JSON string?

- A) `tojson()`
- B) `jsonencode()`
- C) `json()`
- D) `encode_json()`

## Question 35
What does the `self` reference represent inside a `postcondition` block?

- A) The Terraform configuration as a whole
- B) The current resource whose attributes are being validated
- C) The provider configuration
- D) The state file

## Question 36
What is the result of this conditional expression when `var.environment` is `"prod"`?

```hcl
var.environment == "prod" ? 3 : 1
```

- A) `"prod"`
- B) `1`
- C) `3`
- D) `true`

## Question 37
Where does a Terraform module look for its source code?

- A) Only in the Terraform Registry
- B) Only in local directories
- C) In the location specified by the `source` argument, which can be local, registry, Git, S3, or HTTP
- D) In the `.terraform/modules/` directory exclusively

## Question 38
True or False: A child module can directly access variables defined in the root module without them being explicitly passed.

- A) True
- B) False

## Question 39
What is the correct way to pass a value to a child module's input variable?

- A) Set a `TF_VAR_*` environment variable in the child module
- B) Define the variable as a module argument in the calling module block
- C) Use `terraform apply -var` when running from the child module directory
- D) Declare the variable as a global in `terraform.tfvars`

## Question 40
What does `terraform init -upgrade` do regarding modules?

- A) Upgrades Terraform to the latest version
- B) Downloads the latest module versions within version constraints, ignoring previously downloaded versions
- C) Removes all cached modules
- D) Upgrades modules to the latest version regardless of constraints

## Question 41
Which statement about module versioning is correct?

- A) The `version` argument works with all module source types
- B) The `version` argument only works with modules from a Terraform registry
- C) Module versions are tracked in `.terraform.lock.hcl`
- D) Local modules support the `version` argument

## Question 42
How do you reference a specific resource inside a module that was created using `for_each`?

```hcl
module "server" {
  source   = "./modules/server"
  for_each = toset(["web", "api"])
  name     = each.key
}
```

- A) `module.server.instance_id`
- B) `module.server["web"].instance_id`
- C) `module.server[0].instance_id`
- D) `module.server.web.instance_id`

## Question 43
What is the purpose of Terraform's dependency lock file (`.terraform.lock.hcl`)?

- A) To lock the state file during operations
- B) To record exact provider versions and hashes for reproducible installations
- C) To lock module versions
- D) To prevent configuration changes

## Question 44
Which backend feature enables state locking when using the S3 backend?

- A) S3 versioning
- B) S3 server-side encryption
- C) A DynamoDB table
- D) S3 object locking

## Question 45
What does `terraform state list` display?

- A) All variables in the configuration
- B) All resource addresses tracked in the current state
- C) All available Terraform commands
- D) All provider versions installed

## Question 46
A developer renamed `aws_instance.app` to `aws_instance.application` in the configuration. Without any additional steps, what would `terraform plan` show?

- A) No changes
- B) One resource to destroy (`aws_instance.app`) and one to create (`aws_instance.application`)
- C) One resource update
- D) An error

## Question 47
Which configuration correctly handles the rename from Question 46 without destroying the resource?

- A)
```hcl
import {
  to = aws_instance.application
  id = "i-1234567890abcdef0"
}
```

- B)
```hcl
moved {
  from = aws_instance.app
  to   = aws_instance.application
}
```

- C)
```hcl
renamed {
  from = aws_instance.app
  to   = aws_instance.application
}
```

- D)
```hcl
resource "aws_instance" "application" {
  lifecycle {
    ignore_changes = all
  }
}
```

## Question 48
What does `terraform init -migrate-state` do?

- A) Exports state as JSON
- B) Migrates state from one backend to another
- C) Resets state to an empty state
- D) Migrates resources from one cloud provider to another

## Question 49
Which data source reads output values from another Terraform configuration's remote state?

- A) `data "terraform_state_outputs"`
- B) `data "terraform_remote_state"`
- C) `data "remote_state"`
- D) `data "backend_state"`

## Question 50
What is the correct syntax for the `import` block in Terraform?

- A)
```hcl
import {
  resource = aws_instance.web
  id       = "i-1234567890abcdef0"
}
```

- B)
```hcl
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}
```

- C)
```hcl
import "aws_instance" "web" {
  id = "i-1234567890abcdef0"
}
```

- D)
```hcl
terraform import aws_instance.web i-1234567890abcdef0
```

## Question 51
Which command shows the attributes of a specific resource in state?

- A) `terraform state list aws_instance.web`
- B) `terraform state show aws_instance.web`
- C) `terraform show -resource aws_instance.web`
- D) `terraform inspect aws_instance.web`

## Question 52
What is the MOST verbose Terraform log level?

- A) DEBUG
- B) INFO
- C) TRACE
- D) WARN

## Question 53
What is the difference between HCP Terraform workspaces and CLI workspaces?

- A) They are identical in functionality
- B) HCP workspaces are fully independent (separate state, variables, permissions); CLI workspaces share the same configuration and switch state files
- C) CLI workspaces offer more features than HCP workspaces
- D) HCP workspaces cannot store state

## Question 54
Which block configures HCP Terraform integration in Terraform 1.12?

- A) `backend "remote"`
- B) `cloud`
- C) `provider "terraform-cloud"`
- D) `backend "hcp"`

## Question 55
What role do projects serve in HCP Terraform?

- A) Projects are an alternative to workspaces
- B) Projects group workspaces and enable project-level permissions
- C) Projects store Terraform state
- D) Projects define provider configurations

## Question 56
When do Sentinel policies execute in HCP Terraform?

- A) During `terraform init`
- B) During `terraform plan`
- C) Between plan and apply
- D) After `terraform apply` completes

## Question 57
True or False: The `cloud` block and `backend` block can be used together in the same Terraform configuration.

- A) True
- B) False

---

# STOP

Set down your pen (or close this section). Do not proceed to the answer key until you have answered all 57 questions.

---
---
---

# ANSWER KEY

## Scoring

Count your correct answers and calculate your percentage:

| Correct Answers | Percentage | Result |
|---|---|---|
| 50-57 | 88-100% | Strong pass |
| 40-49 | 70-86% | Pass |
| 34-39 | 60-68% | Near miss — review weak domains |
| Below 34 | Below 60% | Study more before scheduling the exam |

For multi-select questions, you must select ALL correct answers to receive credit.

---

## Question 1 — Answer: B
**Domain 1a | Easy**

Infrastructure as Code is the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes.

- A is wrong — IaC is code-based, not GUI-based. Dashboards are monitoring tools, not IaC.
- **B is correct** — this is the textbook definition of IaC.
- C is wrong — cloud APIs are what IaC tools call; the API itself is not IaC.
- D is wrong — manual documentation is the opposite of IaC. IaC is the documentation (self-documenting code).

---

## Question 2 — Answer: B (False)
**Domain 1a | Easy**

Terraform is a **declarative** tool, not imperative. You describe the desired end state, and Terraform determines the steps to reach it. Imperative tools require you to specify step-by-step instructions.

---

## Question 3 — Answer: C
**Domain 1b | Easy**

- A is wrong — IaC does not automatically detect disasters. That requires monitoring and alerting tools.
- B is wrong — IaC does not prevent infrastructure failures.
- **C is correct** — if infrastructure is destroyed, the same IaC configuration can be used to rebuild it identically.
- D is wrong — data replication is a separate concern handled by database and storage services, not IaC itself.

---

## Question 4 — Answer: B
**Domain 1c | Medium**

- A is wrong — Terraform does NOT translate resource definitions between providers. `aws_instance` and `google_compute_instance` are different resource types.
- **B is correct** — Terraform's provider plugin architecture enables the same workflow (init/plan/apply) regardless of target platform.
- C is wrong — a single Terraform binary works with all providers via downloaded plugins.
- D is wrong — Terraform supports hundreds of providers, not just AWS and Azure.

---

## Question 5 — Answer: A, C
**Domain 1b | Medium**

- **A is correct** — IaC files in version control enable pull request reviews for infrastructure changes.
- B is wrong — IaC does not guarantee error-free configurations. It enables testing and review but humans still write the code.
- **C is correct** — the same configuration produces consistent environments, eliminating configuration drift.
- D is wrong — IaC does not replace security controls. You still need IAM, network policies, etc.
- E is wrong — you need cloud knowledge to write correct Terraform configurations.

---

## Question 6 — Answer: B
**Domain 2a | Easy**

The provider source address format is `<NAMESPACE>/<TYPE>`, for example `hashicorp/aws` or `kreuzwerker/docker`.

- A is wrong — version is specified separately in a `version` attribute, not in the source address.
- **B is correct** — `<NAMESPACE>/<TYPE>` is the standard format.
- C is wrong — this reverses the order and adds an extra component.
- D is wrong — `<REGISTRY>/<PROVIDER>` is not the correct format. The registry hostname is optional (defaults to `registry.terraform.io`).

---

## Question 7 — Answer: C
**Domain 2a | Medium**

`~> 4.5.0` allows `>= 4.5.0, < 4.6.0`. Only the rightmost specified component (patch) can increment.

- A is wrong — `4.6.0` is `>= 4.6.0`, which violates the `< 4.6.0` upper bound.
- B is wrong — `5.0.0` is far outside the constraint.
- **C is correct** — `4.5.3` falls within `>= 4.5.0, < 4.6.0`.
- D is wrong — `4.4.9` is below the `>= 4.5.0` minimum.

---

## Question 8 — Answer: C
**Domain 2a | Easy**

- A is wrong — `terraform download` is not a valid command.
- B is wrong — `terraform providers` lists required providers and their configurations but does not download them.
- **C is correct** — `terraform init` downloads and installs providers, modules, and initializes the backend.
- D is wrong — `terraform get` downloads modules only, not providers.

---

## Question 9 — Answer: B
**Domain 2a | Medium**

- A is wrong — this is not the standard provider download path.
- **B is correct** — providers are downloaded to `.terraform/providers/` in the working directory.
- C is wrong — there is no system-wide Terraform provider directory by default.
- D is wrong — `terraform.tfstate` is the state file, not the provider storage location.

---

## Question 10 — Answer: C
**Domain 2c | Easy**

- A is wrong — `count` is not a valid meta-argument for provider blocks.
- B is wrong — `for_each` is not a valid meta-argument for provider blocks.
- **C is correct** — `alias` allows multiple configurations of the same provider (e.g., two AWS regions).
- D is wrong — separate files do not create separate provider instances. All `.tf` files in a directory are merged.

---

## Question 11 — Answer: B
**Domain 2d | Easy**

- A is wrong — source code is in `.tf` files, not state.
- **B is correct** — state maps configuration resource addresses (e.g., `aws_instance.web`) to real-world IDs (e.g., `i-1234567890abcdef0`).
- C is wrong — provider binaries are stored in `.terraform/providers/`.
- D is wrong — CI/CD definitions are in separate pipeline files, not Terraform state.

---

## Question 12 — Answer: C
**Domain 2b | Easy**

- A is wrong — Community providers are maintained by individuals or organizations without HashiCorp review.
- B is wrong — Partner providers are maintained by technology partners, reviewed by HashiCorp.
- **C is correct** — Official providers are owned and maintained by HashiCorp.
- D is wrong — "Enterprise" is not a provider tier.

---

## Question 13 — Answer: D
**Domain 3b | Easy**

- A is wrong — `plan` requires providers, which require `init` to download.
- B is wrong — `validate` requires provider schemas, which require `init`.
- C is wrong — `apply` cannot run without initialization.
- **D is correct** — `terraform init` must be run first to download providers, modules, and configure the backend.

---

## Question 14 — Answer: A, C
**Domain 3b | Medium**

- **A is correct** — `init` downloads providers specified in `required_providers`.
- B is wrong — HCL validation is `terraform validate`, not `init`.
- **C is correct** — `init` downloads modules referenced by `module` blocks.
- D is wrong — `init` does not create cloud resources. That is `apply`.
- E is wrong — execution plans are generated by `terraform plan`, not `init`.

---

## Question 15 — Answer: B (False)
**Domain 3c | Medium**

`terraform validate` performs local-only checks. It verifies HCL syntax and semantic correctness against provider schemas but does NOT make API calls. It cannot check credential validity, resource existence, or permission issues. Those errors surface during `plan` or `apply`.

---

## Question 16 — Answer: C
**Domain 3d | Easy**

- A is wrong — creation is `+`.
- B is wrong — destruction is `-`.
- **C is correct** — `~` indicates an in-place update.
- D is wrong — unchanged resources are not shown in the plan (or shown as "no changes" in verbose output).

---

## Question 17 — Answer: B
**Domain 3e | Easy**

- A is wrong — Terraform always generates and shows a plan before applying (unless using a saved plan with `-auto-approve`).
- **B is correct** — without a saved plan file, `apply` first generates a plan, displays it, and prompts for "yes" confirmation.
- C is wrong — a saved plan file is optional, not required.
- D is wrong — `apply` does apply after confirmation, not just show the plan.

---

## Question 18 — Answer: B
**Domain 3d | Medium**

- A is wrong — the saved plan is a binary file, not human-readable.
- **B is correct** — a saved plan captures the exact changes. `terraform apply tfplan` applies precisely those changes without recalculating.
- C is wrong — this is not a state backup mechanism.
- D is wrong — it is a binary execution plan, not documentation.

---

## Question 19 — Answer: C
**Domain 3f | Medium**

- A is wrong — Terraform uses the dependency graph, not alphabetical order.
- B is wrong — destruction order is deterministic, not random.
- **C is correct** — Terraform destroys in reverse dependency order. Resources that depend on others are destroyed first (e.g., EC2 instance before its VPC).
- D is wrong — file order does not determine execution order. The dependency graph does.

---

## Question 20 — Answer: B
**Domain 3g | Easy**

- A is wrong — `-recursive` formats files in subdirectories but does modify them.
- **B is correct** — `-check` returns a non-zero exit code if files need formatting, without modifying them. Ideal for CI pipelines.
- C is wrong — `-diff` shows what would change but still modifies files (unless combined with other flags). `-check` is the standard CI flag.
- D is wrong — `-write` is not a standard `terraform fmt` flag (writing is the default behavior).

---

## Question 21 — Answer: B
**Domain 3e | Medium**

- A is wrong — `-refresh=true` is the default behavior of `plan` and `apply`; it is not a replacement for `terraform refresh`.
- **B is correct** — `terraform apply -refresh-only` updates state to match real infrastructure without planning any changes. This replaces the deprecated standalone `terraform refresh` command.
- C is wrong — `terraform state refresh` is not a valid command.
- D is wrong — `terraform init -refresh` is not a valid flag.

---

## Question 22 — Answer: B (False)
**Domain 3c | Medium**

`terraform validate` requires `terraform init` to have been run first because it needs provider schemas to validate resource attribute names and types. Without provider schemas, validate cannot determine if resource arguments are valid.

---

## Question 23 — Answer: B
**Domain 4a | Easy**

- A is wrong — `source` is not a valid block type in Terraform.
- **B is correct** — `data` is the correct keyword for data source blocks.
- C is wrong — `read` is not a valid block type.
- D is wrong — `lookup` is a function, not a block type.

---

## Question 24 — Answer: B
**Domain 4b | Easy**

- A is wrong — the VPC does not reference the subnet.
- **B is correct** — `aws_subnet.web` references `aws_vpc.main.id`, creating an implicit dependency. Terraform creates the VPC first, then the subnet.
- C is wrong — there is a clear dependency through the `vpc_id` attribute reference.
- D is wrong — the dependency is one-directional, not circular.

---

## Question 25 — Answer: C
**Domain 4d | Easy**

- A is wrong — `map` is a collection of key-value pairs, not an ordered list.
- B is wrong — `set` is an UNORDERED collection with no duplicates.
- **C is correct** — `list` is an ordered collection of values of the same type, accessed by index.
- D is wrong — `object` is a structural type with named attributes of potentially different types.

---

## Question 26 — Answer: B
**Domain 4c | Medium**

- A is wrong — outputs are displayed in CLI output after apply (unless sensitive).
- **B is correct** — outputs are shown after `terraform apply` completes. Sensitive outputs are redacted from display but still stored in state. `terraform output` shows all outputs at any time.
- C is wrong — `terraform show` displays state or plan, not specifically outputs.
- D is wrong — outputs are displayed to the user, not just available to other modules.

---

## Question 27 — Answer: C
**Domain 4e | Medium**

`lookup(map, key, default)` searches for `key` in `map`. If found, returns the value. If not found, returns `default`.

- A is wrong — `"prod"` is the value for key `"env"`, but the function is looking for key `"team"`.
- B is wrong — `"us-east-1"` is the value for key `"region"`, not `"team"`.
- **C is correct** — the key `"team"` does not exist in the map, so `lookup` returns the default value `"unknown"`.
- D is wrong — `lookup` with a default value does not error on missing keys.

---

## Question 28 — Answer: B
**Domain 4e | Easy**

- A is wrong — dot notation (`resource.name.index`) is not valid for indexed resources.
- **B is correct** — `count`-based resources use zero-based numeric indices in square brackets. The third instance is index `[2]` (0, 1, 2).
- C is wrong — `[3]` would be the fourth instance.
- D is wrong — `["2"]` uses string indexing, which is for `for_each` with string keys.

---

## Question 29 — Answer: C
**Domain 4e | Easy**

- A is wrong — `for_each` does not accept lists directly (you must convert with `toset()`).
- B is wrong — `for_each` works with both maps and sets.
- **C is correct** — `for_each` accepts a map or a set. For lists, convert with `toset()`.
- D is wrong — `for_each` specifically requires a map or set, not any arbitrary type.

---

## Question 30 — Answer: B
**Domain 4f — NEW | Medium**

- A is wrong — overusing `depends_on` adds unnecessary constraints and slows parallelism.
- **B is correct** — use `depends_on` only when the dependency is real but there is no attribute reference to express it implicitly (e.g., IAM policy must exist before an EC2 instance can use it, but no attribute is referenced).
- C is wrong — `count` does not require `depends_on`.
- D is wrong — multi-region deployment uses provider aliases, not `depends_on`.

---

## Question 31 — Answer: B
**Domain 4f — NEW | Medium**

- A is wrong — `prevent_destroy` does not prevent modifications (updates in place). It only prevents destruction.
- **B is correct** — if a plan includes destroying this resource, Terraform raises an error and refuses to proceed. This is a safety net for critical resources.
- C is wrong — `terraform destroy` with `prevent_destroy = true` will error, but you can remove `prevent_destroy` from the config and then destroy. It is not permanent immunity.
- D is wrong — `prevent_destroy` has nothing to do with dependencies.

---

## Question 32 — Answer: B
**Domain 4g — NEW | Hard**

- A is wrong — `precondition` must be nested inside a `lifecycle` block on the resource.
- **B is correct** — preconditions and postconditions are placed inside the `lifecycle` block of a resource or data source.
- C is wrong — `validation` blocks are for variables, not resources.
- D is wrong — `precondition` is not a standalone top-level block.

---

## Question 33 — Answer: B
**Domain 4h | Medium**

- A is wrong — `sensitive = true` does NOT encrypt the state file. State stores the value in plaintext.
- **B is correct** — the `sensitive` flag redacts the value from Terraform CLI output (`plan`, `apply`, `output`) but the value is still stored in plaintext in the state file.
- C is wrong — sensitive variables CAN be passed via `-var` flags (though this exposes them in shell history).
- D is wrong — the value is stored in state. That is why encrypted remote backends are essential.

---

## Question 34 — Answer: B
**Domain 4e | Easy**

- A is wrong — `tojson()` is not a Terraform function.
- **B is correct** — `jsonencode()` converts a Terraform value (map, list, etc.) to a JSON-formatted string.
- C is wrong — `json()` is not a Terraform function.
- D is wrong — `encode_json()` is not a Terraform function.

---

## Question 35 — Answer: B
**Domain 4g — NEW | Medium**

- A is wrong — `self` does not refer to the entire configuration.
- **B is correct** — inside a `postcondition`, `self` refers to the current resource instance, allowing you to validate computed attributes after creation (e.g., `self.public_ip != ""`).
- C is wrong — `self` does not reference provider configuration.
- D is wrong — `self` does not reference the state file.

---

## Question 36 — Answer: C
**Domain 4e | Easy**

The conditional `condition ? true_value : false_value` evaluates the condition. Since `var.environment == "prod"` is `true`, it returns the true branch value `3`.

- A is wrong — the expression returns a number, not the variable value.
- B is wrong — `1` is the false branch, but the condition is true.
- **C is correct** — condition is true, so the true branch `3` is returned.
- D is wrong — the expression returns the selected value, not the boolean result of the condition.

---

## Question 37 — Answer: C
**Domain 5a | Easy**

- A is wrong — Terraform supports many module sources, not just the Registry.
- B is wrong — local paths are just one of many valid sources.
- **C is correct** — the `source` argument can specify local paths, Terraform Registry, GitHub, generic Git, S3, GCS, or HTTP URLs.
- D is wrong — `.terraform/modules/` is where downloaded modules are cached, not where source code is authored.

---

## Question 38 — Answer: B (False)
**Domain 5b | Easy**

Terraform modules have strict variable scoping. A child module can only access values that are explicitly passed to it as module arguments. There is no global variable scope. All data flow between modules must be explicit.

---

## Question 39 — Answer: B
**Domain 5b | Medium**

- A is wrong — `TF_VAR_*` environment variables are processed by the root module, not child modules. Values flow to child modules via module arguments.
- **B is correct** — you pass values to a child module by setting them as arguments in the `module` block: `module "web" { source = "./modules/web"; instance_type = "t3.micro" }`.
- C is wrong — you do not `cd` into a child module directory and run `apply` separately.
- D is wrong — `terraform.tfvars` sets root module variables, not child module variables directly.

---

## Question 40 — Answer: B
**Domain 5d | Medium**

- A is wrong — `init -upgrade` does not upgrade the Terraform binary.
- **B is correct** — `-upgrade` tells `init` to download the latest provider and module versions within configured constraints, ignoring previously cached versions.
- C is wrong — it does not remove cached modules; it downloads newer versions.
- D is wrong — it respects version constraints; it does not download versions outside the constraints.

---

## Question 41 — Answer: B
**Domain 5d | Medium**

- A is wrong — `version` only works with Terraform Registry sources.
- **B is correct** — the `version` argument is exclusively for modules sourced from a Terraform registry (public or private). Git sources use `?ref=`, local sources have no versioning mechanism.
- C is wrong — `.terraform.lock.hcl` tracks provider versions, NOT module versions.
- D is wrong — local modules do not support the `version` argument.

---

## Question 42 — Answer: B
**Domain 5c | Medium**

- A is wrong — without a key, this reference is ambiguous when `for_each` was used.
- **B is correct** — when a module uses `for_each`, each instance is addressed by its key: `module.server["web"].instance_id`.
- C is wrong — numeric indices `[0]` are for `count`, not `for_each`.
- D is wrong — `module.server.web` is not valid Terraform syntax for module instances.

---

## Question 43 — Answer: B
**Domain 2a | Medium**

- A is wrong — state locking during operations uses backend-specific mechanisms (e.g., DynamoDB), not the lock file.
- **B is correct** — `.terraform.lock.hcl` records the exact provider versions selected and their cryptographic hashes, ensuring every team member and CI system uses identical provider binaries.
- C is wrong — the lock file does NOT track module versions, only provider versions.
- D is wrong — the lock file does not prevent configuration changes.

---

## Question 44 — Answer: C
**Domain 6b | Medium**

- A is wrong — S3 versioning provides state version history but not locking.
- B is wrong — encryption protects state at rest but does not prevent concurrent access.
- **C is correct** — the S3 backend uses a DynamoDB table for state locking. The table stores lock entries that prevent concurrent operations.
- D is wrong — S3 object locking (WORM compliance) is for regulatory retention, not Terraform state locking.

---

## Question 45 — Answer: B
**Domain 7b | Easy**

- A is wrong — `state list` shows resources in state, not variables.
- **B is correct** — `terraform state list` outputs all resource addresses currently tracked in the state file.
- C is wrong — that would be `terraform -help` or documentation.
- D is wrong — that would be `terraform providers` or inspection of `.terraform.lock.hcl`.

---

## Question 46 — Answer: B
**Domain 6d — NEW | Medium**

- A is wrong — Terraform would see a new name without a state entry and an old name in state without a config block.
- **B is correct** — without a `moved` block, Terraform sees `aws_instance.app` in state with no matching config (destroy) and `aws_instance.application` in config with no state entry (create). It plans one destroy and one create.
- C is wrong — Terraform does not recognize renames as updates.
- D is wrong — this is valid Terraform behavior, not an error condition.

---

## Question 47 — Answer: B
**Domain 6d — NEW | Medium**

- A is wrong — `import` brings external resources into state; it does not handle renames of existing managed resources.
- **B is correct** — `moved { from = aws_instance.app; to = aws_instance.application }` tells Terraform the resource was renamed. Terraform updates the state address without destroying or recreating.
- C is wrong — `renamed` is not a valid Terraform block type.
- D is wrong — `ignore_changes = all` prevents updates to the resource but does not handle the rename problem. Terraform would still plan a destroy of the old name and create of the new name.

---

## Question 48 — Answer: B
**Domain 6c | Medium**

- A is wrong — state export is `terraform state pull`.
- **B is correct** — `-migrate-state` copies the state from the old backend to the newly configured backend during `init`.
- C is wrong — it does not reset state; it migrates it.
- D is wrong — backend migration is about state storage location, not cloud provider migration.

---

## Question 49 — Answer: B
**Domain 6c | Easy**

- A is wrong — `terraform_state_outputs` is not a valid data source name.
- **B is correct** — `terraform_remote_state` reads output values from another configuration's state stored in a remote backend.
- C is wrong — `remote_state` is not a valid data source name.
- D is wrong — `backend_state` is not a valid data source name.

---

## Question 50 — Answer: B
**Domain 7a | Medium**

- A is wrong — the argument name is `to`, not `resource`.
- **B is correct** — `import { to = <resource_address>; id = "<cloud_id>" }` is the correct declarative import block syntax.
- C is wrong — this syntax resembles resource blocks but is not valid for import blocks.
- D is wrong — this is the imperative CLI command, not the declarative import block. The question asks for block syntax.

---

## Question 51 — Answer: B
**Domain 7b | Easy**

- A is wrong — `state list` with a resource address filters the list but does not show detailed attributes.
- **B is correct** — `terraform state show aws_instance.web` displays all attributes of the specified resource.
- C is wrong — `terraform show` does not accept a `-resource` flag.
- D is wrong — `terraform inspect` is not a valid command.

---

## Question 52 — Answer: C
**Domain 7c | Easy**

- A is wrong — DEBUG is verbose but not the most verbose.
- B is wrong — INFO shows informational messages only.
- **C is correct** — TRACE is the most verbose level, showing all internal operations and provider communication.
- D is wrong — WARN only shows warnings and errors, which is minimal output.

The levels from most to least verbose are: TRACE > DEBUG > INFO > WARN > ERROR.

---

## Question 53 — Answer: B
**Domain 8c — NEW | Medium**

- A is wrong — they differ significantly.
- **B is correct** — HCP Terraform workspaces are fully independent units with their own state, variables, run history, and team permissions. CLI workspaces (`terraform workspace`) share the same configuration directory and merely switch between different state files.
- C is wrong — HCP Terraform workspaces have more features (remote runs, VCS integration, policies), not fewer.
- D is wrong — HCP Terraform workspaces are a primary mechanism for state storage.

---

## Question 54 — Answer: B
**Domain 8d | Easy**

- A is wrong — `backend "remote"` is the legacy approach, still functional but deprecated in favor of the `cloud` block.
- **B is correct** — the `cloud` block (inside `terraform {}`) is the current recommended way to configure HCP Terraform integration.
- C is wrong — `provider "terraform-cloud"` is not a valid provider name for this purpose.
- D is wrong — `backend "hcp"` is not a valid backend type.

---

## Question 55 — Answer: B
**Domain 8c — NEW | Medium**

- A is wrong — projects contain workspaces; they are not an alternative to them.
- **B is correct** — projects are an organizational grouping mechanism above workspaces. They allow assigning permissions at the project level, which apply to all contained workspaces.
- C is wrong — workspaces store state, not projects.
- D is wrong — provider configurations are defined in Terraform code, not in HCP Terraform projects.

---

## Question 56 — Answer: C
**Domain 8b | Medium**

- A is wrong — Sentinel does not run during initialization.
- B is wrong — Sentinel runs after the plan is complete, not during it.
- **C is correct** — Sentinel (and OPA) policies are evaluated after the plan is generated and before the apply is executed. A failing policy blocks the apply.
- D is wrong — running policies after apply would be too late to prevent unwanted changes.

---

## Question 57 — Answer: B (False)
**Domain 8d | Easy**

The `cloud` block and `backend` block are mutually exclusive. You cannot configure both in the same Terraform configuration. The `cloud` block is the modern replacement for `backend "remote"`. If you use the `cloud` block, you must remove any `backend` block, and vice versa.

---

## Domain-Level Score Breakdown

After grading, calculate your per-domain score to identify weak areas:

| Domain | Questions | Your Score | Target |
|---|---|---|---|
| 1 — IaC | Q1-Q5 (5) | __/5 | 4/5 |
| 2 — Fundamentals | Q6-Q12 (7) | __/7 | 5/7 |
| 3 — Workflow | Q13-Q22 (10) | __/10 | 7/10 |
| 4 — Configuration | Q23-Q36 (14) | __/14 | 10/14 |
| 5 — Modules | Q37-Q43 (7) | __/7 | 5/7 |
| 6 — State | Q44-Q49 (6) | __/6 | 4/6 |
| 7 — Maintenance | Q50-Q52 (3) | __/3 | 2/3 |
| 8 — HCP Terraform | Q53-Q57 (5) | __/5 | 4/5 |
| **Total** | **57** | **__/57** | **40/57 (70%)** |

### What to Do with Your Score

- **Domains where you scored below target**: Revisit the corresponding section in `01_Exam_Topics_Deep_Dive.md`. Do hands-on labs for those topics.
- **Domains where you scored at or above target**: Quick review only. Focus your remaining study time on weak areas.
- **If your total is below 70%**: Do NOT schedule the exam yet. Study for 1-2 more weeks, focusing on weak domains, then retake this mock exam.
- **If your total is 70-84%**: You will likely pass but could improve. Review wrong answers and take the practice questions in file 03 for additional practice.
- **If your total is 85%+**: You are ready. Schedule the exam with confidence.

---

*Last updated: 2026-03-18 | Aligned with Terraform 1.12 and HCTA0-004 exam objectives*
