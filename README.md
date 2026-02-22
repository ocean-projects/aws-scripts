# AWS Infrastructure Tooling & Reusable CI

This repository centralizes shared infrastructure tooling and reusable GitHub Actions workflows used across multiple AWS Terraform projects.

It provides a reusable Terraform CI workflow that enforces:

- `terraform fmt`
- `terraform validate`
- `tflint`

---

## Purpose

Instead of duplicating CI logic across repositories, this repo provides a single source of truth for Terraform validation and linting.

Benefits:

- Consistent infrastructure quality across projects
- Easier upgrades (update once, apply everywhere)
- Reduced duplication
- Cleaner repository-level workflows

---

## Reusable Workflow

The primary workflow lives at:

.github/workflows/terraform-ci-reusable.yml

It can be consumed by other repositories like this:    

```yaml
jobs:
  terraform:
    uses: ocean-projects/aws-scripts/.github/workflows/terraform-ci-reusable.yml@main
```