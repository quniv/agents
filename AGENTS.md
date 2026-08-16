# Repository Guidelines

## Project structure and module organization

- `infrastructure/` contains the Terraform/libvirt VM definition, cloud-init
  template, variables, outputs, and provider lock file.
- `agents/` reserves one directory per agent role, such as `agents/devops/`.
  Agent packages should use `INSTRUCTIONS.md` as their canonical definition.
- `skills/` contains reusable Agent Skills. Each skill starts at
  `skills/<lowercase-hyphen-name>/SKILL.md` and may include `agents/`, `scripts/`,
  `references/`, assets, or templates when needed.
- `.agents/` and `.codex/` are ignored local discovery/runtime metadata. Do not
  treat them as canonical project content.

## Build, test, and development commands

Run Terraform commands from the repository root:

```zsh
terraform -chdir=infrastructure fmt -check
terraform -chdir=infrastructure validate
terraform -chdir=infrastructure plan
```

Validate a skill with the installed creator tooling:

```zsh
uv run --offline --with pyyaml \
  ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/<name>
```

Before committing, run `git diff --check` and
`gitleaks dir . --no-banner --redact`. Never run `terraform apply` or `destroy`
as a routine validation step.

## Coding style and naming conventions

Format Terraform with `terraform fmt`; use two-space indentation in HCL and
descriptive `snake_case` variables. Write concise Markdown with sentence-case
headings and fenced, language-tagged command examples. Name skills in lowercase
hyphen-case and keep the directory name equal to the `name` in `SKILL.md`.
Python helper scripts use four-space indentation and should return clear errors
with nonzero exit codes.

## Testing guidelines

There is no repository-wide test runner or coverage threshold. Run the validator
for every changed skill and exercise helper scripts with representative valid
and invalid inputs. For infrastructure changes, require both `fmt -check` and
`validate`; review `plan` for unexpected replacement or deletion.

## Commit and pull request guidelines

Use Conventional Commit-style messages found in history, such as
`feat: add workspace tooling`, `docs: update runbook`, or
`refactor: reorganize workspace structure`. Keep commits focused. Pull requests
should include **Summary**, **Validation**, and **Impact** sections, identify
destructive infrastructure effects, and link related issues when applicable.

## Security and configuration

Never commit Terraform state, `.tfvars`, plans, private keys, tokens, or rendered
cloud-init secrets. Preserve `.gitignore` protections and let commit/push hooks
run; do not bypass Gitleaks with `--no-verify`.
