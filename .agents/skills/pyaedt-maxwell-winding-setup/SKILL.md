---
name: pyaedt-maxwell-winding-setup
description: "PyAEDT Maxwell 2D/3D Stator Winding & Excitation Builder. Use when the user asks to automate pyaedt maxwell 2d/3d stator winding & excitation builder, run ansys cae workflows (ansys.aedt.core.Maxwell2d, assign_winding, add_winding_coils), or generate validated engineering outputs (winding_layout.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: ansys_cae
  author: hmp30072003-byte
  version: "1.0.0"
---

# PyAEDT Maxwell 2D/3D Stator Winding & Excitation Builder

## Purpose
Assigning 3-phase slot-pole winding matrices, coil turns, and phase angles in ANSYS Maxwell GUI is repetitive and prone to polarity mistakes.

## Engineering Context
Computes balanced star-of-slots winding distributions, fundamental winding factor kw1, and emits PyAEDT Maxwell2d/3d excitation definitions.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `build_maxwell_winding.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/build_maxwell_winding.py`

| Flag | Description |
| --- | --- |
| `--slots` | CLI parameter for `build_maxwell_winding.py` |
| `--poles` | CLI parameter for `build_maxwell_winding.py` |
| `--layers` | CLI parameter for `build_maxwell_winding.py` |
| `--turns` | CLI parameter for `build_maxwell_winding.py` |
| `--dry-run` | CLI parameter for `build_maxwell_winding.py` |
| `--output` | CLI parameter for `build_maxwell_winding.py` |

Example invocation:
```bash
python .agents/skills/pyaedt-maxwell-winding-setup/scripts/build_maxwell_winding.py --input .agents/skills/pyaedt-maxwell-winding-setup/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `winding_layout.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
