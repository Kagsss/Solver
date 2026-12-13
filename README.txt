POSTFLOP SOLVER - phone app, v31
===============================

v31 puts every phone change into one build:
- re-solve a turn or river with sizes you pick, and Back from a river to its turn (v30)
- MTT ranges: Library opens Ranges with a Cash / MTT switch
- river size 150 in place of 133; 3 raises per street and flop raises of 60 and all-in by default
  (saved settings switch over once, the first time v31 opens)
- dynamic sizing: two river boxes, "keep one size only" and "keep all-in as well"
To update, upload index.html to your Solver repository (steps at the bottom).
The top right should then read "v31".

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
