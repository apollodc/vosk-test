STAGE 0 - voice recognition test

1. Fill the models/ folder (see models/README.txt).
2. On the MacBook, in this folder:  python3 -m http.server 8000
   Open http://localhost:8000 in Firefox. Microphone works on localhost.
3. For the iPhone you need https. Easiest: upload this whole folder to a free GitHub Pages
   repo (models are about 40 MB each, under GitHub's 100 MB file limit), then open that URL in Safari.
4. Tap Start, allow the mic, say the translation of each word. Tap "Stop" for a summary.
5. Try both modes: "Both running" and "Only the one needed". Note lag, crashes, accuracy.
