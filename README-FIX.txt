CRICKET SCORER BY JCL — FINAL SCORING BUTTON FIX

Based on the latest previously supplied scoring ZIP.

Fix:
- One capture-phase document handler now handles every button[data-run] (0–6), without depending on the .runs wrapper.
- It also handles WICKET and opens the existing wicket dialog.
- The handler survives scoring panel re-renders.
- No button colours, dimensions, grid layout, Firebase module, or overlay design were changed.

Replace index.html in the GitHub repository root. The two overlay files are included unchanged for a complete file set.

Validation: replacement handler syntax and ZIP integrity checked. Real Firebase/PRISM live testing remains required.
