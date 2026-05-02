# Contributing to IDA

Thank you for your interest in IDA (Infinia Decentralized Identity). The project is developed in the open under **Apache 2.0** (code) + **CC0 1.0** (docs); contributions of every size are welcome — bug reports, code, docs, standards review, security disclosures, governance.

## Where contributions go right now

This repository (`myida/ida`) is the community **front door**. The active codebase currently lives in `myida/ida-core` (private) and will be published here in stages — see [`ROADMAP.md`](ROADMAP.md).

What you can do **today**:

- ⭐ **Star** this repo to follow updates
- 💬 [**Open a Discussion**](../../discussions) for ideas, design questions, or use cases
- ✋ [**Register interest as a contributor**](../../issues/new?template=01-register-interest.yml) — share your focus area and we will invite you into Phase 2
- 🐛 **Report a security concern** about anything already public — see [`SECURITY.md`](SECURITY.md)

What is **not yet possible**: code PRs against this repo, because there is no source here to patch. Hold those until Phase 3 lands the source.

---

The rest of this document describes the rules we will enforce on the public codebase from Phase 2 onward. They are written down now so contributors invited into the private preview already know the conventions. They mirror the contributing guide that lives inside `ida-core` today.

## Quick start (Phase 2+)

1. Fork the repo and create a topic branch from `dev`:
   ```sh
   git checkout -b feature/<short-name> dev
   ```
2. Make your change with tests (see [Testing](#testing) below).
3. Sign your commit with the [Developer Certificate of Origin](#developer-certificate-of-origin):
   ```sh
   git commit -s -m "feat(scope): <one-line summary>"
   ```
4. Push and open a Pull Request against `dev`. CI must pass.
5. A maintainer reviews; we aim for first feedback within 5 business days.

The release pipeline merges `dev → main` after a stability soak. Production tags are cut from `main` only.

## What you can contribute

| Type | Where |
|---|---|
| Bug fixes | open an Issue first if non-trivial; PRs welcome once code is public |
| New features | open a [GitHub Discussion](../../discussions) first to align |
| Documentation | `myida/ida-docs` (separate repo); same DCO + PR flow |
| Smart-contract changes | requires `@myida/security` review + a fresh audit |
| Standards work | `_workspace/` design docs + a Discussion thread |
| Translations / locales | `packages/{portal,wallet}/public/locales/` (when source is public) |

## Developer Certificate of Origin

We use the [DCO](https://developercertificate.org/) instead of a CLA. Every commit must be signed off:

```sh
git commit -s -m "your message"
```

The sign-off is a one-line trailer added to your commit message:
`Signed-off-by: Your Name <your.email@example.com>`. By signing off you attest that you wrote the code or have the right to contribute it under the project's licenses (Apache 2.0 / CC0 1.0).

## Project structure (when source is published)

| Package | Path | Language | Notes |
|---|---|---|---|
| API | `packages/api/` | Go 1.22 | Chi router, pgx, Redis |
| Portal | `packages/portal/` | TypeScript / React | Vite + Tailwind |
| Wallet | `packages/wallet/` | TypeScript / React Native | Expo SDK 50 |
| SDK | `packages/sdk/` | TypeScript | tsup dual CJS/ESM |
| Contracts | `packages/blockchain/` | Solidity 0.8.24 | Hardhat + OpenZeppelin v5 |

## Building locally (when source is published)

```sh
# Full stack via Docker Compose
make dev

# Individual packages
cd packages/api      && go build ./cmd/server
cd packages/portal   && npm run dev
cd packages/sdk      && npm run build
cd packages/blockchain && npx hardhat compile
```

## Testing

A PR must keep all of these green:

```sh
# Go API
cd packages/api && go build ./... && go vet ./... && go test ./...

# SDK
cd packages/sdk && npm test && npm run build

# Smart contracts
cd packages/blockchain && npx hardhat test

# Portal
cd packages/portal && npx vite build

# Wallet
cd packages/wallet && npx tsc --noEmit && npm test
```

Unit-test coverage targets: ≥80% for Go services, ≥85% for new Solidity code, ≥80% for SDK and wallet.

## Coding standards

- **Go**: `gofmt`, `go vet`, `golangci-lint run` (config in repo root)
- **TypeScript**: `eslint`, `prettier` (configs per package)
- **Solidity**: `solhint contracts/**/*.sol`; OpenZeppelin v5 patterns; always `ReentrancyGuard` on state-mutating external paths
- **Commits**: Conventional Commits prefix (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `ci:`)

## Standards conformance

Code in `pkg/credential/pex/`, `pkg/zkp/`, and contract code must pass the standards-conformance gates (DIF PEx v2 fixtures under `packages/api/pkg/credential/pex/testdata/dif/`, the on-chain typehash parity tests, etc.). Adding a new credential schema or DIDComm message shape requires referencing the relevant W3C / DIF spec section in the PR description.

## Security

DO NOT open public issues for security vulnerabilities. See [`SECURITY.md`](SECURITY.md) for the disclosure process. Trusted reports within scope are eligible for the public credit list and (for substantive finds) a bounty per the program terms.

## Governance

Project governance is documented in [`GOVERNANCE.md`](GOVERNANCE.md). Substantive design changes go through the lightweight RFC process (`_workspace/RFC-NNN-*.md`); routine fixes do not.

## Code of Conduct

Participation is governed by [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) (Contributor Covenant 2.1). Report violations to `conduct@infinia.ai`.

## Questions?

- Open a [GitHub Discussion](../../discussions) for design or direction
- Open an [Issue](../../issues) for a concrete bug — once the source is public
- Email `opensource@infinia.ai` for governance, partnership, or media
