Cricket Scorer by JCL - Public Overlay Sync Fix

Replace these three files in your GitHub repository:
- index.html
- overlay.html
- overlay-silver.html

Main change:
The live overlay's PublicMatches document is now written independently before the private Matches history document. A failure in the private history write can no longer cancel the public overlay update (the previous writeBatch made both writes atomic).

Validation performed:
- ZIP integrity test
- JavaScript syntax checks for all executable script blocks

Not verified here:
- Live Firebase permissions / Firestore Rules
- Live browser + PRISM overlay behavior
