CRICKET SCORER BY JCL — REQUESTED UI FIXES

Based on 626_Striker_Asterisk_Preview.zip.
1. Hide the redundant ADD BATTER button on the live scoring screen; the wicket flow's next-batter option remains.
2. Bowler dialog X and Choose later dismiss the dialog. Bowler selection remains pending; scoring will require a valid next bowler before the next over proceeds.
3. Custom run entry uses an in-app dialog headed only "Enter runs scored off the bat", removing the browser prompt site/account title.
4. Hide the actual bottom overlay event strip (#jclEventTicker / .jcl-event-ticker) in both overlays.
5. Retain scoring calculations, active striker asterisk, and Powerplay initialisation. Firebase/auth/rules are unchanged.

ZIP integrity and JavaScript syntax checked. Live Firebase and PRISM behaviour still require real-device testing.
