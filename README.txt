POSTFLOP SOLVER - phone app, v32
===============================

v32 is the v31 app with a faster engine. Nothing on screen changes.
- flop solves finish in about 6% fewer iterations (dcfr_g is now 5 in place of 3)
- each flop iteration is about 7% faster (measured on a PC, not on a phone)
- EVs are the same; turn and river solves take about as long as before
To update, upload index.html to your Solver repository (steps at the bottom).
The top right should then read "v32".

Install on Android (same way as your HUD):
1. Put every file in this folder in a GitHub Pages repo
   (index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png).
2. Open the page in Chrome on your phone. It reloads itself once.
   The top right should then say how many cores it found (for example "8 cores").
3. Chrome menu > Add to Home screen > Install. It then opens full screen
   and works offline.

If the top right says "1 core", the page was opened in a way that blocks
multi-core (a local file, or inside another app). It still solves, slower.

The source code for both apps is in the desktop zip, in its "source" folder.

Updating the app on GitHub
--------------------------
1. Open your repository, tap "Add file", then "Upload files".
2. Upload the new index.html (same name, so it replaces the old one), then "Commit changes".
3. Wait a minute, then reload the app twice on your phone.
