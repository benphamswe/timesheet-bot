# Contributing

How to change this repository. The repository is private and holds a draft
skeleton: folders and documents, no Terraform resources yet.

## Before you start

- Read [`docs/architecture/00-overview.md`](docs/architecture/00-overview.md).
- Items marked proposed in the architecture are not accepted decisions.
  Accepted choices are in [`docs/decisions/`](docs/decisions/README.md).
- Work for more than one session needs one plan in `docs/plans/active/`; see
  [`docs/WORKFLOW.md`](docs/WORKFLOW.md).

## Branches and commits

- One branch per work item: `feature/<id>`.
- Never push to `main`. A hook (`.claude/hooks/block-push-on-main.sh`) blocks
  `git push` while the working directory is on `main`.
- The commit subject follows the style already in the repository log.

## Terraform changes

- Run `terraform plan` locally if you need to. Never run `terraform apply`,
  `destroy`, `import` or `state` from a local machine; the pipeline does that.
- Every `provider "aws"` block sets `allowed_account_ids`.
- Account IDs come from [`docs/project/accounts.md`](docs/project/accounts.md)
  and appear nowhere else.
- Role and policy changes go in the code of the layer that owns them.
- Do not commit `.tfstate`, `.tfplan` or `*.tfvars` that hold secrets.

## Secrets and sensitive data

- No credentials, tokens, keys or connection strings in any file.
- No root account emails.
- Application secrets live in AWS Secrets Manager or SSM Parameter Store.
- Mark every Terraform output that carries a secret `sensitive = true`.

## Documentation

- All documents go under `docs/`; see
  [`.claude/rules/docs-location.md`](.claude/rules/docs-location.md) for the
  folder for each kind.
- Write in American English. Code comments explain only what the code cannot.
- Do not publish documents or artifacts outside this repository.

## Checks

Install the commit hooks once per clone:

```bash
pip install pre-commit
pre-commit install
```

They run whitespace and YAML checks, `terraform fmt`, `terraform validate` and
a secret scan on staged files.
