Cricket Scorer by JCL — consolidated scoring-screen update

Included:
- Fixed the missing innings-label render target and added safer fallbacks for selected striker, non-striker, and bowler display.
- Live Match home panel now displays only the latest active match.
- Kept the JCL blue-grey header and the existing JCL scoring palette (0 white, 1/2 blue, 3 purple, 4 green, 6 purple, Custom white dashed, OUT red). The accidental Cricbuzz reference image was not used.
- Reduced the live scoring header/player-card spacing and button sizing for a more compact single-screen layout.
- Arranged WIDE, NO BALL, BYE, LEG BYE, PENALTY, and RETIRE in one row on mobile.
- Renamed the existing default overlay theme label to “JCL Theme”. No additional theme artwork was created; the two new theme reference photos are still pending.
- Preserved the previously added bowler-over limit, selectable powerplay duration, and live scorecard overlay work.

Deployment:
1. Replace the hosted index.html and overlay.html with the files in this ZIP.
2. Clear the browser cache / hard refresh the scoring page.
3. Test a fresh match: enter the two opening batters and bowler, then verify all three names appear in the live scoring panel.
4. Test the six extras buttons on the target phone width and verify the full row fits.

Validation:
- Inline JavaScript syntax checked with Node.js.
- ZIP integrity checked.
- Firebase / PRISM behavior and real-device visual fit still require a live device test.
