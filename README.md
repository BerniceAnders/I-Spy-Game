# I Spy Touch Game - v4 Self-Contained

This build avoids the missing-image problem by embedding all 12 scene images directly inside `index.html`.
There is no `assets/scenes` folder and no scene-image path to break on GitHub Pages.

## GitHub Pages

Upload these files directly to the ROOT of the repository:

- `index.html`
- `sw.js`
- `README.md` (optional)

In GitHub: Settings -> Pages -> Deploy from a branch -> `main` -> `/(root)`.

After updating from an older version, open the Pages site in Safari and reload twice. If an old Home Screen shortcut still shows the previous build, remove the shortcut and add it again after verifying the new site in Safari.

## Offline on iPad

Best option: open the GitHub Pages version once in Safari while online, then Share -> Add to Home Screen. `sw.js` caches the self-contained page for offline use.

The same `index.html` is also a standalone local file: all 12 game images, game logic, styles, hit targets, checks, and confetti are embedded in that one file. iPadOS may vary in how it opens local HTML from Files, so the Home Screen method is usually more reliable.

## Debug hit targets

Add `?debug=1` to the Pages URL to see the clickable circles.
