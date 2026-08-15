# ComfyAngel — Architecture & Development Reference

> Relocated from CLAUDE.md (index+reference split). Load on demand — not needed every turn.

## Project Structure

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
├── docs/                    # PRD.md · design/ · folder-validation.md · this file
├── examples/                # Example workflows
├── assets/                  # README screenshots
├── README.md                # Registry-facing feature docs (A-Z node index)
├── AGENTS.md                # Codex bridge pointer
└── research/                # Research findings
```

## Node Anatomy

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

## ComfyUI Data Types

| Type | Description |
|------|-------------|
| `IMAGE` | Tensor shape (B, H, W, C), values 0.0-1.0 |
| `MASK` | Tensor shape (B, H, W), values 0.0-1.0 |
| `LATENT` | Dict with "samples" key |
| `CONDITIONING` | List of [cond, pooled_dict] |
| `MODEL` | UNet model |
| `CLIP` | CLIP model |
| `VAE` | VAE model |

(Deeper coverage of the node API, execution and caching lives in the `/comfy-node-craft` skill, `references/core-internals.md`.)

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

## Testing Nodes

```bash
# Restart ComfyUI to reload nodes
# Or use ComfyUI-Manager's "Reload Custom Nodes"

# Check console for errors
python main.py --listen
```

## Common Patterns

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
