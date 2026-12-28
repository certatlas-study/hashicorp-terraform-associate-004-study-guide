# Terraform Associate (004) Quick-Reference Tables

Scannable comparison tables for the HashiCorp Certified: Terraform Associate (004) exam, which tests Terraform 1.12. Use them for review, not as a substitute for the official exam content list. Objective numbers are given so you can find each topic in the official list.

[Back to README](../README.md) · [Sample flashcards](sample-flashcards.md) · [4-week roadmap](study-roadmap-4-weeks.md)

---

## 1. Infrastructure as Code and providers (Objectives 1–2)

### Why teams use IaC (1a–1c)

| Benefit | What it looks like in practice |
| --- | --- |
| Repeatable and consistent | The same configuration produces the same result across development, staging, and production |
| Versioned and auditable | Changes are reviewed in pull requests and can be rolled back through version control |
| Automated | Provisioning becomes a pipeline step instead of manual clicks |
| Self-documenting | The configuration files describe the architecture |
| One workflow, many targets | Providers let one declarative workflow manage public clouds, private clouds, on-premises systems, and SaaS services |

Terraform is **declarative**: you describe the desired end state, and Terraform works out the steps to reach it.

### Providers (2a–2c)

| Item | Example | What to remember |
| --- | --- | --- |
| Provider | `hashicorp/aws` | A plugin that translates resource operations into API calls. Terraform core builds the dependency graph and manages state. |
| `required_providers` | `source = "hashicorp/aws"`, `version = "~> 5.0"` | Declared inside the `terraform` block. `source` is the registry address; `version` constrains acceptable versions. |
| Pessimistic constraint `~>` | `~> 1.0.4` allows 1.0.5 and 1.0.10, not 1.1.0; `~> 1.1` allows 1.2, not 2.0 | Only the right-most component may increase |
| Other operators | `=`, `!=`, `>`, `>=`, `<`, `<=` | Combine several with commas |
| Dependency lock file | `.terraform.lock.hcl` | Written or updated by `terraform init`; records selected provider versions and checksums. Commit it to version control. It does **not** lock module versions. |
| Upgrade | `terraform init -upgrade` | Re-selects the newest provider versions allowed by the constraints and updates the lock file |
| `provider` block | `provider "aws" { region = "us-east-1" }` | Configures one provider instance. Optional if the provider needs no settings. |
| Multiple configurations | `alias = "west"`; resource uses `provider = aws.west` | Use `alias` for extra configurations of the same provider. Different providers each get their own block. |

### Why Terraform keeps state (2d)

| Reason | Explanation |
| --- | --- |
| Mapping | Binds each resource address in configuration to the real remote object, such as an instance ID |
| Metadata | Records dependencies so updates and destroys happen in a safe order |
| Performance | Caches attributes so large configurations do not have to query every object on every run |

Default location: `terraform.tfstate` in the working directory (local backend). State can contain sensitive values in plain text, so protect it and restrict access.

**Provider vs. module:** a provider is a plugin that talks to an API; a module is reusable Terraform configuration. Both are downloaded during `init`, but only providers are recorded in the lock file.

---

## 2. Core workflow, commands, and plan symbols (Objective 3)

### The workflow (3a)

**Write → Init → Validate → Plan → Apply** (and **Destroy** when infrastructure is no longer needed).

The day-to-day loop is edit → `plan` → review → `apply`. Re-run `init` when providers, modules, or backend settings change. `fmt` and `validate` can run at any point.

### Command reference (3b–3g)

| Command | What it does | Key flags and notes |
| --- | --- | --- |
| `terraform init` | Configures the backend, downloads providers into `.terraform/`, installs modules, writes `.terraform.lock.hcl` | `-upgrade` newest allowed versions · `-reconfigure` ignore previous backend settings · `-migrate-state` move existing state to a new backend · `-backend=false` skip backend setup |
| `terraform validate` | Checks syntax and internal consistency (argument names, types, references) | Needs an initialized directory. Does not call remote APIs, so it cannot confirm credentials or cloud-side limits. `-json` for machine-readable output. |
| `terraform plan` | Refreshes state, compares configuration with state, and shows proposed actions without changing infrastructure | `-out=FILE` save plan · `-destroy` plan a destroy · `-refresh-only` propose state-only updates · `-replace=ADDR` force replacement · `-target=ADDR` limit scope (exceptional use) |
| `terraform apply` | Executes changes to reach the desired state, then records results in state | Prompts unless given a saved plan file or `-auto-approve`. `-refresh-only` updates state without changing infrastructure. |
| `terraform destroy` | Destroys all remote objects managed by the current working directory or workspace | Equivalent to `terraform apply -destroy`. Preview with `terraform plan -destroy`. |
| `terraform fmt` | Rewrites files into canonical format and style | `-recursive` include submodules · `-check` exit non-zero if changes are needed (CI) · `-diff` show changes · `-write=false` do not overwrite |

### Plan symbols

| Symbol | Planned action | Typical cause |
| --- | --- | --- |
| `+` | Create | A resource is in configuration but not in state |
| `~` | Update in place | An argument changed and the provider can modify the existing object |
| `-` | Destroy | A resource is in state but no longer in configuration, or a destroy is running |
| `-/+` | Replace: destroy, then create | An argument changed that cannot be updated in place |
| `+/-` | Replace: create, then destroy | Replacement with `create_before_destroy` enabled |
| `-/+` with `-replace` | Forced replacement | `terraform plan -replace=aws_instance.web` recreates an object even if configuration is unchanged |

**Saved plans:** in automation, run `terraform plan -out=tfplan`, review or approve the file, then `terraform apply tfplan`. Applying a saved plan does not prompt again and applies exactly the recorded actions.

---

## 3. Configuration building blocks (Objectives 4a–4e)

### Resource vs. data blocks (4a–4b)

| Aspect | `resource` block | `data` block |
| --- | --- | --- |
| Purpose | Declares an object Terraform manages: creates, updates, replaces, destroys | Reads information about objects defined outside this configuration without managing them |
| Address | `aws_vpc.main` | `data.aws_ami.ubuntu` |
| In state? | Yes, bound to the remote object | Read results are recorded as a snapshot; Terraform never modifies or deletes the object |
| Typical use | Create a VPC, subnet, VM, bucket, or DNS record | Look up the latest AMI, an existing VPC, or another state file's outputs |

References use `<RESOURCE TYPE>.<NAME>.<ATTRIBUTE>`, for example `aws_vpc.main.id`. Referencing another resource's attribute creates an **implicit dependency**. `count` (addresses like `aws_instance.web[0]`) and `for_each` (addresses like `aws_instance.web["api"]`) create multiple instances from one block.

### Variables, outputs, and precedence (4c)

| Topic | Key facts |
| --- | --- |
| Input variables | Declared with `variable "name" {}`; optional `type`, `default`, `description`, `sensitive`, `validation`, `nullable`. Referenced as `var.name`. |
| Missing value | With no default, Terraform prompts on the CLI or errors if no input is available |
| Precedence (lowest to highest) | `TF_VAR_name` environment variables → `terraform.tfvars` → `*.auto.tfvars` → `-var` / `-var-file` on the command line |
| Outputs | `output "name" { value = ... }`; shown after apply and readable with `terraform output`. Expose values to callers, other states (`terraform_remote_state`), or automation. |
| `sensitive = true` | Hides the value in CLI output; it is still stored in state |

### Type system (4d)

| Kind | Types |
| --- | --- |
| Primitive | `string`, `number`, `bool` |
| Collection | `list(<TYPE>)` ordered · `set(<TYPE>)` unordered and unique · `map(<TYPE>)` string keys; all elements share one type |
| Structural | `tuple([...])` fixed length, type per position · `object({...})` named attributes, type per attribute |
| Special | `any` placeholder · `null` means unset, so a default applies |

### Expressions and functions (4e)

| Construct | Example |
| --- | --- |
| Template string | `"web-${var.env}"` |
| Conditional | `var.env == "prod" ? 3 : 1` |
| `for` expression | `[for s in var.names : upper(s)]` builds a list; `{for k, v in var.m : k => v}` builds a map |
| Splat | `aws_instance.web[*].id` |
| `dynamic` block | Generates repeated nested blocks from a collection |
| `locals` | Named expressions reused in the module, referenced as `local.<NAME>` |

Handy functions: `length`, `merge`, `concat`, `flatten`, `lookup`, `toset`, `join`, `split`, `format`, `file`, `templatefile`, `jsonencode`, `yamldecode`, `cidrsubnet`, `try`, `can`. Use `terraform console` to experiment interactively.

---

## 4. Dependencies, custom conditions, and sensitive data (Objectives 4f–4h, new in 004)

### Dependencies and lifecycle rules (4f)

| Mechanism | How it works | When to use / watch out |
| --- | --- | --- |
| Implicit dependency | Created automatically when one block references another, e.g. `subnet_id = aws_subnet.a.id` | Preferred: no extra code needed |
| `depends_on` | Explicitly declares a dependency hidden from Terraform because no expression references it | Only when a real ordering requirement exists without a reference |
| `create_before_destroy` | On replacement, creates the new object before destroying the old one (plan shows `+/-`) | Reduces downtime; old and new must be able to coexist. The behavior propagates to dependencies. |
| `prevent_destroy` | Rejects any plan that would destroy the object while it remains in configuration | Guard databases and stateful resources |
| `ignore_changes` | Ignores drift in listed arguments after creation | When another process legitimately changes an attribute |
| `replace_triggered_by` | Forces replacement when a referenced resource or attribute changes | Recreate an instance when its bootstrap configuration changes |

### Custom conditions (4g)

| Check type | Where it lives | When it runs | On failure |
| --- | --- | --- | --- |
| Variable `validation` | `validation { condition = ... error_message = ... }` inside a `variable` block | When the variable value is set | Error; stops the run |
| `precondition` | Inside a `lifecycle` block of a resource, data source, or output | Before Terraform creates or changes the object (assumptions) | Error; stops the run |
| `postcondition` | Inside a `lifecycle` block of a resource or data source | After the object is created or read (guarantees) | Error; stops the run |
| `check` block | Top-level `check "name" { assert { ... } }` | At the end of plan/apply; also for ongoing health checks in HCP Terraform | **Warning only**; does not halt the run |

### Sensitive data (4h)

| Tool | Effect on state and plans |
| --- | --- |
| `sensitive = true` | Redacts the value in CLI and UI output. Still stored in state and plan files. |
| Ephemeral variable (`ephemeral = true`) | Available only during the current operation; not stored in state or plan |
| Ephemeral resource | Temporary objects, such as a generated password or a Vault secret read, that are opened and closed during a run and never written to state |
| Write-only argument | Arguments such as `password_wo` send a value to the provider without persisting it; paired with a `*_wo_version` argument to trigger updates (Terraform 1.11+) |
| Vault | Keep secrets in Vault and read them at run time instead of hard-coding them in `.tf` or `.tfvars` files |

Baseline hygiene: never commit credentials; encrypt state at rest, restrict who can read it, and prefer remote storage with access control.

---

## 5. Modules (Objective 5)

### Module sources (5a)

| Source type | Example | Notes |
| --- | --- | --- |
| Local path | `./modules/network` | Must start with `./` or `../`. No `version` argument. |
| Terraform Registry | `hashicorp/consul/aws` | Supports version constraints |
| Git / GitHub | `git::https://example.com/net.git?ref=v1.2.0` | Pin with `?ref=`; `//` selects a subdirectory |
| HTTP, S3, GCS, Mercurial | `https://example.com/net.zip` | Archives are downloaded and unpacked during `init` |

### Scope, use, and versions (5b–5d)

| Topic | Key facts |
| --- | --- |
| Variable scope | A child module sees only its own input variables; the caller passes values as arguments in the `module` block |
| Reading child values | The root module reads a child's outputs as `module.<NAME>.<OUTPUT>`, not its resources directly |
| Providers | Pass non-default provider configurations explicitly with `providers = { aws = aws.west }` |
| Meta-arguments | `count`, `for_each`, and `depends_on` also work on `module` blocks |
| Versions | `version` works for registry modules only. Module selections are not stored in `.terraform.lock.hcl`; `init` picks the newest version satisfying the constraint, so pin with an exact or pessimistic constraint. |

---

## 6. State management (Objective 6)

| Topic | Key facts | Distinctions |
| --- | --- | --- |
| 6a · Local backend | Default backend; stores `terraform.tfstate` on local disk, with the previous state kept as `terraform.tfstate.backup` | Fine for solo learning; risky for teams without shared storage or central access control |
| 6b · State locking | If the backend supports it, Terraform locks state automatically during operations that could write state; if the lock cannot be acquired, the operation stops | `-lock=false` disables locking (not recommended). `terraform force-unlock LOCK_ID` removes a stuck lock; use it only for your own lock when automatic unlock failed. |
| 6c · Remote state | A nested `backend "<TYPE>" {}` inside the `terraform` block selects remote storage | Only one `backend` block; backend settings cannot use variables. After changing backends, run `init -migrate-state`. Partial configuration can be supplied with `-backend-config`. |
| 6d · Drift | Real infrastructure changed outside Terraform. Plan and apply refresh state first, then propose changes to bring reality back to configuration. | `plan -refresh-only` shows how state would change; `apply -refresh-only` updates state only. `ignore_changes` can accept known external changes. |

**State vs. backend:** state is the data; the backend is where and how that data is stored and whether operations are locked. When using HCP Terraform, state is stored in the workspace; do not add a `backend` block alongside a `cloud` block.

---

## 7. Maintaining infrastructure (Objective 7)

### Import and state commands (7a–7b)

| Import method | Behavior |
| --- | --- |
| `import` block (Terraform 1.5+) | Declarative: `import { to = aws_instance.web, id = "i-0123..." }`. Planned and applied like other changes, reviewable in version control, supports `for_each`. |
| `-generate-config-out=FILE` | Used with `terraform plan` to generate configuration for imported resources that have no matching `resource` block. The target file must not already exist. |
| `terraform import ADDR ID` | Legacy CLI command that imports one object into state. The `resource` block must already exist; it does not generate configuration. |

| State command | Purpose |
| --- | --- |
| `terraform state list` | Lists resource addresses tracked in state |
| `terraform state show ADDR` | Shows the attributes of one resource instance in state |
| `terraform state mv SRC DST` | Moves or renames an item in state without destroying it |
| `terraform state rm ADDR` | Removes an item from state but leaves the real object untouched |
| `terraform state pull` / `push` | Downloads state locally / uploads a local state copy to the backend |

Modern refactoring: `moved` blocks record renames in configuration, and `removed` blocks (with `lifecycle { destroy = false }`) forget resources without destroying them.

### Verbose logging (7c)

| Variable | Use |
| --- | --- |
| `TF_LOG` | Enables logs on stderr. Levels, most to least verbose: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`. `JSON` gives trace-level logs as JSON lines. |
| `TF_LOG_CORE` | Logs only Terraform core |
| `TF_LOG_PROVIDER` | Logs only provider plugins |
| `TF_LOG_PATH` | Appends logs to a file; has no effect unless `TF_LOG` (or core/provider logging) is also set |

Turn logging on for crashes, unexpected provider errors, or suspected bugs, not routine runs. Logs can contain sensitive values, so handle saved log files carefully and disable logging afterwards (`unset TF_LOG`).

---

## 8. HCP Terraform (Objective 8)

| Topic | What to know |
| --- | --- |
| 8a · Workspaces and runs | An HCP Terraform workspace holds one configuration's settings, variables, state history, and run history. Runs follow plan → policy check → apply, executed remotely by default. Workflows: VCS-driven, CLI-driven, API-driven. |
| 8b · Collaboration and governance | Teams with workspace permissions; private registry for shared modules and providers; policy enforcement (Sentinel or OPA) with advisory, soft-mandatory, and hard-mandatory levels; health assessments (drift detection and continuous validation); variable sets |
| 8c · Workspaces and projects (new in 004) | Projects group workspaces; team permissions granted at project level are inherited by its workspaces. Variable sets apply shared variables to an organization, selected projects, or selected workspaces. Run triggers queue a run in one workspace after a successful apply in a source workspace. |
| 8d · Integration | `terraform login` stores an API token for CLI integration. Connect with a `cloud` block (organization and workspaces) or the `remote` backend. VCS connections trigger runs on commits; dynamic provider credentials use OIDC so runs avoid long-lived static secrets. |

| Comparison | One side | Other side |
| --- | --- | --- |
| CLI workspace vs. HCP Terraform workspace | `terraform workspace new dev` keeps multiple states in one backend or working directory | A managed unit with its own variables, state, permissions, and runs |
| Execution modes | Remote (default): runs in HCP Terraform · Agent: runs inside your network through agents | Local: runs on your machine while HCP Terraform stores state and history |

---

## 9. Common confusable pairs

| Pair | First | Second |
| --- | --- | --- |
| `fmt` vs. `validate` | Rewrites files to canonical style | Reports whether configuration is valid |
| `init` vs. `init -upgrade` | Prefers versions already in the lock file | Selects the newest allowed versions |
| `resource` vs. `data` | Manages an object | Reads an existing object |
| `sensitive` vs. ephemeral | Hides a value in CLI output; still in state | Not stored in state or plan when used correctly |
| `check` vs. `precondition` | Failure is a warning | Failure is an error |
| Implicit dependency vs. `depends_on` | Inferred from references | Declared explicitly for hidden dependencies |
| Local vs. remote backend | State file on disk | State stored in a shared remote system |
| Refresh-only vs. normal apply | Updates state to match reality | Changes infrastructure to match configuration |
| `import` block vs. CLI import | Declarative and shown in a plan | Legacy one-object command |
| `moved` vs. `removed` | Changes an address in state | Stops managing an object |
| `cloud` vs. `backend` | HCP Terraform integration | State storage configuration |

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by HashiCorp, Inc. or IBM. "HashiCorp" and "Terraform" are trademarks of HashiCorp, Inc. Original study content only; no exam dumps or recalled exam questions, and no guarantee of passing.*
