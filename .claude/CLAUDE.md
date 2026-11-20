# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A documentation-only site: the **AWS Lake Formation Best Practices Guide**, published at
<https://aws.github.io/aws-lakeformation-best-practices/> from the `aws/aws-lakeformation-best-practices`
GitHub repo. There is no application code — the deliverable is prose. Content is written for data
platform engineers, architects, and SAs who already know AWS analytics basics and need
opinionated guidance, not API reference (that lives in the public AWS docs, which pages link to
liberally).

## Commands

```bash
poetry install                       # one-time; creates .venv in-project
poetry run mkdocs serve              # live preview at http://127.0.0.1:8000
poetry run mkdocs build --strict     # THE verification gate — must exit 0
```

`--strict` turns broken internal links and nav warnings into errors. Run it after any content or
`mkdocs.yml` change; it is the closest thing this repo has to a test suite. There are no unit tests,
linters, or CI workflows — a clean `--strict` build plus visual review in `mkdocs serve` is the
whole check.

Harmless `--strict` output to ignore: an mkdocs-material 2.0 deprecation banner, and
`INFO` lines about files in `content/` that are not in `nav`.

## Structure and how a section is wired together

- `content/` is the mkdocs `docs_dir` (not `docs/` — see below).
- Each top-level topic is a folder `content/<topic>/` containing an `overview.md` plus topic pages.
  The `overview.md` explains why the topic matters and ends with an "In this section" page map.
- Three places must be updated together when adding or renaming a page:
  1. the markdown file under `content/<topic>/`
  2. the `nav:` tree in `mkdocs.yml`
  3. the topic list in `content/index.md` (for a new top-level section)
- Images live in `content/<topic>/images/`.
- SQL and other runnable samples are **inlined in the prose page**, not kept as separate files.
  See `content/auditing/querying-audit-data.md` and `content/cost-allocation/`. There is no
  `artifacts/` directory anywhere under `content/`.
- `docs/superpowers/specs/` and `docs/superpowers/plans/` hold design specs and implementation
  plans for larger content efforts, named `YYYY-MM-DD-<slug>.md`. `docs/` is **not** published.

## Writing conventions

Enabled markdown extensions (see `mkdocs.yml`): admonitions (`!!! note` / `!!! warning`),
collapsible `pymdownx.details`, mermaid diagrams via fenced ` ```mermaid ` blocks, tables,
`attr_list`, and copy/select-enabled code fences. Prefer these over hand-rolled HTML.

Pages are prose-first: short sections under `##`/`###` headings, bulleted best-practice lists
where each bullet is a standalone recommendation, and explicit links to related pages in this
guide using relative paths (`../lf-tags/basics.md`) so `--strict` can validate them.

### Scrubbing rules — apply to every example, always

Real customer or account data must never appear. Use these canonical placeholders (already used
consistently across `content/`):

| Thing | Placeholder |
|---|---|
| AWS account ID | `111122223333` (second account: `444455556666`) |
| S3 bucket | `amzn-s3-demo-bucket` |
| Access key ID | `AKIAIOSFODNN7EXAMPLE` |
| IAM principal / role IDs | `AROAEXAMPLEID`, session suffix `:EXAMPLE-SESSION` |
| Request / event IDs, `x-amz-id-2` | example UUIDs or `EXAMPLE...` |
| Customer IP addresses | `203.0.113.10` |

Keep as-is: AWS service endpoints (`athena.amazonaws.com`), regions, engine identifiers
(`platformType`, `requesterService`), and Lake Formation's `AWSLF-` session-name prefix — these
carry meaning readers need.

## Inclusive language

Use `allowlist`/`denylist`, `primary`/`replica`. Do not use `whitelist`, `blacklist`,
`master`, `slave`.

## Contribution rules that affect what you should write

- Branch off `main`; open a PR. Significant new content should start from a GitHub Issue.
- No utility *code* from outside AWS is accepted (security review requirement) — contributions
  are documentation and in-doc samples.
- Documentation is CC-BY-SA-4.0; sample code in the docs is MIT-0.
