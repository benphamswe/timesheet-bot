# Development

Set up a working copy and know where things are.

## Environment

- Dev container: `.devcontainer/devcontainer.json` (Python 3.13 image, Node
  LTS, git). It does not install Terraform or the AWS CLI yet.
- Required tools: `terraform`, `aws` CLI, `pre-commit`.
- AWS access is read-only. Use only the credentials already in your session,
  and never widen them or assume another role.

## Repository map

| # | Path | Content |
| --- | --- | --- |
| 01 | `01-platform-landing-zone/` | Organization, network, identity, logging, state |
| 02-07 | `<NN>-<domain>-infrastructure/` | `<system>/<layer>/envs/<env>/` |
| 98 | `docs/` | Architecture, project facts, decisions, plans, runbooks |
| 99 | `99-terraform-modules/` | Reusable modules |
| — | `scripts/` | Repository scripts |
| — | `_template/` | Terraform files shared by every layer |
| — | `.claude/` | Agent rules, hooks, skills |

Full layout and open questions: [`README.md`](README.md) and
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Validate a change

```bash
terraform fmt -check -recursive
terraform validate
pre-commit run --all-files
```

`terraform plan` is allowed. `terraform apply` runs only in the pipeline.
