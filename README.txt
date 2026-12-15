POSTFLOP SOLVER - phone app, v33
===============================

v33 adds a custom flop bet size box next to the b30 / b50 / b75 presets
(b33 / b50 / b75 / b100 in Omaha). Type a size like 42 or 62.5, meaning
42% or 62.5% of pot, and it becomes the one flop bet size for both
players, the same as tapping a preset. The engine is unchanged from v32.
To update, upload index.html and sw.js to your Solver repository (steps
at the bottom). The top right should then read "v33".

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
2. Upload the new index.html and sw.js (same names, so they replace the
   old ones), then "Commit changes".
3. Wait a minute, then reload the app twice on your phone.
