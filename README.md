# PyAEDT Maxwell 2D/3D Stator Winding & Excitation Builder

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**ANSYS CAE** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Assigning 3-phase slot-pole winding matrices, coil turns, and phase angles in ANSYS Maxwell GUI is repetitive and prone to polarity mistakes.

## Engineering Context
Computes balanced star-of-slots winding distributions, fundamental winding factor kw1, and emits PyAEDT Maxwell2d/3d excitation definitions.

Key integrated APIs and concepts:
- `ansys.aedt.core.Maxwell2d`
- `assign_winding`
- `add_winding_coils`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/pyaedt-maxwell-winding-setup/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/build_maxwell_winding.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (ansys.aedt.core.Maxwell2d, assign_winding)"]
    M --> O["Structured Artifacts (winding_layout.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/pyaedt-maxwell-winding-setup` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/pyaedt-maxwell-winding-setup ~/.gemini/antigravity/skills/pyaedt-maxwell-winding-setup
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/pyaedt-maxwell-winding-setup .claude/skills/pyaedt-maxwell-winding-setup
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/pyaedt-maxwell-winding-setup ~/.codex/skills/pyaedt-maxwell-winding-setup
```

## Usage Example

```bash
python .agents/skills/pyaedt-maxwell-winding-setup/scripts/build_maxwell_winding.py --input .agents/skills/pyaedt-maxwell-winding-setup/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/pyaedt-maxwell-winding-setup/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/pyaedt-maxwell-winding-setup/scripts/build_maxwell_winding.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/pyaedt-maxwell-winding-setup/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/pyaedt-maxwell-winding-setup/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
