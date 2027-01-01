CRICKET SCORER BY JCL — CLEAN SINGLE SCORING HANDLER

Based on the user's uploaded 658(1).zip.

- Replaced only the active appended scoring controller in index.html.
- Every run button carrying data-run (0 through 6, including 4 and 6) now uses the exact same direct onclick handler and calls addBatRuns(value).
- WICKET uses the same handler and opens the existing wicket dialog.
- Removed the capture-phase event listener and stopImmediatePropagation behaviour.
- Original app functions and both overlay files are otherwise preserved from the supplied ZIP.

Replace index.html, overlay.html and overlay-silver.html in the repository root.
Validation: new handler syntax and ZIP integrity checked. Browser/Firebase/PRISM live testing remains necessary.
