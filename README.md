# The Daily Games Almanac

800+ daily web games on one page. Wordle, and basically everything that came after it. Search them, star the ones you like, and check them off as you go.

**Open it: <https://mayorjames.github.io/DailyGamesAlmanac/>**

## What it does

- **Search** by name, description or category. Word order doesn't matter and neither do accents, so `pokemon guess` works fine.
- **Favorites** live at the top. Tap the star on any game to add it or take it off.
- **Your order.** Drag favorites around to reorder them (press and hold first on a phone), or hit **Arrange** for move buttons. Next up goes in whatever order you set.
- **Played today.** Open a game and its card suit turns into a ✓ until midnight. Favorites shows how many you've got left, plus a **Next up** link to the first one you haven't played.
- **Today's Hand.** Hit the playing-card icon in the corner and it deals you five games for the day, mixed across categories when it can. Everybody gets the same five. Don't like yours? **Redeal** gets you a new five.
- **Text size.** The **A** in the other corner flips between three sizes, and everything scales up with it.
- **Your Ledger** sits at the bottom. It keeps your current streak, your best streak, the last five weeks, and the games you open most. It can also copy a summary of today's play to share.
- **Copy my favorites link** (in the Ledger) makes a link that takes your favorites, in order, to another browser or device. It'll ask before it replaces anything already there.
- **Random** picks a game for you. If you're searching, it picks from the results.
- **Expand all / Collapse all** opens or closes every category at once.
- **?** gives you a one-line rundown of the game (hover or tap).

Games open in a new tab, so you don't lose your place.

On a big screen the categories spread out into two to four columns. On a phone the two corner icons float at the bottom.

Keyboard: `/` jumps to search, `Esc` clears it, and `Enter` opens the first match (on a computer).

Your favorites and their order, check marks, Ledger and text size all save in your browser (`localStorage`). Nothing gets sent anywhere. Nothing follows you to another device either, unless you use the favorites link.

## How it's built

It's one file, [`index.html`](index.html): the list, the styles and the script. No build step, nothing to install. The only outside request is for two Google Fonts.

Want to run it locally? Just open `index.html` in a browser.

GitHub Pages serves the `main` branch, so changes go live about a minute after they land.

## Editing the list

Each game is one line inside its category's `<ul class="games">`:

```html
<li class="game"><a href="https://example.com">Game Name</a><details class="info"><summary class="help" aria-label="About Game Name">?</summary><span>One sentence about the game.</span></details></li>
```

- **Add a game:** copy a line into the right category and swap in the link, the name (it's in there twice) and the description. Don't use the same link twice in the category list.
- **Remove a game:** delete its line.
- **Add a category:** copy a whole `<details class="folder">…</details>` block. Put one block inside another and you've got a subcategory.
- **Counts:** the page recounts each category when it loads. The number in the HTML only shows up if the script doesn't run, so just keep it close.
- **Starting favorites:** the Favorites block at the top of the file is what first-timers see. Once someone stars or unstars anything, their own list takes over. Every link in there has to be in the category list too.

## License and credits

The almanac is under the [GNU General Public License v3.0](LICENSE). You're free to use it, change it and share it, as long as whatever you share stays under the same license with its source available.

Most of the game entries and descriptions come from [aukspot/dles](https://github.com/aukspot/dles), which is also GPL-3.0. Big thanks to them.

- **Original work:** the game list and descriptions are still the copyright of the dles authors. Check their repo for their notices.
- **What I changed:** this is a modified version. In December 2026 I reworked the list (regrouped entries, fixed descriptions) and built this page around it, with search, favorites and the rest.
- **No warranty:** same as the original, it's provided as is, without warranty of any kind, as the license sets out.

Fonts: [UnifrakturMaguntia](https://fonts.google.com/specimen/UnifrakturMaguntia) and [Old Standard TT](https://fonts.google.com/specimen/Old+Standard+TT).
