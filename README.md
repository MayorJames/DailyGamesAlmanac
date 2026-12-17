# The Daily Games Almanac

A single page listing more than 800 daily web games (Wordle and everything that came after it), sorted into groups you can search, star and check off as you play.

**Open it: <https://mayorjames.github.io/DailyGamesAlmanac/>**

## What it does

- **Search** by name, description or category. Every word you type has to match, in any order, and accents are ignored, so `pokemon guess` works.
- **Favorites** sit at the top. Tap the star on any game to add or remove it.
- **Played today.** Opening a game swaps its card suit for a ✓ until midnight, and Favorites shows how many you have left.
- **Random** opens a game you did not choose. During a search it picks from the results.
- **Expand all / Collapse all** opens or closes every category at once.
- **?** shows a one-line description of the game (hover or tap).

Games open in a new tab, so the almanac stays where you left it.

Keyboard: `/` jumps to search, `Esc` clears it.

Favorites and check marks are saved in your browser (`localStorage`). Nothing is sent anywhere, and they do not follow you to another browser or device.

## How it is built

Everything is in [`index.html`](index.html): the list, the styles and the script. There is no build step and nothing to install. The only outside request is for two fonts from Google Fonts.

To run it locally, open `index.html` in a browser.

GitHub Pages serves the `main` branch, so a change is live a minute or so after it lands there.

## Editing the list

Each game is one line inside a category's `<ul class="games">`:

```html
<li class="game"><a href="https://example.com">Game Name</a><details class="info"><summary class="help" aria-label="About Game Name">?</summary><span>One sentence about the game.</span></details></li>
```

- **Add a game:** copy a line into the right category and change the link, the name (it appears twice) and the description. Use each link only once in the category list.
- **Remove a game:** delete its line.
- **Add a category:** copy a whole `<details class="folder">…</details>` block. A block inside another block is a subcategory.
- **Counts:** the number beside each category is recounted when the page loads. The number written in the HTML is only what shows if the script does not run, so keep it roughly right.
- **Starting favorites:** the Favorites block at the top of the file is what a first-time visitor gets. Once someone stars or unstars anything, their own list replaces it. Every link there must also appear in the category list.

## License and credits

The almanac is licensed under the [GNU General Public License v3.0](LICENSE). You are free to use, change and share it, as long as what you share stays under the same license with its source available.

Most game entries and descriptions are adapted from [aukspot/dles](https://github.com/aukspot/dles), which is also GPL-3.0.

Fonts: [UnifrakturMaguntia](https://fonts.google.com/specimen/UnifrakturMaguntia) and [Old Standard TT](https://fonts.google.com/specimen/Old+Standard+TT).
