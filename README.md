# HashiCorp Terraform Associate (004) Study Guide

A free, original study guide for the **HashiCorp Certified: Terraform Associate (004)** exam, which tests **Terraform 1.12**. It has a checklist of all 8 objectives and 37 sub-objectives, quick-reference tables, self-quiz flashcards you can use right here on GitHub, and a 4-week study plan.

Everything here is written as an **unofficial study aid**. It is meant to sit alongside the official exam content list and hands-on practice with Terraform, not replace them.

---

## Exam snapshot: Terraform Associate (004)

| Item | Detail |
| --- | --- |
| Exam | HashiCorp Certified: Terraform Associate (004) |
| Terraform version tested | Terraform 1.12 |
| Time | 1 hour |
| Delivery | Online proctored |
| Language | English |
| Question types | True/false, multiple choice, and multiple answer |
| Objectives | 8 objectives, 37 sub-objectives |
| Objective weights | Not published by HashiCorp |
| Number of questions | Not published by HashiCorp |
| Passing score | Not published by HashiCorp |
| Exam price | $70.50 USD |
| Credential validity | 2 years |

> Always confirm current exam details and objectives on HashiCorp's official certification page before you book.

---

## What changed from 003 to 004

004 keeps the same eight objective areas as 003 and adds four sub-objectives. If you studied from 003 material, make sure these are covered:

| Sub-objective | Topic | What to be able to do |
| --- | --- | --- |
| **4f** | Dependencies: `depends_on` and `create_before_destroy` | Tell implicit dependencies (created by references) from explicit ones (`depends_on`), and explain when `create_before_destroy` changes replacement order and what it requires |
| **4g** | Custom conditions | Know where variable `validation`, `precondition`, `postcondition`, and `check` blocks live, when each runs, and that a failed `check` is a warning while the others stop the run |
| **4h** | Sensitive data, Vault, ephemeral values and write-only arguments | Explain why `sensitive = true` still leaves a value in state, and how ephemeral values and write-only arguments keep secrets out of state and plan files |
| **8c** | Organize and use HCP Terraform workspaces and projects | Describe how projects group workspaces, how project-level team permissions are inherited, and how variable sets and run triggers work across workspaces |

004 also tests Terraform 1.12 and includes HCP Terraform content.

---

## The 8 objectives and 37 sub-objectives: study checklist

HashiCorp does not publish objective weights, so this guide does not rank objectives by exam weight. Objectives with more sub-objectives, and objectives you cannot yet do hands-on, deserve more of your time.

### 1 · Infrastructure as Code (IaC) with Terraform
- [ ] **1a** Explain what IaC is
- [ ] **1b** Describe the advantages of IaC patterns
- [ ] **1c** Explain how Terraform manages multi-cloud, hybrid cloud, and service-agnostic workflows

### 2 · Terraform fundamentals
- [ ] **2a** Install and version Terraform providers
- [ ] **2b** Describe how Terraform uses providers
- [ ] **2c** Write Terraform configuration using multiple providers
- [ ] **2d** Explain how Terraform uses and manages state

### 3 · Core Terraform workflow
- [ ] **3a** Describe the Terraform workflow
- [ ] **3b** Initialize a Terraform working directory (`terraform init`)
- [ ] **3c** Validate a Terraform configuration (`terraform validate`)
- [ ] **3d** Generate and review an execution plan for Terraform (`terraform plan`)
- [ ] **3e** Apply changes to infrastructure with Terraform (`terraform apply`)
- [ ] **3f** Destroy Terraform-managed infrastructure (`terraform destroy`)
- [ ] **3g** Apply formatting and style adjustments to a configuration (`terraform fmt`)

### 4 · Terraform configuration
- [ ] **4a** Use and differentiate `resource` and `data` blocks
- [ ] **4b** Refer to resource attributes and create cross-resource references
- [ ] **4c** Use variables and outputs
- [ ] **4d** Understand and use complex types
- [ ] **4e** Write dynamic configuration using expressions and functions
- [ ] **4f** Define resource dependencies in configuration (`depends_on` and `create_before_destroy` lifecycle rules) — *new in 004*
- [ ] **4g** Validate configuration using custom conditions — *new in 004*
- [ ] **4h** Understand best practices for managing sensitive data, including secrets management with Vault (new in 004: ephemeral values and write-only arguments) — *new in 004*

### 5 · Terraform modules
- [ ] **5a** Explain how Terraform sources modules
- [ ] **5b** Describe variable scope within modules
- [ ] **5c** Use modules in configuration
- [ ] **5d** Manage module versions

### 6 · Terraform state management
- [ ] **6a** Describe the local backend
- [ ] **6b** Describe state locking
- [ ] **6c** Configure remote state using the `backend` block
- [ ] **6d** Manage resource drift and Terraform state

### 7 · Maintain infrastructure with Terraform
- [ ] **7a** Import existing infrastructure into your Terraform workspace
- [ ] **7b** Use the CLI to inspect state (`terraform state <subcommand>`)
- [ ] **7c** Describe when and how to use verbose logging

### 8 · HCP Terraform
- [ ] **8a** Use HCP Terraform to create infrastructure
- [ ] **8b** Describe HCP Terraform collaboration and governance features
- [ ] **8c** Describe how to organize and use HCP Terraform workspaces and projects — *new in 004*
- [ ] **8d** Configure and use HCP Terraform integration

### Study tips

- **Practice in a terminal, not only on paper.** Run `init`, `plan`, `apply`, and `destroy` on a small configuration, and read the plan symbols yourself.
- **Learn comparisons, not just definitions.** Many questions hinge on telling two similar things apart: `validate` vs. `fmt`, `sensitive` vs. ephemeral, `check` vs. `precondition`, CLI workspaces vs. HCP Terraform workspaces, `import` block vs. `terraform import`.
- **Review daily with spaced repetition.** Short daily reviews beat long cram sessions. See the [4-week roadmap](docs/study-roadmap-4-weeks.md).
- **Practice explaining each answer out loud.** If you can't say *why* a command or argument fits a scenario, flag it for another pass.

---

## What's in this repository

| File | What it gives you |
| --- | --- |
| [docs/quick-reference-tables.md](docs/quick-reference-tables.md) | Scannable tables: providers and version constraints, workflow commands and plan symbols, variables and types, dependencies and lifecycle, custom conditions, sensitive data, modules, state and backends, import and logging, and HCP Terraform |
| [docs/sample-flashcards.md](docs/sample-flashcards.md) | 16 original active-recall prompts (2 per objective) with click-to-reveal answers, so you can quiz yourself on GitHub |
| [docs/study-roadmap-4-weeks.md](docs/study-roadmap-4-weeks.md) | A day-by-day 4-week plan that walks through all 37 sub-objectives and combines hands-on practice with spaced repetition |

### Suggested way to use it

1. Read the [4-week roadmap](docs/study-roadmap-4-weeks.md) and adjust the hours to your schedule.
2. Keep the [quick-reference tables](docs/quick-reference-tables.md) open while you study each objective.
3. End each study session with the [sample flashcards](docs/sample-flashcards.md) for the objective you covered, answering before you reveal.
4. In the final week, mix all objectives and revisit anything you got wrong.

---

## Free sample

- **Free sample download on Gumroad** ($0+, pay what you want): 8-page visual quick atlas PDF (A4 and US Letter), 90 original Anki cards, and a CSV: <https://certatlas.gumroad.com/l/terraform-004-sample>
- **90 free Anki cards on AnkiWeb:** <https://ankiweb.net/shared/info/134890689>
- **CertAtlas study hub:** <https://certatlas.apps.grok.bot>
- **CertAtlas store:** <https://certatlas.gumroad.com>

---

## Contributing

Found a typo or a term that could be explained more clearly? Issues and pull requests that improve accuracy or clarity are welcome. Please don't submit exam questions, recalled exam content, or copyrighted material.

## License

The original study content in this repository is released under the [MIT License](LICENSE). The license does not grant any rights to HashiCorp trademarks.

---

## Optional full bundle

If you want a larger set after trying the free material, CertAtlas also offers an optional [$19 complete Terraform Associate 004 bundle](https://certatlas.gumroad.com/l/terraform-004): a 56-page visual quick atlas (A4 and US Letter) and a 720-card Anki deck. Importing it keeps the review progress from the free 90-card sample.

---

## Disclaimer

This repository is an **unofficial, independent study aid**. It is **not affiliated with, sponsored by, endorsed by, or approved by HashiCorp, Inc. or IBM.** "HashiCorp" and "Terraform" are trademarks of HashiCorp, Inc., used here only to identify the exam this guide is written for.

All content is original study material aligned to the publicly published Terraform Associate (004) exam objectives. It contains **no exam dumps and no recalled or real exam questions**, and it **does not guarantee** that you will pass the exam.
