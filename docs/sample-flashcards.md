# Terraform Associate (004) Sample Flashcards: 16 Active-Recall Prompts

Sixteen original recall prompts for HashiCorp Certified: Terraform Associate (004), two for each objective. Read the question, answer it in your own words (out loud or on paper), then click **Show answer** to check yourself. Mark any prompt you missed and come back to it the next day.

These are study prompts written for this guide. They are **not** exam questions.

[Back to README](../README.md) · [Quick-reference tables](quick-reference-tables.md) · [4-week roadmap](study-roadmap-4-weeks.md)

---

## Objective 1 · Infrastructure as Code (IaC) with Terraform

### 1. Declarative vs. imperative

What does it mean that Terraform is **declarative**, and why does that matter for repeatability?

<details>
<summary>Show answer</summary>

**Declarative** means you describe the desired end state of your infrastructure, and Terraform determines the steps needed to reach it. An imperative script lists the steps to run.

Because the configuration describes the target state, applying it again when nothing has changed produces no changes, and the same files can be reused across environments. That is a core reason IaC gives repeatable, consistent results.

</details>

### 2. Benefits of IaC

Name three advantages of managing infrastructure as code rather than through manual console changes.

<details>
<summary>Show answer</summary>

- **Repeatability and consistency:** the same configuration yields the same result across environments.
- **Version history and review:** changes are reviewed in version control and can be rolled back.
- **Automation and speed:** provisioning can run in a pipeline.
- **Documentation:** the files describe the architecture.

Terraform also uses providers so one workflow can manage multiple clouds, hybrid environments, and SaaS services.

</details>

## Objective 2 · Terraform fundamentals

### 3. Version constraints and the lock file

What does `~> 1.2` allow, and what does `.terraform.lock.hcl` record?

<details>
<summary>Show answer</summary>

`~> 1.2` is a pessimistic constraint: it allows versions 1.2 and later 1.x releases, but not 2.0. In general, `~>` lets only the right-most component increase.

`.terraform.lock.hcl` is written or updated by `terraform init` and records the **provider** versions that were selected, along with checksums. Commit it so everyone uses the same provider versions. It does **not** record module versions.

</details>

### 4. Provider aliases

A configuration needs resources in two AWS regions. How do you set this up, and how does a resource choose the second region?

<details>
<summary>Show answer</summary>

Add a second `provider "aws"` block with an `alias`, for example `alias = "west"` and `region = "us-west-2"`. A resource selects it with the `provider` meta-argument, for example `provider = aws.west`. Resources without that argument use the default (unaliased) configuration.

Different providers, such as AWS plus a DNS provider, simply each get their own `provider` block.

</details>

## Objective 3 · Core Terraform workflow

### 5. validate vs. plan

What does `terraform validate` check that `terraform plan` also checks, and what can only `plan` tell you?

<details>
<summary>Show answer</summary>

`terraform validate` checks that the configuration is syntactically valid and internally consistent: argument names, types, and references. It needs an initialized directory but does not contact remote APIs, so it cannot confirm credentials or provider-side limits.

`terraform plan` refreshes state, compares configuration with state and real infrastructure, and shows which creates, updates, replacements, and destroys would happen.

</details>

### 6. Reading plan symbols

In plan output, what do `~`, `-/+`, and `+/-` mean?

<details>
<summary>Show answer</summary>

- `~` updates an existing object in place.
- `-/+` replaces the object: destroy the old one, then create the new one.
- `+/-` also replaces the object, but creates the new one **before** destroying the old one, which happens when `create_before_destroy` is enabled.

For comparison, `+` is a create and `-` is a destroy.

</details>

## Objective 4 · Terraform configuration

### 7. depends_on and create_before_destroy (4f)

When should you use `depends_on`, and what does `create_before_destroy` change?

<details>
<summary>Show answer</summary>

Terraform normally infers dependencies from references between blocks. Use **`depends_on`** only when a real ordering requirement exists that no expression expresses, for example when an IAM policy must exist before an application starts.

**`create_before_destroy`** reverses replacement order: the new object is created before the old one is destroyed, which reduces downtime. The object type must allow the old and new objects to coexist, and the behavior propagates to dependencies.

</details>

### 8. Custom conditions and secrets (4g–4h)

How does a failed `check` block differ from a failed `precondition`, and how does an ephemeral value differ from `sensitive = true`?

<details>
<summary>Show answer</summary>

A failed **`check`** block produces a **warning** and does not stop the run. A failed **`precondition`** (like variable `validation` and `postcondition`) is an **error** and stops the run.

**`sensitive = true`** only redacts a value in CLI and UI output; the value is still stored in state and plan files. An **ephemeral** value is available only during the current operation and is not stored in state or plan. Write-only arguments similarly send a value to the provider without persisting it.

</details>

## Objective 5 · Terraform modules

### 9. Module sources

Which module sources support the `version` argument, and how do you pin a Git module?

<details>
<summary>Show answer</summary>

The `version` argument works for **registry** modules, such as `terraform-aws-modules/vpc/aws`. Local paths (starting with `./` or `../`) do not use it.

For Git sources, pin a tag, branch, or commit with `?ref=`, for example `git::https://example.com/net.git?ref=v1.2.0`. Use `//` to select a subdirectory.

</details>

### 10. Module scope

Can the root module read a resource inside a child module directly? How do values move in and out of a module?

<details>
<summary>Show answer</summary>

No. A child module sees only its own input variables, and the caller passes values as arguments in the `module` block.

The root module can read only the child's **outputs**, using `module.<NAME>.<OUTPUT>`. Module selections are not stored in the dependency lock file, so pin registry module versions for reproducibility.

</details>

## Objective 6 · Terraform state management

### 11. State locking

What happens if Terraform cannot acquire a state lock, and when is `terraform force-unlock` appropriate?

<details>
<summary>Show answer</summary>

If the backend supports locking, Terraform locks state automatically during operations that could write state. If it cannot acquire the lock, the operation stops, which prevents two writers from corrupting state.

`terraform force-unlock LOCK_ID` removes a stuck lock. Use it only for a lock you created, and only when automatic unlocking failed. `-lock=false` disables locking and is not recommended.

</details>

### 12. Drift and refresh-only

What is drift, and what is the difference between `plan -refresh-only` and a normal `apply`?

<details>
<summary>Show answer</summary>

**Drift** means real infrastructure changed outside Terraform.

`terraform plan -refresh-only` shows how state would change to match reality, and `terraform apply -refresh-only` updates state only, without changing infrastructure. A normal `apply` changes infrastructure to match the configuration. `ignore_changes` can tell Terraform to accept known external changes to specific arguments.

</details>

## Objective 7 · Maintain infrastructure with Terraform

### 13. import block vs. terraform import

How does the `import` block differ from the `terraform import` command?

<details>
<summary>Show answer</summary>

The **`import` block** (Terraform 1.5+) is declarative: it is planned and applied like other changes, can be reviewed in version control, and supports `for_each`. With `terraform plan -generate-config-out=FILE`, Terraform can generate configuration for imported objects that have no matching `resource` block.

**`terraform import`** is the legacy CLI command. It imports one object into state, requires the `resource` block to already exist, and does not generate configuration.

</details>

### 14. State commands and logging

What is the difference between `terraform state rm` and destroying a resource, and when should you enable `TF_LOG`?

<details>
<summary>Show answer</summary>

`terraform state rm` **forgets** an item: it removes it from state but leaves the real object untouched. Destroying a resource removes the real object.

Enable verbose logging with `TF_LOG` (levels `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`) for crashes, unexpected provider errors, or suspected bugs, not routine runs. `TF_LOG_PATH` writes logs to a file but needs logging enabled to have an effect. Logs can contain sensitive values.

</details>

## Objective 8 · HCP Terraform

### 15. Projects and workspaces (8c)

How do projects relate to workspaces in HCP Terraform, and what are run triggers?

<details>
<summary>Show answer</summary>

**Projects** group workspaces. Team permissions can be granted at the project level and are inherited by the workspaces in that project.

**Run triggers** queue a run in one workspace after a successful apply in a source workspace, which links related workspaces. Variable sets can apply shared variables to an organization, selected projects, or selected workspaces.

</details>

### 16. CLI workspaces vs. HCP Terraform workspaces

How is `terraform workspace new dev` different from an HCP Terraform workspace?

<details>
<summary>Show answer</summary>

`terraform workspace new dev` creates a **CLI workspace**: multiple separate states kept within one backend or working directory.

An **HCP Terraform workspace** is a managed unit with its own variables, state and state history, permissions, and runs. The similar names are a common source of confusion, so check which one a question describes.

</details>

---

## Keep practicing

- Download the [free sample on Gumroad](https://certatlas.gumroad.com/l/terraform-004-sample): 8-page PDF visual quick atlas (A4 and US Letter), 90 Anki cards, and CSV ($0+, pay what you want).
- Browse the [CertAtlas study hub](https://certatlas.apps.grok.bot).
- Follow the [4-week roadmap](study-roadmap-4-weeks.md) to schedule reviews.

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by HashiCorp, Inc. or IBM. "HashiCorp" and "Terraform" are trademarks of HashiCorp, Inc. Original study prompts only; no exam dumps or recalled exam questions, and no guarantee of passing.*
