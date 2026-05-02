# Roadmap

This document tracks two threads:

1. **Build progress** — what has been engineered inside the private `myida/ida-core` repo. These items are done; they are listed here so the public community has visibility.
2. **Open-source rollout** — the staged path from "follow only" to "fully public development".

Items marked ✅ are complete. Items marked 🔄 are in progress. Items marked ⬜ are planned.

---

## Build progress (private development inside `myida/ida-core`)

These were delivered in the closed-development period leading up to the open-source rollout. They become visible to the public when the source code is published in Phase 3 below.

### Foundation

- ✅ **W3C DID Core v1.0** — `did:adi:*` method, full document lifecycle, key rotation, deactivation
- ✅ **W3C VC Data Model v2.0** — issuance, holding, presentation, selective disclosure
- ✅ **Schema Registry** — on-chain credential schema definitions and versioning
- ✅ **Revocation Registry** — credential revocation status tracking
- ✅ **API surface** — Go 1.22 / Chi router with DID, VC, agent, and ZKP handlers
- ✅ **Portal SPA** — React + Vite + Tailwind, multi-language (i18n)
- ✅ **Mobile wallet** — React Native / Expo SDK 50, secure-store keys
- ✅ **TypeScript SDK** — dual CJS/ESM via tsup
- ✅ **Smart contracts on ADI L2** — five contracts (DIDRegistry, SchemaRegistry, RevocationRegistry, AgentTrustRegistry, ZKProofVerifier) deployed to testnet (chain `99999`)

### AI-agent identity (Phase 7)

- ✅ **Phase 7-A — ZK Identity v2** — on-chain ZK proof anchoring (zkSync Airbender), delegated proofs, indexer
- ✅ **Phase 7-B — Agent Capability Marketplace v2** — tokenised reputation, MarketplaceEscrow + ReputationBadge contracts
- ✅ **Phase 7-C — Presentation Exchange v2** — DIF PEx v2.0.0 round-trip + selective-disclosure UX
- ✅ **Phase 7-D — Mobile Wallet Marketplace + Selective Custody** — R0 + R1 capabilities
- ✅ **Phase 7-E — MCP Tool Registry + Audit-Trail Explorer + IBCT Policy editor** — capability-bound delegation across agent → sub-agent chains
- ✅ **Phase 7-F — Adjudicator Console (cut-down)** — Solidity audit closures + console scaffolding
- ✅ **Phase 7-F.2 — Adjudicator minimal close** — wallet audit ingest, adjudicator read endpoints, reputation refresher

### OSS readiness (just completed)

- ✅ Org transfer to `myida` — repo split into `myida/ida-core` (private code) and `myida/ida` (public front door)
- ✅ OSS scaffolding landed in `ida-core` — `LICENSE` (Apache 2.0), `LICENSE-docs` (CC0), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `GOVERNANCE.md`, `SECURITY.md`, `MAINTAINERS.md`, `NOTICE`, CODEOWNERS, PR + issue templates, CI workflows
- ✅ `ida-docs` landed as `docs-portal/` submodule
- ✅ IDA wordmark + logo set applied across portal
- ✅ Domain rename (`predictstreets.com` → `adid.dev`) and testnet redeploys with audit fixes

---

## Open-source rollout (public, here)

### Phase 1 — Interest collection (Weeks 1–2)

**Goal:** signal the project exists and capture contributors who want in early.

- ✅ Public front-door repo at `myida/ida`
- ✅ Discussions enabled (Announcements, Ideas, Q&A, Show & Tell)
- ✅ Apache-2.0 license + community-health files (CONTRIBUTING, CoC, SECURITY, GOVERNANCE, MAINTAINERS, NOTICE)
- ✅ Issue template for registering contributor interest
- ⬜ Pinned "Register interest" issue
- ⬜ Org profile (`myida/.github`) pointing here
- ⬜ First Announcement Discussion describing the project and the rollout plan

**Exit criteria:** rollout post is up; interest issue is pinned; we have a list of would-be contributors to invite into Phase 2.

### Phase 2 — Contributor preview (Weeks 3–6)

**Goal:** vetted contributors land code in private `ida-core`; everyone else can still follow and discuss here.

- ⬜ Invite Phase 1 respondents into `myida/ida-core` under `@myida/contributors`
- ⬜ DCO sign-off enforced; branch protection on `main`; CODEOWNERS active
- ⬜ CI green: Go API, SDK, contracts, portal, wallet
- ⬜ Standards-conformance gates green (DIF PEx v2 fixtures, on-chain typehash parity)
- ⬜ 10–15 "good first issue" candidates drafted (kept private until Phase 3)
- ⬜ Decide v0.1.0 (or first public tag) scope and cut date

**Exit criteria:** core team confident the codebase is presentable; first-tag scope frozen; "good first issue" backlog ready to publish.

### Phase 3 — Public open source (Target: T+8 weeks)

**Goal:** flip to fully public development.

- ⬜ Publish source from `ida-core` into `myida/ida` (squash-merge clean history into a `v0.1.0` initial commit)
- ⬜ Tag and publish first public release with binaries / npm artifacts
- ⬜ Enable Dependabot, CodeQL, Secret scanning
- ⬜ Publish "good first issue" backlog
- ⬜ Announce in the channels that drove Phase 1 interest

**Exit criteria:** external contributors can clone, build, and ship a PR without private access.

### Beyond v0.1.0 — Steering-committee launch (target: v1.8.0)

- ⬜ First steering-committee seats filled per [`GOVERNANCE.md`](GOVERNANCE.md)
  - Infinia Technologies (project sponsor)
  - Sovereign-government cyber-security council seat (initial outreach to UAE CSC)
  - Two community seats (elected by maintainers from active contributors)
  - One academic / standards-body seat (rotating; coordinated with W3C VC-WG and DIF)
- ⬜ First open RFC cycle on a substantive design topic
- ⬜ External audit of `AgentTrustRegistry` and `ZKProofVerifier` contracts coordinated with deployed-bytecode change policy

---

## Discussion

Anything on this roadmap is open to debate. Comment on the related [Discussion](../../discussions/categories/ideas) or open an issue if something here needs sharpening or a date.
