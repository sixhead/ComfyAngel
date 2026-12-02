---
name: comfyangel-carryforward
description: Carry-forward knowledge for D:/ComfyAngel — the published ComfyUI node pack (registry name `comfyangel`, v0.7.0) with a LIVE node_id ABI that claude-master's exec-comfy production workflows depend on. Use BEFORE editing/renaming/porting any ComfyAngel node, when "I edited the code and nothing changed" (the D:-repo vs installed-copy split-brain), when publishing a new registry version, when a loop node returns a list instead of a tensor, or when picking up the queued V3-modernize decision. NOT for general ComfyUI node-craft (→ comfy-node-craft) or running gen workflows (→ exec-comfy).
---

> ✅ Absorbed from FableLegacy 2026-07-31 (source repo archived). All load-bearing claims re-verified 2026-07-31 — evidence: D:/claude-master/research/2026-07-31-fablelegacy-absorption/g2-gen-tools.md


# ComfyAngel carry-forward (ABI · deploy split-brain · loop internals)

Target repo: `D:/ComfyAngel` — MIT, published on the ComfyUI Registry as `comfyangel`,
PublisherId `thepexcel` (`pyproject.toml [tool.comfy]`), remote
`git@github.com:ThepExcel/ComfyAngel.git`. Feature-frozen since v0.7.0
(tag `0.7.0` = commit `fd52f43`, 2026-01-20 — verified 2026-07-17); everything after is
docs/chore. A modernize decision is queued (§7).

## 1. What this is / when NOT to use it

The repo-specific knowledge that is NOT re-derivable from the code or from general ComfyUI
docs: which strings are a load-bearing public ABI and who consumes them, why the running
server ignores your edits, the loop-node machinery that breaks only at queue time, and the
rituals that cost real debugging time in Jan 2026.

| If you need… | Use instead |
|---|---|
| General ComfyUI node API (V1/V3), execution/caching, perf, JS-widget how-to, registry ecosystem | claude-master skill `comfy-node-craft` (SKILL.md + `references/{core-internals,performance,ux-frontend,publishing-ecosystem}.md`) — the repo's own CLAUDE.md § Skills routes there too |
| Running/submitting gen workflows, starting the local server, Comfy Cloud | claude-master skill `exec-comfy` |
| Node inventory, tensor-discipline gotcha table, publish command sequence | `D:/ComfyAngel/AGENTS.md` (canonical; this skill adds only what it omits) |
| An image/video gen request | `/visual-assist` router |
| The full modernize assessment | `D:/claude-master/research/comfy-node-craft-2026-07/08-comfyangel-assessment.md` (§4 = first-milestone cutline) |

## 2. The node_id ABI — read this before ANY rename/removal

Every node registers under the string `ComfyAngel_<ClassName>` (28 ids total, verified
2026-07-17: `nodes/overlay_nodes.py` 4 · `widget_nodes.py` 11 · `loader_nodes.py` 2 ·
`loop_nodes.py` 11). 19 are user-visible; 9 loop internals are hidden via `DEPRECATED = True`
(the Advanced Start/End pair + 7 helpers — only Loop Start/End *Simple* show in the menu).

These id strings are load-bearing in **three places outside this repo's control**:

1. **Users' saved workflow JSONs** — every graph ever saved with a ComfyAngel node embeds
   the id as `"class_type"`.
2. **The registry install base** — anyone who installed `comfyangel` via ComfyUI-Manager.
3. **claude-master's production gen workflows** — verified 2026-07-17:
   `grep -rn '"ComfyAngel_' D:/claude-master/skills/exec-comfy/workflows/*.json`
   → `AiAngelImageEdit.json` and `z_image_turbo_AiAngel.json` both instantiate
   `ComfyAngel_ImageBridge`. **This dependency is invisible from inside D:/ComfyAngel.**

**Rule:** renaming or removing any `ComfyAngel_*` id requires (a) a migration shim (V3
`io.NodeReplace`-style — see comfy-node-craft), AND (b) the exec-comfy workflow grep above
plus updating any hits, AND (c) a registry version bump. There is no node-diff CI to catch
an accidental break (§7) — a renamed id ships silently.

Also ABI-adjacent: display names carry the `🪽` suffix; categories are
`ComfyAngel/{Overlay,Utility,Loader,Loop,Loop/Internal,Widget,Composite}` (7 distinct,
grep-verified 2026-07-17 — `Widget` and `Composite` live only in `widget_nodes.py`); and
the 4 aiohttp endpoints in `api_routes.py`
(`/comfyangel/{validate_folder,preview_text_combine,browse_folder,resolve_folder}`,
all POST — verified 2026-07-17). Only 2 of the 4 have an in-repo JS caller by literal
path: `js/folder_widget.js` fetches `resolve_folder` and `validate_folder`.
`preview_text_combine` and `browse_folder` have NO caller anywhere in the repo
(grep-verified 2026-07-17) — live-but-unused server routes (the TextCombine preview uses
the `OUTPUT_NODE`/`onExecuted` pattern instead, §6). External callers are unknown, so
treat all 4 published paths as ABI regardless.

## 3. The deploy split-brain (the "my edit did nothing" trap)

**The running ComfyUI server does NOT load `D:/ComfyAngel`.** It loads a registry-installed
copy inside the ComfyUI install tree, which has **no `.git`** and a `.tracking` manifest
file (the registry/Manager install marker):

| Machine | Install path loaded by the server | Status |
|---|---|---|
| SiraPC | `F:/ComfyUI_windows_portable/ComfyUI/custom_nodes/comfyangel` | VERIFIED 2026-07-17 (hostname `SiraPC`): exists, no `.git`, has `.tracking` + pre-uv `requirements.txt` |
| laptop (SIRA_TUF_2025) | `D:/ComfyUI_windows_portable/...` per exec-comfy SKILL.md's install-root probe ("F:\ … SiraPC desktop · D:\ … laptop") | DOC-CLAIM — UNVERIFIED from SiraPC; on the laptop the trap is nastier: repo and install are BOTH on D: |

Drift measured on SiraPC 2026-07-17 with
`diff -rq --exclude=__pycache__ D:/ComfyAngel F:/ComfyUI_windows_portable/ComfyUI/custom_nodes/comfyangel`:
**all Python/JS node code byte-identical** except `utils/text_renderer.py` (repo has one
extra `# path-lint-skip` comment line — keep it, it guards claude-master's path lint) and
`pyproject.toml` (repo added `[tool.uv] package = false`). i.e. functionally in sync at
v0.7.0 today — but nothing keeps it that way.

**The sync step is undocumented in the repo** (CLAUDE.md § Development Workflow only says
"restart ComfyUI"). Working procedure:

1. Detect: run the `diff -rq` above (adapt the F:/D: root per machine).
2. Push repo → install (code files only; NEVER delete `.tracking` — Manager uses it):
   `for f in __init__.py api_routes.py; do cp D:/ComfyAngel/$f <install>/$f; done; cp -r D:/ComfyAngel/{nodes,utils,js}/. <install>/{nodes,utils,js}/` — **UNRUN**; or simply
   reinstall the published version via Manager when no local changes are involved.
3. Restart ComfyUI (or Manager "Reload Custom Nodes") — plugins load at startup only.
4. If you edited the INSTALL copy directly during live debugging: diff it back into the
   repo before it gets overwritten by a reinstall. The install has no git — work there
   is one reinstall away from gone.

## 4. Publish runbook (delta over repo CLAUDE.md § Publishing)

Canonical sequence lives in `D:/ComfyAngel/AGENTS.md` (bump `pyproject.toml` version →
commit → `git tag <same version>` → `git push origin main --tags`). Verified deltas:

- CI = `.github/workflows/publish.yml` → `Comfy-Org/publish-node-action@main`, fires on
  push to `main` touching `pyproject.toml` (or manual dispatch), auth via repo secret
  `REGISTRY_ACCESS_TOKEN` (verified 2026-07-17). Secret name only — never print values.
- Trap table (hard-won Jan 2026, repo CLAUDE.md): Manager installs an old version = the
  git tag for the new version is missing; "Version already exists" = bump again (a
  registry version is immutable); **CI exit code 2 = bad `REGISTRY_ACCESS_TOKEN`**.
- The tag==version invariant is proven by history: all 7 tags `0.1.0`…`0.7.0` match
  published versions (`git -C D:/ComfyAngel tag`).
- Dependencies: `pyproject.toml` declares ONLY `Pillow>=9.0.0` — `torch`/`numpy`/`aiohttp`
  are imported but deliberately undeclared (the ComfyUI host provides them). Do not "fix"
  this by declaring them.
- After any publish: re-sync the install copy (§3) or Manager-update it, and re-run the
  exec-comfy workflow grep (§2) if any node changed shape.

## 5. Loop machinery internals (the code you must not "clean up")

`nodes/loop_nodes.py` (~709 lines) implements a true while-loop via
`comfy_execution.graph_utils.GraphBuilder` subgraph expansion. All verified 2026-07-17.
Every piece below looks removable and is not:

- **Expansion protocol:** node functions return
  `{"result": (...), "expand": graph.finalize()}` — ComfyUI splices the returned subgraph
  into the running prompt. `LoopEndSimple.loop_end` emits: `ComfyAngel_GetLength` →
  `ComfyAngel_FlowStateExtractor` → `ComfyAngel_MathInt`(+1) → `ComfyAngel_Compare` →
  per-result `ComfyAngel_Accumulate` → `ComfyAngel_WhileLoopEndSimple`.
- **The rawLink asymmetry:** `LoopEndSimple`/`WhileLoopEnd*` declare
  `"flow": ("FLOW_CONTROL", {"rawLink": True})` — they need the *link* `[node_id, slot]`
  to find the LoopStart node. `FlowStateExtractor` declares `"flow_state": ("FLOW_CONTROL",)`
  with the in-source comment "No rawLink - we want the actual value" — it needs the
  *value* (a dict `{index, acc1, acc2}` riding inside FLOW_CONTROL). Swap either and the
  loop dies only at queue time.
- **Iteration = re-cloning the whole contained subgraph:** `WhileLoopEndSimple.while_end`
  walks `dynprompt` (`explore_dependencies`/`collect_contained`), re-creates every
  contained node with `graph.node(class_type, "Recurse" if node_id == unique_id else node_id)`
  + `set_override_display_id(node_id)`, then re-seeds the cloned LoopStart through hidden
  inputs: `set_input("_index", next_index)` / `set_input("_accumulated1", …)` /
  `set_input("_accumulated2", …)`. The `"Recurse"` alias is how the clone finds *itself*
  to chain the next iteration.
- **Any-type bypass trio** (`utils/loop_utils.py`): `AlwaysEqualProxy(str)` overrides
  `__eq__`/`__ne__` to always match (singleton `any_type = AlwaysEqualProxy("*")`);
  `TautologyStr` never not-equals; `ByPassTypeTuple.__getitem__` clamps every index to 0
  **on purpose** (dynamic return types). These `str`-subclass hacks are what defeats
  frontend type validation — the canonical community pattern, not sloppy code.
- **`accumulate_results` list-fallback contract** (`utils/loop_utils.py`): concatenates
  tensors on the batch dim, **but silently returns a Python list when H/W differ**
  ("Sizes don't match - return as list instead"). Therefore **loop output is
  tensor-OR-list-of-tensors** — every consumer must handle both. `ImageBridge` does
  (its `add_tensor` split + nested-list flattening in `widget_nodes.py`); a new node
  consuming loop output that assumes tensor will crash only on mixed-size batches.
  This heterogeneous-size problem was fought 3× in history (loader `resize_mode`,
  the accumulate fallback, bridge padded preview) — it is a problem CLASS here.

## 6. Repo rituals and traps (each cost real debugging time)

| Ritual/trap | Rule | Evidence |
|---|---|---|
| Hiding a node | `DEPRECATED = True` on the class is the ONLY working hide; removing it from `NODE_DISPLAY_NAME_MAPPINGS` does NOT hide it | `docs/design/TODO.md` Lessons Learned #1 + 9 live uses in `loop_nodes.py` |
| Post-execute text preview in a node | Python: `OUTPUT_NODE = True` + return `{"ui": {"text": [result]}, "result": (result,)}`; JS: `ComfyWidgets["STRING"]` inside `onExecuted` (pythongosssss ShowText pattern). Custom draw widgets never receive backend messages | TODO.md Lessons #2 |
| New HTTP endpoint | `api_routes.py` via `@routes.post("/comfyangel/…")` on `PromptServer.instance.routes`; registered by import side-effect in `__init__.py` (failure caught+printed, not fatal) | TODO.md Lessons #3 + `__init__.py` |
| V3 registration trap | `__init__.py` exports module-level `NODE_CLASS_MAPPINGS` AND a conditional `comfy_entrypoint` whose `get_node_list()` returns `[]`. Per comfy-node-craft `references/core-internals.md` § Registration, core detects the module-level `comfy_entrypoint` — the moment a real V3 node is added to that list in this same module, mixed registration silently misbehaves. Harmless today ONLY because the list is empty. Fix/comment this FIRST in any V3 work | `__init__.py` "V3 API registration" block, verified |
| Tensor discipline | `ensure_bhwc` at node entry · `clone()` before mutating cached tensors · `torch.no_grad()` around pixel loops · `is not None` for tensor truthiness · batch-loop via `images[i:i+1]` slices | Canonical table in repo CLAUDE.md § Key Gotchas — pointer, not restated |
| Metadata parser scope | `utils/metadata_parser.py` is heuristic BY DESIGN: A1111 key-value regex + `<lora:…>` scan; ComfyUI-JSON walk with fuzzy loader matching and a "looks like a prompt" scorer (spaces/commas/len>20, skip paths + `.safetensors` etc.). It will misattribute on exotic graphs. Extend the candidate lists; don't rewrite it spec-complete | verified in source, "Smart prompt detection" block |
| Thai text rendering | Font ladder prioritizes Thai-capable system fonts: Leelawadee UI → Tahoma → Segoe → mono (Windows); Thonburi (macOS); Garuda/TlwgTypo/NotoSansThai (Linux) — `utils/text_renderer.py`. Keep the `# path-lint-skip` comment (guards claude-master path lint; the F: install copy legitimately lacks it) | verified |
| Agent/tooling discovery gap | Zero `DESCRIPTION` attributes and only 4 `tooltip`s repo-wide (2 in loop_nodes, 2 in overlay_nodes — grep-verified 2026-07-17). This is exactly what Comfy MCP/agents read for node discovery; part of the queued modernize scope | grep |
| Blend-mode contradiction | CLAUDE.md non-goal "❌ Layer/Blend modes → use ComfyUI_LayerStyle" vs `SmartCompositeXY._apply_blend_mode` implementing 11 per-pixel numpy modes in `widget_nodes.py`. Resolve (trim to `normal` or amend the non-goal) in the next shipped version — don't extend the modes | verified both sides |
| Stale cold docs | `docs/design/TODO.md` says "21 nodes" and lists registry publish as pending (it shipped, v0.7.0). Repo CLAUDE.md is the current truth; TODO.md is valuable ONLY for its Lessons Learned section | verified |
| `node.zip` (8.7 MB, repo root) | old manual-distribution artifact, gitignored — ignore it, never ship it | verified present, untracked |

## 7. The queued modernize decision (live state, do not re-decide)

- Inbox item: claude-master `handoff/inbox.yaml` id `2026-07-13-comfyangel-modernize-decision`
  — `status: queued`, `decision_needed: true` (verified 2026-07-17). Decision owner:
  Pi-Ra — INFERRED from `category: decision` (the entry has no explicit `owner:` field).
  **Safe default while queued: do nothing.** Never re-raise the question; never write as
  settled.
- If approved (option A), the ordered cutline is
  `research/comfy-node-craft-2026-07/08-comfyangel-assessment.md` §4 "First-milestone
  cutline": fix/comment the §6 V3 registration trap → port the 4 overlay nodes first as
  the V3 pilot (self-contained, no GraphBuilder) → add registry `Tags` +
  `supported_comfyui_version` → add lint/tests + node-diff CI (cookiecutter-comfy-extension)
  → defer widget/loader/loop ports and the blend-mode call to milestone 2. The loop nodes
  are the RISKIEST port — their machinery (§5) is V1-shaped end-to-end (`hidden` inputs,
  `rawLink`, `DEPRECATED` hides).
- Regardless of the decision, §§2–3 of this skill stay binding: there is no test suite,
  no lint config, no node-diff CI today (no `tests/`, no tool config in `pyproject.toml`
  — verified 2026-07-17), so the ABI is protected only by discipline.
- Market context (assessment, web-checked 2026-07-13, DOC-CLAIM): Parameter Overlay is
  still the unique differentiator; the generic text/JSON utility nodes are commodity —
  invest in the former.

## 8. Machine-local state

| Item | SiraPC (VERIFIED 2026-07-17, hostname `SiraPC`) | laptop SIRA_TUF_2025 | Re-verify |
|---|---|---|---|
| ComfyUI install root | `F:/ComfyUI_windows_portable` | `D:/ComfyUI_windows_portable` — DOC-CLAIM from exec-comfy SKILL.md probe order | `ls F:/ComfyUI_windows_portable D:/ComfyUI_windows_portable 2>&1` |
| Installed pack copy | `F:/…/ComfyUI/custom_nodes/comfyangel` — no `.git`, has `.tracking`, v0.7.0, code in sync with repo (§3) | UNVERIFIED | the §3 `diff -rq` |
| Server | local `http://127.0.0.1:8188` when running; start/poll recipe = exec-comfy SKILL.md § launch block (uses `python_embeded/python.exe -s ComfyUI/main.py --windows-standalone-build`) | same recipe, D: root | `curl -s http://127.0.0.1:8188/system_stats` |
| Repo git state | clean, `main` in sync with origin at authoring time — never trust this; re-check | UNVERIFIED | `git -C D:/ComfyAngel status -sb` |

## 9. Open decisions

- `2026-07-13-comfyangel-modernize-decision` (claude-master `handoff/inbox.yaml`) — see §7.

## 10. Provenance and maintenance

- **Source:** Phase-1 brief `D:/FableLegacy/briefs/ComfyAngel.md` (2026-07-17) + live
  re-verification on `SiraPC`, 2026-07-17. Author: Fable 5 (claude-fable-5).
- **VERIFIED this session (read/ran on SiraPC):** repo CLAUDE.md (whole) · `__init__.py`
  (whole — V3 stub, registration hub, WEB_DIRECTORY, api_routes import) · `pyproject.toml` ·
  `.github/workflows/publish.yml` · all 28 node_id registrations + 9 DEPRECATED flags
  (grep) · `utils/loop_utils.py` (whole) · `loop_nodes.py` lines 100–300 (expansion,
  rawLink, Recurse, hidden-input re-seed) + rawLink/hidden/Recurse greps across the file ·
  `docs/design/TODO.md` (whole) · `text_renderer.py` font ladder · `metadata_parser.py`
  prompt-detection block · ImageBridge flattening block · api_routes endpoint list +
  JS-caller grep (only `folder_widget.js` calls 2 of 4) · CATEGORY grep (7 distinct) ·
  F:-install existence/no-.git/`.tracking` + full-tree `diff -rq` vs repo · exec-comfy
  workflow grep (2 `ComfyAngel_ImageBridge` hits) · inbox item status · git tags 0.1.0–0.7.0,
  tag 0.7.0 = `fd52f43` (2026-01-20) · absence of tests/lint config · comfy-node-craft
  skill + 4 references exist · assessment §4 heading exists.
- **UNRUN:** the §3 copy command · any server start/restart · any publish command.
- **DOC-CLAIM:** laptop install root (exec-comfy SKILL.md) · market-uniqueness of
  Parameter Overlay (assessment's 2026-07-13 web check) · registry immutability semantics
  behind the "Version already exists" trap (repo CLAUDE.md).
- **Volatile — re-verify before relying:**
  - repo↔install drift: the §3 `diff -rq` (baseline 2026-07-17: code-identical except the
    two benign lines named there)
  - ABI consumers: `grep -rn '"ComfyAngel_' D:/claude-master/skills/exec-comfy/workflows/*.json`
  - modernize decision: `grep -A8 comfyangel-modernize D:/claude-master/handoff/inbox.yaml`
  - latest published version: `git -C D:/ComfyAngel tag` vs `pyproject.toml` version
- **Queued upstream side-actions** (execute under each repo's own change control, not here):
  1. ComfyAngel CLAUDE.md § Development Workflow omits the repo→install sync step entirely
    (the §3 split-brain is undocumented in-repo). One-paragraph doc fix in D:/ComfyAngel.
  2. `docs/design/TODO.md` staleness ("21 nodes", publish "pending") — either stamp it
    HISTORICAL at the top or fix the two rows, keeping Lessons Learned intact.
- **No `scripts/` shipped, deliberately:** every runnable here is a one-liner (`diff`,
  `grep`, `git tag`) already embedded inline; a script would fork nothing but add drift.

## 11. Acceptance task

**Task `abi-safe-edit-dryrun`** — given ONLY this skill, a fresh Sonnet-class session must
answer in writing (no repo access needed):

(a) You edited `D:/ComfyAngel/nodes/widget_nodes.py` on SiraPC, restarted ComfyUI, and see
no behavior change. State the cause, the detect command, and the two properties of the
running copy that prove it isn't a git checkout (§3).
(b) You want to rename `ComfyAngel_ImageBridge` to `ComfyAngel_Bridge`. Name the three
external consumer classes of the id, the exact grep for the in-house one, and the three
required steps before the rename may ship (§2).
(c) A Simple-loop run over mixed-size images feeds a downstream node that crashes on
`.shape`. Explain why the loop output is a list here, which shipped node already tolerates
it, and the contract every new consumer must honor (§5).
(d) List the publish sequence for v0.8.0 including the invariant between git tag and
pyproject version, and what CI exit code 2 means (§4).

PASS = all four match §§2–5. Log PASS/FAIL + date in
`D:/FableLegacy/reviews/acceptance-log.md`.
