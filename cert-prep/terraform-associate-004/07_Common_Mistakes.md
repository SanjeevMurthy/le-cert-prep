# Terraform Associate 004 — Common Mistakes

The top 15 mistakes candidates make on the HCTA0-004 exam, sourced from candidate reports and post-exam discussions. Each includes the technical explanation, correct behavior, and an example question where this mistake costs points.

---

## Mistake 1: Confusing `~> 5.0` with `~> 5.0.0`

**What candidates do wrong:** They treat the pessimistic constraint operator `~>` as if it always works the same way regardless of version granularity.

**Why it's wrong:** The `~>` operator allows the rightmost version component to increment. The number of components you specify changes the behavior entirely:

```hcl
# ~> 5.0 = allows 5.x (minor and patch can increment)
# Means: >= 5.0, < 6.0
# Allows: 5.0, 5.1, 5.99.99

# ~> 5.0.0 = allows 5.0.x (only patch can increment)
# Means: >= 5.0.0, < 5.1.0
# Allows: 5.0.0, 5.0.1, 5.0.99
```

**What to do instead:** Count the number of version components. Two components (`~> 5.0`) = minor-level flexibility. Three components (`~> 5.0.0`) = patch-level flexibility.

**Example question where this costs points:**

> What versions does `version = "~> 3.2"` allow?
>
> - A) >= 3.2, < 3.3 ← **Wrong (this is `~> 3.2.0`)**
> - B) >= 3.2, < 4.0 ← **Correct**
> - C) Exactly 3.2

Candidates who pick A are confusing the two-component and three-component behaviors.

---

## Mistake 2: Thinking `terraform validate` Contacts Cloud APIs

**What candidates do wrong:** They believe `terraform validate` checks whether resources exist, whether names are available, or whether credentials are valid.

**Why it's wrong:** `terraform validate` only checks configuration syntax and internal consistency. It verifies:
- HCL syntax is correct
- Required arguments are present
- Variable references resolve
- Type constraints are satisfied
- Block nesting is valid

It does NOT:
- Contact any cloud provider API
- Check if resource names are already taken
- Verify that AMIs, VPCs, or other referenced IDs exist
- Validate credentials or permissions

**What to do instead:** Remember the rule: `validate` = offline check (uses provider schema only); `plan` = online check (contacts APIs).

**Example question where this costs points:**

> `terraform validate` succeeds. Can you be sure that `terraform plan` will also succeed?
>
> - A) Yes ← **Wrong**
> - B) No ← **Correct (plan may fail due to API errors, permissions, non-existent resources)**

---

## Mistake 3: Using Lists Instead of Sets with `for_each`

**What candidates do wrong:** They pass a list directly to `for_each`:

```hcl
# WRONG — for_each does not accept lists
resource "aws_iam_user" "users" {
  for_each = ["alice", "bob", "carol"]
  name     = each.value
}
```

**Why it's wrong:** `for_each` only accepts maps or sets of strings. Lists are ordered and can have duplicates, which conflicts with how Terraform uses `for_each` keys to identify resource instances. Terraform would not know how to handle two identical keys.

**What to do instead:** Convert the list to a set with `toset()`:

```hcl
# CORRECT
resource "aws_iam_user" "users" {
  for_each = toset(["alice", "bob", "carol"])
  name     = each.value
}
```

**Example question where this costs points:**

> Which of these correctly creates one IAM user per name?
>
> - A) `for_each = ["alice", "bob"]` ← **Wrong (list not accepted)**
> - B) `for_each = toset(["alice", "bob"])` ← **Correct**
> - C) `for_each = {"alice", "bob"}` ← **Wrong (invalid HCL syntax)**

---

## Mistake 4: The `count` Index Shift Trap

**What candidates do wrong:** They use `count` with a list and then modify the list by removing or inserting elements in the middle.

**Why it's wrong:** `count` identifies resource instances by numeric index. When you remove an element from the middle of a list, all subsequent indices shift, causing Terraform to see massive changes where none were intended:

```hcl
variable "subnets" {
  default = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
}

resource "aws_subnet" "main" {
  count      = length(var.subnets)
  cidr_block = var.subnets[count.index]
}

# If you remove "10.0.1.0/24" (index 0):
# - main[0] changes from 10.0.1.0/24 → 10.0.2.0/24 (REPLACE)
# - main[1] changes from 10.0.2.0/24 → 10.0.3.0/24 (REPLACE)
# - main[2] is destroyed (no longer exists)
# Result: 3 destroys + 2 creates instead of 1 destroy
```

**What to do instead:** Use `for_each` with a map or set when resources need stable identifiers:

```hcl
resource "aws_subnet" "main" {
  for_each   = toset(var.subnets)
  cidr_block = each.value
}
# Removing "10.0.1.0/24" only destroys that one subnet
```

**Example question where this costs points:**

> What happens when you remove the first element from a list used with `count`?
>
> - A) Only the first resource is destroyed ← **Wrong**
> - B) All resources are destroyed and recreated due to index shift ← **Correct**

---

## Mistake 5: Putting `depends_on` Inside the `lifecycle` Block

**What candidates do wrong:** They nest `depends_on` inside `lifecycle` because both feel like "meta-arguments":

```hcl
# WRONG
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"

  lifecycle {
    depends_on = [aws_iam_role_policy.web]  # WRONG LOCATION
  }
}
```

**Why it's wrong:** `depends_on` is a resource-level meta-argument. It goes at the same level as `ami`, `instance_type`, and other top-level arguments. The `lifecycle` block contains only lifecycle-specific settings: `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`, `precondition`, and `postcondition`.

**What to do instead:**

```hcl
# CORRECT
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  depends_on    = [aws_iam_role_policy.web]  # Top-level, not inside lifecycle

  lifecycle {
    create_before_destroy = true
  }
}
```

**Example question where this costs points:**

> Which correctly declares an explicit dependency?
>
> Option with `depends_on` inside `lifecycle` ← **Wrong**
> Option with `depends_on` at resource top level ← **Correct**

---

## Mistake 6: Using Attribute References in `depends_on`

**What candidates do wrong:** They reference a specific attribute instead of the whole resource:

```hcl
# WRONG — attribute reference
depends_on = [aws_iam_role_policy.web.id]

# WRONG — string instead of reference
depends_on = ["aws_iam_role_policy.web"]
```

**Why it's wrong:** `depends_on` declares a dependency on the entire resource, not on a specific attribute. Terraform uses it to ensure ordering, not to access a value. Including `.id` or any attribute is a syntax error. Similarly, wrapping the reference in quotes makes it a string literal instead of a resource reference.

**What to do instead:**

```hcl
# CORRECT — bare resource reference in a list
depends_on = [aws_iam_role_policy.web]
```

**Example question where this costs points:**

> Which is valid `depends_on` syntax?
>
> - A) `depends_on = [aws_iam_role.web.arn]` ← **Wrong (attribute reference)**
> - B) `depends_on = [aws_iam_role.web]` ← **Correct**
> - C) `depends_on = "aws_iam_role.web"` ← **Wrong (string, not a list)**

---

## Mistake 7: Confusing `precondition` Placement

**What candidates do wrong:** They put `precondition` directly inside a resource block instead of inside the `lifecycle` block:

```hcl
# WRONG
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  precondition {
    condition     = var.instance_type != ""
    error_message = "Instance type must not be empty."
  }
}
```

**Why it's wrong:** In Terraform, `precondition` and `postcondition` blocks MUST be nested inside a `lifecycle` block. This is different from `validation` blocks (which go directly inside `variable` blocks).

**What to do instead:**

```hcl
# CORRECT
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = var.instance_type != ""
      error_message = "Instance type must not be empty."
    }
  }
}
```

**Also know:** `validation` blocks go inside `variable` blocks (not `lifecycle`):

```hcl
variable "instance_type" {
  type = string
  validation {
    condition     = can(regex("^t3\\.", var.instance_type))
    error_message = "Must be a t3 instance type."
  }
}
```

**Example question where this costs points:**

> Which correctly defines a precondition on a resource?
>
> Option with `precondition` at resource top level ← **Wrong**
> Option with `precondition` inside `lifecycle` block ← **Correct**
> Option with `validation` inside resource block ← **Wrong (validation is for variables)**

---

## Mistake 8: Thinking `sensitive = true` Encrypts the State File

**What candidates do wrong:** They believe marking a variable or output as `sensitive` provides encryption or prevents the value from being stored.

**Why it's wrong:** The `sensitive` flag only controls CLI display behavior:
- Hides the value in `terraform plan` output
- Hides the value in `terraform apply` output
- Hides the value in `terraform output` display
- Prevents the value from being used in contexts that could expose it (like `for_each` keys)

It does NOT:
- Encrypt the value in the state file (stored in plaintext)
- Prevent the value from being stored in state
- Provide any actual security for the data at rest

**What to do instead:** For true security:
- Encrypt your state file at the backend level (`encrypt = true` for S3)
- Restrict access to the state file via IAM policies
- Use Vault or other secrets managers for genuinely sensitive data
- Understand that `sensitive = true` is a display convenience, not a security mechanism

**Example question where this costs points:**

> What effect does `sensitive = true` on an output have?
>
> - A) Encrypts the value in the state file ← **Wrong**
> - B) Hides the value in CLI output but stores it in plaintext in state ← **Correct**

---

## Mistake 9: Confusing `terraform state rm` with `terraform destroy -target`

**What candidates do wrong:** They use the wrong command when they want to stop managing a resource without destroying it.

**Why it's wrong:** These commands do completely different things:

| Command | Effect on State | Effect on Infrastructure |
|---------|----------------|-------------------------|
| `terraform state rm <addr>` | Removes from state | Infrastructure is UNTOUCHED |
| `terraform destroy -target=<addr>` | Removes from state | Infrastructure is DESTROYED |

**What to do instead:**
- Want to stop managing without destroying? → `terraform state rm` or `removed` block with `destroy = false`
- Want to destroy the actual resource? → `terraform destroy -target` or remove from configuration

**Example question where this costs points:**

> Which command removes a resource from Terraform management WITHOUT destroying the actual infrastructure?
>
> - A) `terraform destroy -target=aws_instance.web` ← **Wrong (destroys the instance)**
> - B) `terraform state rm aws_instance.web` ← **Correct**

---

## Mistake 10: Getting `terraform import` Argument Order Wrong

**What candidates do wrong:** They reverse the resource address and resource ID:

```bash
# WRONG — reversed arguments
terraform import my-bucket-name aws_s3_bucket.legacy

# CORRECT — address first, then ID
terraform import aws_s3_bucket.legacy my-bucket-name
```

**Why it's wrong:** The syntax is `terraform import <RESOURCE_ADDRESS> <RESOURCE_ID>`. The resource address is the Terraform identifier (type + name), and the resource ID is the provider-specific identifier (bucket name, instance ID, etc.).

**What to do instead:** Remember: "address, then ID" — or think of it as "where in Terraform, then what in the cloud."

**Example question where this costs points:**

> Which imports an existing S3 bucket into Terraform?
>
> - A) `terraform import my-bucket aws_s3_bucket.bucket` ← **Wrong (reversed)**
> - B) `terraform import aws_s3_bucket.bucket my-bucket` ← **Correct**

---

## Mistake 11: Confusing Variable Default Overrides

**What candidates do wrong:** They think that providing a value in `terraform.tfvars` for a map variable merges with the default instead of replacing it.

**Why it's wrong:** When you override a variable value, the ENTIRE default is replaced, not merged:

```hcl
variable "tags" {
  type = map(string)
  default = {
    Environment = "dev"
    Team        = "platform"
    ManagedBy   = "terraform"
  }
}
```

```hcl
# terraform.tfvars
tags = {
  Environment = "prod"
}
```

```hcl
# Result: tags = { Environment = "prod" }
# NOT: { Environment = "prod", Team = "platform", ManagedBy = "terraform" }
# The "Team" and "ManagedBy" keys are GONE
```

**What to do instead:** If you need merge behavior, use the `merge()` function in your resource:

```hcl
locals {
  default_tags = {
    Team      = "platform"
    ManagedBy = "terraform"
  }
}

resource "aws_instance" "web" {
  tags = merge(local.default_tags, var.tags)
}
```

**Example question where this costs points:**

> A variable has a default `{A = 1, B = 2}`. The user provides `{A = 3, C = 4}` in tfvars. What is the variable value?
>
> - A) `{A = 3, B = 2, C = 4}` ← **Wrong (merge does not happen automatically)**
> - B) `{A = 3, C = 4}` ← **Correct (entire default is replaced)**

---

## Mistake 12: Thinking `terraform apply <planfile>` Prompts for Confirmation

**What candidates do wrong:** They believe that `terraform apply` always prompts for yes/no confirmation.

**Why it's wrong:** `terraform apply` prompts for confirmation ONLY when run without a saved plan file. When you pass a saved plan file, it applies the exact plan without any prompt:

```bash
# Prompts for confirmation
terraform apply

# Does NOT prompt — applies the saved plan directly
terraform apply tfplan

# Does NOT prompt — skips confirmation
terraform apply -auto-approve
```

This is by design: the plan file represents a reviewed and approved set of changes. The review happened when the plan was generated and examined.

**What to do instead:** Know the three apply scenarios:
1. `terraform apply` → prompts
2. `terraform apply <planfile>` → no prompt
3. `terraform apply -auto-approve` → no prompt

**Example question where this costs points:**

> After running `terraform plan -out=tfplan`, you run `terraform apply tfplan`. What happens?
>
> - A) Terraform prompts for confirmation ← **Wrong**
> - B) Terraform applies the saved plan without prompting ← **Correct**

---

## Mistake 13: Confusing Module Variable Scope

**What candidates do wrong:** They assume that root module variables are automatically visible inside child modules, or that child module local values/variables leak to the parent.

**Why it's wrong:** Terraform modules have strict encapsulation:

```
Root Module
├── variable "region"        ← Only visible in root
├── module "network" {
│     source = "./modules/network"
│     region = var.region    ← Must explicitly pass
│   }
└── output "vpc_id" = module.network.vpc_id

Child Module (./modules/network/)
├── variable "region"        ← Receives from caller
├── resource "aws_vpc" ...   ← Uses var.region
└── output "vpc_id"          ← Must explicitly expose
```

Variables in → module processes → outputs out. Nothing is automatic.

**What to do instead:**
- To pass data INTO a module: define a `variable` in the child module, pass a value in the `module` block
- To get data OUT of a module: define an `output` in the child module, reference `module.<name>.<output>` in the parent

**Example question where this costs points:**

> True or False: Variables defined in a child module are automatically accessible in the root module.
>
> - A) True ← **Wrong**
> - B) False ← **Correct (you must use outputs)**

---

## Mistake 14: Not Knowing `moved` Block vs `terraform state mv`

**What candidates do wrong:** They default to `terraform state mv` for refactoring, not realizing that the `moved` block is the modern, recommended approach.

**Why it's wrong:** While `terraform state mv` works, it has significant downsides:
- It's an imperative, manual operation — must be run by every team member
- Not tracked in version control
- Easy to forget or execute incorrectly in team environments
- Must be coordinated across all workspaces

The `moved` block is declarative, version-controlled, and automatically processed:

```hcl
# Declarative — applied automatically on next plan/apply
moved {
  from = aws_instance.web
  to   = aws_instance.application
}

# Also works for modules
moved {
  from = module.old_name
  to   = module.new_name
}
```

**What to do instead:** For Terraform 1.1+ (and definitely for the 004 exam covering Terraform 1.12), prefer `moved` blocks over `terraform state mv`. Know both, but recommend `moved` when asked for "best practice" or "recommended approach."

**Example question where this costs points:**

> What is the recommended way to rename a resource in Terraform 1.12 without recreation?
>
> - A) `terraform state mv` ← **Not wrong, but not the recommended approach**
> - B) `moved` block ← **Correct — declarative, version-controlled**

---

## Mistake 15: Confusing HCP Terraform Workspace Types

**What candidates do wrong:** They mix up the three workspace workflow types or confuse HCP Terraform workspaces with Terraform CLI workspaces.

**Why it's wrong:**

**HCP Terraform workspace workflow types:**

| Type | Trigger | Use Case |
|------|---------|----------|
| CLI-driven | `terraform plan/apply` from CLI | Developers who prefer CLI, migrating from local |
| VCS-driven | Git push/PR to linked repo | GitOps workflow, automatic runs on merge |
| API-driven | HTTP API call | CI/CD pipelines (Jenkins, GitHub Actions, etc.) |

**HCP Terraform workspaces vs CLI workspaces:**

| Feature | HCP Terraform Workspace | CLI Workspace (`terraform workspace`) |
|---------|------------------------|---------------------------------------|
| State storage | Each has its own remote state | Each has its own state file locally |
| Variables | Configured in UI/API per workspace | No variable management |
| Governance | Sentinel/OPA policies | None |
| Collaboration | Team access, run history | Single user |
| Scope | Full infrastructure management unit | State file namespace |

**What to do instead:** On the exam, "workspace" almost always means HCP Terraform workspace in Domain 8 questions. CLI workspaces are a separate, simpler concept. Know the three workflow types cold: CLI-driven, VCS-driven, API-driven.

**Example question where this costs points:**

> What are the three workflow types for HCP Terraform workspaces?
>
> - A) Local, Remote, Hybrid ← **Wrong**
> - B) CLI-driven, VCS-driven, API-driven ← **Correct**

---

## Knowledge Gaps: Topics Candidates Consistently Underestimate

### 1. The `removed` Block
Most study materials focus on `moved` but undercover `removed`. Know both:

```hcl
# Remove from state, keep infrastructure
removed {
  from = aws_instance.legacy
  lifecycle {
    destroy = false
  }
}

# Remove from state AND destroy infrastructure
removed {
  from = aws_instance.legacy
  lifecycle {
    destroy = true  # This is the default
  }
}
```

### 2. The `postcondition` with `self`
Postconditions can reference the resource's own computed attributes using `self`:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    postcondition {
      condition     = self.instance_state == "running"
      error_message = "Instance did not reach running state."
    }
  }
}
```

### 3. `terraform plan -refresh-only`
Refreshes state to match reality without planning any changes. Used to adopt manual changes into state.

### 4. `create_before_destroy` Implications
When `create_before_destroy = true`, dependent resources may also need this setting. Terraform propagates this lifecycle rule to dependencies.

### 5. Variable Validation with `can()` and `regex()`
The `can()` function wraps an expression and returns `true` if it succeeds, `false` if it errors. Combined with `regex()`, it's the standard pattern for variable validation:

```hcl
validation {
  condition     = can(regex("^(us|eu)-", var.region))
  error_message = "Region must start with 'us-' or 'eu-'."
}
```

---

## Trap Questions: Patterns Designed to Catch Shallow Knowledge

### Trap 1: "Which command does NOT require init?"
They list `plan`, `apply`, `fmt`, and `validate`. The answer is `fmt` — but many candidates also pick `validate`, which does require init (it needs provider schemas).

### Trap 2: "What does `terraform destroy` delete?"
Distractors include "deletes the state file" or "deletes configuration files." It only destroys infrastructure and updates state to reflect the empty set. State file and config files remain.

### Trap 3: "Partial apply failure — what happens to state?"
Candidates assume rollback. There is no rollback. State reflects whatever succeeded before the failure.

### Trap 4: "Can you use `count` and `for_each` together?"
No. They are mutually exclusive on the same resource block. This seems obvious, but the question is usually embedded in a code snippet where it is easy to miss.

### Trap 5: "`sensitive = true` and the state file"
The exam specifically tests whether you know that sensitive values are still in plaintext in state. Multiple questions probe this from different angles.

### Trap 6: "Module version constraints"
The `version` argument in a `module` block only works with registry modules (public or private). For Git sources, you use `?ref=v1.0.0`. For local modules, there is no version constraint — you always get the current code.

### Trap 7: "What does `terraform init -upgrade` do?"
It updates providers and modules to the latest version allowed by constraints AND updates the lock file. Without `-upgrade`, init respects the existing lock file even if newer versions are available.

### Trap 8: "Applying a saved plan"
The question gives you `terraform plan -out=tfplan` then `terraform apply tfplan`. The trap is offering "Terraform prompts for confirmation" as an answer. It does not — saved plan applies are automatic.
