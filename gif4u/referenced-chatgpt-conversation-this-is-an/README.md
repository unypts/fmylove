# The Four Rooms

An original, self-contained point-and-click mansion mystery built with HTML, CSS and vanilla JavaScript. It needs no build step or dependencies.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static web server. To deploy on GitHub Pages, publish the repository root. Add an optional `song1.mp3` beside `index.html` to use a custom looping soundtrack; otherwise the game plays a quiet synthesized ambient drone with sparse notes after the first interaction.

## Play

Click the room objects to inspect them. Select an inventory item, then click its target in the room and choose the use action. Click an inventory item again to deselect. Use **Combine** when you have compatible objects, **Hint** for increasingly direct nudges, and the volume slider or sound button for audio control. Progress saves in localStorage for this browser.

The editable ending letter is the `PERSONAL_LETTER` constant near the top of `game.js`.

## Files

- `index.html` — page shell and optional custom audio element
- `style.css` — responsive presentation and aged-paper styling
- `game.js` — original SVG room art, story, puzzle interactions, notes, save data, audio, and editable letter
