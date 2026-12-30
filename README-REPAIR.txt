CRICKET SCORER BY JCL — FINAL COMING SOON + POWERPLAY REPAIR

Replace these three files in the repository root:
- index.html
- overlay.html
- overlay-silver.html

Overlay repair:
- During pre-match, Coming Soon fills the lower overlay area; the live scoreboard, event ticker and event-history strip are explicitly hidden (display:none), preventing the stray thin line.
- Opening-player readiness uses the published Striker, NonStriker and Bowler values, with LiveScorecard fallback, and rejects generic placeholders.
- As soon as real opening striker, non-striker and bowler names are published, Coming Soon hides and the live scoreboard appears.

Setup repair:
- Powerplay Duration is visible immediately when Match Setup opens.
- Its options are populated immediately from the currently selected overs, including a 1-over match (1 over is selectable).
- Changing overs refreshes the Powerplay choices.

Validation: JavaScript syntax and ZIP integrity checked. Verify with a new match and fresh PRISM browser source after deployment.
