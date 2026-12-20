CRICKET SCORER BY JCL — UPDATE NOTES

Included files:
- index.html
- overlay.html

New match setup:
- Maximum overs per bowler (default is ceil(match overs / 5), e.g. 20 overs = 4 per bowler).
- Powerplay overs (default is about 30% of innings overs; editable before the match).

Bowling limit:
- A bowler who has reached the configured legal-over limit is disabled in the next-bowler picker.
- Typing/selecting a bowler who has reached the limit is rejected with an explanatory alert.
- The limit is stored with the match and restored when the match is resumed.

Live overlay scorecard:
- The live Firebase payload includes the current innings batting, bowling, partnerships, and fall-of-wickets data.
- A full readable scorecard appears over the live overlay for 10 seconds at five innings checkpoints (20 overs: 4, 8, 12, 16, 20; 10 overs: 2, 4, 6, 8, 10).
- It also appears at the configured powerplay end. If a checkpoint and powerplay end coincide, it appears once.
- Only the current innings is shown, with current batters, all bowlers used so far, partnerships, and fall of wickets.

Deployment:
1. Replace the existing index.html and overlay.html with these files in the hosted repository.
2. Keep existing logo and other supporting assets unchanged.
3. Commit and deploy the site so the PRISM overlay receives the new version.
4. Test a sample match on a phone before using it in a live broadcast.

Note:
- These files pass JavaScript syntax checks. Real-device, Firebase, PRISM and PDF validation should be completed before production use.


LATEST UI CHANGE:
- The Powerplay duration selector is hidden until an innings overs option is selected.
- After selecting 20 overs, a dropdown appears with choices from 1 to 20 overs; for 10 overs, choices from 1 to 10.
- The user must select a powerplay duration before starting a new match.
- On restoring a match, the saved powerplay duration is loaded into the selector.
