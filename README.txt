Cricket Scorer by JCL — integrated overlay update

Important fix:
- Updated overlay URL generation in index.html to point to the root overlay.html file.
  The previous code pointed to a missing jalandhar-cricket-live/ directory, which can
  cause the second overlay page not to load from the current GitHub repository layout.
- Added White & Silver to the theme selector and overlay theme handling.
- Added matching White & Silver colors for the full scorecard panel.

Existing overlay functionality retained:
- Batter milestones (50, 100, 150, 200) trigger the milestone banner and full scorecard.
- Four, Six and Wicket events append 4, 6 and W markers to the bottom event strip.
- Periodic scorecard display remains in the overlay code.

Deployment:
Upload BOTH index.html and overlay.html to the repository root and commit both changes.
Then open the live site in a private browser tab or hard-refresh it.
