# Agentic Income ÔÇö Agent Operating Contract

Scope: All repositories under the **Agentic-Income** GitHub Organization (https://agenticincome.ai).
Brand register: `agentic-income`

## Responsible Agent Team & Governance

| Role | Assigned Owner |
| :--- | :--- |
| **Human Codeowner** | `@frankxai` |
| **Organization Steward** | `steward-wealth` |
| **Executive Seat** | CFO (Capital, Pricing & FinOps) |
| **Universal IS** | Wealth IS,Business IS |
| **Council Lead** | starlight-business,starlight-navigator,starlight-sentinel |
| **Primary Harnesses** | `Claude Code`, `Codex`, `Hermes`, `Grok` |

## Core Guardrails

1. **Think before coding.** State assumptions and surface tradeoffs. Verify file contents and branch state before writing.
2. **Surgical changes.** Touch only the files required for the active slice. Never overwrite or reset another agent's uncommitted worktree.
3. **Branch and worktree discipline.** Never push directly to `main`. Work on `agent/<harness>/<scope>` in a dedicated worktree and open a **draft** pull request first.
4. **Maker != Checker.** The harness that authors a pull request never approves or merges its own pull request.
5. **CI budget discipline.** Keep pull requests in draft until local verification (`lint`, `typecheck`, `test`, `build`) passes. Mark ready for review once.
6. **Non-waivable safety.**
   - Never commit secrets, API keys, or `.env` files.
   - Preserve repository visibility parity: never copy or mirror private repository contents into a public repository.
   - Money fails closed; no autonomous spend or paid API provisioning without explicit human approval.
   - In health and mind domains, model observations only; never diagnose or make clinical claims.

## Repository architecture (14 repositories)

The organisation has 10 active and 4 archived repositories. Active repositories fall into three classes. Human codeownership stays with `@frankxai`.

### Transferred repositories (4)

These repositories moved from `frankxai` to `Agentic-Income`; the old `frankxai/<repo>` paths redirect here. The organisation copy is the source of truth.

| Repository | Visibility | Role |
| :--- | :--- | :--- |
| `awesome-agentic-income` | `public` | Transferred; source of truth |
| `agentic-income-template` | `public` | Transferred; source of truth |
| `awesome-wealth-agent-skills` | `public` | Transferred; source of truth |
| `awesome-investor-agent-skills` | `public` | Transferred; source of truth |

### Federated mirrors (5)

The source of truth remains in `frankxai`. Do not treat the organisation copy as canonical.

| Repository | Visibility | Source of truth |
| :--- | :--- | :--- |
| `agenticincome` | `private` | `frankxai/agenticincome` |
| `agenticpassiveincome` | `private` | `frankxai/agenticpassiveincome` |
| `agentic-income-skills` | `public` | `frankxai/agentic-income-skills` |
| `affiliate-agent-skills` | `public` | `frankxai/affiliate-agent-skills` |
| `GenInvestor` | `public` | `frankxai/GenInvestor` |

**Mirror status verified 2026-11-29.** All four mirrors are tree-identical to canonical `main` at the last sync. Each was synced in its own merge-commit pull request, so the canonical head is an ancestor of the mirror and nothing was rewritten.

| Mirror | Canonical source | Sync pull request |
| :--- | :--- | :--- |
| `agenticincome` | `frankxai/agenticincome` | `Agentic-Income/agenticincome#18`, `#21`, `#22` |
| `agentic-income-skills` | `frankxai/agentic-income-skills` | `Agentic-Income/agentic-income-skills#4` |
| `agenticpassiveincome` | `frankxai/agenticpassiveincome` | `Agentic-Income/agenticpassiveincome#12` |
| `affiliate-agent-skills` | `frankxai/affiliate-agent-skills` | `Agentic-Income/affiliate-agent-skills#7` |

Do not pin a head SHA here. `frankxai/agenticincome` and `frankxai/agenticpassiveincome` land commits regularly, so a mirror lags between syncs; `agenticincome` needed three syncs on 2026-11-29 because the SSOT kept moving. The live answer is the drift check, not this table.

`agentic-income-skills` and `affiliate-agent-skills` merged with an admin override because the `mirror-read-only` ruleset blocks updates to `main`.

`GenInvestor` is not one of the four pairs in the drift check, and its mirror has not been synced: its `main` differs from canonical `frankxai/GenInvestor`. Treat it as an open parity item and sync it in its own pull request.

Dependabot runs against the mirrors because they carry the canonical `.github/dependabot.yml`, and its pull requests reopen the drift the sync just closed. Close them on sight; dependency updates belong in the source of truth. Dependabot pull requests `Agentic-Income/agenticincome#19` and `#20` were closed for that reason on 2026-11-29.

The push-time sync (`org-mirror.yml` in the product repository) records a skip and passes when `ORG_MIRROR_TOKEN` is unset, so it cannot be relied on to report a lagging mirror. [`.github/workflows/mirror-drift.yml`](workflows/mirror-drift.yml) is the independent check: it compares the `main` tree SHA of the four pairs above every day and fails on a confirmed mismatch. A private mirror returns 404 to that public-API job, so such a pair is reported UNVERIFIED, never as in sync; `agenticincome` and `agenticpassiveincome` are in that set today.

A mirror `main` carries a merge commit on top of the canonical history, so its head SHA differs from canonical even when the tree matches; the canonical commits themselves are shared, not re-created. Keep org mirrors read-only (`frankxai/agentic-ops-hub#364`); do not edit them as part of `.github` governance changes.

### Governance

| Repository | Visibility | Role |
| :--- | :--- | :--- |
| `.github` | `public` | Organisation profile, community health files, agent contract, and reusable CI |

### Archived repositories (4)

Retired under the `20261018` naming pass and kept read-only. New work belongs in the active repository with the same base name.

| Archived repository | Superseded by |
| :--- | :--- |
| `agentic-income-template-retired-20261018` | `agentic-income-template` |
| `awesome-agentic-income-retired-20261018` | `awesome-agentic-income` |
| `awesome-investor-agent-skills-retired-20261018` | `awesome-investor-agent-skills` |
| `awesome-wealth-agent-skills-retired-20261018` | `awesome-wealth-agent-skills` |

Built on SIP
