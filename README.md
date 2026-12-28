# Sigma Detection Portfolio

## Purpose
Detection rules derived from SOC analyst experience, with test cases and FP analysis.

## Rules

| Rule | ATT&CK | Log Source | Level |
|------|--------|------------|-------|
| Suspicious PowerShell Encoded Command | T1059.001 | process_creation | medium |
| Suspicious Recon Tool Execution from Unusual Parent | T1046, T1018 | process_creation | medium |


## Testing (to-do)
Each rule has a corresponding test file under `tests/`, including TP/TN events and expected metrics.

## Validation
All rules pass `sigma check`.