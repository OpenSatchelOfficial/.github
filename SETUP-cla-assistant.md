# Setup notes — cla-assistant.io for Open Satchel

This document is a one-time setup checklist. Once the public desktop-app
repository (`OpenSatchelOfficial/open-satchel` or whatever it ends up
named) is pushed to GitHub, follow these steps to wire up automated
CLA enforcement on pull requests.

This is a maintainer-only doc; it does not need to be committed to the
public repo, but lives here for reference.

## What cla-assistant does

cla-assistant.io is a free GitHub App + web service that:

1. Posts a comment on every new pull request linking to the CLA.
2. Captures the contributor's signature via GitHub OAuth.
3. Stores signatures in a private GitHub Gist or repository file.
4. Sets the PR's CLA status check to passing once signed.
5. Re-checks on every commit pushed to the PR.

## Prerequisites

- The public repo is live and you can browse it on GitHub.
- The CLA documents (`CLA-individual.md`, `CLA-corporate.md`) live in
  this `.github` repo and are linked from `CONTRIBUTING.md`. Their
  raw-content URLs will look like:
  `https://raw.githubusercontent.com/OpenSatchelOfficial/.github/main/CLA-individual.md`
- The CLAs have been **reviewed by counsel** and the "DRAFT" header
  has been removed. **Do not enable cla-assistant while the CLAs are
  marked DRAFT** — contributors would be signing a document that says
  it isn't effective.

## Steps

### 1. Sign in at cla-assistant.io

Visit https://cla-assistant.io and click "Sign in with GitHub". Use
your `JayQuan-McCleary` account (or whichever account has admin access
to the `OpenSatchelOfficial` org). Authorize the GitHub App when
prompted.

### 2. Configure the CLA for the public desktop repo

In the cla-assistant dashboard:

1. Click "Configure CLA".
2. Pick the public Open Satchel repository from the dropdown.
3. For "Where is your CLA?", paste the **raw GitHub URL** of the
   finalized (non-draft) `CLA-individual.md` file. Once Section 12 of
   the CLA references the effective date, this URL is the
   authoritative version contributors are agreeing to.
4. Optionally, add custom fields if you want contributors to provide
   extra information at signing time (e.g., a checkbox confirming
   they've read the AGPL-3.0 license). Default field set is fine.
5. Save.

### 3. Test the integration

1. From a different GitHub account (or use a colleague's), fork the
   public repo and open a tiny throwaway pull request (e.g., fix a
   typo in the README).
2. Within a few seconds, the cla-assistant bot should comment on the
   PR with a "Sign the CLA" link.
3. Click the link. The CLA text loads in a modal; sign by clicking
   "I agree" and granting the OAuth permission.
4. The bot updates the PR — the CLA status check goes from pending to
   green.
5. Close the test PR without merging.

### 4. Document the signing experience

Update `CONTRIBUTING.md` with a brief screenshot or text walkthrough of
what contributors will see when they open a PR. Reduces friction for
first-time contributors.

### 5. Corporate CLA workflow

cla-assistant primarily handles the **individual** CLA. Corporate CLAs
are typically out-of-band:

1. Corporation emails `licensing@opensatchel.dev` requesting to sign
   the Corporate CLA.
2. You email back the current `CLA-corporate.md` as a PDF (or as a
   link to the GitHub-hosted version) for their authorized
   representative to sign.
3. Once countersigned, you maintain a `CORPORATE-CLA-LOG.md`
   (private, not in this public repo) recording each Corporate CLA
   on file: corporation name, signing date, listed Authorized
   Contributors, contact.
4. When an Authorized Contributor opens a PR, you can manually
   approve their CLA status in cla-assistant's admin UI without
   requiring them to sign the individual CLA.

## Maintenance

- **CLA version updates**: when the CLA changes (e.g., after legal
  review removes "DRAFT", or when the Project entity changes from
  sole-prop to LLC), you update the document in the `.github` repo and
  cla-assistant detects the change. Existing signatures from previous
  versions can either be honored as-is or re-collected, depending on
  how material the change is. Email all prior signers if their
  consent is no longer covered by the new version.
- **Removing a contributor's signature**: only do this with their
  written consent or in response to a legal request. Their existing
  contributions remain governed by the version they signed.
- **Migrating to LLC**: when the Project's operating entity transitions
  from "JayQuan McCleary, sole proprietor" to "[Wyoming LLC name]",
  the "successors and assigns" clause in Section 1 of the CLA covers
  it automatically — no re-signing required. But update the CLA
  documents to name the new entity for future signers.

## Alternative: contributor-assistant GitHub Action (self-hosted)

If you'd prefer not to depend on the cla-assistant.io third-party
service, you can use the `contributor-assistant/github-action` Action
which runs the same logic inside your own repo's CI. Trade-offs:

- **Pro**: no third-party dependency; signatures stored in a JSON
  file in your repo; full control.
- **Con**: requires more setup (GitHub Personal Access Token, repo
  secret, workflow YAML); the signing UX is slightly less polished
  than cla-assistant.io.

For v1, cla-assistant.io is the simpler choice. Switch to the
self-hosted Action later if you outgrow it.
