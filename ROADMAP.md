# Roadmap

This document tracks two threads:

1. **Build progress** — the 16-sprint engineering plan from the [PRD](https://github.com/myida/ida-core/blob/main/PRD.md) (sprint plan §). Each sprint maps to concrete features with priority IDs (DID-01, VC-05, AID-08…). Items marked ✅ are complete; 🔄 are in flight; ⬜ are planned.
2. **Open-source rollout** — the staged path from "follow only" to "fully public development" published to this repo.

> Source code currently lives in `myida/ida-core` (private). It lands in this public repo at the end of **OSS Rollout — Phase 3**. Where a sprint references private repo paths (`packages/api/...`, `packages/blockchain/...`), those become visible at the same time.

## Contents

- [Build progress — by phase](#build-progress--by-phase)
  - [Phase 1 · Foundation (Sprints 1–4)](#phase-1--foundation-sprints-14)
  - [Phase 2 · Wallet & agent infrastructure (Sprints 5–8)](#phase-2--wallet--agent-infrastructure-sprints-58)
  - [Phase 3 · Portals & ecosystem (Sprints 9–10)](#phase-3--portals--ecosystem-sprints-910)
  - [Phase 4 · Advanced features & launch (Sprints 11–12)](#phase-4--advanced-features--launch-sprints-1112)
  - [Phase 5 · AI Agent Identity (Sprints 13–16 → Phase 7-A through 7-F.2)](#phase-5--ai-agent-identity-sprints-1316--phase-7-a-through-7-f2)
- [Release timeline](#release-timeline)
- [Post-MVP roadmap (v1.2+)](#post-mvp-roadmap-v12)
- [Open-source rollout (this repo)](#open-source-rollout-this-repo)
- [How to influence the roadmap](#how-to-influence-the-roadmap)

---

## Build progress — by phase

### Phase 1 · Foundation (Sprints 1–4)

> **Window:** Weeks 1–8 · **Exit:** Internal Alpha · **Status:** ✅ Complete

#### ✅ Sprint 1 — Project bootstrap & ADI blockchain setup

> **Goal:** Development environment, CI/CD, and blockchain foundation. **29 SP**.

- ✅ Monorepo structure (services, contracts, wallet, portals)
- ✅ CI/CD pipeline (lint, test, build, deploy)
- ✅ ADI blockchain local dev network
- ✅ `did:adi` method specification draft
- ✅ DID Document schema (W3C DID Core compliant)
- ✅ PostgreSQL + Redis off-chain indexing
- ✅ Go API skeleton with health endpoints
- ✅ Cryptographic key types and algorithms defined

**Delivered:** Dev environment running, ADI testnet operational, `did:adi` method spec drafted.

#### ✅ Sprint 2 — DID Registry smart contract & core DID service

> **Goal:** Create and resolve DIDs on ADI. **35 SP**.

- ✅ `DIDRegistry` smart contract — create, resolve, update, deactivate
- ✅ Contract unit tests
- ✅ DID Service: Create (DID-01), Resolve (DID-02), Update (DID-03)
- ✅ Key generation (Ed25519, secp256k1)
- ✅ DID Document validation (W3C compliance)
- ✅ Integration tests: DID create → resolve on ADI testnet

**Delivered:** DIDs can be created and resolved on ADI via the API.

#### ✅ Sprint 3 — Credential schema & VC issuance

> **Goal:** Issue verifiable credentials. **39 SP**.

- ✅ `SchemaRegistry` smart contract
- ✅ VC Service: Create Schema (VC-01), Issue Credential (VC-02)
- ✅ Credential signing (`Ed25519Signature2020`)
- ✅ Standard schemas (education, KYC, address)
- ✅ DID Auth challenge-response (DID-07)
- ✅ API Gateway with rate limiting + API key auth
- ✅ Integration tests: schema → issuance

**Delivered:** Credentials issued against schemas, signed by issuer DID.

#### ✅ Sprint 4 — VC verification & revocation

> **Goal:** Complete the credential lifecycle. **41 SP**.

- ✅ `RevocationRegistry` smart contract
- ✅ VC Service: Verify (VC-05), Revoke (VC-06), Status check (VC-10)
- ✅ Verifiable Presentation creation + verification (VC-04)
- ✅ Credential expiry handling (VC-09)
- ✅ DID key rotation (DID-05)
- ✅ End-to-end test: issue → present → verify → revoke

**Delivered:** Full credential lifecycle working end-to-end. **→ Internal Alpha.**

---

### Phase 2 · Wallet & agent infrastructure (Sprints 5–8)

> **Window:** Weeks 9–16 · **Exit:** Closed Beta · **Status:** ✅ Complete

#### ✅ Sprint 5 — Mobile wallet foundation

> **Goal:** Basic wallet with DID and key management. **35 SP**.

- ✅ React Native + Expo SDK 50 wallet project
- ✅ Wallet creation with secure key generation (WAL-01)
- ✅ Hardware-backed key storage (WAL-02) — `expo-secure-store`
- ✅ DID creation flow in wallet UI
- ✅ Onboarding screens (create / import wallet)
- ✅ Biometric authentication (WAL-06)
- ✅ Encrypted credential storage (WAL-03)
- ✅ Unit tests for wallet crypto operations

**Delivered:** Wallet creates DIDs, stores keys securely, biometric unlock works.

#### ✅ Sprint 6 — DIDComm messaging & agent framework

> **Goal:** Agent-to-agent communication infrastructure. **37 SP**.

- ✅ DIDComm v2 message envelope (AGT-01)
- ✅ Connection protocol — invitation + exchange (AGT-02)
- ✅ Message encryption (X25519 + XChaCha20-Poly1305)
- ✅ NATS for agent message routing
- ✅ Cloud agent service skeleton (AGT-05)
- ✅ Wallet DIDComm message handling
- ✅ Integration test: wallet ↔ cloud-agent messaging

**Delivered:** Agents establish connections and exchange encrypted messages.

#### ✅ Sprint 7 — Credential exchange protocols

> **Goal:** Issue and verify credentials through wallet. **41 SP**.

- ✅ Credential Offer protocol (AGT-03)
- ✅ Proof Request protocol (AGT-04)
- ✅ Wallet credential-offer acceptance flow
- ✅ Wallet proof-request response flow
- ✅ Credential listing + detail view (WAL-04)
- ✅ QR-code scanning (WAL-05) and presentation (WAL-09)
- ✅ Message mediator for offline delivery (AGT-06)

**Delivered:** Wallet receives credential offers, accepts them, responds to proof requests.

#### ✅ Sprint 8 — Wallet polish & backup

> **Goal:** Production-ready wallet. **37 SP**.

- ✅ Push notifications (WAL-10)
- ✅ Presentation history log (WAL-11)
- ✅ Encrypted cloud backup & restore (WAL-07)
- ✅ Key recovery (DID-06)
- ✅ UI/UX polish + accessibility
- ✅ Cold-start performance < 3s

**Delivered:** Wallet ready for alpha testing with backup/recovery. **→ Closed Beta.**

---

### Phase 3 · Portals & ecosystem (Sprints 9–10)

> **Window:** Weeks 17–20 · **Exit:** Open Beta · **Status:** ✅ Complete

#### ✅ Sprint 9 — Issuer portal

> **Goal:** Web portal for credential issuers. **36 SP**.

- ✅ React + TypeScript + Vite + Tailwind project
- ✅ Issuer onboarding + DID registration (ISS-01)
- ✅ Schema management — create, version, browse (ISS-02)
- ✅ Credential issuance UI (ISS-03)
- ✅ Bulk issuance via CSV (ISS-04)
- ✅ Revocation management dashboard (ISS-05)
- ✅ Issuance analytics dashboard (ISS-06)
- ✅ Issuer REST API + API key management (ISS-07)
- ✅ Webhook notifications (ISS-08)

**Delivered:** Issuers onboard, manage schemas, issue & revoke credentials via web.

#### ✅ Sprint 10 — Verifier portal

> **Goal:** Web portal for credential verifiers. **35 SP**.

- ✅ Verifier onboarding + DID registration (VER-01)
- ✅ Proof Request Builder (VER-02)
- ✅ QR-code generation (VER-03)
- ✅ Verification engine + result display (VER-04)
- ✅ Verification history + audit log (VER-05)
- ✅ Verifier REST API (VER-06)
- ✅ Trust framework configuration (VER-07)
- ✅ Webhook notifications (VER-08)
- ✅ Credential templates (VC-12)

**Delivered:** Verifiers create proof requests, verify credentials, manage trust frameworks. **→ Open Beta.**

---

### Phase 4 · Advanced features & launch (Sprints 11–12)

> **Window:** Weeks 21–24 · **Exit:** GA Release v1.0 · **Status:** ✅ Complete

#### ✅ Sprint 11 — Privacy, security & advanced features

> **Goal:** Selective disclosure, ZKP, security hardening. **45 SP**.

- ✅ BBS+ signatures for selective disclosure (VC-07)
- ✅ Zero-knowledge proof generation (VC-08)
- ✅ Wallet selective-disclosure UI
- ✅ DID deactivation for GDPR right-to-erasure (DID-04)
- ✅ Security audit + penetration testing
- ✅ Smart-contract formal review
- ✅ API security hardening (input validation, OWASP)

**Delivered:** ZKP-based selective disclosure shipped, security audit complete.

#### ✅ Sprint 12 — Integration, testing & launch prep

> **Goal:** Production readiness and public beta launch. **45 SP**.

- ✅ Universal Resolver integration for `did:adi`
- ✅ SDK packages (TypeScript dual CJS/ESM via tsup)
- ✅ API documentation (OpenAPI + developer guides on docs.adid.dev)
- ✅ Load testing
- ✅ Production infrastructure
- ✅ Monitoring dashboards (Prometheus + Grafana)
- ✅ End-to-end integration testing
- ✅ Wallet store submission

**Delivered:** Platform ready for public beta, SDKs published, wallet in app stores. **→ GA v1.0.**

---

### Phase 5 · AI Agent Identity (Sprints 13–16 → Phase 7-A through 7-F.2)

> **Window:** Weeks 25–32 · **Exit:** v1.1 · **Status:** ✅ Complete (delivered as the Phase 7 series in `ida-core`)
>
> Sprint 13–16 from the original PRD were delivered through the project's "Phase 7" workstreams — the work was scoped tighter and shipped under those labels. The mapping below preserves the original sprint goals next to the actual shipping milestones.

#### ✅ Sprint 13 — Agent DID & Trust Registry  →  Phase 7-A · ZK Identity v2

> **39 SP**. Original goal: on-chain agent identity and trust registry.

- ✅ Agent DID Document schema (`did:adi:agent:<id>`) with operator, model, capabilities
- ✅ `AgentTrustRegistry` smart contract — register, query, update, decommission (AID-08)
- ✅ Agent DID creation service (AID-01)
- ✅ Agent Card JSON schema + `.well-known/agent.json` (AID-02, AID-13) — A2A-compatible
- ✅ Agent lifecycle state machine: registered → active → suspended → decommissioned (AID-09)
- ✅ Agent decommission with cascading credential revocation (AID-18)
- ✅ Bonus from 7-A: on-chain ZK proof anchoring (zkSync Airbender), delegated proofs, indexer

**Delivered:** AI agents registered with DIDs on ADI, discovered via Agent Cards, decommissioned with full revocation. ZK Identity v2 anchored on-chain.

#### ✅ Sprint 14 — Delegation chains & capability tokens  →  Phase 7-C · Presentation Exchange v2

> **46 SP**. Original goal: human-to-agent delegation with cryptographic authorization.

- ✅ Delegation VC schema (operator → agent — scope, constraints, expiry)
- ✅ Delegation credential issuance human/org → agent (AID-03)
- ✅ IBCT compact mode: EdDSA-signed JWT for single-hop delegation (AID-05)
- ✅ IBCT chained mode: Biscuit tokens with Datalog policies for multi-hop (AID-05)
- ✅ Scope attenuation enforcement: scope can only narrow per hop (AID-16)
- ✅ Delegation chain verification service (AID-04)
- ✅ Capability attestation VC schema (AID-06)
- ✅ Wallet UI: issue / manage delegations
- ✅ Bonus from 7-C: full DIF PEx v2.0.0 round-trip (verifier builder, holder diff, BBS+ field picker, conformance fixtures)

**Delivered:** Full delegation chain from human DID → agent DID → sub-agent with scope attenuation and IBCT verification. PEx v2 conformance achieved.

#### ✅ Sprint 15 — Agent trust, reputation & protocol integration  →  Phase 7-B + 7-E

> **49 SP**. Original goal: trust scoring, MCP-I/A2A integration, agent-to-agent trust.

- ✅ Agent trust scoring algorithm — on-chain reputation from verification history, attestations, delegation validity (AID-07) — **Phase 7-B**
- ✅ Agent autonomy levels — L1 Observer / L2 Restricted / L3 Trusted / L4 Senior / L5 Delegate (AID-10)
- ✅ MCP-I integration layer — identity + delegation verification on MCP tool calls (AID-11) — **Phase 7-E**
- ✅ A2A protocol support — Agent Card serving, task lifecycle, OAuth 2.0 + DID auth (AID-12)
- ✅ Agent-to-agent trust negotiation via VC exchange (AID-15)
- ✅ Agent audit trail service: signed action logs tied to IBCTs (AID-17)
- ✅ Human-in-the-loop authorization for high-risk actions (AID-20)

**Delivered:** Agent trust scoring on-chain, MCP-I and A2A interop, full audit trail with explorer. Phase 7-B added marketplace + tokenised reputation contracts (`MarketplaceEscrow`, `ReputationBadge`).

#### ✅ Sprint 16 — Agent compliance, marketplace & v1.1  →  Phase 7-D + 7-F + 7-F.2

> **50 SP**. Original goal: compliance VCs, agent marketplace, v1.1 release.

- ✅ Compliance VC schemas — EU AI Act, safety audit, model evaluation (AID-14)
- ✅ ZK proofs for agent credentials — prove compliance without revealing details (AID-19)
- ✅ Agent Marketplace UI — browse, filter by capability/trust score/compliance, delegate — **Phase 7-D** (Mobile Wallet Marketplace + Selective Custody)
- ✅ Agent Dashboard UI — monitor delegated agents, trust scores, audit logs, revoke
- ✅ AI Agent SDK — create agent DID, accept delegation, present credentials, call MCP/A2A
- ✅ Agent protocol adapter layer — normalize MCP-I, A2A, AIP into unified IDA interface
- ✅ Load testing — agent registration throughput, IBCT verification latency
- ✅ Documentation — Agent Identity guide, SDK reference, integration tutorials
- ✅ **Phase 7-F + 7-F.2 closeout:** Adjudicator console (Solidity audit closures), wallet audit ingest, adjudicator read endpoints, reputation refresher

**Delivered:** Agent marketplace, compliance VCs, SDK published. v1.1 cut.

---

## Release timeline

```
Weeks 1-8     [Phase 1: Foundation]                            → Internal Alpha
              S1: Bootstrap + ADI                              ✅
              S2: DID Registry + Core Service                  ✅
              S3: Schema + VC Issuance                         ✅
              S4: VC Verification + Revocation                 ✅

Weeks 9-16    [Phase 2: Wallet & Agents]                       → Closed Beta
              S5: Mobile Wallet Foundation                     ✅
              S6: DIDComm + Agent Framework                    ✅
              S7: Credential Exchange Protocols                ✅
              S8: Wallet Polish + Backup                       ✅

Weeks 17-20   [Phase 3: Portals & Ecosystem]                   → Open Beta
              S9 : Issuer Portal                               ✅
              S10: Verifier Portal                             ✅

Weeks 21-24   [Phase 4: Advanced + Launch]                     → GA v1.0
              S11: Privacy (ZKP) + Security                    ✅
              S12: Integration + Launch Prep                   ✅

Weeks 25-32   [Phase 5: AI Agent Identity (delivered as Phase 7-A→F.2)]
              S13 / 7-A:  Agent DID + Trust Registry           ✅
              S14 / 7-C:  Delegation Chains + IBCT             ✅
              S15 / 7-B+E: Trust Scoring + MCP-I/A2A           ✅
              S16 / 7-D+F: Compliance + Marketplace            ✅  → v1.1

Now           [OSS Rollout]                                    🔄
              Phase 1: Interest collection                     ✅ (this repo)
              Phase 2: Contributor preview                     ⬜ (Weeks 3–6)
              Phase 3: Public open source                      ⬜ (T+8 weeks)
              Beyond v0.1.0 → v1.8.0 steering committee        ⬜
```

---

## Post-MVP roadmap (v1.2+)

From the [PRD post-MVP section](https://github.com/myida/ida-core/blob/main/PRD.md#post-mvp-roadmap-v12). Marked ⬜ (planned) — order is indicative, not committed.

### v1.2

- ⬜ Multi-device wallet sync (WAL-08)
- ⬜ Offline credential presentation (WAL-12)
- ⬜ Batch DID operations (DID-10)
- ⬜ DID Document history queries (DID-09)
- ⬜ Batch credential issuance (VC-11)
- ⬜ Protocol versioning (AGT-07)

### v1.3

- ⬜ Agent self-governance experiments (DAO-controlled agent policies)
- ⬜ Agent-to-agent autonomous commerce (crypto wallet integration)
- ⬜ Cross-chain DID resolution (interop with `did:web`, `did:key`, `did:wba`)
- ⬜ Enterprise SSO integration (SAML / OIDC bridge)
- ⬜ IoT device identity at scale
- ⬜ ANS (Agent Name Service) integration for DNS-inspired agent discovery

### v2.0

- ⬜ Governance framework and DID-method governance
- ⬜ DAO-based governance for the `did:adi` method
- ⬜ Decentralized AI Agent Marketplace with tokenized reputation
- ⬜ Agent swarm identity (collective DID for multi-agent systems)
- ⬜ Cross-protocol agent identity bridge (Fetch.ai, SingularityNET, NEAR)

---

## Open-source rollout (this repo)

### ✅ Phase 1 — Interest collection (Weeks 1–2)

**Goal:** signal the project exists and capture contributors who want in early.

- ✅ Public front-door repo at `myida/ida`
- ✅ Discussions enabled (Announcements, Ideas, Q&A, Show & Tell)
- ✅ License + community-health files (`LICENSE`, `LICENSE-docs`, `CONTRIBUTING`, `CODE_OF_CONDUCT`, `SECURITY`, `GOVERNANCE`, `MAINTAINERS`, `NOTICE`)
- ✅ Issue template for [registering interest as a contributor](../../issues/new?template=01-register-interest.yml)
- ✅ Pinned welcome issue + kick-off Announcement Discussion
- ✅ Org profile (`myida/.github`) pointing here
- ✅ Topic tags for discoverability (`decentralized-identity`, `did`, `verifiable-credentials`, `ai-agents`, `w3c`, `ssi`, `zero-knowledge-proof`, `blockchain`, `open-source`, `identity`)

### ⬜ Phase 2 — Contributor preview (Weeks 3–6)

**Goal:** vetted contributors land code in private `ida-core`; everyone else can still follow and discuss here.

- ⬜ Invite Phase 1 respondents into `myida/ida-core` under `@myida/contributors`
- ⬜ DCO sign-off enforced; branch protection on `main`; CODEOWNERS active
- ⬜ CI green: Go API, SDK, contracts, portal, wallet
- ⬜ Standards-conformance gates green (DIF PEx v2 fixtures, on-chain typehash parity)
- ⬜ 10–15 *good first issues* drafted (kept private until Phase 3)
- ⬜ Decide first public-tag scope and cut date

### ⬜ Phase 3 — Public open source (Target: T+8 weeks)

**Goal:** flip to fully public development.

- ⬜ Publish source from `ida-core` into `myida/ida` (squash-merge clean history into a `v0.1.0` initial commit)
- ⬜ Tag and publish first public release with binaries / npm artifacts
- ⬜ Enable Dependabot, CodeQL, Secret scanning
- ⬜ Publish *good first issue* backlog
- ⬜ Announce in the channels that drove Phase 1 interest

### ⬜ Beyond v0.1.0 — Steering-committee launch (target: v1.8.0)

- ⬜ Founding seats filled per [`GOVERNANCE.md`](GOVERNANCE.md):
  - Infinia Technologies (project sponsor)
  - Sovereign-government cyber-security council seat (initial outreach to UAE CSC)
  - Two community seats (elected by maintainers from active contributors)
  - One academic / standards-body seat (rotating; coordinated with W3C VC-WG and DIF)
- ⬜ First open RFC cycle on a substantive design topic
- ⬜ External audit of `AgentTrustRegistry` and `ZKProofVerifier` contracts coordinated with deployed-bytecode change policy

---

## How to influence the roadmap

Anything on this roadmap is open to debate. Three ways to push on it:

1. **For ideas and direction** — open or join a thread under [Discussions → Ideas](../../discussions/categories/ideas).
2. **For scope or priority disagreements** — write an RFC per [`GOVERNANCE.md`](GOVERNANCE.md) (a Discussion titled `RFC: <topic>`); after 7 days of public review, a maintainer accepts/defers/rejects with a written rationale.
3. **For specific bugs or tasks** *(post-Phase-3)* — open an Issue with a minimal reproduction.

Decision thresholds:

| Decision | Threshold |
|---|---|
| Routine PR merge | One maintainer approval + green CI |
| Substantive design change | RFC + maintainer simple-majority vote |
| Smart-contract change touching deployed bytecode | RFC + audit + steering-committee notice |
| License or governance change | Steering-committee unanimous |
| Adding a maintainer | Simple-majority maintainer vote |
| Removing a maintainer | Two-thirds maintainer vote OR steering-committee resolution |
