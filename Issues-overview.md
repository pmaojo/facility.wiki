# Open issues ranked against Facility's stated philosophy

Ten open issues on `pmaojo/facility` (#1–#10), ranked by how well each one serves what
Facility says about itself — not by effort, and not by how interesting the idea is.

Everything in the "anchor" and "strains" columns is a quotation from this repository:
`README.md`, `ROADMAP.md`, `AGENTS.md`, `CONTRIBUTING.md`, and
`apps/docs/docs/concepts/method.md`.

## The philosophy this is measured against

Six statements the repository makes about itself, used as the scoring criteria:

| # | Principle | Where Facility states it |
|---|---|---|
| P1 | **Evidence, not claims.** | `README.md`: "with the humans, the gates and the evidence in one place". `CONTRIBUTING.md`: "A test you did not run is not passing evidence." |
| P2 | **The repository is the source of truth, and the contract stays small.** | `ROADMAP.md`: "`.agents/` is the only agent catalog", "`.facility.yml` is the only environment manifest". `CONTRIBUTING.md`: "Keep the repository contract small. The CLI may write only `.facility.yml` and `.agents/*.md` during kickstart." |
| P3 | **Broad agent access, narrow merge authority.** | `method.md`: "Agent prompts describe expected conduct; they are not a security sandbox." `ROADMAP.md`: "Default-branch protection and pull-request review remain the merge boundary", "Facility does not create per-agent permission profiles." |
| P4 | **Deterministic checks, no live credentials.** | `AGENTS.md`: "Integration tests must use deterministic fakes or local servers for external systems. The default CI suite must not need live credentials or network access." `README.md`: "deterministic checks for repository-specific rules". |
| P5 | **One control plane, no parallel delivery path.** | `method.md`: "There is no MCP-only lifecycle that can drift from the UI." `CONTRIBUTING.md`: "Preserve one shared service path for MCP and UI." |
| P6 | **The roadmap's own next priorities.** | `ROADMAP.md`: workspace recovery and provider portability; delivery evidence easier to inspect; strengthen human review "without creating a parallel delivery path"; agent and skill inspection across repositories; deployment options that preserve the same lifecycle. |

## The table

| Rank | Issue | Fit | Strongest anchor | Where it strains |
|---|---|---|---|---|
| 1 | **#10** — `environment.verify`, acceptance exit code as turn evidence | Very strong | P1, P6. Facility's own `builder.md` says "do not claim a check passed unless it ran successfully" and nothing runs or records it. This replaces self-certification with a recorded exit code, attached where `TurnGitEvidenceService` already writes durable per-turn facts. Adds one optional field to an existing manifest (P2), changes no gate (P3), is a plain exit code (P4). | Nothing material. A project without `verify` behaves exactly as today. |
| 2 | **#5** — one executable contract suite per `WorkspaceRuntime` | Very strong | P4, P6. ROADMAP promises "Merge, archive, and suspend retain the worktree and native sessions" — today that sentence is asserted only against `FakeWorkspaceRuntime`. The issue is designed to `AGENTS.md`'s exact bar: fakes of the Vercel and dockerode surfaces, no credentials, no network. Directly serves "provider portability" and "expand deployment options when they preserve the same story lifecycle". | None. Additive test code; no production change required to land it. |
| 3 | **#4** — vendor the pinned `vord` binary into the runner | Strong | P2, P4. Lands inside a convention the repo already has rather than inventing one: `runner/Dockerfile` pins `dockerd`/`containerd` by `_SOURCE_SHA256` and verifies with `sha256sum --check --strict`, and `guards/actions-pinned.mjs` already argues the case ("Tags and branches are mutable… A 40-hex SHA cannot be re-pointed"). As a guard it is a no-op in any repo without a `vord.toml` — opt-in, repo-owned. | It is the only issue that puts an externally maintained binary in the trust path of every workspace. The version must be a pinned `VORD_VERSION` + `VORD_SHA256` pair bumped by reviewed PR, never `latest` (see the comment on #4). Used as a *write-time gate* rather than a scan, it inherits #2's tension with P3. |
| 4 | **#1** — evidence gate-gaming: suppressions, skipped tests, new deps | Strong | P1, P6. `CONTRIBUTING.md` already forbids the behaviour — "Never relax, skip, or delete a test, guard, or check to make a change pass" — and nothing detects it. Advisory only, writes a `story_evidence_events` row with the shape that table already accepts, so it adds no contract (P2) and no gate (P3, "without creating a parallel delivery path"). | Overlaps #4 once #4 lands: vord's `ai:suppression-added`, `ai:test-skipped` and `supply-chain:new-dependency` are these three detections. Decide whether this is a JS/TS reimplementation or the surfacing layer that renders vord's advisory findings as story evidence. |
| 5 | **#6** — deterministic risk signals on the agent and skill catalog | Strong | P4, P6. "Improve agent and skill inspection across connected repositories" is a roadmap line, near verbatim. No model, no network, no new dependency; attaches to a hash `packages/agents` already computes. Explicitly never blocks, so it does not move the trust boundary (P3) — it makes one class of diff legible while a human decides. | Heuristics over adversarial text have false positives, which the issue accepts by never blocking. The value depends on the badge staying rare enough to mean something; the proposed escape hatch (exempt unchanged kickstart files) may be needed sooner than "if it proves noisy". |
| 6 | **#9** — enforce package dependency boundaries in `guards/` | Good | P4. Turns `architecture.md`'s prose — "Avoid importing service or web code into these packages" — into a deterministic check, which is what `README.md` sells to users ("deterministic checks for repository-specific rules") and what `guards/run.mjs`'s own header asks for. It lands green today, so it is a regression fence rather than a cleanup project. | Internal hygiene, not product surface: it improves nothing a Facility *user* gets, and no roadmap line names it. Cheap and correct, but it competes for review time with work that does. |
| 7 | **#3** — extend `guards/` to managed repos via `facility init` | Mixed | P2 in principle: repo-owned, versioned, reviewed invariants are exactly Facility's posture. | Direct conflict with a written rule. `CONTRIBUTING.md`: "Keep the repository contract small. The CLI may write only `.facility.yml` and `.agents/*.md` during kickstart." Writing a third thing is a decision to change that rule, not a PR. **Split it:** the dead-scaffolding finding inside the issue stands on its own — `packages/cli/templates/claude/` and `packages/cli/modules/` are half-wired and `modules/` is not in `package.json`'s `files`, so it would not even ship. That cleanup is worth doing now; the contract widening should wait for a maintainer decision. |
| 8 | **#8** — declared role pipeline with durable handoffs | Mixed | P1 for the handoff itself: a validated record with a structured `denial` payload beats the next agent re-deriving the reason from prose in the shared conversation. | P3/P6. `method.md`: "Facility does not define software delivery as autonomous code generation. A person chooses or accepts the work." Auto-queuing the next agent moves the human from choosing each step to choosing the pipeline — the roadmap's "without creating a parallel delivery path" is the line to argue against. Adds a third concept to `.facility.yml` (P2), and multiplies spend per story, so the interaction with the budget preflight needs a stated answer. The issue's own mitigation is right: same project scope, same admission checks, stop on failure. |
| 9 | **#2** — write-time Agent Permission Policy | Needs a decision first | The `[[protected_path]]` half is the defensible part and the argument is good: an agent that can edit `.agents/*.md` is editing its own referee. | Head-on with P3. `ROADMAP.md` states as a product contract that "Facility does not create per-agent permission profiles", and `method.md` that prompts "are not a security sandbox" because "the structural safety boundary remains the normal repository workflow". The issue's answer — this is per-repository and per-write, not per-agent — is a fair reading, but it still adds a second enforcement point before the merge boundary. That is a change to the philosophy, not an application of it. Largest lift of the ten, and per #4's own framing it is now the fallback for repos that have not adopted vord. |
| 10 | **#7** — decisions that outlive the story | Needs a decision first | The problem is real and the storage choice is the right instinct: Markdown in the repository, reviewed in a pull request, cached like the agent catalog — that is P2 applied honestly rather than a database table behind Facility's back. | Adds a fourth repository contract (`.facility/memory/`) against "keep the repository contract small", and new MCP tools that need a UI counterpart to satisfy P5. There is also evidence the repo already tried this: `kb_entry_versions` and `kb_space_doc_versions` exist in migrations `0026`/`0027` and did not survive into the v0.12 baseline. Worth asking why that was removed before rebuilding it. The issue's own author flags it as the largest idea and the one most likely to be the wrong shape here. |

## Tiers, if the table is too fine-grained

- **Lands as-is (no philosophy argument to have):** #10, #5, #4, #1, #6, #9.
- **Split before starting:** #3 — do the dead-code cleanup, defer the contract change.
- **Decide before writing code:** #8, #2, #7. Each one asks Facility to change something it
  currently states about itself. That is allowed; it just is not a pull request.

## Execution order, given the decision to vendor vord

The maintainer's decision is to include the vendorized `vord` binary (#4), which resolves the
trade-off #4 raised against #2.

1. **#4** — pinned `VORD_VERSION` + `VORD_SHA256` stage in `runner/Dockerfile`, plus the
   `vord.toml`-gated guard. Decided; it also unblocks the scan-based half of #1.
2. **#10** — smallest diff of the evidence ideas, widest gap closed.
3. **#5** — no production code changes, so it can land in parallel with anything.
4. **#1** — re-scoped after #4: surface vord's advisory findings as story evidence rather
   than reimplementing the three detections.
5. **#6**, then **#9**.
6. **#3** cleanup only.
7. **#8**, **#2**, **#7** — open the design question first; #2 is now explicitly the
   fallback path for repositories that have not adopted vord.

---

Ranking derived from a read of `README.md`, `ROADMAP.md`, `AGENTS.md`, `CONTRIBUTING.md`,
`apps/docs/docs/concepts/method.md` and `the-loop.md` at the current head of
`pmaojo/facility`, against the full text of issues #1–#10.