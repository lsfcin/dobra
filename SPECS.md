# Dobra — Specs
> Architecture constitution: folding invariant, domain model, interfaces. Decision log lives in DECISIONS.md.

## Core Principles

1. **Orchestration in code, cognition in models.** Python decides structure (branch, fold,
   retry, route); models only transform bounded text. A 4B model must never be asked to
   follow a long protocol.
2. **Filesystem is the runtime.** The task tree is a folder tree on disk. Every run is
   inspectable with `ls` and `cat`, resumable after crash, diffable, human-editable mid-run.
3. **The folding invariant** (below) is never violated, by any role, in any flow.
4. **Trace everything.** Every model call logs to `trace.jsonl`. Traces are future LoRA
   training data — losing them loses phase D4.
5. **Verified folds only.** A fold is accepted only after a verifier pass. Errors compound
   across steps; gates are the countermeasure.
6. **Adapt to declared models.** `models.yaml` is the only source of model availability.
   No hardcoded model names outside it.
7. **Small files, small functions.** Workspace R1-R6 + 200-line hard limit apply.

## The Folding Invariant

Context assembled for any model call at node N contains, at most:

```
system      = role card of N's role
lineage     = FOLD.md of each ancestor, root → parent (already-folded summaries only)
goal        = N's node.yaml goal + acceptance
attachments = files explicitly listed in N's node.yaml inputs
```

NEVER: sibling internals, ancestor raw transcripts, unrelated tree branches, whole
documents when a fold of them exists. If assembled context exceeds N's token budget,
the assembler folds the largest attachment first (recursive folding), never truncates silently.

## Architecture Overview

```
flows/*.yaml          declarative flow defs (which roles, which fold policy, budgets)
      │
   runner ──► tree (runs/<id>/… node.yaml, FOLD.md, trace.jsonl per node)
      │            │
      │        context assembler (folding invariant enforced here, single choke point)
      │            │
   roles (cards) ──► backend router ──► backends (ollama | openai-compat)
      │
   verifier loop (accept / retry-with-feedback / escalate)
```

## Domain Model

| Concept | Is | Lives at |
|---------|-----|----------|
| Node | one task: goal, status, role, budget, inputs | `runs/<run>/…/node.yaml` |
| Fold | summary that survives a node's completion | `FOLD.md` next to node.yaml |
| Role | prompt card + output contract + model needs | `dobra/roles/cards/<role>.md` + `.yaml` |
| Flow | declarative recipe: steps, roles, policies | `flows/<name>.yaml` |
| Fold policy | branch/fold strategy (tiered, windowed, chunked) | `dobra/fold/` |
| Backend | `generate()` provider | `dobra/backends/` |
| Trace event | one model call record | `trace.jsonl` (JSONL, append-only) |

**node.yaml** required keys: `id`, `goal`, `role`, `status` (pending|running|done|failed),
`budget_tokens`, `inputs` (list of paths), `acceptance` (how verifier judges output).

**trace.jsonl** event keys: `ts`, `node`, `role`, `model`, `backend`, `prompt_tokens`,
`output_tokens`, `ms`, `config_hash`, `verdict` (verifier outcome, when applicable).

## Module Interfaces (implement exactly; extend via DECISIONS.md)

```python
# dobra/backends/base.py
class Backend(Protocol):
    def generate(self, messages: list[Message], schema: dict | None = None,
                 max_tokens: int = 1024) -> GenResult: ...

# dobra/router/router.py
def resolve(role: RoleSpec, inventory: Inventory) -> ModelChoice: ...

# dobra/context/assembler.py
def assemble(node: Node, tree: Tree, budget: int) -> list[Message]: ...
    # sole implementation of the folding invariant

# dobra/fold/base.py
class FoldPolicy(Protocol):
    def should_branch(self, node: Node, content_chars: int) -> BranchPlan | None: ...
    def fold(self, node: Node, output: str) -> str: ...   # returns FOLD.md content

# dobra/verify/loop.py
def verified(node: Node, output: str, max_retries: int = 2) -> VerifyResult: ...
```

Initial roles (cards in `dobra/roles/cards/`): `decomposer`, `worker`, `folder`,
`verifier`, `critic`. Cards are ≤40 lines each — SLMs get short, concrete instructions
with one output contract, never multi-step protocols.

## Relationship to Neighbors

- `code/flows/` — conceptual donor (slots-as-requirements, typed payloads, trace).
  Dobra stays standalone; see DECISIONS.md AD-1 for the merge-back condition.
- `core/flows/summarize.md` — prose spec of the tiered fold policy; port it as code
  (D1.4), do not interpret it with a model.
- Paper twin `academy/papers/2027-ICLR-dobra` — every measured number there must trace to
  a `runs/` artifact here. Cross-duties: § Twin below.

## Twin — cross-duties

> Was `BRIDGE.md`, folded here 2026-07-30. These are invariants binding two repos, not a
> separate type: "every measured number files a P-task" is a rule about what must be true.
> Task ids: `D*` = code, `P*` = paper. The paper repo states the mirror half in its own SPECS.

Coding sessions (here) and paper sessions (paper repo) are each REQUIRED to feed the other.
That obligation is what keeps dobra an engineering artifact and a sound academic contribution
at the same time.

**A CODING session must** (read at start, act at end):
1. **Results flow to the paper.** Produced any measured number (microbench, eval, ablation)?
   → append to paper `ROADMAP.md § Inbox from code`:
   `- [ ] (from D<task>) <one-line result> — runs/<id>, eval/results/<file>`.
2. **Decisions check literature.** Before writing a DECISIONS.md entry, check the paper's
   `reviews/`: does a reviewed paper already answer this? Cite the review key in the Basis line.
3. **New SOTA sighting.** Found a relevant paper while coding? → add a stub `reviews/<key>.yaml`
   in the paper repo with url + one-line relevance. The paper session completes it.
4. **Claims need evidence.** A claim in README must name a run id or test. Unproven claims are
   written as "TODO: measure (→ E<n>)".

**A PAPER session must** (mirror, stated in the paper's own SPECS):
1. Scan code `ROADMAP.md` history and `DECISIONS.md` since the last paper session; file
   experiment gaps as D-tasks in code `ROADMAP.md § Inbox from paper`.
2. Audit DECISIONS.md `invalidated-if` triggers against newly reviewed literature; if one
   fired, file a D-task quoting the trigger.
3. Keep `reviews/` current — complete stubs left by coding sessions, monthly `/research watch`.
4. Never write a number the code repo cannot trace to `runs/`. EVAL.md binds the paper too.

**Shared invariants:**
- EVAL.md (this repo) is the single prereg registry. The paper cites it; it cites the paper's reviews.
- A P-task or D-task filed across the twin always names its origin task id.
- Twin inboxes are triaged at the START of the receiving side's next session — never left >2.

## Conventions

- Python 3.11+, typed, `.venv` local to project. R1-R6 style (workspace SPECS).
- Runs are immutable after completion; re-runs get new run ids (timestamped slug).
- No network calls except through `Backend` implementations.
- Every module folder has `__init__.py` facade; cross-module imports only via facades
  (workspace hook enforces).
- Benchmark configs and results: `eval/` (prereg in EVAL.md), raw outputs under `runs/`.


## Thesis & Kinship

Dobra ("fold", PT) tests one claim: consumer-grade small models (≤6GB VRAM), orchestrated by explicit context folding, can match frontier LLMs on long-horizon tasks when time is not constrained. Orchestration lives in Python code, not in model prompts — models only do leaf-level cognition.

**Kinship with `/craft`** (`core/flows/craft/craft.md`): dobra's task-tree runner is the *parallel-fan-out* primitive that `/craft` lacks (cross-repo flows parallelize, same-repo flows fight, per the craft `## Field Practice` notes). `/craft` uses one Carry block per sequential chain; dobra uses folded task-tree context — Voyager's "lifelong learning" vision (Wang et al. 2023, <https://arxiv.org/abs/2305.16291>) made durable via files. LATM's two-level cost-spreading (Cai et al. 2023, <https://arxiv.org/abs/2305.17126>) applies to both: frontier-level orchestrators, SLM-level leaves. The two projects share a thesis — **the artifact is the memory** — and should converge on a shared Carry-block / folded-context convention. See `core/flows/craft/prior-art.md` for the citation chain shared by both.

## Session Protocol — mandatory for every agent session

**Start:**
1. Read [SPECS.md](SPECS.md) — architecture constitution. Never edit code that contradicts it.
2. Read [ROADMAP.md](ROADMAP.md) — Status line + active milestone only. Ignore later milestones.
3. Session touches a design decision or produces a measurable result? Read § Twin above and do its duties.

**Work:**
- One ROADMAP task per session (trivial fixes exempt). Task is done only when its acceptance command passes — run it, paste output, then check the box.
- New idea mid-task → one line in [IDEAS.md](IDEAS.md), then back to task. Never implement it now.
- Architecture change → new entry in [DECISIONS.md](DECISIONS.md) FIRST (check `invalidated-if` of existing decisions), then code.
- Phase gate: milestone N+1 tasks are LOCKED while milestone N has unchecked acceptance boxes.

**End:**
- Update ROADMAP checkboxes; delete finished milestones (git is the history).
- If a result is paper-relevant (any measured number, any decision with literature basis) → § Twin duty: file a P-task in the paper ROADMAP inbox.
- `/handoff` with next task id.
