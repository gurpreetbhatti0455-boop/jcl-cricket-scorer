Cricket Scorer by JCL — Powerplay visibility fix

The Powerplay duration selector is now initialized immediately when Match Setup loads.
It no longer waits for the user to change the Overs per innings dropdown.
A default duration is selected based on the chosen innings overs.

The supplied overlay.html is included unchanged. For this specific issue, replacing
index.html is the required change.
