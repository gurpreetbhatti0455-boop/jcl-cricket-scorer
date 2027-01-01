CRICKET SCORER BY JCL — ONE SCORING HANDLER

Based on the newly uploaded 658(1).zip.

The active scoring controls now share one click handler:
- 0, 1, 2, 3, 4, 5 and 6 all call addBatRuns(value).
- WICKET uses the existing wicket dialog and confirmation workflow.
- This removes the old delegated capture handler that could intercept scoring button events inconsistently.
- overlay.html and overlay-silver.html are preserved from the supplied ZIP.

Replace these files in the GitHub repository root:
index.html
overlay.html
overlay-silver.html

Validation: the new handler passes Node syntax validation and the ZIP passes integrity validation. A real match/Firebase/PRISM test remains necessary.
