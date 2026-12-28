# Terraform Associate (004) 4-Week Study Roadmap

A practical plan for preparing for HashiCorp Certified: Terraform Associate (004), which tests Terraform 1.12, in four weeks. It walks through all 8 objectives and 37 sub-objectives, and pairs concept review and hands-on practice with daily spaced repetition.

[Back to README](../README.md) · [Quick-reference tables](quick-reference-tables.md) · [Sample flashcards](sample-flashcards.md)

---

## Before you start

- **Open the official Terraform Associate 004 exam content list** on HashiCorp's developer site and use it as your checklist. Tick off each sub-objective as you can explain it without notes. The same checklist is in the [README](../README.md).
- **Install Terraform** (1.12 or a compatible version) and use a free practice target, such as a local provider (`local`, `random`, `tls`) or a free-tier cloud account, so you can run real commands.
- **Pick a daily time budget.** This plan assumes about **1.5–2 hours per study day**, six days a week, with one lighter review day. If you have more or less time, keep the proportions and stretch or compress the calendar.
- **Set up spaced repetition.** Use any flashcard app that schedules reviews (for example Anki). Review due cards at the **start** of every session, before learning new material.
- **Keep a miss log.** Write down every concept you get wrong, with the objective. Your final week is built around this log.

### How the time is split

HashiCorp does not publish objective weights, so this plan gives more days to objectives with more sub-objectives and more hands-on commands, and makes sure the four sub-objectives added in 004 (4f, 4g, 4h, 8c) get dedicated time.

| Objective | Sub-objectives | Main days |
| --- | --- | --- |
| 1. Infrastructure as Code (IaC) with Terraform | 3 | Week 1, Day 1 |
| 2. Terraform fundamentals | 4 | Week 1, Days 2–3 |
| 3. Core Terraform workflow | 7 | Week 1, Days 4–6 |
| 4. Terraform configuration | 8 | Week 2, Days 1–5 |
| 5. Terraform modules | 4 | Week 2, Day 6 and Week 3, Day 1 |
| 6. Terraform state management | 4 | Week 3, Days 2–3 |
| 7. Maintain infrastructure with Terraform | 3 | Week 3, Days 4–5 |
| 8. HCP Terraform | 4 | Week 3, Day 6 and Week 4, Days 1–2 |
| Mixed review and practice | — | Week 4, Days 3–6, plus weekly review days |

Each week ends with a lighter **review day** for catching up and clearing due flashcards.

### Daily session template (about 90–120 minutes)

| Block | Time | What to do |
| --- | --- | --- |
| 1. Spaced review | 15–25 min | Review all due flashcards. Say the answer before revealing it. |
| 2. Concept study | 30–45 min | Read the day's topics; take short notes in your own words. |
| 3. Hands-on | 20–30 min | Run the day's commands or edit a small configuration and read the output. |
| 4. Active recall and miss log | 15–20 min | Close your notes and explain what you learned. Use the [sample flashcards](sample-flashcards.md), add cards for anything you could not recall, and update your miss log. |

---

## Week 1 · IaC, providers, and the core workflow (Objectives 1–3)

| Day | Focus | Study tasks | Hands-on / recall |
| --- | --- | --- | --- |
| 1 | Objective 1 (1a–1c) | What IaC is; advantages of IaC patterns (repeatability, versioning, automation, documentation); how Terraform manages multi-cloud, hybrid, and service-agnostic workflows; declarative vs. imperative | Objective 1 flashcards |
| 2 | Objective 2 (2a–2b) | Providers as plugins; `required_providers`, `source`, and version constraints including `~>`; the dependency lock file `.terraform.lock.hcl`; `init -upgrade` | Write a `terraform` block with `required_providers`; run `init` and inspect the lock file |
| 3 | Objective 2 (2c–2d) | The `provider` block and `alias` for multiple configurations; multiple providers in one configuration; why Terraform keeps state (mapping, metadata, performance) and why state needs protection | Configure two provider aliases; Objective 2 flashcards |
| 4 | Objective 3 (3a–3c) | The workflow write → init → validate → plan → apply; what `init` does and its flags (`-upgrade`, `-reconfigure`, `-migrate-state`); what `validate` checks and what it cannot check | Run `init` and `validate` on a valid and a deliberately broken configuration |
| 5 | Objective 3 (3d–3e) | `plan` and its flags (`-out`, `-destroy`, `-refresh-only`, `-replace`); saved plans; `apply`, approval prompts, and `-auto-approve`; plan symbols `+`, `~`, `-`, `-/+`, `+/-` | Create a saved plan and apply it; change an argument and identify the symbol |
| 6 | Objective 3 (3f–3g) | `destroy` and `plan -destroy`; `prevent_destroy`; `fmt` and its flags (`-recursive`, `-check`, `-diff`); style conventions beyond formatting | Run `destroy`; misformat a file and run `fmt -check -diff` |
| 7 | Review | Revisit Week 1 misses; redraw the workflow from memory | All due cards |

**End-of-week check:** You can explain what each core command reads and changes, and you can read plan symbols without notes.

---

## Week 2 · Configuration, including the new 004 topics (Objective 4), then modules (Objective 5)

| Day | Focus | Study tasks | Hands-on / recall |
| --- | --- | --- | --- |
| 1 | 4a–4b | `resource` vs. `data` blocks; resource addresses; attribute and cross-resource references; implicit dependencies; `count` and `for_each` | Reference one resource from another and view the dependency in the plan |
| 2 | 4c–4d | Input variables and outputs; variable precedence (`TF_VAR_`, `terraform.tfvars`, `*.auto.tfvars`, `-var`/`-var-file`); `sensitive`; primitive, collection, and structural types | Set the same variable in two places and see which wins; try `terraform output` |
| 3 | 4e | Template strings, conditionals, `for` expressions, splats, `dynamic` blocks, `locals`; common functions | Experiment in `terraform console` |
| 4 | **4f (new in 004)** | Implicit vs. explicit dependencies; `depends_on`; `create_before_destroy`; `prevent_destroy`, `ignore_changes`, `replace_triggered_by` | Force a replacement with and without `create_before_destroy` and compare the symbols |
| 5 | **4g and 4h (new in 004)** | Variable `validation`, `precondition`, `postcondition`, `check` blocks and warning vs. error behavior; `sensitive` vs. ephemeral variables and resources; write-only arguments; Vault; secrets hygiene | Add a validation rule and a `check` block; trigger each failure and read the message |
| 6 | Objective 5 (5a–5b) | Module sources (local, registry, Git, HTTP/S3/GCS); pinning Git with `?ref=`; variable scope within modules | Call a local module and pass inputs |
| 7 | Review | Revisit Week 2 misses; rebuild the custom-conditions table from memory | All due cards |

**End-of-week check:** You can say where each custom condition lives, when it runs, and whether failure stops the run, and you can explain why `sensitive = true` does not keep a value out of state.

---

## Week 3 · Modules, state, maintenance, and HCP Terraform (Objectives 5–8)

| Day | Focus | Study tasks | Hands-on / recall |
| --- | --- | --- | --- |
| 1 | Objective 5 (5c–5d) | Using modules in configuration; reading child outputs as `module.<NAME>.<OUTPUT>`; passing providers; `count`, `for_each`, `depends_on` on modules; module versions and why they are not in the lock file | Output a child module value from the root module |
| 2 | Objective 6 (6a–6b) | The local backend and `terraform.tfstate.backup`; state locking behavior; `-lock=false`; `force-unlock` | Inspect the state file and backup after an apply |
| 3 | Objective 6 (6c–6d) | Remote state with the `backend` block; one backend only; `init -migrate-state`; `-backend-config`; drift; refresh-only plans and applies | Change a managed object outside Terraform, then run `plan` and `plan -refresh-only` |
| 4 | Objective 7 (7a–7b) | `import` blocks, `-generate-config-out`, legacy `terraform import`; `moved` and `removed` blocks; `terraform state list`, `show`, `mv`, `rm`, `pull`, `push` | Use `terraform state list` and `state show` on your practice configuration |
| 5 | Objective 7 (7c) | `TF_LOG` levels; `TF_LOG_CORE`, `TF_LOG_PROVIDER`, `TF_LOG_PATH`; when to enable logging; sensitive data in logs | Run a plan with `TF_LOG=DEBUG` and skim the output, then `unset TF_LOG` |
| 6 | Objective 8 (8a–8b) | HCP Terraform workspaces and runs; VCS-, CLI-, and API-driven workflows; remote, agent, and local execution modes; teams, private registry, policy enforcement levels, health assessments, variable sets | Objective 8 flashcards |
| 7 | Review | Revisit Week 3 misses; rebuild the state and import tables from memory | All due cards |

**End-of-week check:** You can explain the difference between state and a backend, between refresh-only and a normal apply, and between the `import` block and `terraform import`.

---

## Week 4 · Finish HCP Terraform, then mixed review

| Day | Focus | Study tasks | Recall practice |
| --- | --- | --- | --- |
| 1 | **8c (new in 004)** | Projects grouping workspaces; project-level team permissions inherited by workspaces; variable sets at organization, project, and workspace scope; run triggers between workspaces | Objective 8 flashcards |
| 2 | 8d | `terraform login`; connecting with a `cloud` block or the `remote` backend; VCS connections; dynamic provider credentials with OIDC; migrating local state to HCP Terraform; CLI workspaces vs. HCP Terraform workspaces | Explain each integration option aloud |
| 3 | Mixed review: Objectives 1–4 | Work through your miss log for Objectives 1–4; redo the provider, command, and configuration tables from memory | Objectives 1–4 cards |
| 4 | Mixed review: Objectives 5–8 | Work through your miss log for Objectives 5–8; revisit 4f, 4g, 4h, and 8c | Objectives 5–8 cards |
| 5 | Confusable pairs | Review the confusable-pairs table in the [quick-reference tables](quick-reference-tables.md); practice explaining each contrast in a scenario | All due cards |
| 6 | Full practice and final check | Try the official sample questions to see the question format, under timed conditions; tag every miss by objective; review the official content list for gaps | All due cards |
| 7 | Light review | Skim the [quick-reference tables](quick-reference-tables.md), review remaining misses, and rest before exam day | Light review only |

**End-of-week check:** Every sub-objective on the official list is ticked, and your miss log contains only items you have since re-answered correctly.

---

## Spaced repetition tips

- **Review every day, even on busy days.** Ten minutes of due cards keeps memories from fading.
- **Make cards that ask one thing.** "`check` vs. `precondition`: which one stops the run?" is better than "Explain custom conditions."
- **Write cards for contrasts.** Most confusion comes from similar commands and arguments, so make cards that force you to choose between them.
- **Turn misses into cards.** Every item in your miss log should become a card or a short note you revisit.
- **Don't just recognize answers.** If you can only pick the right answer from options, practice recalling it with no options, and confirm it by running the command.

---

## Free practice resources

- [Free sample on Gumroad](https://certatlas.gumroad.com/l/terraform-004-sample): 8-page PDF visual quick atlas (A4 and US Letter), 90 Anki cards, and CSV ($0+, pay what you want)
- [CertAtlas study hub](https://certatlas.apps.grok.bot)

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by HashiCorp, Inc. or IBM. "HashiCorp" and "Terraform" are trademarks of HashiCorp, Inc. Original study content only; no exam dumps or recalled exam questions, and no guarantee of passing.*
