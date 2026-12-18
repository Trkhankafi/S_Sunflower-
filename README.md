# Dear Sadiya

A 3D sunflower made of glowing words, each saying "I like you" in a different language, with a looping song (`music.mp3`).

## Put it on GitHub Pages
1. Make a new repository and upload everything in this folder. Keep `index.html`, `music.mp3` and the `vendor` folder together.
2. Go to Settings → Pages → Build and deployment, and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. After a minute or so the site is at `https://<your-username>.github.io/<repo-name>/`.

Tap the screen to open the page. Browsers only play sound after a tap. The speaker button turns the music on and off. To use a different song, replace `music.mp3` with another mp3 of the same name.

## Files
- `index.html`: the page itself (the flower, animation and music)
- `music.mp3`: the song, taken from the reference video and trimmed to loop smoothly
- `vendor/`: three.js r128 (MIT license, see `vendor/three-LICENSE.txt`)
