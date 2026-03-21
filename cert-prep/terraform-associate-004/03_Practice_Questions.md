# Practice Questions — HashiCorp Terraform Associate 004

50 practice questions organized by exam domain, weighted to match the actual exam distribution. Each question includes the correct answer and a detailed explanation of why each option is right or wrong.

**Distribution:**
- Domain 1 (IaC): 4 questions
- Domain 2 (Fundamentals): 6 questions
- Domain 3 (Workflow): 9 questions
- Domain 4 (Configuration): 13 questions
- Domain 5 (Modules): 6 questions
- Domain 6 (State): 6 questions
- Domain 7 (Maintenance): 3 questions
- Domain 8 (HCP Terraform): 3 questions

**Difficulty mix:** 30% easy, 50% medium, 20% hard

---

## Domain 1: Infrastructure as Code (4 Questions)

### Question 1 — Easy
**[Domain 1a]** What is the primary characteristic that distinguishes Infrastructure as Code from manual infrastructure management?

- A) IaC requires a graphical user interface
- B) IaC defines infrastructure in machine-readable definition files that can be version-controlled
- C) IaC eliminates the need for cloud provider APIs
- D) IaC can only be used with public cloud providers

**Correct Answer: B**

**Explanation:**
- **B is correct.** The defining characteristic of IaC is that infrastructure is managed through code files (HCL, JSON, YAML, etc.) that can be stored in version control, reviewed, and automated.
- A is wrong — IaC is code-based, not GUI-based. GUIs are what IaC replaces.
- C is wrong — IaC tools like Terraform work BY calling cloud provider APIs. They do not eliminate APIs.
- D is wrong — IaC tools work with on-premises infrastructure (VMware, Proxmox), SaaS services, and hybrid environments.

---

### Question 2 — Medium
**[Domain 1b]** Which TWO of the following are advantages of using Infrastructure as Code? (Choose 2)

- A) Infrastructure changes can be reviewed through pull requests before being applied
- B) IaC guarantees zero downtime during deployments
- C) Infrastructure configurations can be consistently replicated across multiple environments
- D) IaC eliminates the need for infrastructure monitoring
- E) IaC automatically selects the cheapest cloud provider

**Correct Answers: A, C**

**Explanation:**
- **A is correct.** IaC files are stored in version control, enabling pull request workflows for peer review of infrastructure changes.
- **C is correct.** The same IaC configuration can be used to provision identical dev, staging, and production environments, ensuring consistency.
- B is wrong — IaC does not guarantee zero downtime. You still need strategies like blue-green deployments or `create_before_destroy`.
- D is wrong — IaC handles provisioning, not monitoring. You still need monitoring tools.
- E is wrong — IaC does not make provider selection decisions. That is an architectural choice made by humans.

---

### Question 3 — Medium
**[Domain 1c]** How does Terraform support a multi-cloud strategy?

- A) Terraform translates resources from one cloud provider to another automatically
- B) Terraform uses a provider-based architecture that applies the same workflow across different cloud platforms
- C) Terraform only supports AWS, Azure, and GCP
- D) Terraform requires a separate installation for each cloud provider

**Correct Answer: B**

**Explanation:**
- **B is correct.** Terraform's provider-based architecture means the workflow (init, plan, apply) is consistent regardless of the target platform. Each provider plugin handles the specific API interactions.
- A is wrong — Terraform does NOT translate resources between providers. An `aws_instance` cannot become an `azurerm_virtual_machine` automatically. Resource definitions are provider-specific.
- C is wrong — Terraform supports hundreds of providers including on-premises, SaaS, and niche platforms.
- D is wrong — a single Terraform binary works with all providers. Providers are plugins downloaded during `init`.

---

### Question 4 — Easy
**[Domain 1a]** Terraform uses which approach to infrastructure management?

- A) Imperative — you specify the exact steps to create infrastructure
- B) Declarative — you specify the desired end state and Terraform determines how to achieve it
- C) Reactive — Terraform responds to infrastructure events in real time
- D) Interactive — Terraform prompts for each configuration decision

**Correct Answer: B**

**Explanation:**
- **B is correct.** Terraform is declarative. You describe WHAT you want (desired state), and Terraform calculates HOW to get there (execution plan).
- A is wrong — imperative describes tools like shell scripts or some Ansible playbooks where you specify step-by-step instructions.
- C is wrong — Terraform does not react to events. It runs when you invoke it (plan/apply).
- D is wrong — while Terraform may prompt for variable values or apply confirmation, its fundamental approach is declarative, not interactive.

---

## Domain 2: Terraform Fundamentals (6 Questions)

### Question 5 — Easy
**[Domain 2a]** What does the `~>` operator mean in a provider version constraint?

- A) Exactly this version
- B) Any version greater than or equal to this version
- C) Allows only the rightmost version component to increment
- D) Any version less than this version

**Correct Answer: C**

**Explanation:**
- **C is correct.** The pessimistic constraint operator `~>` allows only the rightmost specified version component to increment. `~> 3.1` allows `>= 3.1, < 4.0`. `~> 3.1.0` allows `>= 3.1.0, < 3.2.0`.
- A is wrong — exact version is specified with `= 3.1.0`.
- B is wrong — that is the `>=` operator.
- D is wrong — that would be `< 3.1`.

---

### Question 6 — Medium
**[Domain 2a]** Given the following configuration, which provider version would be installed?

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.1.0"
    }
  }
}
```

- A) 5.0.0
- B) 5.1.0
- C) 5.2.0
- D) 5.1.7

**Correct Answer: D**

**Explanation:**
- **D is correct.** `~> 5.1.0` allows versions `>= 5.1.0` and `< 5.2.0`. Among the options, `5.1.7` falls within this range, and Terraform selects the latest version within the constraint.
- A is wrong — `5.0.0` is below the minimum `5.1.0`.
- B is correct syntax-wise and within the range, but Terraform selects the latest matching version, which would be `5.1.7`.
- C is wrong — `5.2.0` is outside the `< 5.2.0` constraint.

---

### Question 7 — Easy
**[Domain 2b]** What role do providers play in Terraform?

- A) Providers store the Terraform state file
- B) Providers are plugins that interact with APIs to manage resources
- C) Providers define the Terraform workflow
- D) Providers encrypt sensitive variables

**Correct Answer: B**

**Explanation:**
- **B is correct.** Providers are plugins that translate Terraform configuration into API calls against infrastructure platforms (cloud providers, SaaS services, etc.).
- A is wrong — backends store state, not providers.
- C is wrong — the workflow (init, plan, apply) is defined by Terraform core, not providers.
- D is wrong — providers do not handle variable encryption. Sensitive variable handling is a Terraform core feature.

---

### Question 8 — Medium
**[Domain 2c]** How do you configure Terraform to deploy resources to two different AWS regions in the same configuration?

- A) Create two separate `terraform` blocks
- B) Use the `alias` meta-argument on the provider block
- C) Set the `region` in each resource block
- D) Use `for_each` on the provider block

**Correct Answer: B**

**Explanation:**
- **B is correct.** You create two `provider "aws"` blocks — one default and one with `alias = "west"` — then reference the alias on specific resources with `provider = aws.west`.
- A is wrong — there can only be one `terraform` block per configuration (with the exception of partial configurations). Multiple `terraform` blocks is not how multi-region works.
- C is wrong — the `region` argument belongs on the provider block, not individual resource blocks. Resources do not have a `region` argument.
- D is wrong — `for_each` is a resource meta-argument, not a provider meta-argument. You cannot use `for_each` on provider blocks.

---

### Question 9 — Hard
**[Domain 2a]** Which file should be committed to version control to ensure all team members use the same provider versions?

- A) `terraform.tfstate`
- B) `.terraform/` directory
- C) `.terraform.lock.hcl`
- D) `terraform.tfvars`

**Correct Answer: C**

**Explanation:**
- **C is correct.** `.terraform.lock.hcl` records the exact provider versions and cryptographic hashes selected during `init`. Committing it ensures reproducible provider installation across the team.
- A is wrong — `terraform.tfstate` contains sensitive data and should NOT be in version control. Use a remote backend.
- B is wrong — `.terraform/` contains downloaded provider binaries and cached modules. These are large, platform-specific, and should be in `.gitignore`.
- D is wrong — `terraform.tfvars` may contain sensitive values and is environment-specific. Whether to commit it depends on content, but it does not control provider versions.

---

### Question 10 — Medium
**[Domain 2d]** What happens if the Terraform state file is deleted?

- A) Terraform automatically recreates the state by scanning the cloud provider
- B) Terraform loses track of all managed resources and would attempt to create duplicates on the next apply
- C) Terraform refuses to run any commands
- D) Nothing — Terraform does not need state

**Correct Answer: B**

**Explanation:**
- **B is correct.** Without state, Terraform has no record of existing resources. It treats the configuration as entirely new and attempts to create all resources, resulting in duplicates or errors (if resource names must be unique).
- A is wrong — Terraform does NOT auto-discover resources. Discovery requires explicit `import`.
- C is wrong — Terraform will run but will behave as if no resources exist.
- D is wrong — state is essential to Terraform's operation. It maps configuration to real-world resources.

---

## Domain 3: Core Terraform Workflow (9 Questions)

### Question 11 — Easy
**[Domain 3a]** What is the correct order of the core Terraform workflow?

- A) Apply -> Plan -> Init
- B) Plan -> Init -> Apply
- C) Init -> Plan -> Apply
- D) Init -> Apply -> Plan

**Correct Answer: C**

**Explanation:**
- **C is correct.** The standard workflow is: `init` (download providers, modules, configure backend) -> `plan` (preview changes) -> `apply` (execute changes).
- All other options have the steps in the wrong order. You must initialize before planning, and plan before applying.

---

### Question 12 — Medium
**[Domain 3b]** Which of the following does `terraform init` NOT do?

- A) Download required providers
- B) Download referenced modules
- C) Initialize the configured backend
- D) Validate the configuration syntax

**Correct Answer: D**

**Explanation:**
- **D is correct.** `terraform init` does NOT validate configuration syntax. That is the job of `terraform validate`.
- A is wrong — `init` DOES download providers specified in `required_providers`.
- B is wrong — `init` DOES download modules referenced in `module` blocks.
- C is wrong — `init` DOES initialize the backend (local or remote).

---

### Question 13 — Medium
**[Domain 3c]** True or False: `terraform validate` checks that your AWS credentials are valid and that the specified AMI ID exists.

**Correct Answer: False**

**Explanation:**
`terraform validate` checks syntactic and semantic correctness of the HCL configuration only. It does NOT make API calls to verify credentials, check if AMI IDs exist, or validate that resource configurations will succeed. Those errors surface during `terraform plan` or `terraform apply`, which do interact with provider APIs.

---

### Question 14 — Easy
**[Domain 3d]** What does the `+` symbol indicate in `terraform plan` output?

- A) The resource will be updated in place
- B) The resource will be destroyed
- C) The resource will be created
- D) The resource will be imported

**Correct Answer: C**

**Explanation:**
- **C is correct.** `+` means a new resource will be created.
- A is wrong — update in place is shown with `~`.
- B is wrong — destruction is shown with `-`.
- D is wrong — import is shown with a separate import indicator, not `+`.

---

### Question 15 — Hard
**[Domain 3d]** What is the purpose of saving a plan with `terraform plan -out=tfplan`?

- A) To create a human-readable summary for documentation
- B) To ensure the exact planned changes are applied, even if infrastructure changes between plan and apply
- C) To share the plan with team members as a text file
- D) To back up the state file

**Correct Answer: B**

**Explanation:**
- **B is correct.** A saved plan captures the exact changes calculated at plan time. When you run `terraform apply tfplan`, Terraform applies precisely those changes — it does not recalculate. This prevents surprises if infrastructure changed between plan and apply.
- A is wrong — the saved plan is a binary file, not human-readable text.
- C is wrong — the plan file is opaque binary. You cannot read or edit it. To share plans as text, use `terraform show tfplan`.
- D is wrong — a plan file is not a state backup. State backups are `terraform.tfstate.backup`.

---

### Question 16 — Medium
**[Domain 3e]** Which flag skips the confirmation prompt during `terraform apply`?

- A) `-force`
- B) `-yes`
- C) `-auto-approve`
- D) `-no-prompt`

**Correct Answer: C**

**Explanation:**
- **C is correct.** `terraform apply -auto-approve` skips the interactive confirmation prompt and immediately executes the plan.
- A is wrong — `-force` is not a valid flag for `terraform apply`.
- B is wrong — `-yes` is not a valid flag for `terraform apply`.
- D is wrong — `-no-prompt` is not a valid Terraform flag.

---

### Question 17 — Medium
**[Domain 3e]** Which command has replaced `terraform taint` in modern Terraform?

- A) `terraform state rm`
- B) `terraform apply -replace=<resource>`
- C) `terraform destroy -target=<resource>`
- D) `terraform refresh`

**Correct Answer: B**

**Explanation:**
- **B is correct.** `terraform apply -replace=<resource_address>` forces Terraform to destroy and recreate the specified resource. This replaces the deprecated `terraform taint` command.
- A is wrong — `terraform state rm` removes a resource from state (unmanages it) but does not recreate it.
- C is wrong — `terraform destroy -target` destroys the resource without recreating it.
- D is wrong — `terraform refresh` (deprecated) updates state to match reality. It does not recreate anything. Use `terraform apply -refresh-only` instead.

---

### Question 18 — Easy
**[Domain 3f]** What does `terraform destroy` do?

- A) Deletes the Terraform configuration files
- B) Removes all resources managed by the current configuration
- C) Deletes the state file
- D) Uninstalls Terraform providers

**Correct Answer: B**

**Explanation:**
- **B is correct.** `terraform destroy` removes all infrastructure resources tracked in the current state. It is equivalent to `terraform apply -destroy`.
- A is wrong — `destroy` does not touch `.tf` files.
- C is wrong — the state file is updated (resources removed from it) but the file itself is not deleted.
- D is wrong — providers are not uninstalled by `destroy`.

---

### Question 19 — Medium
**[Domain 3g]** What does `terraform fmt -check` do?

- A) Automatically formats all Terraform files
- B) Returns a non-zero exit code if any files are not properly formatted
- C) Validates the syntax of Terraform files
- D) Checks for security vulnerabilities in the configuration

**Correct Answer: B**

**Explanation:**
- **B is correct.** The `-check` flag causes `terraform fmt` to report whether files need formatting by returning a non-zero exit code if changes are needed. It does NOT modify files. This is commonly used in CI pipelines.
- A is wrong — `-check` does not modify files. Without `-check`, `terraform fmt` does auto-format.
- C is wrong — syntax validation is `terraform validate`, not `fmt`.
- D is wrong — `terraform fmt` handles code style only, not security analysis.

---

## Domain 4: Terraform Configuration (13 Questions)

### Question 20 — Easy
**[Domain 4a]** What is the difference between a `resource` block and a `data` block in Terraform?

- A) There is no difference; they are interchangeable
- B) A resource block creates and manages infrastructure; a data block reads existing infrastructure
- C) A data block creates infrastructure; a resource block reads it
- D) Resource blocks are for cloud resources; data blocks are for local files only

**Correct Answer: B**

**Explanation:**
- **B is correct.** `resource` blocks perform full CRUD (create, read, update, delete). `data` blocks are read-only — they query existing resources or compute values.
- A is wrong — they serve fundamentally different purposes.
- C is wrong — it reverses the actual roles.
- D is wrong — data blocks can read cloud resources, external APIs, and local files (e.g., `data "local_file"`).

---

### Question 21 — Medium
**[Domain 4a]** How do you reference the ID attribute of a data source named `aws_ami.ubuntu`?

- A) `aws_ami.ubuntu.id`
- B) `data.aws_ami.ubuntu.id`
- C) `source.aws_ami.ubuntu.id`
- D) `var.aws_ami.ubuntu.id`

**Correct Answer: B**

**Explanation:**
- **B is correct.** Data sources are referenced with the `data.` prefix: `data.<TYPE>.<NAME>.<ATTRIBUTE>`.
- A is wrong — `aws_ami.ubuntu.id` without the `data.` prefix would reference a resource, not a data source.
- C is wrong — there is no `source.` prefix in Terraform references.
- D is wrong — `var.` is for input variables, not data sources.

---

### Question 22 — Medium
**[Domain 4c]** Given no other variable definitions or flags, what is the variable precedence order from highest to lowest?

- A) `-var` flag > `*.auto.tfvars` > `terraform.tfvars` > `TF_VAR_*` env var > `default`
- B) `default` > `TF_VAR_*` env var > `terraform.tfvars` > `-var` flag
- C) `terraform.tfvars` > `-var` flag > `TF_VAR_*` env var > `default`
- D) `TF_VAR_*` env var > `terraform.tfvars` > `*.auto.tfvars` > `-var` flag > `default`

**Correct Answer: A**

**Explanation:**
- **A is correct.** The precedence from highest to lowest is: CLI flags (`-var`, `-var-file`) > `*.auto.tfvars` (alphabetical) > `terraform.tfvars` > `TF_VAR_*` environment variables > `default` value.
- B is wrong — it reverses the order completely. The `default` has the LOWEST precedence.
- C is wrong — `-var` flag has higher precedence than `terraform.tfvars`.
- D is wrong — `-var` flag has higher precedence than environment variables and tfvars files.

---

### Question 23 — Hard
**[Domain 4d]** Given the following variable definition, which value is a valid assignment?

```hcl
variable "server_config" {
  type = object({
    name          = string
    instance_type = string
    disk_size     = number
    public        = bool
  })
}
```

- A) `server_config = ["web", "t3.micro", 50, true]`
- B) `server_config = { name = "web", instance_type = "t3.micro", disk_size = 50, public = true }`
- C) `server_config = "web,t3.micro,50,true"`
- D) `server_config = { name = "web", instance_type = "t3.micro" }`

**Correct Answer: B**

**Explanation:**
- **B is correct.** The `object` type requires a map-like structure with named attributes matching the type definition. All four attributes are provided with correct types.
- A is wrong — this is a list/tuple syntax, not an object. Objects require named keys.
- C is wrong — this is a string, not an object.
- D is wrong — this is missing `disk_size` and `public` attributes, which are required (no `optional()` modifier is specified).

---

### Question 24 — Medium
**[Domain 4e]** What does the following expression evaluate to?

```hcl
[for s in ["hello", "world", ""] : upper(s) if s != ""]
```

- A) `["HELLO", "WORLD", ""]`
- B) `["HELLO", "WORLD"]`
- C) `["hello", "world"]`
- D) `{"HELLO", "WORLD"}`

**Correct Answer: B**

**Explanation:**
- **B is correct.** The `for` expression iterates over the list, applies `upper()` to each element, and filters out empty strings with `if s != ""`. The result is `["HELLO", "WORLD"]`.
- A is wrong — the empty string is filtered out by the `if` clause.
- C is wrong — `upper()` converts strings to uppercase.
- D is wrong — curly braces `{}` produce a map, not a list. Square brackets `[]` produce a list.

---

### Question 25 — Hard
**[Domain 4e]** What is the key difference between using `count` and `for_each` to create multiple resources?

- A) `count` is faster than `for_each`
- B) `count` uses numeric indices; `for_each` uses string keys — making `for_each` more stable when items are added or removed
- C) `for_each` can only be used with maps; `count` works with any type
- D) `count` and `for_each` produce identical resource addresses

**Correct Answer: B**

**Explanation:**
- **B is correct.** `count` creates resources indexed by number (`resource.name[0]`, `resource.name[1]`). Removing item `[0]` shifts all higher indices, causing unnecessary recreation. `for_each` uses string keys (`resource.name["web"]`), so adding or removing items only affects the specific resource.
- A is wrong — there is no meaningful performance difference.
- C is wrong — `for_each` works with maps AND sets (not just maps).
- D is wrong — `count` produces numeric addresses (`[0]`, `[1]`); `for_each` produces string-keyed addresses (`["key"]`).

---

### Question 26 — Medium
**[Domain 4f — NEW]** When should you use `depends_on` instead of relying on implicit dependencies?

- A) Always — explicit dependencies are best practice
- B) When there is a dependency that cannot be expressed through attribute references
- C) When you want to speed up resource creation
- D) When using the `count` meta-argument

**Correct Answer: B**

**Explanation:**
- **B is correct.** `depends_on` is needed when a dependency exists but there is no attribute reference between the resources. Example: an EC2 instance needs an IAM policy to be attached first, but the instance does not reference any attribute of the policy attachment.
- A is wrong — implicit dependencies (via attribute references) are preferred. `depends_on` should be a last resort because it creates a hard ordering constraint.
- C is wrong — `depends_on` does not affect speed; it enforces ordering.
- D is wrong — `count` does not require `depends_on`.

---

### Question 27 — Hard
**[Domain 4f — NEW]** What does the `create_before_destroy` lifecycle argument do?

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

- A) Creates a backup of the resource before destroying the original
- B) When a replacement is needed, creates the new resource first and then destroys the old one
- C) Prevents the resource from ever being destroyed
- D) Creates the resource only if it does not already exist

**Correct Answer: B**

**Explanation:**
- **B is correct.** When Terraform determines a resource must be replaced (e.g., AMI change on an EC2 instance), `create_before_destroy = true` ensures the new resource is created successfully before the old one is destroyed. This minimizes downtime.
- A is wrong — it does not create a "backup." It manages replacement ordering.
- C is wrong — that is `prevent_destroy = true`.
- D is wrong — Terraform always checks if a resource exists in state. This argument controls replacement behavior, not initial creation.

---

### Question 28 — Hard
**[Domain 4g — NEW]** What is the difference between a `precondition` and a `postcondition` on a resource?

- A) Preconditions run before the resource is created; postconditions run after
- B) Preconditions validate inputs; postconditions validate outputs of the entire configuration
- C) There is no difference; they are aliases
- D) Preconditions apply to data sources only; postconditions apply to resources only

**Correct Answer: A**

**Explanation:**
- **A is correct.** Preconditions are evaluated BEFORE the resource is created or updated — they validate assumptions about inputs and dependencies. Postconditions are evaluated AFTER the resource is created or updated — they validate the result (using `self` to reference the resource's computed attributes).
- B is wrong — both operate on the resource they are attached to, not on the entire configuration. Postconditions validate the resource's own attributes, not global outputs.
- C is wrong — they run at different times and serve different purposes.
- D is wrong — both preconditions and postconditions can be used on both resources and data sources.

---

### Question 29 — Medium
**[Domain 4g — NEW]** What happens when a variable validation block fails?

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

If the user passes `environment = "test"`, what occurs?

- A) Terraform silently uses the default value
- B) Terraform raises an error with the custom error message before any plan or apply
- C) Terraform ignores the invalid value and skips the variable
- D) Terraform prompts the user to enter a new value

**Correct Answer: B**

**Explanation:**
- **B is correct.** When a validation condition evaluates to `false`, Terraform immediately raises an error displaying the custom `error_message`. This happens during variable evaluation, before planning.
- A is wrong — Terraform does not silently fall back to defaults on validation failure.
- C is wrong — Terraform does not skip variables.
- D is wrong — Terraform does not re-prompt on validation failure. It errors out.

---

### Question 30 — Medium
**[Domain 4h]** Which practice BEST protects sensitive values in a Terraform workflow?

- A) Set `sensitive = true` on the variable and commit the state file to Git
- B) Store secrets in Vault and reference them via a `vault_generic_secret` data source; use an encrypted remote backend for state
- C) Hardcode secrets in the configuration and restrict file permissions
- D) Pass secrets as command-line flags, which are never logged

**Correct Answer: B**

**Explanation:**
- **B is correct.** Using Vault for secret retrieval and an encrypted remote backend for state is the recommended approach. Secrets are not stored in code, and state (which contains secret values) is encrypted.
- A is wrong — `sensitive = true` only redacts CLI output. The state file still contains secrets in plaintext. Committing state to Git exposes them.
- C is wrong — hardcoding secrets in configuration is the worst practice. File permissions alone are insufficient.
- D is wrong — command-line flags ARE logged in shell history (`~/.bash_history`) and process tables. They are not secure.

---

### Question 31 — Medium
**[Domain 4e]** Which Terraform function reads a file from disk and renders it as a template with variable substitution?

- A) `file()`
- B) `templatefile()`
- C) `filebase64()`
- D) `jsonencode()`

**Correct Answer: B**

**Explanation:**
- **B is correct.** `templatefile(path, vars)` reads a file and renders it as a template, substituting variables using `${var_name}` syntax within the file.
- A is wrong — `file()` reads a file as a plain string with no template rendering.
- C is wrong — `filebase64()` reads a file and returns its contents as a base64-encoded string.
- D is wrong — `jsonencode()` converts a Terraform value to a JSON string; it does not read files.

---

### Question 32 — Hard
**[Domain 4e]** What does the following `dynamic` block produce?

```hcl
variable "ports" {
  default = [80, 443, 8080]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

- A) A single ingress rule with all three ports
- B) Three separate ingress rules, one for each port
- C) An error because `dynamic` blocks cannot iterate over lists
- D) An ingress rule for port 8080 only (the last value)

**Correct Answer: B**

**Explanation:**
- **B is correct.** The `dynamic` block iterates over `var.ports` and generates one `ingress` block per element. The result is three separate ingress rules for ports 80, 443, and 8080.
- A is wrong — each iteration creates a separate block, not one combined block.
- C is wrong — `dynamic` blocks can iterate over lists, maps, and sets.
- D is wrong — `dynamic` creates one block per iteration, not just the last value.

---

## Domain 5: Terraform Modules (6 Questions)

### Question 33 — Easy
**[Domain 5a]** Which of the following is a valid module source?

- A) `source = var.module_path`
- B) `source = "./modules/vpc"`
- C) `source = 443`
- D) `source = true`

**Correct Answer: B**

**Explanation:**
- **B is correct.** A local path is a valid module source. Other valid sources include Terraform Registry, GitHub, Git, S3, GCS, and HTTP URLs.
- A is wrong — `source` must be a literal string. It cannot be a variable or expression.
- C is wrong — `source` must be a string, not a number.
- D is wrong — `source` must be a string, not a boolean.

---

### Question 34 — Medium
**[Domain 5b]** How does a child module expose values to the parent module?

- A) Through `variable` blocks in the child module
- B) Through `output` blocks in the child module
- C) Through `export` blocks in the child module
- D) All child module values are automatically available to the parent

**Correct Answer: B**

**Explanation:**
- **B is correct.** Child modules expose values to their parent via `output` blocks. The parent accesses them as `module.<NAME>.<OUTPUT_NAME>`.
- A is wrong — `variable` blocks define INPUTS to the module (from parent to child), not outputs.
- C is wrong — there is no `export` block in Terraform.
- D is wrong — Terraform modules have strict encapsulation. Only explicitly defined outputs are available to the parent.

---

### Question 35 — Medium
**[Domain 5c]** What is the standard file structure convention for a Terraform module?

- A) A single `module.tf` file containing everything
- B) `main.tf` for resources, `variables.tf` for inputs, `outputs.tf` for outputs
- C) `resources.json`, `variables.json`, `outputs.json`
- D) A `Modulefile` and a `spec/` directory

**Correct Answer: B**

**Explanation:**
- **B is correct.** The conventional Terraform module structure uses `main.tf` for resource definitions, `variables.tf` for input variable declarations, and `outputs.tf` for output value declarations. Additional files like `providers.tf` and `versions.tf` are also common.
- A is wrong — while a single file would work, it is not the convention.
- C is wrong — Terraform uses HCL (`.tf` files), not JSON, as the standard format.
- D is wrong — `Modulefile` is not a Terraform concept (it resembles Puppet's module format).

---

### Question 36 — Hard
**[Domain 5d]** Which module source type supports the `version` argument?

- A) Local path modules
- B) GitHub modules
- C) Terraform Registry modules
- D) S3 bucket modules

**Correct Answer: C**

**Explanation:**
- **C is correct.** The `version` argument is only supported for modules sourced from a Terraform registry (public or private).
- A is wrong — local modules do not use `version`. They are always at the current state of the local files.
- B is wrong — GitHub modules use `?ref=v1.0.0` appended to the source URL for versioning, not the `version` argument.
- D is wrong — S3 modules do not support the `version` argument.

---

### Question 37 — Medium
**[Domain 5a]** What does `terraform get` do?

- A) Downloads providers and initializes the backend
- B) Downloads modules only, without initializing providers or backend
- C) Retrieves the current state from the remote backend
- D) Gets the latest version of Terraform

**Correct Answer: B**

**Explanation:**
- **B is correct.** `terraform get` downloads and updates modules referenced in the configuration. It does NOT download providers or initialize the backend.
- A is wrong — that is `terraform init`, which handles providers, modules, AND the backend.
- C is wrong — `terraform state pull` retrieves state. `terraform get` handles modules.
- D is wrong — Terraform version management is done through package managers or `tfenv`, not `terraform get`.

---

### Question 38 — Medium
**[Domain 5b]** Given the following root module configuration, how do you reference the `instance_id` output from the `web` module?

```hcl
module "web" {
  source        = "./modules/web"
  instance_type = "t3.micro"
}
```

- A) `var.web.instance_id`
- B) `module.web.instance_id`
- C) `output.web.instance_id`
- D) `web.instance_id`

**Correct Answer: B**

**Explanation:**
- **B is correct.** Module outputs are accessed as `module.<MODULE_NAME>.<OUTPUT_NAME>`.
- A is wrong — `var.` references input variables, not module outputs.
- C is wrong — `output.` is not a valid reference prefix.
- D is wrong — module references require the `module.` prefix.

---

## Domain 6: Terraform State Management (6 Questions)

### Question 39 — Easy
**[Domain 6a]** Where does Terraform store state by default?

- A) In the cloud provider's API
- B) In a file named `terraform.tfstate` in the working directory
- C) In memory only — it is not persisted
- D) In the `.terraform/` directory

**Correct Answer: B**

**Explanation:**
- **B is correct.** The default local backend stores state in `terraform.tfstate` in the current working directory.
- A is wrong — state is not stored in the cloud provider. The cloud provider stores actual infrastructure.
- C is wrong — state is persisted to disk (or a remote backend).
- D is wrong — `.terraform/` stores provider binaries and cached modules, not the state file.

---

### Question 40 — Medium
**[Domain 6b]** What is the purpose of state locking?

- A) To encrypt the state file at rest
- B) To prevent concurrent Terraform operations from corrupting the state
- C) To prevent unauthorized users from reading the state
- D) To lock resource changes so they cannot be modified

**Correct Answer: B**

**Explanation:**
- **B is correct.** State locking prevents two simultaneous Terraform operations (e.g., two `apply` runs) from writing to state at the same time, which would corrupt it.
- A is wrong — encryption at rest is a backend configuration feature (e.g., S3 `encrypt = true`), not state locking.
- C is wrong — access control is handled by backend permissions (IAM policies), not state locking.
- D is wrong — state locking locks the state file during operations, not individual resources.

---

### Question 41 — Hard
**[Domain 6c]** Why can't you use variables in a `backend` configuration block?

```hcl
terraform {
  backend "s3" {
    bucket = var.state_bucket    # This will NOT work
    key    = "terraform.tfstate"
    region = "us-east-1"
  }
}
```

- A) Variables are not yet evaluated when the backend is initialized
- B) The S3 backend does not support the `bucket` argument
- C) You must use locals instead of variables
- D) This syntax is actually valid in Terraform 1.12

**Correct Answer: A**

**Explanation:**
- **A is correct.** Backend configuration is processed during `terraform init`, before variables, locals, or any other configuration is evaluated. Therefore, backend blocks cannot contain variable references, local values, or expressions — only literal values.
- B is wrong — S3 backend absolutely supports the `bucket` argument. The issue is using a variable reference.
- C is wrong — locals are also not available during backend initialization.
- D is wrong — this syntax is invalid in all Terraform versions. Use `-backend-config` for dynamic values.

---

### Question 42 — Medium
**[Domain 6d — NEW]** What is the purpose of a `moved` block?

- A) To move the state file to a different backend
- B) To rename or reorganize resources in state without destroying and recreating them
- C) To import existing infrastructure
- D) To move resources between cloud providers

**Correct Answer: B**

**Explanation:**
- **B is correct.** `moved` blocks declaratively tell Terraform that a resource has been renamed (e.g., `aws_instance.web` to `aws_instance.application`) or reorganized (e.g., moved into a module). Terraform updates the state mapping without destroying the real resource.
- A is wrong — backend migration is done with `terraform init -migrate-state`.
- C is wrong — importing is done with `import` blocks or `terraform import`.
- D is wrong — you cannot move resources between cloud providers. A `moved` block changes the Terraform address, not the infrastructure.

---

### Question 43 — Hard
**[Domain 6d — NEW]** A team wants to remove an RDS database from Terraform management without deleting the actual database. Which configuration achieves this?

- A)
```hcl
removed {
  from = aws_db_instance.production

  lifecycle {
    destroy = true
  }
}
```

- B)
```hcl
removed {
  from = aws_db_instance.production

  lifecycle {
    destroy = false
  }
}
```

- C) Delete the resource block and run `terraform apply`

- D)
```hcl
resource "aws_db_instance" "production" {
  lifecycle {
    prevent_destroy = true
  }
}
```

**Correct Answer: B**

**Explanation:**
- **B is correct.** A `removed` block with `destroy = false` tells Terraform to remove the resource from state WITHOUT destroying the actual infrastructure. The database continues to exist unmanaged.
- A is wrong — `destroy = true` (the default) would remove the resource from state AND destroy the actual database.
- C is wrong — deleting the resource block causes Terraform to plan a destruction of the real database.
- D is wrong — `prevent_destroy` prevents Terraform from planning a destroy, but it does not remove the resource from state. The resource remains managed.

---

### Question 44 — Medium
**[Domain 6c]** Which data source allows one Terraform configuration to read outputs from another configuration's state?

- A) `data "terraform_state"`
- B) `data "terraform_remote_state"`
- C) `data "remote_backend"`
- D) `data "state_output"`

**Correct Answer: B**

**Explanation:**
- **B is correct.** `terraform_remote_state` is the data source that reads output values from another Terraform configuration's state stored in a remote backend.
- A is wrong — there is no data source named `terraform_state`.
- C is wrong — there is no data source named `remote_backend`.
- D is wrong — there is no data source named `state_output`.

---

## Domain 7: Maintain Infrastructure (3 Questions)

### Question 45 — Medium
**[Domain 7a]** After running `terraform import aws_instance.web i-1234567890abcdef0`, what must you do next?

- A) Nothing — the resource is fully managed
- B) Run `terraform destroy` to clean up
- C) Write the resource configuration in a `.tf` file and adjust until `terraform plan` shows no changes
- D) Run `terraform refresh` to generate the configuration

**Correct Answer: C**

**Explanation:**
- **C is correct.** `terraform import` only adds the resource to state. It does NOT generate the configuration. You must write the corresponding `resource` block and iteratively adjust it until `terraform plan` reports no differences.
- A is wrong — without a matching configuration, the next `plan` would show the resource for destruction (since it is in state but not in config).
- B is wrong — destroying would remove the imported resource.
- D is wrong — `terraform refresh` updates state but does not generate configuration files.

---

### Question 46 — Easy
**[Domain 7b]** Which command shows the attributes of a specific resource in the Terraform state?

- A) `terraform state list`
- B) `terraform state show aws_instance.web`
- C) `terraform show -state aws_instance.web`
- D) `terraform output aws_instance.web`

**Correct Answer: B**

**Explanation:**
- **B is correct.** `terraform state show <resource_address>` displays all attributes of a specific resource as recorded in state.
- A is wrong — `terraform state list` lists resource addresses but does not show their attributes.
- C is wrong — `terraform show` does not accept a `-state` flag with a resource address.
- D is wrong — `terraform output` shows output values, not resource attributes.

---

### Question 47 — Medium
**[Domain 7c]** Which environment variable combination writes Terraform debug logs to a file?

- A) `TF_LOG=TRACE` and `TF_LOG_PATH=terraform.log`
- B) `TF_DEBUG=true` and `TF_DEBUG_FILE=terraform.log`
- C) `TF_LOG=TRACE` and `TF_OUTPUT=terraform.log`
- D) `TF_VERBOSE=true` and `TF_LOG_PATH=terraform.log`

**Correct Answer: A**

**Explanation:**
- **A is correct.** `TF_LOG` sets the log level (TRACE, DEBUG, INFO, WARN, ERROR) and `TF_LOG_PATH` directs the output to a file.
- B is wrong — `TF_DEBUG` and `TF_DEBUG_FILE` are not valid Terraform environment variables.
- C is wrong — `TF_OUTPUT` is not a valid Terraform environment variable.
- D is wrong — `TF_VERBOSE` is not a valid Terraform environment variable.

---

## Domain 8: HCP Terraform (3 Questions)

### Question 48 — Medium
**[Domain 8c — NEW]** What is the relationship between organizations, projects, and workspaces in HCP Terraform?

- A) Organization > Workspace > Project
- B) Organization > Project > Workspace
- C) Project > Organization > Workspace
- D) Workspace > Project > Organization

**Correct Answer: B**

**Explanation:**
- **B is correct.** The hierarchy is: Organization (top level) > Project (grouping mechanism) > Workspace (unit of state, variables, and runs). Projects contain workspaces, and organizations contain projects.
- All other options have the hierarchy in the wrong order.

---

### Question 49 — Medium
**[Domain 8b]** At what point in the Terraform workflow do Sentinel policies execute in HCP Terraform?

- A) Before `terraform init`
- B) During `terraform plan`
- C) Between `terraform plan` and `terraform apply`
- D) After `terraform apply`

**Correct Answer: C**

**Explanation:**
- **C is correct.** Sentinel policy checks run after the plan is generated but before the apply is executed. If a policy fails, the apply is blocked.
- A is wrong — policies do not run during initialization.
- B is wrong — policies run after the plan completes, not during it.
- D is wrong — by the time apply completes, the changes are already made. Policy enforcement must happen before apply.

---

### Question 50 — Hard
**[Domain 8a/8d]** Which block configures HCP Terraform integration in Terraform 1.12, and how does it differ from the legacy approach?

- A) `backend "cloud"` replaces `backend "remote"` — same syntax, different name
- B) The `cloud` block inside `terraform {}` replaces `backend "remote"` and supports workspace tags for dynamic matching
- C) `provider "hcp"` replaces `backend "remote"` for state storage
- D) `backend "s3"` with an HCP Terraform endpoint URL

**Correct Answer: B**

**Explanation:**
- **B is correct.** The `cloud` block is a top-level block inside `terraform {}` that replaces the legacy `backend "remote"` configuration. It supports features like workspace tags for dynamic workspace selection, which the old backend syntax did not.
- A is wrong — the syntax is different. `cloud {}` is not a backend type — it is its own block distinct from `backend` blocks. Also, `backend "cloud"` is not valid syntax.
- C is wrong — `provider "hcp"` is for managing HCP resources (Vault, Consul clusters), not for state storage or workspace configuration.
- D is wrong — S3 backend is for storing state in AWS S3, not for HCP Terraform integration.

---

## Score Interpretation

| Score | Assessment | Next Step |
|---|---|---|
| **45-50 (90-100%)** | Exam ready | Schedule the exam with confidence |
| **40-44 (80-89%)** | Strong — minor gaps | Review explanations for wrong answers, revisit those domains in file 01 |
| **35-39 (70-78%)** | Borderline pass | Focus study on your weakest 2-3 domains, retake this quiz |
| **Below 35 (<70%)** | Not yet ready | Work through file 01 domain by domain, complete hands-on labs, then retake |

---

*Last updated: 2026-03-18 | Aligned with Terraform 1.12 and HCTA0-004 exam objectives*
