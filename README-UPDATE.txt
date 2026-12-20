Cricket Scorer by JCL – Home Screen and Resume Update

Files:
- index.html: compact home dashboard, latest active match only, green Live Matches card, compact three-action row, and safer resume-state restoration.
- overlay.html: retained from the previous consolidated update.

Home screen changes:
1. Live Matches displays only the newest non-completed match, ordered by CreatedAtMs.
2. Older matches remain available through Match History.
3. The Live Matches card is green and more compact; team names wrap rather than being clipped.
4. Resume now validates the match ID, shows an opening state, reports the actual failure reason, and normalizes older saved-state fields before rendering.
5. New Match and Multiple Matches remain the two main tiles.
6. Match History, How to Go Live, and Instructions are three compact buttons below them. Their detailed content opens only after tapping.
7. Removed the always-visible instruction paragraph and compacted the mobile home screen to reduce scrolling.

Validation:
- Inline JavaScript syntax checked successfully.
- Firebase account ownership, cloud data availability, and resume behavior still require a real-device test with the account that owns the match.
