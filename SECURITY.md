# Security

This repository is private. Security rules for changes are in
[`.claude/rules/security.md`](.claude/rules/security.md).

## Reporting a security issue

Reporting contact: not defined yet.

Until one exists:

- Do not put the report in an issue, pull request, commit message or chat that
  leaves the organization.
- Do not paste credentials, account IDs or project details into any external
  service.

## If a secret is exposed

A credential printed to chat, a log or a file counts as compromised.

1. Revoke it first.
2. Remove it from the file and from git history.
3. Report it to the platform team.

## Scope

- Terraform code and pipeline configuration in this repository.
- Documents under `docs/`, which include account IDs.
