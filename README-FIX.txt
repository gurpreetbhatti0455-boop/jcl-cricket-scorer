CRICKET SCORER BY JCL — RENDER-AWARE SCORING BUTTON FIX

Root cause addressed:
The scoring panel is rebuilt by render() after each ball. Binding only once to the old button elements can leave the newly-rendered Four, Six and Wicket buttons without their click handlers.

Fix:
- Removed the previous document-level capture scoring handler.
- Added direct click handlers to all run buttons (0–6) and Wicket.
- Wrapped render() so handlers are rebound every time the scoring panel is rebuilt.
- The existing addBatRuns() and wicket dialog logic are retained.
- No scoring button colours, sizes, layout, or overlay files were changed.

Replace index.html in the GitHub repository root. Overlay files are included unchanged.
Validation: JavaScript syntax and ZIP integrity checked. Real live/Firebase/PRISM testing remains required.
