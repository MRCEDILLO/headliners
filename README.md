# Headliners

A party guessing game for phones. Hold the phone sideways on your forehead while friends give clues.
Tip the screen to the floor for correct, or to the ceiling to pass.

The whole game is in `index.html`, with no build step. The other files are pictures: the app icons used when
someone saves the site to their phone (`icon-*.png`, listed in `manifest.webmanifest`) and the picture shown when
the link is shared (`share.png`).

## Changing the cards

Each category is a list near the bottom of the page, marked `BUILT-IN CATEGORY`.

- Separate cards with a semicolon.
- A line starting with `#` begins a group players can switch on or off.
- Music cards are written as `Song title | Artist`.

A new category also needs a line in `decks`, an icon in `icons` and colours in `looks`.
