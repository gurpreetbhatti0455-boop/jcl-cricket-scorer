Cricket Scorer by JCL – Repair V5

Updated:
- overlay.html (Red & Blue)
- overlay-silver.html (Silver & Grey)

Change:
At each individual batter milestone (50, 100, 150, 200), the event banner now displays the batter name plus runs, balls, strike rate, fours and sixes. This uses the LiveScorecard batter stats; legacy striker/non-striker fields are supported as a fallback.

Replace the two overlay HTML files in the GitHub repository, commit the changes, then refresh/re-add the overlay browser source in PRISM. index.html is included unchanged for convenience.

The JavaScript syntax was checked. A live match test is still required to confirm the app's actual batter-stat field values and event timing.
