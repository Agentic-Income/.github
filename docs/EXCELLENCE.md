# Excellence verification

How the Agentic Income surfaces are kept honest, what each check proves, and what is still unchecked. Scores below were measured on **2026-11-29** by running each gate against the live public endpoints. Re-measure before quoting them.

## The gates

| Gate | Checks | Measured 2026-11-29 | Proves | Does not prove |
| :--- | ---: | :--- | :--- | :--- |
| [Organization Surface Check](../.github/workflows/org-surface-check.yml) | 26 | 26 pass, 0 warn, 0 fail | The profile renders its assets, every public repo has a description, at least 3 topics and a homepage, `llms.txt` exists everywhere, MCP manifest and `tools/list` agree on names | That the repos are good, or that README images and links resolve |
| [Live Site Surface Check](../.github/workflows/site-surface-check.yml) | 29 | 29 pass, 0 warn, 0 fail | The three live sites return 200 with a title, description, parseable JSON-LD, social card, `llms.txt`, `robots.txt`, `sitemap.xml`, and MCP parity where claimed | Speed, accessibility, or visual quality |
| [MCP Contract Check](../.github/workflows/mcp-contract-check.yml) | 12 self-test cases plus a live diff | 17 tools in snapshot, 17 live: 0 breaking, 3 compatible description changes | A tool's inputs have not changed in a way that breaks a caller: removed tool, removed or retyped property, new required input, lost enum value | That a tool's output is correct, or that descriptions read well to an agent |
| [Content Truth Check](../.github/workflows/content-truth-check.yml) | 23 self-test fixtures plus a live scan | 18 sources: 0 hard, 4 soft, 0 opt-outs | Flags defined promise and social-proof phrases in repository copy and the live homepages. An unrelated negative elsewhere in the sentence does not excuse a claim. | The truth of a number or claims expressed outside the patterns |
| [Mirror Drift](../.github/workflows/mirror-drift.yml) | 5 mirror pairs | 3 readable and clean, 2 private reported UNVERIFIED; `GenInvestor` covered on content parity with `README.md` exempt | That an organisation mirror holds the same content as its source of truth, on every path except a documented exception | That a private mirror is in sync, or that the exempt file is correct |

Together that is 55 measured checks in the two original gates, plus three gates that fail on drift instead of on absence. All five are dependency-free Node, read public endpoints anonymously, and never edit anything. Hard failures exit 1; soft gaps warn and exit 0. All five run on a monthly schedule, on manual dispatch, and on pull requests that touch them.

**Drift coverage changed on 2026-11-29.** `GenInvestor` was the fifth federated mirror and the only one no gate looked at: its public storefront `README.md` is intentionally different from the canonical `README.md`, so whole-tree equality would have reported permanent drift and no one could have acted on it. It is now compared on the file set and every blob, excluding that one path. Drift in any other path fails the run and names the path. The four existing pairs still compare whole tree SHAs and are unchanged. `Agentic-Income/.github#13`.

## What the content gate found on 2026-11-29

- **Hard failures: 0.** No income promise or unsubstantiated social proof in 18 sources.
- **Fixed:** `www.agenticpassiveincome.com` printed an x402 record claiming cumulative volume, a transaction count, an active-agent count and a median ticket size, sourced to "Coinbase figures" with a source date of April 2026. No primary source existed for any of the four figures: Coinbase's own x402 documentation states only that CDP "has processed more than 100 million x402 payments across Base and Solana", and x402.org states only that the protocol "has processed millions of transactions". The figures and the unsupported source date were withdrawn; the record is now qualitative and still named and dated. `frankxai/agenticpassiveincome#86`, mirrored as `Agentic-Income/agenticpassiveincome#13`. A regression test pins the four figures out.
- **Soft, probably fine:** product prices on `www.agenticincome.ai` and the pack price list in `www.agenticpassiveincome.com/llms.txt`. A price is a statement of what something costs, not a claim; add a source marker only if you want the warning gone.

## What is not gated yet

1. **Experience:** no Lighthouse or Core Web Vitals, no axe accessibility run, no screenshot check at 1440 and 390 px, no no-JS or reduced-motion check. This needs a browser and a dependency, so it belongs in a job of its own rather than in these dependency-free gates.
2. **README depth:** the org gate reads repository metadata and `llms.txt`, not every README image and link.
3. **Output correctness:** nothing yet exercises what the MCP tools return, only their declared inputs.

## Governance gap (measured, not a recommendation to merge faster)

A gate is only as strong as the merge policy behind it. Re-checked on 2026-11-29, the position is unchanged from 2026-11-13:

- `.github` `main` is **not protected**, and the organization has **0 rulesets**. Organization-level rulesets are not available on this plan (the API answers `403`, "upgrade to GitHub Team").
- The same account authors and merges the pull requests that this document measures. #13 and the two sync pull requests below were merged that way.
- The organization does not require two-factor authentication (`two_factor_requirement_enabled: false` as the API reported it; confirm in the organization settings).

None of this was changed. These are organization settings and the decision is the owner's. The smallest useful change is one ruleset on `main` of the active public repositories: require a pull request, require these gates to pass, and require one approval from someone other than the author.

## Monthly Excellence Review

One page, one owner, once a month: the gate results, the scores, what moved, and the single decision that would raise the bar next. This document is the template. Update the measured column from a fresh run, not from memory.

## Provenance

Authored 2026-11-13. Re-measured 2026-11-29. Owned by @frankxai. Gates: `scripts/org-surface-check.mjs`, `scripts/site-surface-check.mjs`, `scripts/mcp-contract-check.mjs`, `scripts/content-truth-check.mjs`, `.github/workflows/mirror-drift.yml`. MCP snapshot: `contracts/agenticincome-mcp.snapshot.json`; accept an intended contract change with `node scripts/mcp-contract-check.mjs --write` in the same reviewed pull request. The three compatible MCP description changes measured above have **not** been accepted: that is a separate decision about how agents read those tools.
