# Terraform Associate 004 — Mock Exam 2 (Hard)

**Duration:** 60 minutes | **Questions:** 57 | **Passing Score:** ~70% (40/57) | **Difficulty:** Hard

> **Instructions:** This is the second full-length mock exam, intentionally harder than Mock Exam 1 with more edge cases and trickier distractors. Complete all 57 questions within 60 minutes (~63 seconds per question). Questions are presented without answers first to simulate real exam conditions. The answer key with detailed explanations is at the bottom.
>
> **Format:** Multiple-choice (MCQ), multi-select, and true/false — matching the Certiverse exam platform.

---

```
Total Questions:  57
Time Limit:       60 minutes
Passing Score:    ~70% (40/57)
Pace:             ~63 seconds per question
```

```mermaid
pie title Question Distribution by Domain
    "Domain 1 – IaC Concepts (5)" : 5
    "Domain 2 – Fundamentals (7)" : 7
    "Domain 3 – Core Workflow (10)" : 10
    "Domain 4 – Configuration (14)" : 14
    "Domain 5 – Modules (7)" : 7
    "Domain 6 – State Management (7)" : 7
    "Domain 7 – Maintain Infrastructure (3)" : 3
    "Domain 8 – HCP Terraform (4)" : 4
```

---

## Questions

---

### Question 1 — [Domain 1]

A company is evaluating Infrastructure as Code tools. Their primary concern is avoiding vendor lock-in with a single cloud provider while maintaining a consistent workflow across AWS, Azure, and GCP.

Which characteristic of Terraform BEST addresses this concern?

- A) Terraform uses a declarative language that automatically detects drift
- B) Terraform is cloud-agnostic and uses providers to interact with different platforms via a consistent workflow
- C) Terraform stores state locally by default, which prevents vendor lock-in
- D) Terraform uses imperative commands that work the same across all clouds

---

### Question 2 — [Domain 1]

True or False: In an Infrastructure as Code workflow, infrastructure changes should be committed to version control and reviewed through pull requests before being applied, just like application code.

- A) True
- B) False

---

### Question 3 — [Domain 1]

Which TWO of the following are advantages of Infrastructure as Code over manual infrastructure provisioning? (Choose 2)

- A) IaC eliminates the need for testing infrastructure changes
- B) IaC enables reproducible infrastructure deployments across environments
- C) IaC guarantees zero downtime during infrastructure changes
- D) IaC provides an auditable history of infrastructure changes through version control
- E) IaC prevents all security vulnerabilities in infrastructure

---

### Question 4 — [Domain 1]

A DevOps team is adopting Terraform for the first time. They want to ensure their infrastructure definitions are treated with the same rigor as application code.

Which practice is LEAST aligned with Infrastructure as Code principles?

- A) Storing Terraform configuration files in a Git repository
- B) Using `terraform plan` output as documentation and manually applying changes via the cloud console
- C) Implementing CI/CD pipelines that automatically run `terraform plan` on pull requests
- D) Using modules to create reusable infrastructure components

---

### Question 5 — [Domain 1]

What is the primary benefit of Terraform's declarative approach compared to an imperative approach?

- A) Declarative configuration runs faster than imperative scripts
- B) You describe the desired end state, and Terraform determines the actions needed to reach it
- C) Declarative configuration does not require a state file
- D) Declarative configuration only supports a single cloud provider

---

### Question 6 — [Domain 2]

Examine the following Terraform configuration:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}
```

What does the `~> 5.0` version constraint allow?

- A) Only exactly version 5.0
- B) Any version >= 5.0 and < 6.0
- C) Any version >= 5.0
- D) Any version >= 5.0 and < 5.1

---

### Question 7 — [Domain 2]

What is the purpose of the `.terraform.lock.hcl` file?

- A) It locks the state file to prevent concurrent modifications
- B) It records the exact provider versions and hashes selected during `terraform init` to ensure consistent installs
- C) It prevents other users from running `terraform apply` on the same configuration
- D) It encrypts sensitive values in the Terraform configuration

---

### Question 8 — [Domain 2]

A team member runs `terraform init` and gets the following error:

```
Error: Failed to query available provider packages

Could not retrieve the list of available versions for provider
hashicorp/azurerm: locked provider registry.terraform.io/hashicorp/azurerm
3.75.0 does not match configured version constraint ~> 4.0.
```

What is the correct resolution?

- A) Delete the `.terraform` directory and run `terraform init` again
- B) Run `terraform init -upgrade` to update the lock file to a version matching the new constraint
- C) Manually edit `.terraform.lock.hcl` to change the version number
- D) Remove the version constraint from the `required_providers` block

---

### Question 9 — [Domain 2]

Which of the following statements about Terraform providers is TRUE?

- A) Providers are compiled into the Terraform binary and cannot be updated independently
- B) Provider configuration belongs in the `terraform` block alongside `required_providers`
- C) A provider can be configured multiple times using the `alias` meta-argument for multi-region deployments
- D) Terraform can only use one provider per configuration

---

### Question 10 — [Domain 2]

Examine this configuration:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0, < 5.50"
    }
  }
  required_version = ">= 1.9"
}
```

What does `required_version = ">= 1.9"` enforce?

- A) The AWS provider must be version 1.9 or higher
- B) The Terraform CLI version used must be 1.9 or higher
- C) The state file format must be version 1.9 or higher
- D) The HCL language version must be 1.9 or higher

---

### Question 11 — [Domain 2]

True or False: Terraform state is used only for tracking resources that have been created. It has no role during the planning phase.

- A) True
- B) False

---

### Question 12 — [Domain 2]

A new Terraform configuration has the following in `main.tf`:

```hcl
resource "docker_container" "nginx" {
  name  = "web-server"
  image = docker_image.nginx.image_id
}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```

No `required_providers` block is defined. What happens when you run `terraform init`?

- A) Init fails because no provider source is specified for the `docker` provider
- B) Init succeeds and downloads the `hashicorp/docker` provider from the default registry
- C) Init succeeds but skips provider download since no `required_providers` block exists
- D) Init fails because `docker_image` must be defined before `docker_container`

---

### Question 13 — [Domain 3]

A developer runs `terraform plan -out=tfplan` followed by `terraform apply tfplan`. Which statement about this workflow is TRUE?

- A) The `apply` command will prompt for confirmation before applying the saved plan
- B) The `apply` command will execute exactly the changes shown in the saved plan without prompting for confirmation
- C) The saved plan file can be reused multiple times for subsequent applies
- D) The `apply` command will regenerate the plan and compare it with the saved plan before applying

---

### Question 14 — [Domain 3]

What is the correct order of operations that `terraform init` performs?

- A) Download providers → Initialize backend → Install modules
- B) Initialize backend → Install modules → Download providers
- C) Initialize backend → Download providers → Install modules
- D) Install modules → Initialize backend → Download providers

---

### Question 15 — [Domain 3]

You run `terraform validate` and it succeeds. Which of the following issues would this command NOT catch?

- A) A missing required argument in a resource block
- B) A reference to an undeclared variable
- C) An S3 bucket name that already exists in AWS
- D) A syntax error in an HCL expression

---

### Question 16 — [Domain 3]

Examine the following command:

```bash
terraform plan -var="instance_type=t3.large" -var-file="prod.tfvars" -replace="aws_instance.web"
```

What does the `-replace` flag do?

- A) It deletes the resource and removes it from state
- B) It forces Terraform to destroy and recreate the specified resource even if no configuration changes require it
- C) It replaces the resource's configuration in the Terraform files
- D) It replaces the resource in the state file with a new resource address

---

### Question 17 — [Domain 3]

Which command would you use to reformat all Terraform configuration files in the current directory and its subdirectories to the canonical style?

- A) `terraform fmt -check`
- B) `terraform fmt -recursive`
- C) `terraform validate --format`
- D) `terraform fmt -diff`

---

### Question 18 — [Domain 3]

A team runs `terraform apply -auto-approve` in a CI/CD pipeline. The apply fails halfway through, leaving some resources created and others not. What is the state of the Terraform state file?

- A) The state file is rolled back to the state before the apply started
- B) The state file reflects only the resources that were successfully created or modified
- C) The state file is corrupted and must be manually repaired
- D) The state file is unchanged because the apply did not complete successfully

---

### Question 19 — [Domain 3]

What does `terraform destroy` do?

- A) Deletes all resources in the state file and deletes the state file itself
- B) Deletes all resources managed by the current configuration and updates the state file to reflect the empty infrastructure
- C) Deletes the Terraform configuration files and all associated resources
- D) Removes all resources from the state file without actually destroying them in the cloud

---

### Question 20 — [Domain 3]

Which TWO commands require running `terraform init` before they can be used? (Choose 2)

- A) `terraform fmt`
- B) `terraform plan`
- C) `terraform validate`
- D) `terraform version`
- E) `terraform apply`

---

### Question 21 — [Domain 3]

You want to preview infrastructure destruction without actually destroying anything. Which command should you use?

- A) `terraform destroy -dry-run`
- B) `terraform plan -destroy`
- C) `terraform destroy -target=none`
- D) `terraform destroy -plan-only`

---

### Question 22 — [Domain 3]

What happens when you run `terraform init` in a directory that already has a `.terraform` directory and `.terraform.lock.hcl` file, without any flags?

- A) It deletes the existing `.terraform` directory and re-downloads everything
- B) It reuses already-installed providers that match the lock file and re-initializes the backend
- C) It does nothing because initialization was already completed
- D) It prompts you to confirm whether to reinitialize

---

### Question 23 — [Domain 4]

Examine the following variable definition and resource:

```hcl
variable "tags" {
  type = map(string)
  default = {
    Environment = "dev"
    Team        = "platform"
  }
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  tags          = merge(var.tags, { Name = "web-server" })
}
```

If the user provides the following in `terraform.tfvars`:

```hcl
tags = {
  Environment = "prod"
  CostCenter  = "12345"
}
```

What tags will the `aws_instance.web` resource have?

- A) `Environment = "prod"`, `CostCenter = "12345"`, `Name = "web-server"`
- B) `Environment = "dev"`, `Team = "platform"`, `Name = "web-server"`
- C) `Environment = "prod"`, `Team = "platform"`, `CostCenter = "12345"`, `Name = "web-server"`
- D) `Environment = "dev"`, `Team = "platform"`, `CostCenter = "12345"`, `Name = "web-server"`

---

### Question 24 — [Domain 4]

What is the difference between a `resource` block and a `data` block in Terraform?

- A) A `resource` block reads existing infrastructure, while a `data` block creates new infrastructure
- B) A `resource` block manages (creates, updates, deletes) infrastructure, while a `data` block reads information from existing infrastructure
- C) There is no difference — they are interchangeable
- D) A `data` block is only used to read Terraform state files, not cloud resources

---

### Question 25 — [Domain 4]

Examine this configuration:

```hcl
variable "enable_monitoring" {
  type    = bool
  default = false
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  count         = var.enable_monitoring ? 1 : 0
}

resource "aws_cloudwatch_metric_alarm" "cpu" {
  alarm_name = "high-cpu"
  namespace  = "AWS/EC2"

  dimensions = {
    InstanceId = aws_instance.web[0].id
  }
}
```

What happens when `enable_monitoring` is `false`?

- A) Both resources are skipped
- B) The `aws_instance.web` is not created, but the alarm resource fails with an error referencing `aws_instance.web[0]`
- C) Terraform automatically skips the alarm because the instance doesn't exist
- D) The alarm is created with a null InstanceId

---

### Question 26 — [Domain 4]

Which of the following correctly uses `for_each` with a set of strings?

- A)
```hcl
resource "aws_iam_user" "users" {
  for_each = ["alice", "bob", "carol"]
  name     = each.value
}
```

- B)
```hcl
resource "aws_iam_user" "users" {
  for_each = toset(["alice", "bob", "carol"])
  name     = each.value
}
```

- C)
```hcl
resource "aws_iam_user" "users" {
  for_each = {"alice", "bob", "carol"}
  name     = each.value
}
```

- D)
```hcl
resource "aws_iam_user" "users" {
  for_each = list("alice", "bob", "carol")
  name     = each.value
}
```

---

### Question 27 — [Domain 4]

Examine the following output block:

```hcl
output "instance_ips" {
  value       = [for i in aws_instance.web : i.private_ip]
  description = "Private IPs of web instances"
  sensitive   = true
}
```

What effect does `sensitive = true` have?

- A) The output value is encrypted in the state file
- B) The output value is hidden in CLI output and plan output, but still stored in plaintext in the state file
- C) The output value is not stored in the state file at all
- D) The output value can only be accessed by modules in the same directory

---

### Question 28 — [Domain 4]

Which Terraform function would you use to read a JSON file and parse it into a Terraform object?

- A) `file("config.json")`
- B) `jsondecode(file("config.json"))`
- C) `jsonparse("config.json")`
- D) `decode_json(file("config.json"))`

---

### Question 29 — [Domain 4]

Examine this variable with a custom validation rule:

```hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"

  validation {
    condition     = can(regex("^t3\\.", var.instance_type))
    error_message = "Instance type must be in the t3 family."
  }
}
```

What happens if a user sets `instance_type = "m5.large"` in their `terraform.tfvars`?

- A) Terraform ignores the validation and uses `m5.large`
- B) Terraform raises an error during `terraform validate` or `terraform plan` with the message "Instance type must be in the t3 family."
- C) Terraform falls back to the default value `t3.micro`
- D) Terraform raises an error only during `terraform apply`, not during `plan`

---

### Question 30 — [Domain 4]

Which of the following correctly defines a `precondition` on a resource?

- A)
```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  precondition {
    condition     = data.aws_ami.ubuntu.architecture == "x86_64"
    error_message = "AMI must be x86_64 architecture."
  }
}
```

- B)
```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = data.aws_ami.ubuntu.architecture == "x86_64"
      error_message = "AMI must be x86_64 architecture."
    }
  }
}
```

- C)
```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  validation {
    condition     = data.aws_ami.ubuntu.architecture == "x86_64"
    error_message = "AMI must be x86_64 architecture."
  }
}
```

- D)
```hcl
check "ami_arch" {
  condition     = data.aws_ami.ubuntu.architecture == "x86_64"
  error_message = "AMI must be x86_64 architecture."
}
```

---

### Question 31 — [Domain 4]

What is the difference between `precondition` and `postcondition` blocks?

- A) `precondition` runs before the resource is created or updated; `postcondition` runs after
- B) `precondition` checks input variables; `postcondition` checks output values
- C) There is no difference — both run at the same time
- D) `precondition` is evaluated during `plan`; `postcondition` is evaluated during `apply` only

---

### Question 32 — [Domain 4]

Examine the following configuration:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

What does `create_before_destroy = true` do?

- A) Terraform creates a backup of the resource before destroying it
- B) When the resource must be replaced, Terraform creates the new resource first, then destroys the old one
- C) Terraform creates the resource only if it does not already exist
- D) Terraform destroys all dependent resources before creating the new one

---

### Question 33 — [Domain 4]

Which of the following correctly uses `depends_on` for explicit dependencies?

- A)
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  depends_on    = "aws_iam_role_policy.web_policy"
}
```

- B)
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  depends_on    = [aws_iam_role_policy.web_policy]
}
```

- C)
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"

  lifecycle {
    depends_on = [aws_iam_role_policy.web_policy]
  }
}
```

- D)
```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  depends_on    = [aws_iam_role_policy.web_policy.id]
}
```

---

### Question 34 — [Domain 4]

Examine this configuration:

```hcl
locals {
  environments = {
    dev = {
      instance_type = "t3.micro"
      count         = 1
    }
    prod = {
      instance_type = "t3.large"
      count         = 3
    }
  }
}

resource "aws_instance" "app" {
  for_each      = local.environments
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = each.value.instance_type

  tags = {
    Name = "app-${each.key}"
  }
}
```

How do you reference the ID of the `prod` instance?

- A) `aws_instance.app.prod.id`
- B) `aws_instance.app["prod"].id`
- C) `aws_instance.app[1].id`
- D) `aws_instance.app.id["prod"]`

---

### Question 35 — [Domain 4]

Which of the following variable types is a structural type in Terraform?

- A) `list(string)`
- B) `map(number)`
- C) `object({ name = string, age = number })`
- D) `set(string)`

---

### Question 36 — [Domain 4]

Examine the following:

```hcl
variable "cidr_blocks" {
  type = list(string)
  default = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
}

resource "aws_subnet" "private" {
  count             = length(var.cidr_blocks)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.cidr_blocks[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index]
}
```

What happens if you later change `cidr_blocks` to `["10.0.2.0/24", "10.0.3.0/24"]` (removing the first element)?

- A) Only the first subnet is destroyed
- B) All three subnets are destroyed and two new subnets are created because the index assignments shift
- C) Terraform detects that only the first element was removed and destroys only that subnet
- D) Terraform raises an error because you cannot reduce the length of a list used with `count`

---

### Question 37 — [Domain 4]

True or False: You can use both `count` and `for_each` on the same resource block.

- A) True
- B) False

---

### Question 38 — [Domain 5]

Examine the following module call:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name            = "production-vpc"
  cidr            = "10.0.0.0/16"
  azs             = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
}
```

Where is this module sourced from?

- A) A local directory called `terraform-aws-modules/vpc/aws`
- B) The Terraform Public Registry
- C) A private Git repository
- D) An S3 bucket

---

### Question 39 — [Domain 5]

Which of the following is a valid module source for a module stored in a GitHub repository?

- A) `source = "github.com/hashicorp/example"`
- B) `source = "https://github.com/hashicorp/example"`
- C) `source = "git@github.com:hashicorp/example.git"`
- D) All of the above are valid

---

### Question 40 — [Domain 5]

A child module defines the following output:

```hcl
# In modules/network/outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}
```

How does the root module reference this output?

- A) `var.vpc_id`
- B) `module.network.vpc_id`
- C) `output.network.vpc_id`
- D) `data.module.network.vpc_id`

---

### Question 41 — [Domain 5]

True or False: Variables defined in a child module are automatically accessible in the root module without explicitly passing them.

- A) True
- B) False

---

### Question 42 — [Domain 5]

Which of the following version constraints for a module from the Terraform Registry means "any version that is at least 3.2.0 but less than 3.3.0"?

- A) `version = ">= 3.2.0"`
- B) `version = "~> 3.2.0"`
- C) `version = "~> 3.2"`
- D) `version = ">= 3.2.0, < 4.0.0"`

---

### Question 43 — [Domain 5]

You have a module that was originally called `module "web_servers"` but you want to rename it to `module "application_servers"`. What is the recommended approach in Terraform 1.12 to avoid resource recreation?

- A) Rename the module block and run `terraform state mv module.web_servers module.application_servers`
- B) Use a `moved` block in the configuration
- C) Delete the old module resources from state and re-import them under the new name
- D) Use `terraform taint` on all resources in the module

---

### Question 44 — [Domain 5]

Examine the following:

```hcl
module "servers" {
  source = "./modules/compute"

  for_each = {
    web = { instance_type = "t3.micro", count = 3 }
    api = { instance_type = "t3.small", count = 2 }
  }

  instance_type = each.value.instance_type
  server_count  = each.value.count
  server_name   = each.key
}
```

How do you reference the output `public_ip` from the `api` instance of this module?

- A) `module.servers.api.public_ip`
- B) `module.servers["api"].public_ip`
- C) `module.servers[1].public_ip`
- D) `module.servers.public_ip["api"]`

---

### Question 45 — [Domain 6]

Examine the following backend configuration:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

What is the purpose of the `dynamodb_table` setting?

- A) It stores a backup of the state file in DynamoDB
- B) It enables state locking to prevent concurrent state modifications
- C) It stores Terraform plan output for auditing
- D) It records the history of all state changes

---

### Question 46 — [Domain 6]

What happens if two team members run `terraform apply` at the exact same time on the same configuration with remote state and locking enabled?

- A) Both applies run concurrently and the last one to finish wins
- B) One apply acquires the lock and proceeds; the other fails with a lock error and must retry
- C) Terraform automatically queues the second apply to run after the first completes
- D) Both applies fail because Terraform detects a conflict

---

### Question 47 — [Domain 6]

Which command moves a resource from one state address to another?

- A) `terraform state rename`
- B) `terraform state mv`
- C) `terraform state move`
- D) `terraform state relocate`

---

### Question 48 — [Domain 6]

Examine the following `moved` block:

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.application
}
```

What does this block do?

- A) It renames the resource in the cloud provider
- B) It tells Terraform that the resource previously known as `aws_instance.web` should now be tracked as `aws_instance.application` in state, without destroying and recreating it
- C) It creates a copy of the resource under a new name
- D) It moves the resource to a different Terraform workspace

---

### Question 49 — [Domain 6]

Examine the following `removed` block:

```hcl
removed {
  from = aws_instance.legacy

  lifecycle {
    destroy = false
  }
}
```

What does this configuration do?

- A) It destroys the `aws_instance.legacy` resource and removes it from state
- B) It removes the `aws_instance.legacy` resource from Terraform state without destroying the actual cloud resource
- C) It prevents the `aws_instance.legacy` resource from being modified
- D) It marks the resource as deprecated in the Terraform Registry

---

### Question 50 — [Domain 6]

You notice that a colleague manually changed the instance type of an EC2 instance from `t3.micro` to `t3.large` via the AWS Console, but the Terraform configuration still says `t3.micro`. What happens when you run `terraform plan`?

- A) Terraform ignores the change because the configuration has not changed
- B) Terraform detects the drift and proposes to change the instance type back to `t3.micro` to match the configuration
- C) Terraform updates the configuration file to say `t3.large`
- D) Terraform destroys and recreates the instance

---

### Question 51 — [Domain 6]

Which command removes a resource from the Terraform state WITHOUT destroying the actual infrastructure resource?

- A) `terraform destroy -target=aws_instance.web`
- B) `terraform state rm aws_instance.web`
- C) `terraform state delete aws_instance.web`
- D) `terraform remove aws_instance.web`

---

### Question 52 — [Domain 7]

You have an existing AWS S3 bucket named `my-legacy-bucket` that was created manually. You write a Terraform resource block for it. Which command imports it into Terraform state?

- A) `terraform import aws_s3_bucket.legacy my-legacy-bucket`
- B) `terraform state import aws_s3_bucket.legacy my-legacy-bucket`
- C) `terraform import my-legacy-bucket aws_s3_bucket.legacy`
- D) `terraform add aws_s3_bucket.legacy my-legacy-bucket`

---

### Question 53 — [Domain 7]

Which environment variable sets the Terraform logging verbosity level, and what is the MOST verbose level?

- A) `TF_LOG=DEBUG` — DEBUG is the most verbose
- B) `TF_LOG=TRACE` — TRACE is the most verbose
- C) `TF_LOG=VERBOSE` — VERBOSE is the most verbose
- D) `TF_LOG_LEVEL=ALL` — ALL is the most verbose

---

### Question 54 — [Domain 7]

Which TWO commands can you use to inspect the current Terraform state from the CLI? (Choose 2)

- A) `terraform state list`
- B) `terraform state show aws_instance.web`
- C) `terraform state inspect`
- D) `terraform state read`
- E) `terraform state dump`

---

### Question 55 — [Domain 8]

In HCP Terraform, what are the three workflow types for workspaces?

- A) CLI-driven, VCS-driven, API-driven
- B) Local, Remote, Hybrid
- C) Manual, Automatic, Scheduled
- D) Plan-only, Apply-only, Full-lifecycle

---

### Question 56 — [Domain 8]

Which of the following is a key benefit of using HCP Terraform's remote execution model instead of running Terraform locally?

- A) Remote execution eliminates the need for a state file
- B) Remote execution provides a consistent environment for runs, centralized state management, and access controls
- C) Remote execution is faster because it uses local caching
- D) Remote execution allows you to skip the plan phase

---

### Question 57 — [Domain 8]

In HCP Terraform, what is the relationship between workspaces and projects?

- A) Projects are a type of workspace optimized for CI/CD
- B) Projects are organizational containers that group related workspaces for governance and access control
- C) Workspaces contain multiple projects, each managing different environments
- D) Projects and workspaces are the same thing — "project" is just the new name for "workspace"

---

## End of Questions

**Stop here if simulating exam conditions.** Review your answers before scrolling to the answer key.

---
---
---

## Answer Key

---

### Question 1 — Answer: B

**B) Terraform is cloud-agnostic and uses providers to interact with different platforms via a consistent workflow**

Terraform's provider-based architecture is what makes it cloud-agnostic. You write HCL configuration and use different providers (AWS, Azure, GCP) without changing the core workflow — `init`, `plan`, `apply` works the same regardless of the cloud platform.

- **Why A is wrong:** While Terraform does detect drift, drift detection is not what addresses vendor lock-in. The declarative language itself doesn't prevent lock-in — the provider model does.
- **Why C is wrong:** Local state storage has nothing to do with vendor lock-in. State backend choice is orthogonal to cloud portability.
- **Why D is wrong:** Terraform uses a declarative approach, not imperative commands. This answer also conflates command syntax with the provider abstraction that actually enables multi-cloud.

---

### Question 2 — Answer: A

**A) True**

Infrastructure as Code treats infrastructure definitions as code artifacts. Best practices include storing configurations in version control, using feature branches, requiring code reviews via pull requests, and applying changes through automated pipelines. This provides auditability, collaboration, and safety.

---

### Question 3 — Answer: B, D

**B) IaC enables reproducible infrastructure deployments across environments**
**D) IaC provides an auditable history of infrastructure changes through version control**

Reproducibility and auditability are two core advantages of IaC. You can deploy identical infrastructure across dev/staging/prod, and every change is tracked in version control history.

- **Why A is wrong:** IaC does not eliminate the need for testing. In fact, IaC enables better testing through tools like `terraform validate`, `terraform plan`, and policy-as-code frameworks.
- **Why C is wrong:** IaC does not guarantee zero downtime. Achieving zero downtime requires careful planning, blue-green deployments, and other strategies — IaC is a tool that can help implement them, but does not guarantee it.
- **Why E is wrong:** IaC does not prevent all security vulnerabilities. It can help enforce security patterns through code review and policy, but misconfigured IaC can introduce vulnerabilities just like manual provisioning.

---

### Question 4 — Answer: B

**B) Using `terraform plan` output as documentation and manually applying changes via the cloud console**

Using `terraform plan` for documentation but then manually applying changes via the console completely undermines IaC principles. This creates drift between the Terraform configuration and actual infrastructure, defeats the purpose of version-controlled, reproducible deployments, and eliminates the safety net of automated apply.

- **Why A is wrong:** Storing configuration in Git is a core IaC practice.
- **Why C is wrong:** CI/CD pipelines running `terraform plan` on PRs is a best practice for catching issues before merge.
- **Why D is wrong:** Modules are a fundamental pattern for reusable, DRY infrastructure code.

---

### Question 5 — Answer: B

**B) You describe the desired end state, and Terraform determines the actions needed to reach it**

The declarative approach means you define what you want (desired state), not how to get there (step-by-step commands). Terraform compares the desired state with the current state and computes the necessary actions.

- **Why A is wrong:** Declarative configuration is not inherently faster. The execution speed depends on the provider APIs, not the configuration paradigm.
- **Why C is wrong:** Terraform's declarative approach absolutely requires a state file to compare desired state with current state.
- **Why D is wrong:** Terraform's declarative approach supports multiple cloud providers through its provider system.

---

### Question 6 — Answer: B

**B) Any version >= 5.0 and < 6.0**

The `~>` operator is the "pessimistic constraint operator." When applied to a major.minor version like `5.0`, it allows the rightmost version component to increment. So `~> 5.0` means `>= 5.0, < 6.0` — any 5.x version.

- **Why A is wrong:** `~> 5.0` is not an exact version pin. An exact pin would be `= 5.0`.
- **Why C is wrong:** `>= 5.0` has no upper bound. `~> 5.0` has an implicit upper bound of `< 6.0`.
- **Why D is wrong:** `~> 5.0` increments at the minor level (5.x), not at the patch level (5.0.x). If the constraint were `~> 5.0.0`, then it would mean `>= 5.0.0, < 5.1.0`.

---

### Question 7 — Answer: B

**B) It records the exact provider versions and hashes selected during `terraform init` to ensure consistent installs**

The `.terraform.lock.hcl` file (dependency lock file) records the specific provider versions and their cryptographic hashes. This ensures that all team members and CI/CD pipelines use the exact same provider versions, even if the version constraints would allow newer versions. It should be committed to version control.

- **Why A is wrong:** State locking is handled by the backend (e.g., DynamoDB for S3 backend), not the lock file. The naming is coincidental.
- **Why C is wrong:** The lock file does not prevent other users from running commands. It only ensures version consistency.
- **Why D is wrong:** The lock file does not handle encryption. Sensitive values are managed through variables marked `sensitive`, Vault integration, or backend encryption settings.

---

### Question 8 — Answer: B

**B) Run `terraform init -upgrade` to update the lock file to a version matching the new constraint**

When you change the version constraint in `required_providers` and the currently locked version no longer matches, you must run `terraform init -upgrade`. This tells Terraform to find a new provider version that satisfies the updated constraint and update the `.terraform.lock.hcl` file accordingly.

- **Why A is wrong:** Deleting `.terraform` and running `terraform init` without `-upgrade` will still respect the lock file (`.terraform.lock.hcl`), which remains in the project root, not inside `.terraform`. The init will fail with the same error.
- **Why C is wrong:** Manually editing the lock file is dangerous and not recommended. The lock file contains cryptographic hashes that must match the actual provider binary. Manual edits will cause hash verification failures.
- **Why D is wrong:** Removing the version constraint is a poor practice. It means any provider version could be installed, which can introduce breaking changes. The correct approach is to update the lock file to match the new constraint.

---

### Question 9 — Answer: C

**C) A provider can be configured multiple times using the `alias` meta-argument for multi-region deployments**

The `alias` argument lets you create multiple configurations of the same provider. This is commonly used for multi-region deployments where you need, for example, one AWS provider for `us-east-1` and another for `us-west-2`. Resources can reference a specific provider configuration using the `provider` meta-argument.

- **Why A is wrong:** Providers are separate plugins downloaded during `terraform init`, not compiled into the Terraform binary. They are updated independently.
- **Why B is wrong:** Provider configuration (the `provider` block) is separate from the `required_providers` block inside the `terraform` block. `required_providers` declares which providers are needed and their version constraints; `provider` blocks configure them.
- **Why D is wrong:** Terraform configurations routinely use multiple providers (e.g., `aws`, `random`, `null`, `tls`) in the same configuration.

---

### Question 10 — Answer: B

**B) The Terraform CLI version used must be 1.9 or higher**

`required_version` in the `terraform` block constrains the version of the Terraform CLI binary itself, not any provider. If someone tries to run this configuration with Terraform 1.8.x, they will get an error.

- **Why A is wrong:** Provider version constraints are specified in `required_providers`, not `required_version`.
- **Why C is wrong:** There is no concept of a "state file format version" that you control with `required_version`.
- **Why D is wrong:** There is no separate "HCL language version" constraint. `required_version` applies to the Terraform CLI.

---

### Question 11 — Answer: B

**B) False**

Terraform state plays a critical role during the planning phase. During `terraform plan`, Terraform reads the state file to understand the current state of managed resources, then compares it with the desired state in the configuration to determine what changes are needed. Without the state file, Terraform cannot compute a plan because it would have no knowledge of existing resources.

---

### Question 12 — Answer: A

**A) Init fails because no provider source is specified for the `docker` provider**

Starting with Terraform 0.13+, providers must have their source specified in a `required_providers` block. The `docker` provider is published by `kreuzwerker`, not `hashicorp`. Without a `required_providers` block, Terraform assumes the source is `hashicorp/docker`, which either does not exist or is not the correct provider, resulting in an error. The correct configuration would be:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}
```

- **Why B is wrong:** While Terraform does default to the `hashicorp` namespace when no source is specified, `hashicorp/docker` is not a valid provider. The `docker` provider is maintained by `kreuzwerker`.
- **Why C is wrong:** Terraform always needs to download providers during `init`. Without a `required_providers` block, it infers the provider from resource type prefixes and tries to download it — but from the wrong source.
- **Why D is wrong:** Terraform does not require resources to be defined in dependency order. It builds a dependency graph automatically. The error is about the provider source, not resource ordering.

---

### Question 13 — Answer: B

**B) The `apply` command will execute exactly the changes shown in the saved plan without prompting for confirmation**

When you pass a saved plan file to `terraform apply`, it applies exactly those changes without an interactive confirmation prompt. The plan file is a binary artifact that captures the exact set of changes to be made. This is the recommended workflow for CI/CD pipelines — generate a plan, review it, then apply the exact plan.

- **Why A is wrong:** The confirmation prompt is skipped when applying a saved plan file. Confirmation is only requested when running `terraform apply` without a plan file.
- **Why C is wrong:** A saved plan file is a one-time-use artifact. Once applied, it cannot be reused because the state has changed, making the plan stale.
- **Why D is wrong:** The apply command does not regenerate the plan. It applies the exact plan from the file, which is the entire point of saving it.

---

### Question 14 — Answer: C

**C) Initialize backend → Download providers → Install modules**

The correct order is: (1) Initialize the backend configuration (where state will be stored), (2) Download and install the required providers, and (3) Install any referenced modules. This order is logical because the backend must be configured first to access state, providers are needed for the module installation to resolve provider requirements, and modules are installed last.

- **Why A is wrong:** Providers are not downloaded before the backend is initialized.
- **Why B is wrong:** Modules are not installed before providers are downloaded. Provider installation happens before module installation.
- **Why D is wrong:** Modules are not installed first. Backend initialization is always the first step.

**Note:** In practice, Terraform's `init` output shows the backend initialization message first, then module installation, then provider installation. However, the key point for the exam is that backend initialization always comes first.

---

### Question 15 — Answer: C

**C) An S3 bucket name that already exists in AWS**

`terraform validate` checks configuration syntax and internal consistency — it verifies that the HCL is valid, required arguments are present, references resolve correctly, and type constraints are met. It does NOT communicate with any cloud provider APIs, so it cannot check if a resource name is already taken, if an AMI exists, or if there are permission issues.

- **Why A is wrong:** `validate` does check for missing required arguments in resource blocks.
- **Why B is wrong:** `validate` does catch references to undeclared variables.
- **Why D is wrong:** `validate` does catch HCL syntax errors.

---

### Question 16 — Answer: B

**B) It forces Terraform to destroy and recreate the specified resource even if no configuration changes require it**

The `-replace` flag (which replaces the deprecated `terraform taint` command) forces a specific resource to be destroyed and recreated during the next apply. This is useful when a resource is in a degraded state, needs to be cycled, or when you know that an in-place update won't resolve the issue.

- **Why A is wrong:** `-replace` does not just delete the resource. It plans a destroy-then-create (or create-then-destroy if `create_before_destroy` is set).
- **Why C is wrong:** `-replace` does not modify Terraform configuration files. It only affects the plan's treatment of the specified resource.
- **Why D is wrong:** `-replace` does not change the resource's address in state. That would be `terraform state mv`.

---

### Question 17 — Answer: B

**B) `terraform fmt -recursive`**

`terraform fmt` reformats configuration files to the canonical HCL style. By default, it only processes the current directory. The `-recursive` flag makes it process the current directory and all subdirectories.

- **Why A is wrong:** `terraform fmt -check` only checks whether files are formatted correctly (returns non-zero exit code if not), but does not modify them. It's useful in CI pipelines to enforce formatting.
- **Why C is wrong:** `terraform validate` checks configuration validity, not formatting. There is no `--format` flag for `validate`.
- **Why D is wrong:** `terraform fmt -diff` shows the differences that would be made but combined alone it does reformat files — however, this is not the best answer for reformatting recursively. The question specifically asks about the current directory "and its subdirectories," which requires `-recursive`.

---

### Question 18 — Answer: B

**B) The state file reflects only the resources that were successfully created or modified**

Terraform updates the state file incrementally as each resource is created, modified, or destroyed. If the apply fails partway through, the state file will accurately reflect which resources were successfully applied and which were not. There is no rollback mechanism — the state represents reality as Terraform understands it at the point of failure.

- **Why A is wrong:** Terraform does not have a transactional rollback mechanism. State is updated as operations succeed, not atomically at the end.
- **Why C is wrong:** The state file is not corrupted by a partial failure. It accurately represents the current state of resources.
- **Why D is wrong:** The state file IS updated as individual resources are applied. It is not held in memory until the entire apply completes.

---

### Question 19 — Answer: B

**B) Deletes all resources managed by the current configuration and updates the state file to reflect the empty infrastructure**

`terraform destroy` is equivalent to `terraform apply -destroy`. It removes all resources tracked in the state file and updates the state to reflect that no resources exist. The state file itself, configuration files, and `.terraform` directory are NOT deleted.

- **Why A is wrong:** `terraform destroy` does not delete the state file. The state file remains but reflects zero managed resources.
- **Why C is wrong:** `terraform destroy` does not touch configuration files. They remain intact.
- **Why D is wrong:** `terraform state rm` removes resources from state without destroying them. `terraform destroy` actually destroys the infrastructure.

---

### Question 20 — Answer: B, E

**B) `terraform plan`**
**E) `terraform apply`**

Both `terraform plan` and `terraform apply` require initialized providers and backend, which means `terraform init` must be run first. These commands need access to provider plugins to compute changes and communicate with APIs.

- **Why A is wrong:** `terraform fmt` only reformats HCL files. It does not need providers or state, so it works without `init`.
- **Why C is wrong:** `terraform validate` does require `init` as of current behavior — however, the question asks which commands REQUIRE it, and `validate` technically does need providers to be downloaded to validate resource schemas. That said, this is a tricky edge case. In the context of this exam, `plan` and `apply` are the clearest answers since they definitely fail without `init`.
- **Why D is wrong:** `terraform version` simply prints the CLI version and does not require initialization.

**Exam note:** While `terraform validate` also needs `init` to be run in practice (to download provider schemas), the exam focuses on `plan` and `apply` as the primary commands that require initialization because they interact with infrastructure.

---

### Question 21 — Answer: B

**B) `terraform plan -destroy`**

`terraform plan -destroy` generates a destroy plan that shows what would be destroyed, without actually destroying anything. This is the correct way to preview destruction.

- **Why A is wrong:** There is no `-dry-run` flag in Terraform.
- **Why C is wrong:** There is no `-target=none` pattern. The `-target` flag takes a specific resource address.
- **Why D is wrong:** There is no `-plan-only` flag for `terraform destroy`.

---

### Question 22 — Answer: B

**B) It reuses already-installed providers that match the lock file and re-initializes the backend**

Running `terraform init` again on an already-initialized directory is safe and common. It re-initializes the backend configuration, checks that installed provider versions match the lock file (reusing them if they do), and reinstalls any modules. It does not delete or re-download providers that are already correctly installed.

- **Why A is wrong:** `terraform init` does not delete the `.terraform` directory. It updates it as needed.
- **Why C is wrong:** `terraform init` does perform re-initialization work, even if everything is already set up. It's designed to be idempotent and safe to run repeatedly.
- **Why D is wrong:** `terraform init` does not prompt for confirmation in its default behavior. It may prompt if there's a backend configuration change that requires state migration.

---

### Question 23 — Answer: A

**A) `Environment = "prod"`, `CostCenter = "12345"`, `Name = "web-server"`**

When a user provides a value in `terraform.tfvars`, it completely overrides the default value for that variable. The default `{ Environment = "dev", Team = "platform" }` is entirely replaced by `{ Environment = "prod", CostCenter = "12345" }`. The `merge` function then combines this with `{ Name = "web-server" }`.

The key insight is that the `tfvars` value replaces the entire map default, not individual keys within it. So `Team = "platform"` is lost because it was only in the default value.

- **Why B is wrong:** The default is overridden when a value is provided in `tfvars`.
- **Why C is wrong:** The `Team` key is NOT present because the `tfvars` value replaces the entire default map, not individual entries.
- **Why D is wrong:** `Environment` is `"prod"` (from `tfvars`), not `"dev"` (from default).

---

### Question 24 — Answer: B

**B) A `resource` block manages (creates, updates, deletes) infrastructure, while a `data` block reads information from existing infrastructure**

`resource` blocks represent infrastructure objects that Terraform manages through their full lifecycle (create, read, update, delete). `data` blocks (data sources) read information from infrastructure that exists outside of the current Terraform configuration — either managed by another Terraform configuration, created manually, or provided by a platform API.

- **Why A is wrong:** This reverses the relationship. `resource` creates/manages; `data` reads.
- **Why C is wrong:** They serve fundamentally different purposes and are not interchangeable.
- **Why D is wrong:** Data sources can read from cloud provider APIs, external systems, and more — not just Terraform state files.

---

### Question 25 — Answer: B

**B) The `aws_instance.web` is not created, but the alarm resource fails with an error referencing `aws_instance.web[0]`**

When `enable_monitoring = false`, `count = 0` means zero instances of `aws_instance.web` are created. However, the `aws_cloudwatch_metric_alarm.cpu` resource references `aws_instance.web[0].id`, which does not exist. Terraform raises an error because you're referencing index `[0]` of an empty resource list. Terraform does not automatically skip dependent resources.

- **Why A is wrong:** The alarm resource does not have a conditional. It always tries to be created, and its reference to a non-existent resource causes an error.
- **Why C is wrong:** Terraform does not automatically infer that a dependent resource should be skipped. You would need to add `count` to the alarm as well.
- **Why D is wrong:** The error occurs during planning, not at apply time. Terraform cannot resolve the reference at all.

---

### Question 26 — Answer: B

**B) `for_each = toset(["alice", "bob", "carol"])`**

`for_each` requires a map or a set of strings. A list is not directly accepted — you must convert it using `toset()`. When using `toset()`, both `each.key` and `each.value` are the same (the string value).

- **Why A is wrong:** A list literal `["alice", "bob", "carol"]` is not accepted by `for_each`. You get the error: "The `for_each` value depends on resource attributes that cannot be determined until apply, and so Terraform cannot determine the full set of keys that will identify the instances of this resource." Actually, the real error is: "`for_each` supports maps and sets of strings, but you provided a list."
- **Why C is wrong:** `{"alice", "bob", "carol"}` is not valid HCL syntax. Curly braces in HCL denote maps, which require key-value pairs.
- **Why D is wrong:** `list()` is a deprecated function, and even if it worked, it would produce a list, which `for_each` does not accept.

---

### Question 27 — Answer: B

**B) The output value is hidden in CLI output and plan output, but still stored in plaintext in the state file**

Marking an output as `sensitive = true` prevents Terraform from displaying the value in terminal output (plan, apply, output commands). However, the value is still stored in the state file in plaintext. This means anyone with access to the state file can see the value. Securing the state file (encryption at rest, access controls) is essential for truly protecting sensitive data.

- **Why A is wrong:** The `sensitive` flag does not encrypt values in the state file. State file encryption is handled by the backend configuration (e.g., `encrypt = true` for S3 backend).
- **Why C is wrong:** Outputs marked as sensitive are still stored in the state file. They must be in state so that other configurations (e.g., using `terraform_remote_state`) can reference them.
- **Why D is wrong:** The `sensitive` flag has no effect on access scope. Any module can reference the output through the normal `module.<name>.<output>` syntax.

---

### Question 28 — Answer: B

**B) `jsondecode(file("config.json"))`**

The `file()` function reads a file and returns its contents as a string. The `jsondecode()` function parses a JSON string into a Terraform object (maps, lists, strings, numbers, bools). Combining them reads and parses a JSON file.

- **Why A is wrong:** `file("config.json")` returns the raw file contents as a string, not a parsed object. You would get a single string value, not a structured object you can traverse.
- **Why C is wrong:** There is no `jsonparse` function in Terraform.
- **Why D is wrong:** There is no `decode_json` function in Terraform. The correct function name is `jsondecode`.

---

### Question 29 — Answer: B

**B) Terraform raises an error during `terraform validate` or `terraform plan` with the message "Instance type must be in the t3 family."**

Custom validation rules are evaluated early in the Terraform workflow — during `terraform validate` and at the beginning of `terraform plan`. If the condition evaluates to `false`, Terraform raises an error with the specified `error_message` and stops execution. It does NOT fall back to the default value.

- **Why A is wrong:** Validation rules are enforced; they cannot be ignored.
- **Why C is wrong:** Terraform does not fall back to the default when validation fails. It stops with an error.
- **Why D is wrong:** Validation errors are raised during `plan` (and `validate`), not just during `apply`.

---

### Question 30 — Answer: B

**B) The `precondition` inside a `lifecycle` block**

`precondition` and `postcondition` blocks must be placed inside a `lifecycle` block within a resource or data source.

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = data.aws_ami.ubuntu.architecture == "x86_64"
      error_message = "AMI must be x86_64 architecture."
    }
  }
}
```

- **Why A is wrong:** A `precondition` block at the top level of a resource block (not inside `lifecycle`) is a syntax error.
- **Why C is wrong:** `validation` blocks are only valid inside `variable` blocks, not inside resource blocks.
- **Why D is wrong:** A `check` block is a separate top-level block for continuous validation, and its inner assertions use `assert` blocks, not bare `condition`/`error_message`. The syntax shown is also incorrect for a `check` block.

---

### Question 31 — Answer: A

**A) `precondition` runs before the resource is created or updated; `postcondition` runs after**

- `precondition` is evaluated before Terraform takes any action on the resource. It's used to verify that inputs and assumptions are correct before creating or modifying the resource.
- `postcondition` is evaluated after the resource is created or updated. It's used to verify that the result matches expected guarantees, using `self` to reference the resource's computed attributes.

- **Why B is wrong:** While preconditions often check inputs and postconditions often check outputs, this is not the defining difference. Both can reference data sources, variables, and other resources. The timing of evaluation is the key distinction.
- **Why C is wrong:** They run at different times — preconditions before, postconditions after.
- **Why D is wrong:** Both preconditions and postconditions are evaluated during both `plan` and `apply` phases, depending on whether the values they reference are known at plan time.

---

### Question 32 — Answer: B

**B) When the resource must be replaced, Terraform creates the new resource first, then destroys the old one**

By default, when Terraform needs to replace a resource (destroy and recreate), it destroys the old one first, then creates the new one. `create_before_destroy = true` reverses this order: the new resource is created first, and only after it's successfully created is the old resource destroyed. This is essential for resources that must maintain availability, like load balancers or DNS records.

- **Why A is wrong:** `create_before_destroy` does not create backups. It changes the order of destroy/create operations.
- **Why C is wrong:** This describes idempotency, not `create_before_destroy`. Terraform already handles idempotent creates through its plan/apply cycle.
- **Why D is wrong:** `create_before_destroy` does not affect dependent resources' destruction order in the way described.

---

### Question 33 — Answer: B

**B) `depends_on = [aws_iam_role_policy.web_policy]`**

`depends_on` is a meta-argument that takes a list of resource references (not strings, not attribute references). It creates an explicit dependency that Terraform cannot automatically infer from configuration references.

- **Why A is wrong:** `depends_on` takes a list, not a string. `"aws_iam_role_policy.web_policy"` (in quotes) is a string literal, not a resource reference.
- **Why C is wrong:** `depends_on` is a resource-level meta-argument, not a `lifecycle` argument. It does not go inside the `lifecycle` block.
- **Why D is wrong:** `depends_on` references whole resources, not specific attributes. `aws_iam_role_policy.web_policy.id` is an attribute reference, not a resource reference. The correct syntax is `aws_iam_role_policy.web_policy`.

---

### Question 34 — Answer: B

**B) `aws_instance.app["prod"].id`**

When a resource uses `for_each` with a map, instances are identified by the map keys. To reference a specific instance, use bracket notation with the key as a string: `aws_instance.app["prod"]`.

- **Why A is wrong:** Dot notation (`aws_instance.app.prod`) is not valid for `for_each` resource references. Terraform would interpret `prod` as an attribute of the resource, not a key.
- **Why C is wrong:** Numeric indexing (`[1]`) is used with `count`, not `for_each`. Resources using `for_each` are accessed by their string keys.
- **Why D is wrong:** `.id["prod"]` applies the key lookup to the `id` attribute rather than the resource instance. The key must be applied to the resource, not the attribute.

---

### Question 35 — Answer: C

**C) `object({ name = string, age = number })`**

Terraform has two categories of complex types: **collection types** (list, map, set) that contain multiple values of a single type, and **structural types** (object, tuple) that contain a fixed structure with potentially different types for each element. `object` is a structural type because it defines a specific structure with named attributes, each having their own type.

- **Why A is wrong:** `list(string)` is a collection type — a variable-length sequence of values all sharing the same type.
- **Why B is wrong:** `map(number)` is a collection type — string-keyed pairs all sharing the same value type.
- **Why D is wrong:** `set(string)` is a collection type — an unordered collection of unique values of the same type.

---

### Question 36 — Answer: B

**B) All three subnets are destroyed and two new subnets are created because the index assignments shift**

This is a classic `count` pitfall. When you remove the first element of the list, all indices shift: what was `[1]` becomes `[0]`, and `[2]` becomes `[1]`. Terraform sees that:
- `aws_subnet.private[0]` changed from `10.0.1.0/24` to `10.0.2.0/24` → replace
- `aws_subnet.private[1]` changed from `10.0.2.0/24` to `10.0.3.0/24` → replace
- `aws_subnet.private[2]` no longer exists → destroy

This results in destroying all three subnets and creating two new ones. This is why `for_each` is preferred over `count` for resources that need stable identifiers.

- **Why A is wrong:** It's not just the first subnet. The index shift affects all subnets.
- **Why C is wrong:** Terraform does not track which specific list elements were added or removed. It only compares by index position.
- **Why D is wrong:** There is no such restriction. You can change the value of `count` freely.

---

### Question 37 — Answer: B

**B) False**

You cannot use both `count` and `for_each` on the same resource block. Terraform will raise an error: "The `count` and `for_each` meta-arguments are mutually exclusive." You must choose one or the other.

---

### Question 38 — Answer: B

**B) The Terraform Public Registry**

The module source `"terraform-aws-modules/vpc/aws"` follows the Terraform Registry shorthand format: `<NAMESPACE>/<NAME>/<PROVIDER>`. This is the standard way to reference modules from the public Terraform Registry at `registry.terraform.io`. The `version` argument further confirms this — version constraints for modules are only supported for registry modules and modules from HCP Terraform's private registry.

- **Why A is wrong:** Local module sources start with `./` or `../`. The three-part `namespace/name/provider` format is specific to the registry.
- **Why C is wrong:** Git repository sources use prefixes like `git::`, `github.com/`, or `git@github.com:`.
- **Why D is wrong:** S3 bucket sources use the `s3::` prefix.

---

### Question 39 — Answer: D

**D) All of the above are valid**

Terraform supports multiple Git-based module source formats:
- `"github.com/hashicorp/example"` — GitHub shorthand (uses HTTPS)
- `"https://github.com/hashicorp/example"` — Generic HTTPS Git URL
- `"git@github.com:hashicorp/example.git"` — SSH Git URL

All three are valid ways to reference a module from a GitHub repository. Terraform recognizes these patterns and uses the appropriate Git protocol.

---

### Question 40 — Answer: B

**B) `module.network.vpc_id`**

To access a child module's output from the root module, use `module.<MODULE_NAME>.<OUTPUT_NAME>`. In this case, if the module block is named `network`, you reference it as `module.network.vpc_id`.

- **Why A is wrong:** `var.vpc_id` references an input variable, not a module output. Variables and module outputs are accessed differently.
- **Why C is wrong:** There is no `output.` prefix for referencing module outputs. Outputs are accessed through the `module.` prefix.
- **Why D is wrong:** `data.module` is not valid syntax. `data.` is for data sources, not module references.

---

### Question 41 — Answer: B

**B) False**

Variables defined in a child module are NOT automatically accessible in the root module. Terraform modules have strict encapsulation — a child module's variables are its inputs, and they must be explicitly passed values from the calling module. Similarly, to expose values from a child module, you must define `output` blocks in the child module and reference them via `module.<name>.<output>` in the root.

---

### Question 42 — Answer: B

**B) `version = "~> 3.2.0"`**

The pessimistic constraint operator `~>` allows only the rightmost version component to increment:
- `~> 3.2.0` means `>= 3.2.0, < 3.3.0` (patch-level flexibility)
- `~> 3.2` means `>= 3.2, < 4.0` (minor-level flexibility)

The question asks for "at least 3.2.0 but less than 3.3.0," which is `~> 3.2.0`.

- **Why A is wrong:** `>= 3.2.0` has no upper bound, so it would allow 4.0.0, 5.0.0, etc.
- **Why C is wrong:** `~> 3.2` means `>= 3.2, < 4.0` — that allows 3.9.0, which is beyond the `< 3.3.0` requirement.
- **Why D is wrong:** `>= 3.2.0, < 4.0.0` allows versions like 3.5.0, 3.99.0, etc., which is broader than `< 3.3.0`.

---

### Question 43 — Answer: B

**B) Use a `moved` block in the configuration**

In Terraform 1.1+, the `moved` block is the recommended, declarative approach for refactoring resource and module addresses without causing destruction and recreation:

```hcl
moved {
  from = module.web_servers
  to   = module.application_servers
}
```

This tells Terraform to update the state to reflect the new name. It's version-controlled, self-documenting, and does not require manual state manipulation.

- **Why A is wrong:** While `terraform state mv` works, it's an imperative operation that must be run manually, isn't tracked in version control, and can be error-prone in team environments. The `moved` block is the recommended approach in modern Terraform.
- **Why C is wrong:** Deleting and re-importing resources is destructive and unnecessarily complex.
- **Why D is wrong:** `terraform taint` (deprecated in favor of `-replace`) marks resources for recreation, which is the opposite of what you want when renaming.

---

### Question 44 — Answer: B

**B) `module.servers["api"].public_ip`**

When using `for_each` on a module, each instance is identified by its map key. To access an output from a specific instance, use `module.<NAME>["<KEY>"].<OUTPUT>`.

- **Why A is wrong:** Dot notation (`module.servers.api`) is not valid for `for_each` module references.
- **Why C is wrong:** Numeric indexing is for `count`, not `for_each`.
- **Why D is wrong:** The key lookup must be on the module instance, not on the output.

---

### Question 45 — Answer: B

**B) It enables state locking to prevent concurrent state modifications**

The `dynamodb_table` setting specifies a DynamoDB table that Terraform uses for state locking when using the S3 backend. Before any operation that writes state (plan with `-out`, apply, destroy), Terraform creates a lock record in the DynamoDB table. If another process is already holding the lock, the operation fails with a lock error.

- **Why A is wrong:** DynamoDB is used for locking, not state backup. The state itself is stored in the S3 bucket.
- **Why C is wrong:** Plan outputs are not stored in DynamoDB. They're either held in memory or saved to a local file with `-out`.
- **Why D is wrong:** While DynamoDB does store a lock record with metadata, it is not a full history of state changes. For state history, you would use S3 versioning.

---

### Question 46 — Answer: B

**B) One apply acquires the lock and proceeds; the other fails with a lock error and must retry**

State locking is a mutual exclusion mechanism. When one `terraform apply` acquires the lock, any concurrent operation that attempts to acquire the same lock will fail immediately with an error message like: "Error locking state: Error acquiring the state lock." The second user must wait and retry after the first operation completes.

- **Why A is wrong:** Concurrent writes to state are prevented by locking. The lock ensures only one operation modifies state at a time.
- **Why C is wrong:** Terraform does not have a queueing mechanism for state operations. The second operation simply fails. (HCP Terraform does queue runs, but the question asks about the state locking mechanism itself.)
- **Why D is wrong:** Only the second operation fails, not both.

---

### Question 47 — Answer: B

**B) `terraform state mv`**

`terraform state mv` moves a resource from one address to another within the state file. For example: `terraform state mv aws_instance.old aws_instance.new`. This is useful when refactoring configurations — renaming resources, moving resources into or out of modules, etc.

- **Why A is wrong:** There is no `terraform state rename` command.
- **Why C is wrong:** There is no `terraform state move` command. The subcommand is `mv`.
- **Why D is wrong:** There is no `terraform state relocate` command.

---

### Question 48 — Answer: B

**B) It tells Terraform that the resource previously known as `aws_instance.web` should now be tracked as `aws_instance.application` in state, without destroying and recreating it**

The `moved` block (introduced in Terraform 1.1) provides a declarative way to rename or reorganize resources in your configuration without triggering destruction and recreation. When Terraform encounters a `moved` block, it updates the resource's address in state. The `moved` block should be left in the configuration for at least one apply cycle to ensure all team members and workspaces have processed the state change.

- **Why A is wrong:** `moved` does not rename anything at the cloud provider level. It only changes the address in Terraform's state file.
- **Why C is wrong:** `moved` does not copy the resource. It relocates the existing state record from one address to another.
- **Why D is wrong:** `moved` has nothing to do with Terraform workspaces. It operates within a single state file.

---

### Question 49 — Answer: B

**B) It removes the `aws_instance.legacy` resource from Terraform state without destroying the actual cloud resource**

The `removed` block (introduced in Terraform 1.7) allows you to declaratively remove a resource from Terraform management. With `destroy = false` in the lifecycle block, the resource is removed from state but the actual infrastructure remains untouched. This is the declarative equivalent of `terraform state rm`.

- **Why A is wrong:** The `destroy = false` setting explicitly prevents destruction. If `destroy` were set to `true` (the default), it would destroy the resource.
- **Why C is wrong:** The `removed` block does not make a resource immutable. It completely removes Terraform's knowledge of the resource.
- **Why D is wrong:** The `removed` block has nothing to do with the Terraform Registry. It's a state management tool.

---

### Question 50 — Answer: B

**B) Terraform detects the drift and proposes to change the instance type back to `t3.micro` to match the configuration**

During `terraform plan`, Terraform refreshes the state by reading the current attributes of managed resources from the cloud provider. When it detects that the actual instance type (`t3.large`) differs from the configuration (`t3.micro`), it proposes an update to change the instance type back to `t3.micro`. This is Terraform's drift detection and correction mechanism — the configuration is the source of truth.

- **Why A is wrong:** Terraform does not ignore real-world changes. It detects them during the refresh phase of `plan`.
- **Why C is wrong:** Terraform never modifies configuration files. It only compares configuration against state and proposes changes to infrastructure.
- **Why D is wrong:** Changing instance type is an in-place update (or stop/start), not a full destroy/recreate (depending on the provider).

---

### Question 51 — Answer: B

**B) `terraform state rm aws_instance.web`**

`terraform state rm` removes a resource from the state file without touching the actual infrastructure. After this operation, Terraform no longer manages the resource — it still exists in the cloud, but Terraform is unaware of it. This is useful when you want to stop managing a resource with Terraform without destroying it.

- **Why A is wrong:** `terraform destroy -target` destroys the actual infrastructure resource. The question specifically asks about removing from state WITHOUT destroying.
- **Why C is wrong:** There is no `terraform state delete` command. The correct subcommand is `rm`.
- **Why D is wrong:** There is no `terraform remove` command. (The `removed` block in configuration achieves a similar result declaratively.)

---

### Question 52 — Answer: A

**A) `terraform import aws_s3_bucket.legacy my-legacy-bucket`**

The `terraform import` command syntax is: `terraform import <RESOURCE_ADDRESS> <RESOURCE_ID>`. The resource address is the Terraform resource type and name, and the resource ID is the provider-specific identifier (for S3 buckets, this is the bucket name).

- **Why B is wrong:** There is no `terraform state import` command. `import` is a top-level command, not a subcommand of `state`.
- **Why C is wrong:** The argument order is reversed. The resource address comes first, then the resource ID.
- **Why D is wrong:** There is no `terraform add` command.

---

### Question 53 — Answer: B

**B) `TF_LOG=TRACE` — TRACE is the most verbose**

The `TF_LOG` environment variable controls Terraform's logging verbosity. The levels from most to least verbose are: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`. `TRACE` is the most verbose and includes all log output including internal Terraform operations and provider plugin communication.

- **Why A is wrong:** While `DEBUG` is a valid level, it is NOT the most verbose. `TRACE` provides more detail than `DEBUG`.
- **Why C is wrong:** There is no `VERBOSE` level in Terraform's logging.
- **Why D is wrong:** The environment variable is `TF_LOG`, not `TF_LOG_LEVEL`, and there is no `ALL` level.

---

### Question 54 — Answer: A, B

**A) `terraform state list`**
**B) `terraform state show aws_instance.web`**

`terraform state list` displays all resource addresses tracked in the current state file. `terraform state show <ADDRESS>` displays the detailed attributes of a specific resource in state. Both are CLI commands for inspecting state.

- **Why C is wrong:** There is no `terraform state inspect` command.
- **Why D is wrong:** There is no `terraform state read` command.
- **Why E is wrong:** There is no `terraform state dump` command. (You can use `terraform show` to dump the entire state, but the question asks about `terraform state` subcommands.)

---

### Question 55 — Answer: A

**A) CLI-driven, VCS-driven, API-driven**

HCP Terraform workspaces support three workflow types:
1. **CLI-driven:** Triggered from the local Terraform CLI with remote execution
2. **VCS-driven:** Triggered automatically by commits to a linked version control repository
3. **API-driven:** Triggered programmatically via the HCP Terraform API (used by CI/CD tools)

- **Why B is wrong:** "Local, Remote, Hybrid" describes execution modes, not workspace workflow types.
- **Why C is wrong:** "Manual, Automatic, Scheduled" are not the official workflow type names.
- **Why D is wrong:** "Plan-only, Apply-only, Full-lifecycle" are not real HCP Terraform concepts.

---

### Question 56 — Answer: B

**B) Remote execution provides a consistent environment for runs, centralized state management, and access controls**

HCP Terraform's remote execution model runs Terraform operations (plan, apply) on HCP Terraform's infrastructure rather than on individual developers' machines. This ensures a consistent environment, centralizes state storage and locking, provides audit logs, enables policy enforcement (Sentinel/OPA), and allows fine-grained access controls through team-based permissions.

- **Why A is wrong:** Remote execution still uses a state file — it's just stored and managed by HCP Terraform rather than locally or in a self-managed backend.
- **Why C is wrong:** Remote execution does not use "local caching" for speed. The benefit is consistency and governance, not speed.
- **Why D is wrong:** You cannot skip the plan phase. HCP Terraform always generates a plan before applying.

---

### Question 57 — Answer: B

**B) Projects are organizational containers that group related workspaces for governance and access control**

In HCP Terraform, projects provide a way to organize workspaces into logical groups (e.g., by team, product, or environment). Projects enable:
- Grouping related workspaces together
- Applying team-level access controls at the project level (instead of per-workspace)
- Organizing the workspace list for easier navigation
- Applying variable sets at the project level

- **Why A is wrong:** Projects are not a type of workspace. They are a container that holds multiple workspaces.
- **Why C is wrong:** The relationship is inverted. Projects contain workspaces, not the other way around.
- **Why D is wrong:** Projects and workspaces are distinct concepts. Projects were introduced to provide organizational hierarchy above workspaces.

---

## Scoring Guide

| Score | Result | Interpretation |
|-------|--------|----------------|
| 50-57 (88-100%) | **Strong Pass** | Excellent preparation. You are very well prepared for the exam. |
| 40-49 (70-86%) | **Pass** | Meets the passing threshold. Review questions you got wrong. |
| 30-39 (53-68%) | **Borderline** | Close but not passing. Focus on your weakest domains. |
| 20-29 (35-51%) | **Needs Work** | Significant gaps remain. Review study materials for all domains. |
| 0-19 (0-33%) | **Not Ready** | Substantial preparation needed. Start with the fundamentals. |

### Domain-Level Analysis

After scoring, count your correct answers per domain:

| Domain | Questions | Target (70%) | Your Score |
|--------|-----------|--------------|------------|
| Domain 1 — IaC Concepts | Q1-Q5 (5) | 4 | __ / 5 |
| Domain 2 — Fundamentals | Q6-Q12 (7) | 5 | __ / 7 |
| Domain 3 — Core Workflow | Q13-Q22 (10) | 7 | __ / 10 |
| Domain 4 — Configuration | Q23-Q37 (15) | 11 | __ / 15 |
| Domain 5 — Modules | Q38-Q44 (7) | 5 | __ / 7 |
| Domain 6 — State Mgmt | Q45-Q51 (7) | 5 | __ / 7 |
| Domain 7 — Maintain Infra | Q52-Q54 (3) | 2 | __ / 3 |
| Domain 8 — HCP Terraform | Q55-Q57 (3) | 2 | __ / 3 |
| **Total** | **57** | **40** | **__ / 57** |

### If You Scored Below 70%

1. Identify your weakest domains from the table above
2. Review the corresponding study materials for those domains
3. Pay special attention to questions where you chose a "close" wrong answer — these reveal misunderstandings
4. Retake Mock Exam 1 to verify improvement, then retake this exam
5. Focus on hands-on practice for Domain 3 (workflow) and Domain 4 (configuration) — they carry the most weight
