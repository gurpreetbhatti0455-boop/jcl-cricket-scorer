Cricket Scorer by JCL — No Coming Soon Overlay Flow

Replace these three files in your GitHub repository:
- index.html
- overlay.html
- overlay-silver.html

Changes:
- Removed the Coming Soon/pre-match banner from both overlay themes.
- Removed the rule that hid the live scoreboard until both batter names and bowler name were present.
- The normal live scoreboard is now visible from the first Firebase snapshot, initially showing the default score until live data arrives.
- If the overlay link is missing or Firebase has not published a document yet, the scoreboard remains visible and the connection status is shown; no Coming Soon screen is displayed.
- Kept the current scorer-side Copy Overlay Link and player-selection flow and the previous bounded link-verification fix.

Validation:
- JavaScript syntax checks for all executable script blocks.
- ZIP integrity check.

Not verified:
- Live Firestore/PRISM runtime behavior. This change removes the pre-match display gate; it does not by itself prove the separate Four/Six/Wicket sync issue is fixed.
