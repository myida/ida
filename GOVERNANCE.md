# Governance

IDA is an open-source project. This document describes how decisions are
made and how someone earns the ability to make them.

## Roles

### Contributor
Anyone who submits a PR, an issue, a doc change, or a translation. No
nomination needed; the act of contributing is enough.

### Triager
A contributor with `triage` permission on the GitHub repository. Helps
label issues, request changes on PRs, and run the release-readiness
checklist. Nominated by any maintainer; activated on simple-majority
maintainer vote.

### Maintainer
A contributor with write access to the repository. Reviews and merges
PRs, sets the project roadmap, and votes on governance. Nominated by an
existing maintainer after the candidate has merged 5+ non-trivial PRs.
Activated on simple-majority maintainer vote.

### Steering Committee (founding committee at v1.8.0 release)

The steering committee sets long-range direction (release cadence,
license posture, partnerships, security policy). Founding seats:

- Infinia Technologies (project sponsor)
- One sovereign-government cyber-security council seat (open invitation;
  initial outreach to UAE CSC per the v1.8 launch plan)
- Two community seats (elected by maintainers from active contributors)
- One academic / standards-body seat (rotating; coordinated with W3C VC-WG and DIF)

Steering decisions are by simple majority; ties go to the project
sponsor seat.

## Decision-making

| Decision | Threshold |
|---|---|
| Routine PR merge | One maintainer approval + green CI |
| Substantive design change | RFC + maintainer simple-majority vote |
| Smart-contract change touching deployed bytecode | RFC + audit + steering-committee notice |
| License or governance change | Steering-committee unanimous |
| Adding a maintainer | Simple-majority maintainer vote |
| Removing a maintainer | Two-thirds maintainer vote OR steering-committee resolution |

## RFC process

Substantive changes (new on-chain primitives, breaking API changes,
license posture) go through a lightweight RFC:

1. Open a `discussion` titled `RFC: <topic>`.
2. After 7 days of public review, a maintainer either accepts (with the
   feedback addressed), defers, or rejects with a written rationale.
3. The RFC document is committed under `_workspace/RFC-NNN-<slug>.md` if
   accepted; the discussion stays as the public record.

## Releases

- Versioning: SemVer (`MAJOR.MINOR.PATCH`).
- Tagged releases are cut from `main`. `dev` is the integration branch.
- Each tag carries a CHANGELOG entry and a GitHub Release with binaries
  / npm artifacts where applicable.

## Communication

| Channel | Use |
|---|---|
| GitHub Issues | Bug reports, concrete tasks |
| GitHub Discussions | Design, questions, RFC drafts |
| `opensource@infinia.ai` | Governance, partnerships, press |
| `security@infinia.ai` | Vulnerability reports (see `SECURITY.md`) |
| `conduct@infinia.ai` | Code-of-Conduct reports |

## Attribution

Project ownership and copyright are held collectively by the
contributors. Code is licensed under the Apache License 2.0; documentation
under CC0 1.0. Individual contributors retain their copyright and grant
the licenses described in `CONTRIBUTING.md` (Developer Certificate of Origin).
