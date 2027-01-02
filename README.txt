Cricket Scorer by JCL — Immediate Public Overlay Sync Fix

Replace these three files in your GitHub repository:
- index.html
- overlay.html
- overlay-silver.html

Change:
- Every scoring render requests a fresh PublicMatches write.
- PublicMatches updates carry a unique SyncVersion and SyncUpdatedAtMs.
- The public overlay write is completed before the private Matches history write.
- A failure in private match history cannot block the public overlay update.
- Overlay records the latest SyncVersion for diagnostic visibility.

Validation:
- HTML script blocks are extracted and JavaScript syntax-checked.
- ZIP integrity is checked.

Not verified:
- Live Firebase permissions and real PRISM/browser behavior. Please test one 4, one 6, and one wicket after deployment.
