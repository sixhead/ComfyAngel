---
purpose: |
  Let me build the custom image-generation pieces my AI-art needs so I can create images off-the-shelf tools can't — sharpening a creative craft I'm proud of and can show others.
---

# CLAUDE.md — ComfyAngel

> **Maintainer runbook** (Fable-authored hand-off, read-on-demand — re-verify facts before relying): `D:/FableLegacy/skills/comfyangel-carryforward/SKILL.md` (node_id ABI, D:-vs-F: deploy split-brain) · full library index → `D:/FableLegacy/reviews/2026-07-17-phase1-review.md`

> **Docs:** ดู `docs/PRD.md` สำหรับ full specifications

---

## Project Overview

**ComfyAngel** — Custom nodes สำหรับ ComfyUI ที่เน้น:
1. **Parameter Overlay** — วาด workflow params บนรูป (ไม่มีใครทำ!)
2. **Visual Widgets** — UI ที่ใช้ง่ายกว่า nodes ปกติ
3. **Loop Nodes** — true loop (ไม่ต้องพึ่ง Auto Queue) วน process ทีละ item แล้วเก็บผลลัพธ์
4. **Loader/Batch Nodes** — โหลดรูปทั้งโฟลเดอร์แบบมี validation + history, แยก image batch

**Tech Stack:** Python + PyTorch + Pillow + ComfyUI API (V1 + V3)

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

## Architecture

### Project Structure

```
ComfyAngel/
├── __init__.py              # Node registration (V1 + V3 dual support)
├── api_routes.py            # Flask/API routes (folder browse, etc.)
├── pyproject.toml           # Registry metadata
├── requirements.txt
├── nodes/
│   ├── __init__.py
│   ├── overlay_nodes.py     # Parameter Overlay (main feature!)
│   ├── widget_nodes.py      # Visual widget nodes (Crop/Composite/Color/Text/JSON...)
│   ├── loader_nodes.py      # Load Images Batch from Folder, Split Image Batch
│   └── loop_nodes.py        # True-loop nodes (Simple + Advanced Start/End)
├── utils/
│   ├── __init__.py
│   ├── tensor_ops.py        # BHWC handling, squeeze fix
│   ├── metadata_parser.py   # Parse PNG metadata (A1111, ComfyUI format)
│   ├── text_renderer.py     # System font text rendering
│   ├── color_utils.py       # Color conversion/eyedropper helpers
│   └── loop_utils.py        # Loop-state helpers
├── js/                      # Frontend widgets
│   ├── crop_widget.js
│   ├── composite_widget.js
│   ├── color_widget.js
│   ├── color_utils.js
│   ├── folder_widget.js
│   ├── json_extract_widget.js
│   ├── resolution_widget.js
│   └── text_preview_widget.js
├── docs/
│   └── PRD.md
├── examples/                # Example workflows
├── assets/                  # README screenshots
├── README.md                # Registry-facing feature docs (A-Z node index)
├── AGENTS.md                # Codex bridge pointer
└── research/                # Research findings
```

### Node Anatomy

```python
class MyCustomNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "image": ("IMAGE",),
                "strength": ("FLOAT", {"default": 1.0, "min": 0.0, "max": 1.0}),
            },
            "optional": {
                "mask": ("MASK",),
            }
        }

    RETURN_TYPES = ("IMAGE",)
    RETURN_NAMES = ("image",)
    FUNCTION = "process"
    CATEGORY = "ComfyAngel"

    def process(self, image, strength, mask=None):
        # Implementation
        return (result_image,)
```

### Key Gotchas

| Issue | Solution |
|-------|----------|
| Tensor shape mismatch | ComfyUI uses BHWC format (Batch, Height, Width, Channel) |
| Squeezed tensor | ตรวจสอบ `if image.dim() == 3: image = image.unsqueeze(0)` |
| Modifying cached data | ใช้ `image.clone()` ก่อน modify เสมอ |
| Tensor truthiness | ใช้ `if mask is not None:` ไม่ใช่ `if mask:` |
| Memory leaks | ใช้ `torch.no_grad()` และ clear unused tensors |
| Node not showing | ตรวจสอบ `NODE_CLASS_MAPPINGS` ใน `__init__.py` |
| JS widget not loading | ตรวจสอบ `WEB_DIRECTORY` และ path |

### ComfyUI Data Types

| Type | Description |
|------|-------------|
| `IMAGE` | Tensor shape (B, H, W, C), values 0.0-1.0 |
| `MASK` | Tensor shape (B, H, W), values 0.0-1.0 |
| `LATENT` | Dict with "samples" key |
| `CONDITIONING` | List of [cond, pooled_dict] |
| `MODEL` | UNet model |
| `CLIP` | CLIP model |
| `VAE` | VAE model |

---

## Parameter Overlay Implementation

### Approach: อ่าน Metadata จากรูปที่ Save แล้ว

```
[Save Image w/Metadata] → [Load Image] → [Parameter Overlay] → [Preview/Save]
```

**ไม่ใช้** hidden PROMPT input → ใช้ PNG metadata แทน (ง่ายกว่า + ใช้กับรูปเก่าได้)

### Metadata Formats ที่ต้อง Support

```python
# A1111 format: "parameters" key
metadata["parameters"] = "prompt text\nNegative: ...\nSteps: 30, CFG: 7, Seed: 12345..."

# ComfyUI format: "prompt" key (JSON)
metadata["prompt"] = '{"3": {"class_type": "KSampler", "inputs": {...}}}'
```

---

## Implementation Phases

| Phase | Focus | Status |
|-------|-------|--------|
| 1 | Project Setup (V1+V3, pyproject.toml) | ✅ |
| 2 | **Parameter Overlay** (metadata parser, text render) | ✅ |
| 3 | Visual Widgets - Crop & Color | ✅ |
| 4 | Visual Widgets - Position | ✅ |
| 5 | Loop Nodes + Loader/Batch Nodes | ✅ |
| 6 | Polish & Registry Publish | ✅ (v0.7.0 live on ComfyUI Registry, CI publish via `.github/workflows/publish.yml`) |

**Total: 28 registered nodes** across `nodes/overlay_nodes.py` (4), `nodes/widget_nodes.py` (11), `nodes/loader_nodes.py` (2), `nodes/loop_nodes.py` (11 — incl. internal loop-control nodes)

---

## Development Workflow

### Testing Nodes

```bash
# Restart ComfyUI to reload nodes
# Or use ComfyUI-Manager's "Reload Custom Nodes"

# Check console for errors
python main.py --listen
```

### Publishing to Registry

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

**Gotchas:**
| Issue | Solution |
|-------|----------|
| Manager install version เก่า | ตรวจสอบว่ามี git tag สำหรับ version นั้นหรือยัง |
| "Version already exists" error | Version นี้ publish ไปแล้ว ต้อง bump version ใหม่ |
| Exit code 2 | `REGISTRY_ACCESS_TOKEN` secret ไม่ถูกต้อง |

### Common Patterns

**Image Batch Processing:**
```python
def process(self, images):
    results = []
    for i in range(images.shape[0]):
        img = images[i]  # Single image (H, W, C)
        # Process...
        results.append(processed)
    return (torch.stack(results),)
```

**Optional Inputs:**
```python
def process(self, required_input, optional_input=None):
    if optional_input is not None:
        # Use optional
    else:
        # Default behavior
```

---

## Skills & Agents

### Primary Skill: `/comfy-node-craft`

**ใช้ skill นี้สำหรับงาน ComfyUI node ทุกอย่าง** — V3-first, UX, perf, publishing, ทั้งออกแบบและ implement (superseded the retired comfyui-node-designer/-spec/pytorch-tensors/image-processing/text-rendering/advanced-comfyui, 2026-07-13)

| Task | Reference |
|------|-------|
| Node API, data types, execution/caching | `references/core-internals.md` |
| VRAM/speed optimization | `references/performance.md` |
| Node UX, JS widgets, frontend | `references/ux-frontend.md` |
| Scaffolding, CI, registry publish | `references/publishing-ecosystem.md` |

---

## Lessons Learned (Project Level)

*(เพิ่มบทเรียนเฉพาะ project นี้ที่นี่)*

> Absorbed FableLegacy runbooks (2026-07-31) live in `.claude/skills/` — any skill whose banner says ⚠️ PARTIAL needs its flagged sections re-verified before use (audit: D:/claude-master/research/2026-07-31-fablelegacy-absorption/).
