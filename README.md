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

## This repo is the community front door

Code currently lives in **`myida/ida-core`** (private) and will be published here in stages. Today this repo is where you:

- ⭐ **Star** to follow the project
- 💬 [**Open a Discussion**](../../discussions) — Ideas, Q&A, Show & Tell
- ✋ [**Register interest as a contributor**](../../issues/new?template=01-register-interest.yml) — we'll reach out as Phase 2 invites go out

See [`ROADMAP.md`](ROADMAP.md) for what's shipped, what's next, and how the source code lands here.

## Why IDA

Autonomous AI agents are signing contracts, executing payments, and operating on citizen and corporate data on behalf of humans, organisations, and governments. Without **decentralized identity**, a **traceable delegation chain**, and a **sovereign trust registry**, every agent action is an unattributable credential — and every misuse is a regulatory blind spot.

IDA gives every agent a verifiable identity, every delegation a cryptographic chain, and every nation a trust registry it can govern.

## What IDA ships

| Capability | Detail |
|---|---|
| **Agent DIDs** | W3C DID Core v1.0 with first-class AI-agent identity. Every agent has a DID, a key set, and a controller chain. |
| **Trust scoring** | On-chain `AgentTrustRegistry` aggregates verifier attestations into a queryable trust score. |
| **Autonomy ladder** | Five tiers (L1 Observer → L5 Delegate). Capability scope and risk grow with the level; only L5 may issue further delegations. |
| **Identity-Bound Capability Tokens (IBCT)** | Scope-restricted, time-bounded, replay-safe delegation across `agent → sub-agent` chains. |
| **Verifiable Credentials** | W3C VC Data Model v2.0 with JSON-LD + JWT proof formats. Issuer, schema, revocation, and selective-disclosure surfaces. |
| **Presentation Exchange v2** | DIF PEx v2.0.0 round-trip — verifier builder, holder diff, BBS+ field picker, conformance fixtures. |
| **Zero-Knowledge Identity** | On-chain ZK proof anchoring (zkSync Airbender on ADI). Selective disclosure of age, residency, citizenship without revealing identity. |
| **Standards** | W3C DID Core, W3C VC Data Model 2.0, DIF DIDComm v2, DIF Presentation Exchange v2, MCP-I, A2A. |

Architecture, package layout, and full build instructions will land here when the source is published. Deployments target the **ADI L2** (zkSync Airbender-compatible; chain id `8400` mainnet, `99999` testnet).

## Get involved before the code lands

| If you want to… | Do this |
|---|---|
| Follow the project | ⭐ Star this repo |
| Discuss design or ask questions | [Open a Discussion](../../discussions) |
| Be invited to private contributor preview | [Register interest](../../issues/new?template=01-register-interest.yml) |
| Report a security concern about something already public | See [`SECURITY.md`](SECURITY.md) |
| Understand how decisions are made | Read [`GOVERNANCE.md`](GOVERNANCE.md) |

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
