# Contributing to Open Satchel

Thanks for your interest. The contribution policy below applies to every
repository under the `OpenSatchelOfficial` organization.

## TL;DR

- **Bug reports**: open an issue. Always welcome.
- **Feature requests**: open an issue. Always welcome.
- **Pull requests**: require a signed Contributor License Agreement
  (CLA) before they can be merged. See below.
- **Security issues**: do not open a public issue — email
  **security@opensatchel.dev**. See [SECURITY.md](SECURITY.md).

## Why we require a CLA

Open Satchel is **dual-licensed**: the Community Edition under
AGPL-3.0, with separate commercial licenses available for organizations
that need non-AGPL terms.

When you submit code to an AGPL project, your contribution is licensed
to the project on AGPL terms by default. That means the project cannot
include your code in its commercial-licensed builds without your
explicit permission. The CLA gives the project that permission while
preserving your rights as the original author of your contribution.

The CLA is a one-time signature per contributor. After signing, all
your future contributions to any Open Satchel repository are covered.

## Filing an issue

Two templates are provided in `.github/ISSUE_TEMPLATE/`:

- **Bug report** — for reproducible problems.
- **Feature request** — for proposed improvements.

Issues are read by the maintainer. Not every request will be
implemented, but every report is appreciated and informs the roadmap.

## Submitting a pull request

1. Open or comment on an issue first if the change is non-trivial.
   This avoids wasted effort if the direction isn't a fit.
2. Fork the repository and create a feature branch.
3. Make your change. Keep PRs focused — one logical change per PR.
4. Open the pull request. The CLA bot will comment with a link to
   sign the CLA via GitHub.
5. Sign the CLA. The bot updates the PR status when it sees your
   signature.
6. The maintainer reviews. Discussion may follow.
7. Once approved and CI is green, the PR is merged.

The CLA documents are in this repository:

- [CLA-individual.md](CLA-individual.md) — for individual contributors
- [CLA-corporate.md](CLA-corporate.md) — for employees contributing on
  behalf of an employer (signed by the company's authorized representative)

## What we will and won't accept

**Likely yes**: bug fixes with tests, performance improvements,
documentation corrections, accessibility improvements, additional test
coverage, well-scoped feature additions that align with the roadmap.

**Likely no**: large refactors without prior discussion, additions of
heavy dependencies, features that change the local-first architecture,
features that add network calls, sweeping style changes.

**Not accepted**: contributions that depend on copylefted code from
sources we cannot relicense, or contributions you do not have the
right to make.

## Style

Follow the conventions already in the codebase. Each repository's
`README.md` or `CLAUDE.md` documents the project-specific rules.
TypeScript uses the project's ESLint config; Rust follows `rustfmt`
defaults plus the project's Clippy lints.

## Questions

For licensing questions: **licensing@opensatchel.dev**
For contribution process questions: open an issue tagged `meta`.
For anything else: **support@opensatchel.dev**
