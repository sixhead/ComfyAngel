---
purpose: |
  Let me build the custom image-generation pieces my AI-art needs so I can create images off-the-shelf tools can't — sharpening a creative craft I'm proud of and can show others.
---

# AGENTS.md — ComfyAngel

> **Docs:** `docs/PRD.md` (full spec) · `docs/architecture.md` (structure tree, node anatomy, data types, parameter-overlay design, testing, common patterns) · `docs/design/` · `docs/folder-validation.md`

> **Maintainer runbooks** (absorbed from FableLegacy, now in-repo): `.claude/skills/` — start at `.claude/skills/comfyangel-carryforward/SKILL.md` (node_id ABI, D:-vs-F: deploy split-brain). Any skill banner saying ⚠️ PARTIAL → re-verify flagged sections before use (audit: `D:/claude-master/research/2026-07-31-fablelegacy-absorption/`).

---

## Project Overview

**ComfyAngel** — Custom nodes สำหรับ ComfyUI ที่เน้น:
1. **Parameter Overlay** — วาด workflow params บนรูป (ไม่มีใครทำ!)
2. **Visual Widgets** — UI ที่ใช้ง่ายกว่า nodes ปกติ
3. **Loop Nodes** — true loop (ไม่ต้องพึ่ง Auto Queue) วน process ทีละ item แล้วเก็บผลลัพธ์
4. **Loader/Batch Nodes** — โหลดรูปทั้งโฟลเดอร์แบบมี validation + history, แยก image batch

**Tech Stack:** Python + PyTorch + Pillow + ComfyUI API (V1 + V3)

**Status:** v0.7.0 live on ComfyUI Registry · CI publish via `.github/workflows/publish.yml` · **28 registered nodes** across `nodes/overlay_nodes.py` (4), `nodes/widget_nodes.py` (11), `nodes/loader_nodes.py` (2), `nodes/loop_nodes.py` (11 — incl. internal loop-control nodes)

### What We DO NOT Build (มีคนทำแล้ว)
- ❌ Layer/Blend modes → ใช้ [ComfyUI_LayerStyle](https://github.com/chflame163/ComfyUI_LayerStyle)
- ❌ Filters (Brightness/Contrast) → ใช้ LayerStyle หรือ Virtuoso
- ❌ Mask operations → ใช้ LayerStyle
- ❌ Basic resize/crop → ใช้ ComfyUI Essentials

### What We BUILD (Unique Value)
| Node | Why Unique |
|------|------------|
| `Parameter Overlay` | วาด metadata บนรูป (ไม่ใช่แค่ embed ใน file) |
| `Custom Text Overlay` | วาด text บนรูป |
| `Smart Crop` | มี visual crop selector widget |
| `Smart Composite` | visual position picker สำหรับวาง watermark/overlay |
| `Solid Color` / `Color Picker` | มี visual color picker widget |
| `Loop Start` / `Loop End` (Simple + Advanced) | true loop วน process ทีละ item ไม่ต้องพึ่ง Auto Queue |
| `Load Images Batch from Folder` / `Split Image Batch` | โหลดทั้งโฟลเดอร์แบบมี validation + history |
| `Text Permutation` | gen prompt combinations จาก `{cat,dog} on {chair,sofa}` syntax |
| `JSON Extract` | ดึงค่าจาก JSON ด้วย field path พร้อม visual browser |
| `Resolution Picker` / `Image Info` / `Image Bridge` / `Workflow Metadata` / `Text Combine` | visual widget nodes เสริมเวิร์กโฟลว์ |

---

## Key Gotchas

| Issue | Solution |
|-------|----------|
| Tensor shape mismatch | ComfyUI uses BHWC format (Batch, Height, Width, Channel) |
| Squeezed tensor | ตรวจสอบ `if image.dim() == 3: image = image.unsqueeze(0)` |
| Modifying cached data | ใช้ `image.clone()` ก่อน modify เสมอ |
| Tensor truthiness | ใช้ `if mask is not None:` ไม่ใช่ `if mask:` |
| Memory leaks | ใช้ `torch.no_grad()` และ clear unused tensors |
| Node not showing | ตรวจสอบ `NODE_CLASS_MAPPINGS` ใน `__init__.py` |
| JS widget not loading | ตรวจสอบ `WEB_DIRECTORY` และ path |

---

## Publishing to Registry

**สำคัญ:** ComfyUI Registry ใช้ **git tags** เพื่อระบุ version ที่ download ได้

```bash
# 1. แก้ version ใน pyproject.toml
version = "0.7.0"

# 2. Commit การเปลี่ยนแปลง
git add pyproject.toml
git commit -m "chore: bump version to 0.7.0"

# 3. สร้าง git tag (ต้องตรงกับ version ใน pyproject.toml)
git tag 0.7.0

# 4. Push ทั้ง commit และ tag
git push origin main --tags
```

| Issue | Solution |
|-------|----------|
| Manager install version เก่า | ตรวจสอบว่ามี git tag สำหรับ version นั้นหรือยัง |
| "Version already exists" error | Version นี้ publish ไปแล้ว ต้อง bump version ใหม่ |
| Exit code 2 | `REGISTRY_ACCESS_TOKEN` secret ไม่ถูกต้อง |

---

## Skills & Agents

### Primary Skill: `/comfy-node-craft`

**ใช้ skill นี้สำหรับงาน ComfyUI node ทุกอย่าง** — V3-first, UX, perf, publishing, ทั้งออกแบบและ implement

| Task | Reference |
|------|-------|
| Node API, data types, execution/caching | `references/core-internals.md` |
| VRAM/speed optimization | `references/performance.md` |
| Node UX, JS widgets, frontend | `references/ux-frontend.md` |
| Scaffolding, CI, registry publish | `references/publishing-ecosystem.md` |

---

## Lessons Learned (Project Level)

*(เพิ่มบทเรียนเฉพาะ project นี้ที่นี่)*
