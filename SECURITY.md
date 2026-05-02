# Security Policy

## Supported versions

| Version  | Supported |
|----------|-----------|
| `dev` (HEAD) | Yes — receives all fixes |
| Latest tagged release | Yes — receives security fixes for 12 months |
| Older releases | Best-effort; please upgrade |

## Reporting a finding

**Do not open a public GitHub Issue for security findings.**

Send a private report to `security@infinia.ai`. PGP key is published on the
project home page when the public org transfer completes.

Please include:

1. A short description of the finding and its impact.
2. Reproduction steps (a minimal repro is ideal).
3. The affected component (API / SDK / portal / wallet / smart contract / docs).
4. Any suggested fix or mitigation.
5. Whether you would like public credit on disclosure.

We aim to:

- Acknowledge receipt within 2 business days.
- Provide a triage and severity assessment within 7 business days.
- Coordinate a fix release date with you for any finding rated medium or higher.

## Scope

In scope:

- Code in **`myida/ida-core`** (private until Phase 3) and — when published — this repository: `packages/api`, `packages/portal`, `packages/wallet`, `packages/sdk`, `packages/blockchain`.
- Smart contracts deployed under the project's official addresses (deployment manifests live at `packages/blockchain/deployments/*.json` inside `ida-core`).
- The `myida/ida-docs` repository.
- Default deployments at `adid.dev` (testing only — no live user data).
- Public content of this front-door repo (broken links, leaked secrets, supply-chain issues in CI workflows when added).

Out of scope:

- Forks, third-party deployments, or downstream packages.
- Vulnerabilities in dependencies that already have an upstream advisory; please report those upstream.
- Best-practice findings that do not establish a concrete impact (rate-limit suggestions, header recommendations, etc.).

## Smart contract findings

Smart contract findings are coordinated alongside an audit cycle. The
project's prior audits are summarised in `_workspace/phase-7-B-archive/audit_report.md`. Please specify whether the finding affects deployed
addresses on ADI testnet (chain `99999`) or applies only to source.

## Disclosure

Once a fix is shipped, we publish a GitHub Security Advisory with the
finding ID, affected versions, fix commit, and reporter credit (subject
to the reporter's preference).

Thank you for helping keep IDA users safe.
