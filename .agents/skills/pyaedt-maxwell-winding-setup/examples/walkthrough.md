# Prompt Walkthrough: PyAEDT Maxwell 2D/3D Stator Winding & Excitation Builder

## Example User Prompt
> "Use `pyaedt-maxwell-winding-setup` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `pyaedt-maxwell-winding-setup` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/pyaedt-maxwell-winding-setup/scripts/build_maxwell_winding.py --input .agents/skills/pyaedt-maxwell-winding-setup/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
