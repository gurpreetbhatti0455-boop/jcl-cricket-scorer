CRICKET SCORER BY JCL — LIVE OVERLAY SYNC FIX

Files included:
- index.html (based on supplied 622.zip; hardened Firestore publishing/retry and visible sync errors)
- overlay.html (Red & Blue / classic overlay with Coming Soon state)
- overlay-silver.html (Silver & Gray overlay with Coming Soon state)

Important:
- Keep all three files in the same GitHub Pages folder as in this ZIP.
- The live overlay uses Firestore PublicMatches/{matchId}. The scoring page must be signed in with the Google account used for this app, and Firestore rules must permit the signed-in owner to write the public match document.
- The scoring page now retries publishing while a match is live and displays a sync error in the scoring screen if Firestore rejects the write.
- ZIP and JavaScript syntax were checked. A real Firebase/PRISM match test still needs to be performed after deployment.
