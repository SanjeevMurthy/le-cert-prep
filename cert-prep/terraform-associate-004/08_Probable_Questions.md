# Probable Exam Questions -- Terraform Associate 004 (HCTA0-004)

> **Disclaimer:** These questions are sourced from candidate reports, forums, community question banks, official sample questions, and practice exam platforms. They represent questions that candidates have reported encountering or that closely mirror reported exam content. There is no guarantee these exact questions will appear on your exam. Use them to identify knowledge gaps and guide your study.

---

## Question Heat Map

| Domain | Domain Name | Reported Question Density | Confidence |
|--------|------------|--------------------------|------------|
| 1 | Infrastructure as Code | Medium (3-5 questions) | High |
| 2 | Terraform Fundamentals | Medium-High (5-7 questions) | High |
| 3 | Core Terraform Workflow | High (7-9 questions) | High |
| 4 | Terraform Configuration | Very High (10-12 questions) | High |
| 5 | Terraform Modules | Medium (4-6 questions) | High |
| 6 | Terraform State Management | High (7-9 questions) | High |
| 7 | Maintain Infrastructure | Medium (4-5 questions) | High |
| 8 | HCP Terraform | Medium-High (5-7 questions) | Medium-High |

**Total estimated: ~57 questions across 60 minutes**

---

## Patterns & Recurring Themes

Based on analysis of candidate reports, practice exams, and community forums, the following patterns emerge:

### Most Frequently Reported Topics
1. **State management** -- state locking, remote backends, drift detection, `terraform.tfstate` sensitivity
2. **Lifecycle rules** -- `create_before_destroy`, `prevent_destroy`, `ignore_changes` (NEW emphasis in 004)
3. **Custom validation conditions** -- variable `validation` blocks with `condition` and `error_message` (NEW in 004)
4. **`moved` and `removed` blocks** -- refactoring without recreation, removing from state without destroying (NEW in 004)
5. **HCP Terraform** -- workspaces, projects, run triggers, variable sets (EXPANDED in 004)
6. **Import workflows** -- both `terraform import` CLI and declarative `import` blocks
7. **Provider versioning** -- `terraform init -upgrade`, lock files, version constraints
8. **Variable precedence** -- `terraform.tfvars`, `-var`, `-var-file`, environment variables
9. **`depends_on` vs implicit dependencies** -- when to use explicit dependencies
10. **Ephemeral values and write-only arguments** -- sensitive data not persisted to state (NEW in 004)

### Question Style Observations
- Approximately 60% multiple choice, 25% multiple-select (pick 2-3), 15% true/false
- Many questions present code snippets and ask about behavior
- "Which command..." questions are very common
- Scenario-based questions are more prevalent in 004 than in 003
- Questions test *understanding of behavior*, not just command memorization

---

## Questions by Domain

---

### Domain 1: Infrastructure as Code

#### Q1. IaC Advantages

**Question:** What are the benefits of Infrastructure as Code tools like Terraform?

- A) Manage and track infrastructure
- B) Automate infrastructure changes
- C) Support reusable configuration
- D) Collaboration using version control systems
- **E) All of the above**

**Correct Answer:** E

**Explanation:** Terraform as an IaC tool provides all of these benefits. It enables infrastructure to be managed declaratively, tracked through state files, automated through CLI workflows, reused via modules, and collaborated on through version control. Each individual option describes a real benefit, making "All of the above" correct.

- **Source:** [Whizlabs Practice Questions](https://www.whizlabs.com/blog/terraform-certification-exam-questions/) / [Coding N Concepts](https://codingnconcepts.com/post/terraform-associate-exam-questions/)
- **Confidence:** paraphrased
- **Related topics:** IaC principles, declarative vs imperative, idempotency

---

#### Q2. Multi-Cloud Workflows

**Question:** Which of the following best describes how Terraform supports multi-cloud deployments?

- A) Terraform requires separate installations for each cloud provider
- B) Terraform uses a single configuration language (HCL) with provider-specific plugins to manage resources across multiple clouds
- C) Terraform can only manage one cloud provider per configuration directory
- D) Terraform multi-cloud support requires HCP Terraform Enterprise

**Correct Answer:** B

**Explanation:** Terraform's provider plugin architecture allows a single HCL configuration to manage resources across multiple cloud providers simultaneously. Each provider plugin handles the API interactions for its specific platform. You do not need separate installations (A is wrong), you can use multiple providers in one directory (C is wrong), and multi-cloud is available in open-source Terraform, not just Enterprise (D is wrong).

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 1c
- **Confidence:** inferred from pattern
- **Related topics:** Provider plugins, HCL, cloud-agnostic workflows

---

#### Q3. Terraform vs Other IaC Tools

**Question:** True or False: Terraform is cloud-agnostic and can manage infrastructure across multiple cloud providers and services using the same workflow.

- A) True
- B) False

**Correct Answer:** A (True)

**Explanation:** Terraform uses a plugin-based provider model that allows it to interact with virtually any API. Unlike CloudFormation (AWS-only) or ARM templates (Azure-only), Terraform works across AWS, Azure, GCP, and hundreds of other providers using the same init/plan/apply workflow.

- **Source:** [CloudFluently Exam Guide](https://cloudfluently.com/blog/terraform-associate-004-exam-guide-everything-you-need-to-know)
- **Confidence:** inferred from pattern
- **Related topics:** Provider ecosystem, Terraform Registry, cloud-agnostic design

---

### Domain 2: Terraform Fundamentals

#### Q4. Provider Configuration Requirement

**Question:** True or False: A provider configuration block is required in every Terraform configuration.

- A) True
- B) False

**Correct Answer:** B (False)

**Explanation:** Provider configuration blocks are not strictly required in every Terraform configuration. If you do not include one, Terraform will attempt to use default settings or inherit provider configuration from a parent module. For example, a child module typically inherits provider configuration from its calling module. Additionally, Terraform can download and configure providers automatically based on the resource types used.

- **Source:** [ITExams.com](https://www.itexams.com/exam/Terraform-Associate) -- Question 5
- **Confidence:** verbatim
- **Related topics:** Provider inheritance, implicit provider configuration, required_providers block

---

#### Q5. Provider Versioning and Lock Files

**Question:** You copied HCL files from another repository and changed the provider version constraint. When you run `terraform init`, Terraform reports that the provider version in `.terraform.lock.hcl` does not match the new constraint. What should you do?

- A) Delete `.terraform.lock.hcl` and run `terraform init` again so Terraform recreates it
- B) Run `terraform init -upgrade` to allow Terraform to select a newer provider version and update the lock file
- C) Manually edit `.terraform.lock.hcl` to set the desired provider version and then run `terraform validate`
- D) Run `terraform apply` directly; Terraform will automatically ignore the lock file and use the new version

**Correct Answer:** B

**Explanation:** `terraform init -upgrade` re-evaluates version constraints and updates both the installed providers and the lock file. Deleting the lock file (A) would work but is not the recommended approach and loses hash verification. Manually editing the lock file (C) is error-prone and bypasses integrity checks. `terraform apply` (D) will not resolve a version constraint mismatch.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q9
- **Confidence:** verbatim
- **Related topics:** `.terraform.lock.hcl`, version constraints (`~>`, `>=`, `=`), `terraform init -upgrade`

---

#### Q6. Multiple Providers

**Question:** You are creating a Terraform configuration which needs to make use of multiple providers, one for AWS and one for Datadog. Which of the following is the correct approach?

- A) Create separate Terraform configurations for each provider
- B) Define both provider blocks in the same configuration with their respective configurations
- C) Use a single provider block with both AWS and Datadog settings
- D) Multiple providers are only supported in HCP Terraform

**Correct Answer:** B

**Explanation:** Terraform supports multiple provider blocks within the same configuration. Each provider has its own block with its specific configuration (e.g., region for AWS, API key for Datadog). Resources then reference their respective providers. This is a core Terraform capability available in all editions.

- **Source:** [Exams4Success Practice Questions](https://www.exams4success.com/terraform-associate-004/practice-questions) -- Q2
- **Confidence:** paraphrased
- **Related topics:** Provider aliases, required_providers, multi-provider configurations

---

#### Q7. How Terraform Uses State

**Question:** Which of the following best describes how Terraform manages state?

- A) State is used only during `terraform plan` and discarded after
- B) State maps real-world resources to your configuration, tracks metadata, and improves performance for large infrastructures
- C) State is optional and Terraform can query the cloud provider API for current resource status on every run
- D) State is only needed when using remote backends

**Correct Answer:** B

**Explanation:** Terraform state serves as the source of truth mapping configuration to real infrastructure. It tracks resource metadata (dependencies, attributes), enables Terraform to determine what changes need to be made, and improves performance by caching resource attributes so Terraform doesn't need to query every resource on every plan. State is always used (not optional), persists between runs (not discarded), and is needed regardless of backend type.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 2d
- **Confidence:** inferred from pattern
- **Related topics:** State file structure, resource metadata, state as source of truth

---

### Domain 3: Core Terraform Workflow

#### Q8. Standard Deployment Workflow

**Question:** What is the workflow for deploying new infrastructure with Terraform?

- A) `terraform plan` to import current infrastructure to state file, make code changes, apply
- B) Write configuration, run `terraform show` to view changes, `terraform apply`
- C) `terraform import` to import current infrastructure, make changes, apply
- D) Write configuration, run `terraform init`, `terraform plan`, `terraform apply`

**Correct Answer:** D

**Explanation:** The standard Terraform workflow is: (1) Write your HCL configuration, (2) Run `terraform init` to initialize the working directory and download providers, (3) Run `terraform plan` to preview changes, (4) Run `terraform apply` to execute the changes. Option A confuses `plan` with `import`. Option B uses `show` which displays state but doesn't generate execution plans. Option C describes importing existing resources, not deploying new infrastructure.

- **Source:** [ITExams.com](https://www.itexams.com/exam/Terraform-Associate) -- Question 4
- **Confidence:** verbatim
- **Related topics:** `terraform init`, `terraform plan`, `terraform apply`, execution plans

---

#### Q9. State-Refreshing Commands

**Question:** Which of the following Terraform commands will automatically refresh the state unless supplied with additional flags or arguments? (Select TWO)

- A) `terraform plan`
- B) `terraform state`
- C) `terraform apply`
- D) `terraform validate`
- E) `terraform output`

**Correct Answer:** A and C

**Explanation:** Both `terraform plan` and `terraform apply` perform a state refresh by default to ensure the plan/apply reflects the current real-world state of infrastructure. You can disable this with `-refresh=false`. `terraform state` subcommands read state directly without refreshing. `terraform validate` checks configuration syntax without accessing state or APIs. `terraform output` reads outputs from state without refreshing.

- **Source:** [HashiCorp Official Sample Questions](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) -- Question 4
- **Confidence:** verbatim
- **Related topics:** State refresh, `-refresh=false`, `-refresh-only`, plan vs apply behavior

---

#### Q10. terraform apply Behavior

**Question:** Which TWO of the following occur when running `terraform apply`? (Select TWO)

- A) Makes infrastructure changes defined in configuration
- B) Gets required provider plugins
- C) Updates state file with changes
- D) Corrects formatting errors
- E) Destroys and recreates all infrastructure

**Correct Answer:** A and C

**Explanation:** `terraform apply` executes the planned changes to create, update, or destroy resources (A) and records the resulting state in the state file (C). It does not download plugins (that's `terraform init` -- B is wrong), it does not format code (that's `terraform fmt` -- D is wrong), and it does not destroy all infrastructure (that's `terraform destroy` -- E is wrong).

- **Source:** [HashiCorp Official Sample Questions](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) -- Question 5
- **Confidence:** verbatim
- **Related topics:** Apply execution, state updates, auto-approve flag

---

#### Q11. terraform validate

**Question:** What does `terraform validate` check?

- A) Whether the infrastructure matches the state file
- B) Whether the configuration is syntactically valid and internally consistent
- C) Whether the provider credentials are correct
- D) Whether the planned changes will succeed

**Correct Answer:** B

**Explanation:** `terraform validate` checks the syntax and internal consistency of a configuration without accessing remote state or provider APIs. It verifies that attribute names and value types are correct, required arguments are present, and references are valid. It does not check real infrastructure (A), test credentials (C), or simulate execution (D).

- **Source:** [CloudFluently Exam Guide](https://cloudfluently.com/blog/terraform-associate-004-exam-guide-everything-you-need-to-know) / [HashiCorp Exam Content](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 3c
- **Confidence:** inferred from pattern
- **Related topics:** `terraform validate`, `terraform fmt`, configuration syntax

---

#### Q12. terraform init

**Question:** Which command initializes a Terraform working directory?

- A) `terraform start`
- B) `terraform init`
- C) `terraform begin`
- D) `terraform setup`

**Correct Answer:** B

**Explanation:** `terraform init` is the first command to run in a new Terraform configuration directory. It downloads provider plugins, initializes the backend, and downloads any modules referenced in the configuration. The other options are not valid Terraform commands.

- **Source:** [CloudFluently Exam Guide](https://cloudfluently.com/blog/terraform-associate-004-exam-guide-everything-you-need-to-know)
- **Confidence:** verbatim
- **Related topics:** `terraform init`, `-upgrade`, `-reconfigure`, `-migrate-state`

---

#### Q13. Formatting Configuration

**Question:** Which Terraform command is used to automatically format configuration files to a canonical style?

- A) `terraform validate`
- B) `terraform fmt`
- C) `terraform style`
- D) `terraform format`

**Correct Answer:** B

**Explanation:** `terraform fmt` rewrites Terraform configuration files to the canonical HCL formatting style. It adjusts indentation, alignment, and spacing. `terraform validate` checks for errors but does not change formatting. The other options are not valid Terraform commands.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 3g
- **Confidence:** inferred from pattern
- **Related topics:** `terraform fmt`, `-check` flag, `-recursive` flag, canonical style

---

### Domain 4: Terraform Configuration

#### Q14. Referencing Map Variables

**Question:** Given a variable defined as `variable "vpc_cidrs" { type = map(string) }` containing region keys, how would you reference the CIDR block for `us-east-1` in an `aws_vpc` resource?

- A) `var.vpc_cidrs["us-east-1"]`
- B) `var.vpc_cidrs.0`
- C) `vpc_cidrs["us-east-1"]`
- D) `var.vpc_cidrs[0]`

**Correct Answer:** A

**Explanation:** Map values are accessed using bracket notation with the key name. The `var.` prefix is required to reference input variables. Option B and D use numeric indices which are for lists, not maps. Option C omits the required `var.` prefix.

- **Source:** [HashiCorp Official Sample Questions](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) -- Question 2
- **Confidence:** verbatim
- **Related topics:** Map type, variable references, bracket notation, complex types

---

#### Q15. Variable File Auto-Loading

**Question:** With a `terraform.tfvars` file in your configuration directory, which command(s) will use those variable values during planning?

- A) `terraform plan`
- B) `terraform plan -var-file=terraform.tfvars`
- C) All of the above
- D) None of the above

**Correct Answer:** C

**Explanation:** Terraform automatically loads variable definitions from files named `terraform.tfvars` or `*.auto.tfvars` in the current directory. So `terraform plan` without any flags (A) will load it automatically. Explicitly specifying `-var-file=terraform.tfvars` (B) also works (it just explicitly does what Terraform already does by default). Therefore both commands work, making "All of the above" (C) correct.

- **Source:** [HashiCorp Official Sample Questions](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) -- Question 3
- **Confidence:** verbatim
- **Related topics:** Variable precedence, `terraform.tfvars`, `*.auto.tfvars`, `-var`, `-var-file`, `TF_VAR_` environment variables

---

#### Q16. Custom Validation Conditions (NEW in 004)

**Question:** You are writing a reusable module that creates an AWS EC2 instance. You want to ensure callers pass a valid instance type from a small allowed list. If they pass anything else, `terraform plan` should fail with a clear message. Which configuration in `variables.tf` best implements this?

- A) `variable "instance_type" { type = string  default = "t3.micro" }`
- B) `variable "instance_type" { type = string  validation { condition = contains(["t3.micro", "t3.small"], var.instance_type)  error_message = "instance_type must be t3.micro or t3.small" } }`
- C) `variable "instance_type" { type = list(string)  validation { condition = length(var.instance_type) > 0  error_message = "instance_type cannot be empty" } }`
- D) `variable "instance_type" { type = string  lifecycle { prevent_destroy = true } }`

**Correct Answer:** B

**Explanation:** Terraform 1.x supports `validation` blocks within variable declarations to enforce custom conditions. Option B uses `contains()` to restrict `instance_type` to an explicit allowlist and provides a clear `error_message`, causing `terraform plan` to fail if the condition is not met. Option A has no validation. Option C uses the wrong type (list instead of string) and checks length, not allowed values. Option D uses `lifecycle` which applies to resources, not variables.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q5
- **Confidence:** verbatim
- **Related topics:** Variable validation, `condition`, `error_message`, `contains()`, `regex()`, preconditions, postconditions

---

#### Q17. Resource vs Data Blocks

**Question:** What is the primary difference between a `resource` block and a `data` block in Terraform?

- A) A `resource` block creates and manages infrastructure; a `data` block reads information from existing infrastructure
- B) A `resource` block is for cloud resources; a `data` block is for local resources
- C) There is no difference; they are interchangeable
- D) A `data` block creates resources that are read-only after creation

**Correct Answer:** A

**Explanation:** Resource blocks (`resource "type" "name"`) define infrastructure that Terraform creates, updates, and destroys. Data source blocks (`data "type" "name"`) query existing infrastructure or external information that Terraform can reference but does not manage. Data sources are read-only references; they never create or modify infrastructure.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 4a
- **Confidence:** inferred from pattern
- **Related topics:** Resource lifecycle, data sources, read vs manage, `data` block syntax

---

#### Q18. depends_on -- Explicit Dependencies (Enhanced in 004)

**Question:** When should you use `depends_on` in a Terraform configuration?

- A) Always, to ensure Terraform processes resources in the correct order
- B) Only when Terraform cannot automatically infer the dependency from resource references
- C) Only in module blocks, not in resource blocks
- D) When you want to prevent a resource from being destroyed

**Correct Answer:** B

**Explanation:** Terraform automatically detects implicit dependencies when one resource references another's attributes. `depends_on` is only needed when a dependency exists that Terraform cannot detect from the configuration -- for example, when a resource depends on a side effect of another resource (like an IAM policy being applied). Overusing `depends_on` can create unnecessary ordering constraints and is considered poor practice (A is wrong). It works in both resource and module blocks (C is wrong). Preventing destruction uses `prevent_destroy` (D is wrong).

- **Source:** [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) / [HashiCorp Exam Content](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 4f
- **Confidence:** inferred from pattern
- **Related topics:** Implicit vs explicit dependencies, resource ordering, dependency graph, `depends_on` in modules

---

#### Q19. create_before_destroy Lifecycle (NEW emphasis in 004)

**Question:** You have a production load balancer that must maintain availability during updates. Which lifecycle meta-argument ensures the replacement resource is created before the old one is destroyed?

- A) `prevent_destroy = true`
- B) `create_before_destroy = true`
- C) `ignore_changes = all`
- D) `replace_triggered_by = [self]`

**Correct Answer:** B

**Explanation:** `create_before_destroy = true` inverts the default destroy-then-create behavior. Terraform will create the new resource first, then destroy the old one, minimizing downtime. `prevent_destroy` (A) blocks all destruction but doesn't help with updates. `ignore_changes` (C) prevents Terraform from detecting changes. `replace_triggered_by` (D) forces replacement when referenced attributes change, but doesn't control ordering.

- **Source:** [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) / Objective 4f
- **Confidence:** inferred from pattern
- **Related topics:** Lifecycle block, `create_before_destroy`, zero-downtime deployments, resource replacement

---

#### Q20. Sensitive Data in State

**Question:** True or False: Usernames and passwords referenced in the Terraform code, even as variables, will end up in plain text in the state file.

- A) True
- B) False

**Correct Answer:** A (True)

**Explanation:** Even when using input variables marked as `sensitive`, the actual values are still stored in the state file in plain text. The `sensitive` flag only prevents values from being displayed in CLI output and plan logs. This is why it is critical to protect your state file (encrypt at rest, use remote backends with access controls) and why ephemeral values (new in 004) are important for truly sensitive data.

- **Source:** [HashiCorp Official Sample Questions](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) -- Question 1
- **Confidence:** verbatim
- **Related topics:** State file security, `sensitive` variable flag, remote backends, encryption at rest, ephemeral values

---

#### Q21. Ephemeral Values and Write-Only Arguments (NEW in 004)

**Question:** Your Terraform configuration provisions a database and must pass a password to the provider. You want to ensure the password is never stored in the state file or plan output. Which Terraform 1.12 feature should you use?

- A) Mark the variable as `sensitive = true`
- B) Use an ephemeral value or write-only argument
- C) Store the password in a `.tfvars` file and add it to `.gitignore`
- D) Use `terraform apply -no-state` to skip state storage

**Correct Answer:** B

**Explanation:** Ephemeral values (new in Terraform 1.12 / exam 004) are computed and never persisted to state or plan files. Write-only arguments accept inputs but don't expose them back in state. While `sensitive = true` (A) hides values from CLI output, the values still appear in state. A `.tfvars` file (C) protects source control but not state. There is no `-no-state` flag (D).

- **Source:** [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) / [HashiCorp Exam Content](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 4h
- **Confidence:** inferred from pattern
- **Related topics:** Ephemeral values, write-only arguments, sensitive variables, Vault integration, state security

---

#### Q22. Dynamic Expressions and Functions

**Question:** Which Terraform function would you use to merge two maps into a single map?

- A) `concat()`
- B) `merge()`
- C) `join()`
- D) `combine()`

**Correct Answer:** B

**Explanation:** `merge()` takes one or more maps and returns a single map containing all elements. If duplicate keys exist, values from later arguments take precedence. `concat()` (A) combines lists, not maps. `join()` (C) combines string list elements with a separator. `combine()` (D) is not a Terraform function.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 4e
- **Confidence:** inferred from pattern
- **Related topics:** Built-in functions, `merge()`, `concat()`, `lookup()`, `element()`, `coalesce()`

---

#### Q23. Complex Types

**Question:** Which of the following is a valid Terraform variable type constraint for a variable that holds a list of objects, each with a `name` (string) and `port` (number)?

- A) `type = list(map(string))`
- B) `type = list(object({ name = string, port = number }))`
- C) `type = set(tuple([string, number]))`
- D) `type = map(list(string))`

**Correct Answer:** B

**Explanation:** `list(object({ name = string, port = number }))` defines a list where each element is an object with specific typed attributes. Option A allows a list of maps but with all-string values and no schema enforcement. Option C uses set and tuple which don't match the named-attribute requirement. Option D defines a map of string lists, which is a completely different structure.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 4d
- **Confidence:** inferred from pattern
- **Related topics:** Type constraints, `object`, `list`, `map`, `set`, `tuple`, structural types

---

### Domain 5: Terraform Modules

#### Q24. Module Version Requirement

**Question:** True or False: Module version is required to reference a module on the Terraform Module Registry.

- A) True
- B) False

**Correct Answer:** B (False)

**Explanation:** While specifying a module version is a best practice and strongly recommended (especially in production), it is not strictly required. If you omit the `version` argument, Terraform will use the latest available version. However, this can lead to unexpected changes if a new version is published, which is why version pinning is recommended.

- **Source:** [Exams4Success Practice Questions](https://www.exams4success.com/terraform-associate-004/practice-questions) -- Q1
- **Confidence:** verbatim
- **Related topics:** Module versioning, `version` constraint, Terraform Registry, `source` argument

---

#### Q25. Variable Scope in Modules

**Question:** A child module defines a variable `instance_type`. How does the root module pass a value to this variable?

- A) By setting a `TF_VAR_instance_type` environment variable
- B) By using the variable name as an argument in the `module` block
- C) By defining the same variable name in the root module's `variables.tf`
- D) Child modules automatically inherit all root module variables

**Correct Answer:** B

**Explanation:** Variables are passed to child modules explicitly as arguments in the `module` block (e.g., `module "compute" { source = "./modules/compute"  instance_type = "t3.micro" }`). Environment variables (A) only set root module variables. Defining the same variable name (C) creates a separate variable, not inheritance. Modules do NOT automatically inherit variables (D) -- this is a deliberate design decision for encapsulation.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 5b
- **Confidence:** inferred from pattern
- **Related topics:** Module inputs/outputs, variable encapsulation, module composition

---

#### Q26. Module Sources

**Question:** Which of the following are valid module sources in Terraform? (Select THREE)

- A) Terraform Registry
- B) GitHub repository
- C) Local file path
- D) Direct cloud provider API
- E) S3 bucket

**Correct Answer:** A, B, C (and E is also valid)

**Explanation:** Terraform modules can be sourced from: the Terraform Registry (`source = "hashicorp/consul/aws"`), Git repositories including GitHub (`source = "github.com/org/repo"`), local paths (`source = "./modules/vpc"`), S3 buckets (`source = "s3::https://..."`), GCS buckets, and HTTP URLs. Direct cloud provider APIs (D) are not valid module sources -- providers are separate from modules.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 5a
- **Confidence:** inferred from pattern
- **Related topics:** Module sources, Terraform Registry, Git modules, local modules, `source` argument

---

#### Q27. Using Modules in Configuration

**Question:** Which of the following is the correct way to reference an output from a child module named "network"?

- A) `var.network.vpc_id`
- B) `module.network.vpc_id`
- C) `output.network.vpc_id`
- D) `data.network.vpc_id`

**Correct Answer:** B

**Explanation:** Module outputs are referenced using the syntax `module.<MODULE_NAME>.<OUTPUT_NAME>`. The `var.` prefix is for input variables, `output.` is not a valid reference prefix in expressions, and `data.` is for data sources. The child module must explicitly declare the output using an `output` block for it to be accessible.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 5c
- **Confidence:** inferred from pattern
- **Related topics:** Module outputs, `module.<name>.<output>`, output blocks, module composition

---

### Domain 6: Terraform State Management

#### Q28. State File Accuracy

**Question:** True or False: The `terraform.tfstate` file always matches your currently built infrastructure.

- A) True
- B) False

**Correct Answer:** B (False)

**Explanation:** The state file represents Terraform's last known view of infrastructure and may not match the actual state if changes were made outside of Terraform (manual changes, other tools, etc.). This is called "drift." Terraform detects drift during `plan` and `apply` by refreshing state against real infrastructure. The state file is a point-in-time snapshot, not a live representation.

- **Source:** [ITExams.com](https://www.itexams.com/exam/Terraform-Associate) -- Question 1
- **Confidence:** verbatim
- **Related topics:** State drift, state refresh, `-refresh-only`, out-of-band changes, reconciliation

---

#### Q29. Remote Backend vs Other Backends

**Question:** How is the Terraform remote backend different from other state backends such as S3, Consul, etc.?

- A) It can execute Terraform runs on dedicated infrastructure on premises or in Terraform Cloud
- B) It doesn't show the output of a `terraform apply` locally
- C) It is only available to paying customers
- D) All of the above

**Correct Answer:** A

**Explanation:** The key differentiator of the remote backend (used with Terraform Cloud/HCP Terraform) is its ability to execute Terraform operations remotely on dedicated infrastructure, not just store state. S3 and Consul backends only provide state storage and locking. The remote backend does stream apply output locally (B is wrong), and free-tier Terraform Cloud accounts can use it (C is wrong).

- **Source:** [ITExams.com](https://www.itexams.com/exam/Terraform-Associate) -- Question 3
- **Confidence:** verbatim
- **Related topics:** Remote execution, Terraform Cloud, backend types, state storage vs remote operations

---

#### Q30. Remote Backend and Workspaces

**Question:** True or False: One remote backend configuration always maps to a single remote workspace.

- A) True
- B) False

**Correct Answer:** B (False)

**Explanation:** A remote backend configuration can map to multiple workspaces using the `workspaces` block with either a `name` (single workspace) or `prefix`/`tags` (multiple workspaces). When using prefix or tags, you can use `terraform workspace` commands to switch between workspaces. This is fundamental to multi-environment workflows.

- **Source:** [ITExams.com](https://www.itexams.com/exam/Terraform-Associate) -- Question 2
- **Confidence:** verbatim
- **Related topics:** Workspaces, backend configuration, `workspace` block, `prefix`, `tags`

---

#### Q31. State Locking

**Question:** Your team uses a remote backend that supports state locking. A teammate reports that `terraform apply` is hanging longer than usual. You suspect another run is holding the lock. What is the most appropriate action?

- A) Run `terraform apply -replace=*` to force Terraform to ignore the lock and recreate all resources
- B) Manually edit the remote state file to remove the lock information and then rerun `terraform apply`
- C) Ask the teammate to cancel or complete their run, then rerun your command so Terraform can acquire the lock
- D) Switch the backend to local state temporarily so you can apply changes without waiting for the lock

**Correct Answer:** C

**Explanation:** When using a backend that supports state locking, only one operation can modify state at a time. This prevents corruption from concurrent modifications. The correct approach is to coordinate with the person or system holding the lock (C), wait for the run to finish or be canceled, then rerun your command. Force-replacing resources (A) doesn't bypass locks. Manually editing state (B) risks corruption. Switching backends (D) would create a separate state, not solve the problem.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q1
- **Confidence:** verbatim
- **Related topics:** State locking, DynamoDB locking, `terraform force-unlock`, concurrent operations, lock timeouts

---

#### Q32. Concurrent State Operations

**Question:** Two engineers accidentally run `terraform apply` at the same time in the same workspace with a remote backend that supports locking. What is the expected behavior?

- A) Both applies run concurrently and Terraform automatically merges the state updates
- B) The first apply acquires a lock; the second apply waits or fails until the lock is released
- C) Terraform detects the conflict only after both applies finish and then prompts for manual resolution
- D) The second apply automatically switches to a new workspace to avoid state conflicts

**Correct Answer:** B

**Explanation:** When using a locking-capable backend, Terraform acquires a state lock at the start of operations like `apply` and `plan`. The first operation obtains the lock; subsequent operations either block until the lock is released or fail with a locking error. Terraform never merges concurrent state changes (A), never defers conflict detection (C), and never auto-switches workspaces (D).

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q2
- **Confidence:** verbatim
- **Related topics:** State locking, concurrent operations, DynamoDB, lock ID, `force-unlock`

---

#### Q33. Protecting State Files from Version Control

**Question:** You are starting a new project with local state. Your team is concerned about accidentally committing state files to version control. What is the most appropriate action before running `terraform init`?

- A) Configure a remote backend in the `terraform` block so state is never written locally
- B) Add `.terraform/` to `.gitignore` so the working directory is not committed
- C) Add `terraform.tfstate` and `terraform.tfstate.*` patterns to `.gitignore` to avoid committing state
- D) Set the environment variable `TF_STATE_IGNORE=true` so Terraform skips writing state files

**Correct Answer:** C

**Explanation:** With local state, Terraform writes `terraform.tfstate` and backup files like `terraform.tfstate.backup` in the working directory. Adding these patterns to `.gitignore` prevents accidental commits. While a remote backend (A) is a good long-term solution, the question specifies local state. Adding `.terraform/` (B) protects plugins but not state files. `TF_STATE_IGNORE` (D) is not a real environment variable.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q7
- **Confidence:** verbatim
- **Related topics:** `.gitignore`, state security, local backend, `.terraform/` directory, `terraform.tfstate.backup`

---

### Domain 7: Maintain Infrastructure with Terraform

#### Q34. Importing Existing Infrastructure -- CLI Approach

**Question:** You manage an existing AWS security group created outside Terraform. You added the resource to your configuration and want Terraform to manage it without recreating it. Which approach is correct?

- A) Add the resource block and run `terraform apply`; Terraform will automatically adopt the existing security group
- B) Add the resource block and run `terraform import aws_security_group.web sg-1234567890abcdef0`
- C) Create a `data "aws_security_group"` data source and then run `terraform import` on the data source
- D) Add a `lifecycle { prevent_destroy = true }` block so Terraform links to the existing security group

**Correct Answer:** B

**Explanation:** To bring an existing resource under Terraform management, you must both define the resource in configuration AND associate it with the real infrastructure object using `terraform import`. Just adding the resource block (A) would cause Terraform to try to create a new resource. Data sources (C) are read-only and cannot be imported. `prevent_destroy` (D) prevents destruction but doesn't create an association with existing infrastructure.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q4
- **Confidence:** verbatim
- **Related topics:** `terraform import`, import blocks, state management, adopting existing infrastructure

---

#### Q35. Importing Existing Infrastructure -- Declarative Approach (NEW in 004)

**Question:** Your team is migrating a manually created Google Cloud Storage bucket into Terraform management. You have written a matching resource block. You want to import with minimal risk and clear tracking in configuration. Which approach is most appropriate for Terraform 1.x?

- A) Run `terraform import google_storage_bucket.bucket` and keep the resource block as-is
- B) Use an `import` block in the configuration and then run `terraform apply` to import and manage the bucket
- C) Run `terraform apply` so Terraform will automatically detect and adopt the existing bucket
- D) Delete the existing bucket and let Terraform create a new one during the next `terraform apply`

**Correct Answer:** B

**Explanation:** Terraform 1.x supports declarative imports via `import` blocks in configuration. An `import` block documents the mapping between the existing bucket and the Terraform resource; `terraform apply` performs the import and then manages the bucket. This approach is preferred over CLI import (A, which is also missing the resource ID argument) because it is trackable in version control, reviewable in PRs, and repeatable. Option C is wrong because Terraform never auto-adopts. Option D destroys production data unnecessarily.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q3
- **Confidence:** verbatim
- **Related topics:** `import` block, declarative import, `terraform import` CLI, state management, migration workflows

---

#### Q36. Using `moved` Blocks for Refactoring (NEW in 004)

**Question:** You refactor a configuration that manages a GCP Compute Engine instance. Originally defined as `google_compute_instance.app`, you move it into a child module and expose it as `module.compute.google_compute_instance.app`. After refactoring, `terraform plan` shows it will destroy the old instance and create a new one. How do you preserve the existing instance?

- A) Run `terraform apply -replace=google_compute_instance.app` to force recreation in the module
- B) Add a `moved` block to map the old resource address to the new module address
- C) Delete `.terraform` and re-run `terraform init` so Terraform detects the move automatically
- D) Use `depends_on` in the module to point to the original resource

**Correct Answer:** B

**Explanation:** `moved` blocks tell Terraform how a resource address changed during refactoring. This updates state without destroying and recreating the resource. Example: `moved { from = google_compute_instance.app  to = module.compute.google_compute_instance.app }`. Option A forces recreation, which is the opposite of the goal. Terraform cannot auto-detect moves (C). `depends_on` (D) creates ordering, not address mapping.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q8
- **Confidence:** verbatim
- **Related topics:** `moved` block, refactoring, state address mapping, module migration, `terraform state mv`

---

#### Q37. Using `removed` Blocks (NEW in 004)

**Question:** Your configuration creates multiple AWS S3 buckets using `for_each`. You need to remove one bucket from the map, but the bucket still exists in production and must be kept. You want Terraform to forget this bucket without deleting it. Which feature should you use?

- A) Add `lifecycle { prevent_destroy = true }` to the bucket resource and run `terraform destroy`
- B) Use a `moved` block to map the old bucket address to `null` so Terraform stops tracking it
- C) Use a `removed` block specifying the resource address for the bucket to be forgotten
- D) Run `terraform apply -replace=aws_s3_bucket.example["old"]` to detach the bucket from state

**Correct Answer:** C

**Explanation:** Terraform 1.x introduced `removed` blocks to declare resources that should be removed from state without affecting real infrastructure. This is ideal when you want Terraform to stop managing a specific resource while leaving it intact. `prevent_destroy` (A) prevents destruction but doesn't remove from state, and running `destroy` contradicts the goal. `moved` blocks (B) remap addresses, they cannot map to `null`. `-replace` (D) forces recreation, not removal from state.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q10
- **Confidence:** verbatim
- **Related topics:** `removed` block, `terraform state rm`, state management, `for_each`, resource lifecycle

---

#### Q38. count to for_each Migration with moved Blocks (NEW in 004)

**Question:** You have three identical web servers created with `count`. You need to give each instance a different `instance_type` based on a map variable while minimizing resource recreation. What is the best approach?

- A) Replace `count` with `for_each` using a map, and accept that all instances will be destroyed and recreated
- B) Keep `count` and use a conditional expression on `count.index` to choose the `instance_type`
- C) Refactor to `for_each` using a map, and use `moved` blocks to map old `count` indexes to new keys
- D) Change `count` to `length(var.instance_types)` and rely on Terraform to automatically preserve instance identities

**Correct Answer:** C

**Explanation:** Switching from `count` to `for_each` changes the resource address from index-based (`[0]`, `[1]`) to key-based (`["web1"]`, `["web2"]`). Without `moved` blocks, Terraform sees these as entirely different resources and destroys/recreates them. Using `moved` blocks maps the old index-based addresses to the new key-based addresses, preserving existing resources. Option B keeps count which doesn't support per-instance configuration cleanly. Options A and D result in unnecessary recreation.

- **Source:** [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) -- Q6
- **Confidence:** verbatim
- **Related topics:** `count` vs `for_each`, `moved` blocks, resource addressing, state migration

---

#### Q39. Inspecting State with CLI

**Question:** Which command would you use to list all resources currently tracked in the Terraform state?

- A) `terraform show`
- B) `terraform state list`
- C) `terraform plan`
- D) `terraform output`

**Correct Answer:** B

**Explanation:** `terraform state list` outputs the addresses of all resources in the state file. `terraform show` (A) displays a full human-readable output of the state or a plan file but doesn't provide a clean list of resource addresses. `terraform plan` (C) compares configuration to state and shows planned changes. `terraform output` (D) displays output values, not resource addresses.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 7b
- **Confidence:** inferred from pattern
- **Related topics:** `terraform state list`, `terraform state show`, `terraform show`, state inspection

---

#### Q40. Verbose Logging

**Question:** How do you enable detailed debug logging in Terraform?

- A) Run `terraform apply --debug`
- B) Set the `TF_LOG` environment variable to `DEBUG` or `TRACE`
- C) Add `debug = true` to the `terraform` block
- D) Run `terraform plan -verbose`

**Correct Answer:** B

**Explanation:** Terraform uses the `TF_LOG` environment variable to control logging verbosity. Valid levels are `TRACE`, `DEBUG`, `INFO`, `WARN`, and `ERROR`. You can also use `TF_LOG_PATH` to redirect logs to a file. There are no `--debug` or `-verbose` flags (A and D are wrong). There is no `debug` setting in the terraform block (C is wrong).

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 7c
- **Confidence:** inferred from pattern
- **Related topics:** `TF_LOG`, `TF_LOG_PATH`, `TF_LOG_CORE`, `TF_LOG_PROVIDER`, debugging

---

### Domain 8: HCP Terraform

#### Q41. HCP Terraform Workspaces

**Question:** In HCP Terraform, what is the primary purpose of a workspace?

- A) To store Terraform provider plugins
- B) To provide an isolated environment for managing a collection of infrastructure with its own state, variables, and access controls
- C) To define the cloud provider region for deployments
- D) To store Git repository credentials

**Correct Answer:** B

**Explanation:** An HCP Terraform workspace is an isolated environment that contains its own Terraform configuration, state file, variables, and run history. Workspaces enable teams to manage separate collections of infrastructure independently with their own access controls and settings. They do not store provider plugins (A), define regions (C), or store Git credentials (D) as their primary purpose.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 8c
- **Confidence:** inferred from pattern
- **Related topics:** HCP Terraform workspaces, workspace organization, state isolation, workspace variables

---

#### Q42. HCP Terraform Projects (NEW/Enhanced in 004)

**Question:** In HCP Terraform, what is the purpose of projects?

- A) To define the Terraform version used across all workspaces
- B) To organize workspaces into logical groups for better management and governance
- C) To configure VCS connections for all workspaces simultaneously
- D) To define cost estimation policies

**Correct Answer:** B

**Explanation:** Projects in HCP Terraform provide a layer of organization above workspaces. They allow teams to group related workspaces (e.g., by team, environment, or application) and apply governance policies at the project level. This makes it easier to manage large numbers of workspaces. Projects do not define Terraform versions (A), configure VCS globally (C), or set cost policies (D) as their primary function.

- **Source:** [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) / Objective 8c
- **Confidence:** inferred from pattern
- **Related topics:** HCP Terraform projects, workspace organization, governance, team management

---

#### Q43. Run Triggers

**Question:** In HCP Terraform, how can you configure one workspace to automatically trigger a run when another workspace completes a successful apply?

- A) Use `depends_on` in the workspace configuration
- B) Configure a run trigger that connects the source and target workspaces
- C) Use a shared state backend between workspaces
- D) Set up a webhook in the VCS provider

**Correct Answer:** B

**Explanation:** Run triggers in HCP Terraform allow you to create dependencies between workspaces. When a source workspace completes a successful apply, it can automatically trigger a run in a connected downstream workspace. This is useful for pipeline-style deployments. `depends_on` (A) is a Terraform HCL construct, not an HCP Terraform workspace setting. Shared state (C) doesn't trigger runs. VCS webhooks (D) trigger runs from code changes, not from other workspace completions.

- **Source:** [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) / Objective 8b
- **Confidence:** inferred from pattern
- **Related topics:** Run triggers, workspace dependencies, pipeline workflows, HCP Terraform automation

---

#### Q44. Variable Sets in HCP Terraform

**Question:** Your organization uses HCP Terraform and needs to share the same cloud provider credentials across 20 workspaces. What is the most efficient approach?

- A) Define the credentials as workspace variables in each of the 20 workspaces
- B) Use a variable set that applies to all relevant workspaces or projects
- C) Store credentials in a shared `.tfvars` file in the VCS repository
- D) Use a single workspace to manage all infrastructure

**Correct Answer:** B

**Explanation:** Variable sets in HCP Terraform allow you to define variables once and apply them across multiple workspaces or entire projects. This eliminates the need to duplicate variable definitions (A) and keeps credentials out of version control (C). Consolidating to a single workspace (D) eliminates the organizational benefits of multiple workspaces.

- **Source:** [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) / Objective 8b
- **Confidence:** inferred from pattern
- **Related topics:** Variable sets, workspace variables, credential management, project-level variables

---

#### Q45. VCS-Driven Workflows

**Question:** In HCP Terraform, what happens when you configure a workspace with a VCS connection and push a commit to the connected branch?

- A) Terraform automatically runs `terraform destroy` and recreates all infrastructure
- B) HCP Terraform queues a speculative plan on pull requests and a full plan/apply on merges to the connected branch
- C) Nothing happens until you manually trigger a run in the HCP Terraform UI
- D) HCP Terraform only downloads the code but requires CLI commands to run

**Correct Answer:** B

**Explanation:** With VCS-driven workflows, HCP Terraform automatically triggers speculative plans when pull requests are opened (providing plan output as a PR check) and triggers full plan-and-apply runs when changes are merged to the connected branch. This enables GitOps-style workflows with automatic infrastructure updates. It does not destroy/recreate (A), it does run automatically (C is wrong), and it performs full remote execution (D is wrong).

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 8d
- **Confidence:** inferred from pattern
- **Related topics:** VCS integration, speculative plans, GitOps, auto-apply, run queue

---

#### Q46. CLI Integration with HCP Terraform

**Question:** How can you use the Terraform CLI to trigger runs in HCP Terraform?

- A) It is not possible; HCP Terraform only supports UI and API-driven runs
- B) Configure the `cloud` block in the `terraform` configuration and run `terraform plan`/`terraform apply` locally -- the operations execute remotely
- C) Use `terraform push` to upload configuration to HCP Terraform
- D) SSH into the HCP Terraform runner and execute commands directly

**Correct Answer:** B

**Explanation:** The `cloud` block (which replaced the `remote` backend) allows CLI-driven runs in HCP Terraform. When configured, running `terraform plan` or `terraform apply` locally sends the configuration to HCP Terraform for remote execution while streaming the output back to the local terminal. Option A is wrong because CLI integration is a supported workflow. `terraform push` (C) was deprecated. Direct SSH access (D) is not available.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 8d
- **Confidence:** inferred from pattern
- **Related topics:** `cloud` block, remote execution, CLI-driven runs, `remote` backend migration

---

## Bonus Questions -- Cross-Domain Scenarios

#### Q47. Lifecycle and Dependencies Combined

**Question:** You have an AWS RDS database that depends on a security group. The security group rules change frequently. You want Terraform to ignore external changes to security group rules while ensuring the database is always created after the security group. Which combination of meta-arguments should you use?

- A) `depends_on` on the RDS resource and `ignore_changes` on the security group
- B) `create_before_destroy` on both resources
- C) `prevent_destroy` on the security group and `depends_on` on the RDS resource
- D) `replace_triggered_by` on the RDS resource pointing to the security group

**Correct Answer:** A

**Explanation:** `depends_on` on the RDS resource ensures it is created after the security group (explicit dependency). `ignore_changes` on the security group's rules attribute tells Terraform not to detect or revert changes made outside of Terraform. This combination addresses both requirements. `create_before_destroy` (B) handles replacement ordering, not change ignoring. `prevent_destroy` (C) prevents destruction entirely but doesn't ignore changes. `replace_triggered_by` (D) forces replacement, which is the opposite of ignoring changes.

- **Source:** Inferred from exam objectives 4f (lifecycle/dependencies) combined with candidate reports
- **Confidence:** inferred from pattern
- **Related topics:** `depends_on`, `ignore_changes`, lifecycle meta-arguments, RDS/security group patterns

---

#### Q48. Preconditions and Postconditions (NEW in 004)

**Question:** You want to ensure that an AWS EC2 instance's AMI ID starts with "ami-" before Terraform attempts to create it. Which configuration achieves this?

- A) A `validation` block on the `ami` variable
- B) A `precondition` block within the `lifecycle` of the `aws_instance` resource
- C) A `postcondition` block within the `lifecycle` of the `aws_instance` resource
- D) Both A and B would work

**Correct Answer:** D

**Explanation:** Both approaches are valid. A `validation` block on the variable checks the input at plan time before any resource evaluation. A `precondition` in the resource's `lifecycle` block checks conditions before the resource is created or updated. A `postcondition` (C) runs after the resource is created, which would be too late to prevent an invalid AMI from being used. For input validation, variable validation (A) is typically preferred; for conditions that involve other resource attributes, preconditions (B) are more appropriate.

- **Source:** [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) / Objective 4g
- **Confidence:** inferred from pattern
- **Related topics:** `precondition`, `postcondition`, `validation`, custom conditions, `check` blocks

---

#### Q49. Terraform Destroy Behavior

**Question:** What does `terraform destroy` do?

- A) Removes the Terraform configuration files from the working directory
- B) Destroys all resources managed by the current Terraform state
- C) Deletes the state file
- D) Removes the `.terraform` directory

**Correct Answer:** B

**Explanation:** `terraform destroy` creates a plan to destroy all resources tracked in the state file and, upon confirmation, executes that plan. It does not delete configuration files (A), the state file (C), or the `.terraform` directory (D). After `destroy` completes, the state file still exists but shows no resources. You can also use `terraform apply -destroy` as an alternative syntax.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 3f
- **Confidence:** inferred from pattern
- **Related topics:** `terraform destroy`, `-target`, `terraform apply -destroy`, destroy plan

---

#### Q50. Drift Detection

**Question:** A team member manually modifies an AWS security group rule that is managed by Terraform. On the next `terraform plan`, what happens?

- A) Terraform ignores the change since it was made outside of Terraform
- B) Terraform detects the drift and proposes changes to bring the infrastructure back to the desired state defined in configuration
- C) Terraform automatically reverts the manual change without showing a plan
- D) Terraform marks the resource as tainted and proposes recreation

**Correct Answer:** B

**Explanation:** During `terraform plan`, Terraform refreshes the state by querying the real infrastructure. If the actual state differs from the desired state in configuration (drift), Terraform proposes changes to reconcile the difference. It does not ignore out-of-band changes (A), does not auto-revert without showing a plan (C), and does not automatically taint resources (D). The plan shows exactly what Terraform would change to restore the desired state.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 6d
- **Confidence:** inferred from pattern
- **Related topics:** Drift detection, state refresh, `-refresh-only`, reconciliation, out-of-band changes

---

#### Q51. Terraform Taint (Deprecated) vs Replace

**Question:** You want to force Terraform to destroy and recreate a specific resource on the next apply. Which is the recommended approach in Terraform 1.x?

- A) `terraform taint aws_instance.web`
- B) `terraform apply -replace=aws_instance.web`
- C) `terraform destroy -target=aws_instance.web` followed by `terraform apply`
- D) Delete the resource from the state file and re-apply

**Correct Answer:** B

**Explanation:** `terraform apply -replace=<address>` is the recommended way to force recreation in Terraform 1.x. `terraform taint` (A) is deprecated in favor of `-replace`. The destroy-then-apply approach (C) risks leaving infrastructure in an incomplete state between commands. Deleting from state (D) loses track of the resource and could leave orphaned infrastructure.

- **Source:** Candidate reports / [HashiCorp documentation](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
- **Confidence:** paraphrased
- **Related topics:** `terraform apply -replace`, `terraform taint` (deprecated), resource recreation, targeted operations

---

#### Q52. Terraform Output Values

**Question:** Which command displays the output values from the Terraform state?

- A) `terraform show outputs`
- B) `terraform output`
- C) `terraform state outputs`
- D) `terraform get outputs`

**Correct Answer:** B

**Explanation:** `terraform output` reads and displays the output values defined in the configuration from the current state. You can also specify a specific output name: `terraform output <name>`. Use `-json` for machine-readable format or `-raw` for unquoted string output. The other options (A, C, D) are not valid Terraform commands.

- **Source:** [HashiCorp Exam Content List](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 4c
- **Confidence:** inferred from pattern
- **Related topics:** Output values, `terraform output`, `-json`, `-raw`, module outputs

---

## Quick-Fire True/False Questions

These true/false questions are commonly reported across multiple sources:

#### Q53.
**Question:** True or False: `terraform plan` modifies infrastructure.

**Answer:** False. `terraform plan` only creates an execution plan showing what changes Terraform would make. It does not modify infrastructure.

- **Source:** Multiple candidate reports
- **Confidence:** paraphrased

#### Q54.
**Question:** True or False: Terraform can manage infrastructure across multiple cloud providers in a single configuration.

**Answer:** True. Terraform's provider system allows multiple provider configurations in a single root module.

- **Source:** [HashiCorp Exam Content](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 1c
- **Confidence:** paraphrased

#### Q55.
**Question:** True or False: Child modules automatically have access to all variables defined in the root module.

**Answer:** False. Variables must be explicitly passed to child modules as arguments in the `module` block. Modules are encapsulated by design.

- **Source:** [HashiCorp Exam Content](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 5b
- **Confidence:** paraphrased

#### Q56.
**Question:** True or False: The `terraform.lock.hcl` file should be committed to version control.

**Answer:** True. The dependency lock file (`.terraform.lock.hcl`) should be included in version control to ensure all team members and CI/CD pipelines use the same provider versions.

- **Source:** Candidate reports / HashiCorp documentation
- **Confidence:** paraphrased

#### Q57.
**Question:** True or False: `terraform fmt` will return a non-zero exit code if files are not formatted correctly when run with the `-check` flag.

**Answer:** True. `terraform fmt -check` checks formatting without modifying files and returns exit code 0 if all files are formatted, or non-zero if changes are needed. This is useful in CI pipelines.

- **Source:** [HashiCorp Exam Content](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) -- Objective 3g
- **Confidence:** paraphrased

---

## Study Priority Matrix

Based on question frequency across sources, prioritize your study in this order:

| Priority | Topic | Why |
|----------|-------|-----|
| 1 (Critical) | State management (locking, backends, drift) | Appears in ~15% of questions |
| 2 (Critical) | Lifecycle rules (`create_before_destroy`, `prevent_destroy`, `ignore_changes`) | New 004 emphasis, heavily tested |
| 3 (Critical) | Custom validation (`validation`, preconditions, postconditions) | New in 004, high question density |
| 4 (High) | `moved`/`removed`/`import` blocks | New in 004, multiple questions reported |
| 5 (High) | HCP Terraform (workspaces, projects, run triggers, variable sets) | Expanded in 004, entire domain dedicated |
| 6 (High) | Variables and outputs (types, precedence, sensitivity) | Foundational, always tested |
| 7 (Medium) | Provider versioning and lock files | `terraform init -upgrade` scenarios |
| 8 (Medium) | Modules (sources, versioning, variable scope) | Consistently tested |
| 9 (Medium) | Core workflow commands | Bread and butter, easy points |
| 10 (Lower) | Ephemeral values / write-only arguments | New concept, fewer reported questions so far |

---

## Source Summary

| Source Type | Source | Questions Extracted |
|-------------|--------|-------------------|
| Official | [HashiCorp Sample Questions (004)](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) | 5 |
| Official | [HashiCorp Exam Content List (004)](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004) | Domain objectives |
| Practice Platform | [FlashGenius Practice Questions](https://flashgenius.net/blog-article/terraform-004-terraform-fundamentals-practice-questions) | 10 |
| Practice Platform | [ITExams.com](https://www.itexams.com/exam/Terraform-Associate) | 5 |
| Practice Platform | [Exams4Success](https://www.exams4success.com/terraform-associate-004/practice-questions) | 2 |
| Study Guide | [CloudFluently Exam Guide](https://cloudfluently.com/blog/terraform-associate-004-exam-guide-everything-you-need-to-know) | 3 (with domain analysis) |
| Study Guide | [CloudFluently 003 vs 004 Comparison](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition) | Topic change analysis |
| Community | [Coding N Concepts](https://codingnconcepts.com/post/terraform-associate-exam-questions/) | Question patterns |
| Community | [GitHub - devenes/HashiCorp-Certified-Terraform-Associate](https://github.com/devenes/HashiCorp-Certified-Terraform-Associate) | Question format reference |
