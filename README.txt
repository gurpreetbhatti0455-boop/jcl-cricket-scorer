Cricket Scorer by JCL - Overlay Event Fix

Files included:
- index.html
- overlay.html
- overlay-silver.html

What changed:
- Updated both overlay themes to process new RecentDeliveries / CurrentOverBalls events independently.
- A wicket update no longer prevents the same snapshot from being checked for a Four or Six event.
- Wicket labels W and W+<runs> are recognized directly from delivery records.
- Removed a redundant previousSnapshot assignment.

Replace these three files in your existing project/repository. Keep the same Firebase project configuration and Firestore Rules; this package does not change database permissions.

Validation:
- ZIP integrity checked.
- JavaScript syntax checks are required for each script block; this fix has not been tested against a live Firebase project or PRISM session.
