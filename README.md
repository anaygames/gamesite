# Little Arcade

A lightweight static website for hosting browser games. Open `index.html` in a browser or publish this folder with any static web host.

## Add a game

1. Put the game's standalone HTML file in `games/`.
2. Add a card in `index.html` inside `.game-grid`. Link it to the HTML file and give it a thumbnail using the existing `.game-art` styles (or add a local image).
3. Update the displayed game count in the library heading.

Game pages can use their own CSS and JavaScript. Link back to the home page with `href="../"`. Keep game files and assets within this folder so they work on static hosting.
