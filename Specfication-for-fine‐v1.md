# Barei On-Chain — Tron USDT laundering screener

## Problem Statement

An investigator or compliance officer in Cambodia who is handed a Tron wallet has no affordable way to answer three questions in one place: *how risky does this wallet look*, *where did the money come from and go*, and *can I defend that judgement in writing*. Incumbent tools are enterprise-priced and output opaque scores; manual tracing takes days. Worse, existing free data is unusable without provenance: the seed addresses a well-meaning analyst copies from a report may not even be valid addresses, and a score without a labelled entity behind it means nothing.

## Solution

A self-hosted tool over Tron USDT that ingests a bounded slice of TRC-20 transfers around sanctions- and freeze-listed seeds, scores every wallet with a model whose features include the outputs of a six-rule baseline, traces fund flows hop by hop, and exports an evidence dossier that states what it does not know. Three provenance-classed label tiers (OFAC SDN, the Tether USDT blacklist, NBCTF seizures) are first-class data, versioned and sourced. Any address the investigator pastes can be screened: if the index does not hold it, the tool ingests its neighbourhood on demand and says exactly how much it loaded.

## User Stories

**Access and roles**

1. As a compliance officer, I want to sign in with a seeded account, so that my work is attributable to me.
2. As an admin, I want to manage users and their roles, so that access follows responsibility.
3. As an investigator, I want admin surfaces hidden from me, so that I cannot reach metrics or user management by accident.
4. As any signed-in user, I want navigation to hide what I am not permitted to do, so that I never hit a dead end that looks like a bug.

**Dashboard**

5. As an investigator, I want a dashboard of the wallets I have already analysed — address, score, band, confidence, label tier, decision status, last analysed — so that I can resume work across sessions.
6. As an investigator, I want to filter that list by decision status, so that I can pick up what is still open.
7. As an investigator, I want to sort by score and by confidence, so that I can work the riskiest first.
8. As a compliance officer, I want the list to respect my own thresholds, so that "high risk" means what my risk appetite says it means.

**Adding and screening an address**

9. As an investigator, I want to paste a Tron address with a date range, so that the tool builds a network around it.
10. As an investigator, I want an invalid address rejected with a clear message, so that I do not waste a run on a typo or a fabricated address.
11. As an investigator, I want an address outside the current index to trigger an on-demand ingest rather than a refusal, so that the tool can screen the address I was actually handed.
12. As an investigator, I want to see the coverage counter for a screened address, so that I know how much of its neighbourhood was actually loaded before I trust a clean result.
13. As an investigator, I want to choose hop depth (1–4, default 3) and a minimum transfer value, so that dust does not clutter the graph I am reading.
14. As an investigator, I want the interface to tell me when a trace was truncated at the node cap, so that I never mistake a partial trace for the whole picture.

**Reading the graph**

15. As an investigator, I want an interactive graph of the network, so that I can see the shape of the layering before reading any feature.
16. As an investigator, I want to click a node and see its features and score, so that I can move from shape to evidence.
17. As an investigator, I want to click an edge and see the transaction hash, value and timestamp, so that every visual claim is traceable to a transfer.
18. As an investigator, I want sanctioned and frozen addresses highlighted distinctly from ordinary nodes, so that the network's anchors are visible at a glance.
19. As an investigator, I want intermediary wallets flagged as pass-through, peel-chain or consolidation, so that shell layers are distinguishable from real counterparties.
20. As an investigator, I want indirect exposure paths shown as a highlighted overlay, so that I can see how funds reached a labelled address rather than only that they did.
21. As an investigator, I want each highlight to name the rule or feature that produced it, so that I can defend the emphasis I am looking at.
22. As an investigator, I want infrastructure wallets marked rather than hidden, so that the cash-out end of a flow is visible while I know not to treat it as a target.
23. As an investigator, I want the limits of exposure detection stated on the graph itself when a path runs deeper than the feature can see, so that the visual and the dossier agree.

**Judging a wallet**

24. As an investigator, I want the feature panel split into structural and intelligence features, so that I can tell deterministic graph facts from claims that depend on external attribution.
25. As an investigator, I want a score panel showing the score, the band, the calibrated probability and the confidence, so that I can distinguish how risky the model thinks a wallet is from how well the evidence covers it.
26. As an investigator, I want the six rules listed with their triggered status, so that I can see what the hand-tuned baseline thinks independently of the model.
27. As an investigator, I want a "why this score" panel with the top contributing features, their values and their weights, so that I can justify a decision to someone else.
28. As an investigator, I want every labelled wallet to show its label tier with source and date, so that I know whether I am looking at a sanction, a freeze or a foreign seizure.
29. As an investigator, I want known limitations listed against a wallet, so that I never present a bounded result as a general one.

**Deciding and exporting**

30. As an investigator, I want to flag a wallet as suspicious, so that my judgement is on the record.
31. As an investigator, I want to clear a wallet as a false positive with a rationale of at least ten characters, so that a clearance explains itself later.
32. As an investigator, I want decisions recorded append-only with actor, timestamp and rationale, so that the log is evidence rather than state.
33. As an investigator, I want to export a single dossier as a PDF, so that I can share a self-contained case file.
34. As an investigator, I want that dossier to include the score, band, confidence, both feature tables, the graph image, intermediaries, labelled nodes encountered, indirect exposure paths, transaction hashes, the decision, the model version and the known limitations, so that nothing decisive lives only in the UI.
35. As an investigator, I want to export every dossier in my current filter as one archive, so that I can hand over a batch without clicking through them.
36. As an investigator, I want the dossier's plain-language summary generated from a template, so that two exports of the same wallet say the same thing.

**Configuration**

37. As an investigator, I want to set my own score thresholds and rule-count threshold, so that the tool matches my risk appetite.
38. As a compliance officer, I want my own settings separate from the investigator's, so that a clearance-heavy investigation workflow does not loosen my screening.
39. As a compliance officer, I want settings changes logged, so that a threshold change is auditable.

**Operating the system**

40. As a developer, I want a page showing ingestion runs with status, rows, duration and source used, so that I can tell whether the data is current.
41. As a developer, I want API latency percentiles and the slowest database queries, so that I can find the bottleneck before a demo does.
42. As a developer, I want model scoring runs with their version and duration, so that I can tie a score to the artifact that produced it.
43. As a developer, I want the source-rotation log, so that throttling and fallbacks are visible rather than mysterious.
44. As a developer, I want the index's size and coverage reported, so that on-demand growth is observable.
45. As a developer, I want the daily ingest to append new transfers and land raw responses in object storage, so that the graph stays current without anyone re-running a full ingest.
46. As a developer, I want one command to bring up the stack and seed it, so that a new pair is productive on day one.
47. As a Khmer-speaking analyst, I want Khmer text to survive ingest, storage, the API and the PDF unchanged, so that entity names and rationales are never mangled.

## Implementation Decisions

**Base.** The repo is a fork of `ts-fullstack-template` (npm workspaces, `apps/client`, `apps/server`, `packages/contracts`, plus `pipeline/` at the root), which fixes the stack: NestJS 12 + Fastify + Mercurius GraphQL + Drizzle + Effect + better-auth on the server, React 19 + Vite + TanStack Router/Query/Form on the client, PostgreSQL 17, vitest on both. See ADR-0020 and ADR-0021.

**API surface.** GraphQL for all data operations; REST only for binary responses (dossier PDF, bulk archive) and health. Request and response shapes live in `packages/contracts` as zod schemas and are consumed by both apps — no wire shape is duplicated in either app. Errors carry a `code` from contracts and are localised by code, never by message.

**Server modules** (vertical slices, each: pure domain → module with service and resolver → contract → tests). `wallet` (add/screen/list/get, address normalisation), `trace` (hop trace, truncation, cycle handling, infrastructure marking), `feature` (read structural and intelligence feature rows), `score` (score, band, p_laundering, confidence, top contributors), `label` (tiered labels with provenance), `decision` (flag/clear, append-only), `dossier` (assembly and export), `settings` (per-user thresholds), `admin` (ingestion runs, latency, model runs, rotation log, index coverage), `ingest` (request/trigger on-demand ingest, budget accounting).

**Purity rule.** Structural feature computation is pure and deterministic, returns `Result<T, DomainError>`, and imports neither Nest, Drizzle, Effect nor anything performing I/O. All effects live at the service boundary and expose `Effect.Effect<A, E, never>`.

**Score semantics.** Three bands from two configurable score thresholds (low < 0.4, moderate 0.4–0.7, high ≥ 0.7); the rule-count threshold (default 4) escalates the band and can never lower it. `confidence` is a three-level evidence-sufficiency grade computed from window coverage, hop depth actually reached and held-out support for the score region; `p_laundering` is the calibrated probability and is displayed separately, never labelled "confidence" (ADR-0005, ADR-0006).

**Features.** Structural: transaction count, frequency, burstiness, inflow/outflow ratio, unique counterparties, fan-in, fan-out, median and maximum transfer size, pass-through ratio, peel-chain score, consolidation score, round-amount ratio, account-age proxy, TRX-balance-to-USDT-volume ratio, sequential-forwarding count, zero-TRX-balance flag. Intelligence: direct exposure, indirect exposure, and the R1–R6 rule outputs — each carrying source and date. Every feature row is versioned.

**Indirect exposure.** The share of a wallet's outflow reaching a labelled address within three hops, counting each originating transfer once; one implementation serves both the feature and the trace overlay. The divergence from the vendors' unbounded definition is recorded and surfaced as a limitation (ADR-0007).

**Model.** Logistic regression (L2/elastic net) over structural features plus the six rule outputs as binary features; per-wallet attribution as `coefficient × standardised value`. Trained and evaluated by a batch pipeline run, artifact and training configuration versioned. Evaluation is grouped K-fold cross-validation by connected component, stratified by label tier and time, with leave-one-positive-out as a diagnostic; the six-rule baseline and the two model variants (with and without rule features) are compared inside the same protocol (ADR-0008, ADR-0023).

**Labels and tiers.** Three tiers with precedence (OFAC SDN > Tether freeze > seizure/attribution), each row versioned with source and date. Tier 1 is 53 OFAC Tron addresses plus the Bitrace-documented Huione address; Tier 2 is all currently blacklisted addresses, replayed from the contract's own events; Tier 3 is the NBCTF set. Metrics are reported per tier; the headline numbers are computed on Tier 1 (ADR-0012, ADR-0022).

**Ingest.** Frozen set of sources: TronGrid V1 (primary), Tronscan (fallback 1), with request budgets measured in requests, exponential backoff, key rotation, and live decoding of rate limits rather than hard-coded constants. Seeds are the two address-bearing label sets only; other labels count when they land inside the slice. Initial expansion is depth 2 from seeds, capped at 25,000 wallets, value-prioritised. Raw responses are written to R2 as immutable checksummed objects; the built dataset is also stored there and the seed step pulls it rather than re-ingesting (ADR-0003, ADR-0004, ADR-0013, ADR-0014, ADR-0015).

**On-demand expansion.** A pasted address outside the index triggers a depth-2 ingest of its neighbourhood, budgeted at 2,000 wallets and 500 transfer pages, value-prioritised, sharing the request budget and backoff path with the batch ingest. Truncation is reported through the coverage counter, never silently (ADR-0024).

**Schema.** Tables: `wallets`, `transfers`, `labels`, `features`, `scores`, `traces`, `decisions`, `ingestion_runs`, `user_settings`, plus better-auth's own tables. Addresses are stored normalised to lowercase hex without `0x` and displayed as base58; USDT amounts are exact numerics with six decimals; `transfers` is indexed on from, to and timestamp; the decision log has `UPDATE` and `DELETE` revoked at the database level.

**Ingestion mechanics that the research fixed.** SDN input is parsed from the untruncated XML export, not the CSV (whose truncated remarks lose two thirds of the Tron addresses); the Tether blacklist is derived by replaying `AddedBlackList` minus `RemovedBlackList` events on the USDT contract; blacklist point-queries pass the 20-byte payload left-padded into the ABI parameter, never the 25-byte base58check decode. The Xinbi label set is reconciled against the official action text at ingest, and a count mismatch fails the run.

**Auth and RBAC.** better-auth sessions with the template's `resource:action` permission model as the single source of truth for both server guards and client navigation filtering. Two roles, `admin` and `user`; the application's resources (`wallet`, `trace`, `dossier`, `decision`, `label`, `settings`, `admin`) are granted to `user` for the investigative actions, and admin-only for metrics, user management and global settings.

**Dossiers.** Assembled server-side and rendered to PDF through headless Chromium reusing the client's graph renderer, in a separate compose service from the API so the API image stays lean and one browser instance is reused. The graph image therefore matches the screen exactly (ADR-0011).

**Settings.** Per-user rows for the two score thresholds, the rule-count threshold and the indirect-exposure threshold; changes are appended to a log with actor and timestamp.

**Client.** Dashboard, add/screen modal, subgraph view, feature and score panels, why-this-score panel, decision actions, dossier export, settings panel and admin page, built from the template's component library; the `km` locale is kept and only demo surfaces are translated, while Khmer data round-trips everywhere (ADR-0026).

**Deployment.** The template's Compose stack (nginx, client, server, Postgres, dossier renderer, pipeline) on one machine, with the seed step pulling from R2 (ADR-0025).

## Testing Decisions

**What makes a good test here.** Tests assert externally observable behaviour at a seam: a GraphQL operation's response, a contract's parse result, rendered client output, or the database rows a pipeline command produced. They do not assert on internal structure, private function calls, or the sequence of effects. Tests never assert that a value is merely non-empty, nor that a mock was called; where behaviour is deterministic (structural features, address normalisation, score banding), the assertion is on the exact value.

**Seams — four, three of them already in the template:**

1. **GraphQL boundary (server, existing).** Every server behaviour is tested through the GraphQL operation that exposes it, with a real Postgres: screen a wallet, read its score, trace it, flag it, export its dossier, read settings, read admin metrics. This is the highest seam on the server and it is where RBAC is asserted too — including the assertion that an investigator cannot reach an admin operation.

   The dossier is asserted here as well, on the **exported PDF's text**, which must contain every element US-34 requires: score, band, confidence, both feature tables, the graph image, intermediaries, labelled nodes encountered, indirect exposure paths, transaction hashes, the decision and rationale, the model version, the generation timestamp, and the known limitations block. A dossier that silently omits its limitations is the one failure this project cannot ship, and only the rendered artefact proves it did not.
2. **Contract parsing (`packages/contracts`, existing).** Each zod schema is tested against valid and invalid payloads, including the shapes that cross the wire between server and client — notably address format, tiered label rows and score payloads.
3. **Rendered client output (existing).** Dashboard, feature panel, score panel and why-this-score panel are asserted through rendered output with testing-library, including the states that carry meaning: truncated trace, low-confidence grading, infrastructure-marked node, band escalated by rules.
4. **Pipeline command boundary (new).** The Python pipeline is tested by running a command against a fixture slice (a small committed dataset plus recorded raw responses) and asserting the resulting feature, score and label rows. This is the one new seam, and it is the highest one available for the pipeline: it covers ingestion idempotency, feature determinism, tier precedence and score persistence in one place, instead of a seam per module.

Deterministic feature functions (structural features in particular) additionally get direct unit tests with positive and negative cases, because NFR-18 and FR-24 require them and because a wrong feature value is invisible through the command seam until it changes a score.

**Prior art in the codebase.** The template ships a complete vertical slice with tests at exactly seams 1–3 (vitest for server, contracts and client) plus `tsx` end-to-end scripts that exercise a live database; the pipeline seam follows the same shape — a script-driven run against a fixture, asserting rows rather than internals.

**Reproducibility.** Evaluation runs are reproducible from one command with a fixed seed, and the sampling seeds and slice definition used by a run are stored with its results.

## Out of Scope

- The two Nice-priority requirements: the timeline slider on the subgraph and the LLM-generated dossier summary (ADR-0017).
- Full Khmer localisation; only UTF-8 robustness and demo-surface translation (ADR-0026).
- A global or near-global USDT-Tron index and its bulk backfill; recorded as future work with measured costs (ADR-0027).
- The SQD Portal fallback as a working ingest path — its free tiers cannot carry the volume, so it stays documented and gated (ADR-0027).
- Entity resolution and clustering beyond labels; co-spend heuristics do not apply to an account-based chain, and manual alias tables are the stated limit.
- Chains other than Tron, tokens other than USDT, bridges and cross-chain tracing.
- Real-time monitoring, alerting, KYT, case management, regulator reporting, multi-tenancy, billing, mobile.
- Paid data APIs, and paid label vendors (Elliptic, Chainalysis, TRM) — none publish machine-readable Tron attribution at any price this project can pay.
- Production-grade security: no TLS, no hardened deployment (ADR-0025).
- Deep learning and custom-trained language models.

## Further Notes

**The claim this project is allowed to make.** Metrics are reported per label tier, and the headline comparison runs on the Huione-successor network (53 OFAC addresses plus one documented Huione address) — not on the 7,954 Tether freezes, which are a different kind of decision by a different actor. The report states the slice's share of the chain (roughly 0.03% of USDT holders, 0.06–0.12% of the window's transfers) and does not claim general detection performance.

**Prerequisites before the first ticket.** Fork the template into this repository and run its init step; merge `AGENTS.md` rather than replacing it; capture TronGrid, Tronscan and R2 credentials through the wizard script; create the five triage labels on the tracker before the first card is pasted.

**Boundary contract.** The analytics pair owns the feature and score semantics; the web pair owns the API and client; the feature and score table schemas are frozen in a ticket both pairs accept before either writes code, because the API reads Postgres directly and no runtime contract will catch a mismatch (ADR-0016).

**Provenance discipline.** Every label carries a source URL and a date, and every dossier carries the limitations its score relies on. If a number in the report cannot be traced to a source or a run, it does not go in the report.
