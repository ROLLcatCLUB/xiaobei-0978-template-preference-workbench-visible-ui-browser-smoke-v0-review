# Xiaobei 0978A-F Workbench Visible UI Browser Smoke V0 Review

This review area contains `0978A-0978F`.

## Scope

This package reviews the minimal real Workbench UI apply from 0977. It captures a headless browser screenshot and validates static DOM markers. It does not perform any new UI apply, backend change, provider call, memory read/write, database write, route, or endpoint.

## Stage Summary

```text
0978A=GATE_PASS
0978B=PASS_WITH_VISIBILITY_CAVEAT
0978C=PASS_WITH_FIRST_VIEWPORT_CAVEAT
0978D=HOLD_FOR_PLACEMENT_REPAIR
0978E=REPAIR_RECOMMENDED
0978F=SEALED_WITH_PRODUCT_CAVEAT
SCREENSHOT_CAPTURED=true
DOM_MARKER_CHECKS_PASS=true
FIRST_VIEWPORT_VISIBLE=false
NEXT_STAGE=0979A_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_PLACEMENT_REPAIR_SCOPE_CONTRACT
```

## Validation

```powershell
python -m py_compile scripts/validate_template_preference_workbench_visible_ui_*0978*.py
python scripts/validate_template_preference_workbench_visible_ui_browser_smoke_v0_seal_0978F.py --root . --external-dir reports/0978F_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_BROWSER_SMOKE_V0_SEAL_20260607_100213
```

Expected marker:

```text
ALL_0978F_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_BROWSER_SMOKE_V0_SEAL_CHECKS_OK
```
