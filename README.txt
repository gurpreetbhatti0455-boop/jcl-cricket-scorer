Cricket Scorer by JCL — Overlay Render Fix

Included:
- index.html: copied byte-for-byte from the latest index.html supplied on 02-Jan-2027.
- overlay.html: fixed an undefined `scorecard` reference in render(); bowler rows now read from d.LiveScorecard.bowlers. Removed the visible "MATCH STARTING SHORTLY" text and force-hidden the pre-match banner.
- overlay-silver.html: same overlay fix for the silver theme.

Why this matters:
The undefined `scorecard` reference could throw during render after the main score had been drawn but before the current-over ball row and live-connection status were refreshed. This matches the screenshot symptom where the score is visible but "Connecting to live score…" remains and the current-over display is blank/WAIT.

Validation:
- ZIP integrity checked.
- Overlay JavaScript syntax checked with Node.
- index.html is unchanged byte-for-byte from the supplied source.
- This is static validation, not a live Firebase/browser test. The separate delayed Four/Six/Wicket publishing symptom cannot be certified as fixed without testing the live app.
