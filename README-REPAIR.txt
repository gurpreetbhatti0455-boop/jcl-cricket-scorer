CRICKET SCORER BY JCL — POWERPLAY + PRE-MATCH OVERLAY REPAIR

Replace these three files in the repository root:
- index.html
- overlay.html
- overlay-silver.html

Setup repair:
- Powerplay Duration is visible immediately when Match Setup opens.
- Choices are populated from the selected overs immediately and default to the calculated duration.
- Changing overs refreshes the choices; custom overs refresh when a valid value is entered.
- The Powerplay selection is no longer an extra blocking step before starting/updating setup.

Overlay repair:
- New matches no longer publish fake opening-player names.
- Both Red & Blue and Silver & Grey overlays show COMING SOON until the real opening striker, non-striker, and bowler names are entered.
- The live scoreboard appears after all three names are entered.
- The pre-match banner hides the event ticker/history until players are ready.

Validation: JavaScript syntax checks and ZIP integrity check passed. Deploy all three HTML files together. For PRISM, refresh the browser source after deployment; if the overlay is cached, remove and re-add the source.
