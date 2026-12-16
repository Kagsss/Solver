POSTFLOP SOLVER - phone app, v36 candidate
===============================

v34 replaces the flop bet preset buttons with one box: "Flop bet sizes
(% of pot)". Type one size like 30, or several separated by commas like
30, 75 to offer both bet sizes on the flop. Decimals and allin work too,
and empty means no flop bets. The sizes apply to both players; to give
the players different sizes, separate their lists with a slash, first to
act first, like 30, 75 / 50. More sizes make a bigger, slower tree.
The engine is unchanged from v32/v33.

v35 candidate adds one thing: opening a saved solve on the phone.
The setup screen has a "Saved solves" panel with an "Open a saved
solve" button. Tap it, pick a .pfs file stored on the phone, and the
solved flop opens in the normal result screen, turns included. A
river you pick is solved on the phone when you pick it. Saved solve
files are made by the desktop solver. This is a candidate build for
testing; it has not been pushed or shipped.
v36 candidate changes one thing: on the setup screen, the
"Saved solves" panel moves from near the top of the screen
(below "Spot") to the bottom, below "Accuracy and speed".
Nothing else changes. This is a candidate build for testing;
it has not been pushed or shipped.
To update, upload index.html and sw.js to your Solver repository (steps
at the bottom). The top right should then read "v36".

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
