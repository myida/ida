<p align="center">
  <strong>IDA — Identity for the AI Age</strong>
</p>

<p align="center">
  <em>Open-source, W3C-conformant decentralized identity with first-class AI-agent identity, on-chain trust scoring, and capability-bound delegation chains.</em>
</p>

<p align="center">
  <a href="LICENSE"><img alt="Code license" src="https://img.shields.io/badge/code-Apache%202.0-blue"></a>
  <a href="LICENSE-docs"><img alt="Docs license" src="https://img.shields.io/badge/docs-CC0--1.0-lightgrey"></a>
  <img alt="Standards" src="https://img.shields.io/badge/standards-W3C%20DID%20%C2%B7%20VC%C2%B7%20DIF%20PEx%202-success">
  <img alt="Status" src="https://img.shields.io/badge/status-pre--release-orange">
  <a href="../../discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-join-purple"></a>
</p>

---

> **This repo is the community front door.** Source code currently lives in `myida/ida-core` (private) and will be published here in **Phase 3** of our staged rollout. ⭐ Star to follow, [open a Discussion](../../discussions) for ideas, or [register interest as a contributor](../../issues/new?template=01-register-interest.yml).
>
> See [`ROADMAP.md`](ROADMAP.md) for the full 16-sprint build plan with what's already shipped vs. what's coming next.

## Contents

- [Vision](#vision)
- [Problem & solution](#problem--solution)
- [What IDA ships](#what-ida-ships)
- [Architecture](#architecture)
- [Trust model](#trust-model)
- [Use cases](#use-cases)
- [Standards we anchor on](#standards-we-anchor-on)
- [Goals & success metrics](#goals--success-metrics)
- [Get involved](#get-involved)
- [Open governance](#open-governance)
- [Licensing](#licensing)

---

## Vision

Restore the original promise of the internet as a decentralized, open, and trust-enabled network by giving users — *and AI agents* — full sovereignty over their digital identities, credentials, and personal data.

## Problem & solution

**The problem.** The internet has no native identity layer. Identity is mediated by a small number of centralized providers, which produces silos, vendor lock-in, breaches, and fraud. As autonomous AI agents start signing contracts, executing payments, and operating on citizen and corporate data on behalf of humans and organisations, every action they take is unattributable: there is no verifiable answer to *who authorized this*, *under what scope*, *and for how long*. Without a delegation chain that survives a court of law, every misuse becomes a regulatory blind spot.

**The solution.** A blockchain-based decentralized-identity platform that provides:

- Self-sovereign identity management through [W3C DID standards](https://www.w3.org/TR/did-core/)
- [Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/) issuance, storage, presentation, and verification
- Digital wallets and agents for end-user credential management
- A trust model connecting Issuers, Holders, and Verifiers
- Privacy-preserving selective disclosure ([BBS+](https://identity.foundation/bbs-signature/draft-irtf-cfrg-bbs-signatures.html)) and zero-knowledge proofs
- First-class DID identity for AI agents with verifiable delegation chains
- Agent capability attestation and trust scoring on-chain
- Interoperability with [MCP](https://modelcontextprotocol.io/), [A2A](https://a2a-protocol.org/latest/specification/), and emerging agent protocols

## What IDA ships

| Capability | Detail |
|---|---|
| **Agent DIDs** | [W3C DID Core v1.0](https://www.w3.org/TR/did-core/) with first-class AI-agent identity (`did:adi:agent:<id>`). Every agent has a DID, a key set, and a controller chain. |
| **Trust scoring** | On-chain `AgentTrustRegistry` aggregates verifier attestations into a queryable trust score. ERC-8004-inspired. |
| **Autonomy ladder** | Five tiers (L1 Observer → L5 Delegate). Capability scope and risk grow with the level; only L5 may issue further delegations. |
| **Identity-Bound Capability Tokens (IBCT)** | Scope-restricted, time-bounded, replay-safe delegation. Compact JWT for single-hop, chained [Biscuit](https://www.biscuitsec.org/) tokens with Datalog policies for multi-hop. |
| **Verifiable Credentials** | [W3C VC Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/) with JSON-LD + JWT proof formats. Issuer, schema, revocation, and selective-disclosure surfaces. |
| **Presentation Exchange v2** | [DIF PEx v2.0.0](https://identity.foundation/presentation-exchange/spec/v2.0.0/) round-trip — verifier builder, holder diff, BBS+ field picker, conformance fixtures. |
| **Zero-Knowledge Identity** | On-chain ZK proof anchoring (zkSync Airbender on ADI). Selective disclosure of age, residency, citizenship without revealing identity. |
| **DIDComm v2 messaging** | Encrypted agent-to-agent transport (X25519 + XChaCha20-Poly1305). Pairwise connections, credential offer / proof request protocols. |
| **Mobile wallet** | Hardware-backed key storage, biometric unlock, encrypted credential storage, QR-code presentation flows, encrypted backup & recovery. |
| **Issuer + Verifier portals** | Web portals for schema management, bulk issuance, proof-request building, verification engine, trust-framework configuration. |
| **Standards posture** | W3C DID Core, W3C VC Data Model 2.0, DIF DIDComm v2, DIF Presentation Exchange v2, MCP-I, A2A, ERC-8004, EU AI Act-aligned. |

A row-by-row functional-requirement list (DID-01 … DID-10, VC-01 … VC-12, WAL-01 … WAL-12, AGT-01 … AGT-07, AID-01 … AID-20, ISS-01 … ISS-08, VER-01 … VER-08) lives in the [PRD inside `ida-core`](https://github.com/myida/ida-core/blob/main/PRD.md) and lands in this repo with the source publish in Phase 3.

## Architecture

```
+------------------+  +------------------+  +------------------+  +------------------+
|  Holder Wallet   |  |  Issuer Portal   |  | Verifier Portal  |  |  AI Agent SDK    |
|  (Mobile/Web)    |  |  (Web App)       |  | (Web App)        |  |  (MCP / A2A)     |
+--------+---------+  +--------+---------+  +--------+---------+  +--------+---------+
         |                     |                     |                     |
         v                     v                     v                     v
+------------------------------------------------------------------------------------+
|                        IDA Platform API Gateway                                    |
+------------------------------------------------------------------------------------+
         |                     |                     |                     |
         v                     v                     v                     v
+------------------+  +------------------+  +------------------+  +------------------+
|  DID Service     |  |  VC Service      |  |  Agent Service   |  | AI Agent Identity|
|  Create/Resolve  |  |  Issue/Verify    |  |  DIDComm v2      |  |  Agent DID Mgmt  |
|  Update/Deact.   |  |  Revoke/Status   |  |  Mediation       |  |  Delegation/IBCT |
|  Key Mgmt        |  |  Schema Mgmt     |  |                  |  |  Trust Scoring   |
+--------+---------+  +--------+---------+  +--------+---------+  +--------+---------+
         |                     |                     |                     |
         v                     v                     v                     v
+------------------------------------------------------------------------------------+
|                          ADI L2 Blockchain (zkSync Airbender)                      |
|  +---------------+  +----------------+  +-----------------+  +------------------+  |
|  | DIDRegistry   |  | SchemaRegistry |  | RevocationReg.  |  | AgentTrustReg.   |  |
|  | (Solidity)    |  | (Solidity)     |  | (Solidity)      |  | + ZKProofVerifier|  |
|  +---------------+  +----------------+  +-----------------+  +------------------+  |
+------------------------------------------------------------------------------------+
         |
         v
+------------------------------------------------------------------------------------+
|         Decentralized Storage (IPFS / ADI Storage)                                 |
|         DID Documents · Credential Schemas · Revocation Lists · Agent Cards        |
+------------------------------------------------------------------------------------+
```

**ADI L2** is zkSync Airbender-compatible. Mainnet chain id `8400`, testnet chain id `99999`. Five contracts ship with deterministic addresses; deployment manifests are tracked in `packages/blockchain/deployments/*.json`.

**Stack at a glance:** Go 1.22 / Chi for the API · React + Vite + Tailwind for the portal · React Native + Expo SDK 50 for the wallet · Solidity 0.8.24 + Hardhat + OpenZeppelin v5 for contracts · TypeScript SDK with dual CJS/ESM via tsup · PostgreSQL + Redis off-chain · NATS for agent message routing.

A more detailed architecture write-up (sequence diagrams, contract interaction maps, RBAC matrix) lives in the docs site:

- 🌐 **Docs:** https://docs.adid.dev
- 🌐 **Live testnet portal:** https://adid.dev

## Trust model

IDA implements a Web of Trust connecting six primary roles:

| Role | Responsibility |
|---|---|
| **Subject** | Entity (person, org, IoT device) about which verifiable claims are made |
| **Holder** | Holds VCs in a wallet, generates Verifiable Presentations for Verifiers (typically the Subject, but can differ — e.g. a parent holding a child's credentials) |
| **Issuer** | Trusted entity (university, government, employer) that asserts claims about Subjects by signing and issuing VCs |
| **Verifier** | Relying party that cryptographically verifies presentations without contacting the Issuer at presentation time |
| **AI Agent** | Autonomous software entity with its own DID, holding delegation VCs from a human/org principal, acting within an attenuated scope |
| **Agent Operator** | Human or organisation accountable for an AI agent's actions; issues delegation credentials and sets policy |

The **ADI blockchain** is the verifiable data registry — it stores DID Documents, public keys, credential schemas, revocation registries, and the agent trust registry. Verifiable Credentials themselves are *never* stored on-chain.

## Use cases

A small selection — the [full set in the PRD](https://github.com/myida/ida-core/blob/main/PRD.md#8-use-case-scenarios) covers education transcripts, finance KYC reuse, healthcare records, retail address verification, and IoT device identity. The agent-centric scenarios are the differentiators:

### AI agent — delegated commerce

A user deploys a personal shopping agent and issues a scoped delegation VC: *"purchase groceries · max $200/week · merchants: FreshMart, OrganicCo"*. The agent receives its own `did:adi:agent:<id>`, presents its Agent Card + delegation VC to the merchant, completes the purchase, and the transaction is logged with an IBCT linking *user DID → delegation → agent DID → action*. The user can revoke the agent's delegation at any time from their wallet.

### AI agent — multi-agent orchestration

An enterprise deploys three agents — `DataCollector`, `Analyzer`, `ReportWriter` — each with its own DID. `DataCollector` is delegated read-access to a survey API; it sub-delegates a *narrower* scope to `Analyzer` (scope can only attenuate, never widen). The chained delegation `Org → DataCollector → Analyzer` is verified by the API at request time. Every action ends up in an on-chain audit trail tying the action to the human who authorized it.

### AI agent — EU AI Act compliance

A high-risk healthcare-triage agent is registered on IDA. An auditor issues compliance VCs (*"EU AI Act Conformity Assessment: PASSED", "Bias Audit: 2026-03-01"*). When a hospital's verifier challenges the agent, the agent presents a **ZK proof** — *"I am EU AI Act compliant"* — without revealing the underlying audit report. If the model is updated, old compliance VCs are revoked and a fresh assessment is required.

### AI agent — decentralized agent marketplace

Agents register on the IDA Agent Marketplace with their Agent Cards and capability VCs. Users browse by capability, trust score, and compliance status; delegate via VC; rate the agent on completion. Ratings update the trust score on-chain, visible to future delegators.

## Standards we anchor on

### Identity, credentials, messaging

- [W3C DID Core v1.0](https://www.w3.org/TR/did-core/)
- [W3C Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/)
- [DIF DIDComm Messaging v2](https://identity.foundation/didcomm-messaging/spec/)
- [DIF Presentation Exchange v2.0.0](https://identity.foundation/presentation-exchange/spec/v2.0.0/)
- [BBS+ Signatures](https://identity.foundation/bbs-signature/draft-irtf-cfrg-bbs-signatures.html)
- [Hyperledger Aries](https://www.hyperledger.org/projects/aries) (interoperability target)

### AI-agent identity

- [DIF Trusted AI Agents Working Group](https://identity.foundation/working-groups/trusted-agents.html)
- [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) and MCP-I (Identity profile)
- [Google A2A Protocol](https://a2a-protocol.org/latest/specification/)
- [AIP — Agent Identity Protocol](https://arxiv.org/abs/2603.24775)
- [ERC-8004 — Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004) (inspiration for the on-chain trust registry)
- [IETF Agent Name Service draft](https://www.ietf.org/archive/id/draft-narajala-ans-00.html)
- [Agentic AI Foundation (AAIF)](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)
- [W3C AI Agent Protocol Community Group](https://www.w3.org/community/agentprotocol/)
- [Agentic Trust Framework](https://agentictrustframework.ai/)
- [WEF — AI Agents in Action](https://www.weforum.org/publications/ai-agents-in-action-foundations-for-evaluation-and-governance/)

### Regulation & compliance

- [EU AI Act (Regulation 2024/1689)](https://artificialintelligenceact.eu/high-level-summary/) — high-risk system compliance by **August 2026**
- eIDAS 2.0 — alignment with EU digital identity regulation
- GDPR — right-to-be-forgotten via DID deactivation, data minimization
- NIST 800-63-3 — assurance levels

## Goals & success metrics

| # | Goal | Description |
|---|---|---|
| G1 | User Sovereignty | Users (and agents) fully own and control their digital identity — no central authority |
| G2 | Interoperability | W3C DID and VC standards compliance for cross-platform portability |
| G3 | Privacy by Design | Selective disclosure via BBS+, zero-knowledge proofs, minimal data sharing |
| G4 | Trust Establishment | Verifiable trust chain between Issuers, Holders, Verifiers, and AI agents |
| G5 | Developer Ecosystem | SDKs and APIs that let third parties integrate without reading the source |
| G6 | Scalability | Support millions of DIDs and VC operations on the ADI L2 |

| Metric | Target (6 months) | Target (12 months) |
|---|---|---|
| Registered DIDs | 10,000 | 100,000 |
| VCs issued | 50,000 | 500,000 |
| Verification transactions | 100,000 | 1,000,000 |
| Registered Issuers | 50 | 500 |
| Registered Verifiers | 100 | 1,000 |
| API response time (p95) | < 500ms | < 200ms |
| Wallet app rating | 4.0+ | 4.5+ |

## Get involved

| If you want to… | Do this |
|---|---|
| Follow the project | ⭐ Star this repo |
| Discuss design or ask questions | [Open a Discussion](../../discussions) |
| Be invited to private contributor preview | [Register interest](../../issues/new?template=01-register-interest.yml) |
| Report a security concern | See [`SECURITY.md`](SECURITY.md) (do *not* file public issues) |
| Understand how decisions are made | Read [`GOVERNANCE.md`](GOVERNANCE.md) |
| See what's shipped and what's next | Read [`ROADMAP.md`](ROADMAP.md) |
| Read the contributor flow we'll enforce post-Phase-3 | Read [`CONTRIBUTING.md`](CONTRIBUTING.md) |

External links:

- 🌐 **Live testnet portal** — https://adid.dev
- 📚 **Docs** — https://docs.adid.dev
- 🏛 **Org profile** — https://github.com/myida
- 🔭 **PRD (in private repo)** — https://github.com/myida/ida-core/blob/main/PRD.md *(visible to invited contributors in Phase 2)*

## Open governance

IDA is governed in the open. The full governance model — roles, RFC process, decision thresholds, and the founding steering-committee composition — lives in [`GOVERNANCE.md`](GOVERNANCE.md). Founding seats include the project sponsor (Infinia Technologies), a sovereign-government cyber-security council seat (initial outreach to UAE CSC), two community seats, and a rotating standards-body seat coordinated with W3C VC-WG and DIF.

## Licensing

- Source code: [Apache License 2.0](LICENSE)
- Documentation prose: [CC0 1.0 Universal](LICENSE-docs)
- Attribution + dependencies: [`NOTICE`](NOTICE)

---

<p align="center">
  <em>IDA is Identity for the AI Age — open-source, sovereign-friendly, standards-anchored.</em>
</p>
