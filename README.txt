POSTFLOP SOLVER - phone app
===========================

Install on Android (same way as your HUD):
1. Put every file in this folder except "source" in a GitHub Pages repo
   (index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png).
2. Open the page in Chrome on your phone. It reloads itself once.
   The top right should then say how many cores it found (for example "8 cores").
3. Chrome menu > Add to Home screen > Install. It then opens full screen
   and works offline.

If the top right says "1 core", the page was opened in a way that blocks
multi-core (a local file, or inside another app). It still solves, slower.

The "source" folder holds the engine (the same C++ as the Windows solver,
compiled for phones) and the app code. You do not need it to run the app.

Updating the app on GitHub
--------------------------
1. Open your repository, tap "Add file", then "Upload files".
2. Upload the new index.html (same name, so it replaces the old one), then "Commit changes".
3. Wait a minute, then reload the app twice on your phone.
