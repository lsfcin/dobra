# Dobra
> Context folding + small local models: task-tree runner for SLMs under folded context (twin: `academy/papers/2027-ICLR-dobra`).
> goal: [local-ai](../../brain/goals/local-ai.md)

Python orchestrates, SLMs (≤6GB VRAM) do leaf work; read [SPECS.md](SPECS.md) (constitution, § Twin, session protocol) & [ROADMAP.md](ROADMAP.md).
One task/session (acceptance command must pass); milestone N+1 locked while N is open; architecture changes log in [DECISIONS.md](DECISIONS.md) first.
Ideas go to [IDEAS.md](IDEAS.md); verify with `tests/test_smoke.py` and end with `/handoff`.

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`refs/`](refs/CONTEXT.md) | Captured references for dobra — tier-1 links in [REFS.md](refs/REFS.md); promote to `<slug>.yaml` for deep study (schema: `academy/papers/*/refs/CONTEXT.md`). |

| File | Description |
|------|-------------|
| `dobra/__init__.py` | **facade** — Dobra package facade — public API grows here as kernel modules land (SPECS.md interfaces). |
| `DECISIONS.md` | Append-only decision log. Every entry has literature basis + invalidated-if trigger. Paper sessions audit these against new literature (BRIDGE duty). |
| `EVAL.md` | Benchmarks, metrics, and baselines are FIXED here before the code that runs them exists. Changing a prereg after results exist requires a DECISIONS.md entry explaining why. |
| `IDEAS.md` | Anti-scatter valve. Mid-task ideas land here as one-liners, NEVER in code. Triage: promote to ROADMAP Backlog, send to paper inbox, or delete. Review at each milestone exit. |
| `ISSUES.md` | Dobra — Issues |
| `README.md` | Context folding + small local models: match frontier LLMs on long-horizon tasks with a 6GB-VRAM laptop, trading time for capability. |
| `ROADMAP.md` | Pending work only. Completed milestones are deleted (git is the history). Task IDs are permanent (D<milestone>.<n>). |
| `SETUP.md` | Zero to running on a clean machine. Reference platform: RTX 3050 Laptop 6GB VRAM, 14GB RAM, Linux. |
| `SPECS.md` | Architecture constitution: folding invariant, domain model, interfaces. Decision log lives in DECISIONS.md. |
| `models.yaml` | Model inventory — the ONLY source of model availability (SPECS principle 6). Edit per machine; router adapts. |
| `tests/test_smoke.py` | Smoke test — proves the verify:fast gate wiring; real suites arrive with each D-task. |
<!-- routing:end -->
