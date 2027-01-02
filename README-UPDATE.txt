CRICKET SCORER BY JCL — SOURCE RESTORE + REQUESTED FIXES

Source basis: the user's uploaded 02-Jan-2027 index.html, overlay.html and overlay-silver.html. This restores the complete uploaded index rather than the smaller previous 626 package.

Preserved from source:
- Full Firebase queued publisher, PublicMatches-first write, periodic 1-second safety sync.
- Google login, Match History list and remote restore/resume code.
- Existing scoring and Powerplay code.

Changes:
- Bowler X, Choose later and backdrop tap dismiss the bowler dialog.
- Custom score entry is an in-app dialog labelled "Enter runs scored off the bat".
- Overlay bowler figures show only runs, wickets and overs.
- Bottom event ticker strip is hidden on both overlay themes.

Firestore Rules are not changed by this ZIP. History requires authenticated read access to Matches and owner create/update access. Public overlay requires authenticated owner writes to PublicMatches and public reads.

ZIP integrity and inline JavaScript syntax checked. Live Firebase/PRISM integration is not verified here.
