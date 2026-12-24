<div align="center">

<img src="./docs/img/icon.png" alt="icon" height="150">

# Chess threat board

[![HTML5](https://img.shields.io/badge/HTML5-E34F26.svg?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E.svg?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

An interactive chess board that marks checks, captures, threats and loose pieces in any position. It runs as a single HTML file.

</div>

> [!NOTE]
> Try it now!: <https://marfullsen.github.io/chess-threat-board/>

## Features

- Opens on 1. e4 e5 2. Bc4 Nc6 3. Qh5 Qf6 4. Qxe5+ Be7, with White to move
- Step through moves with Back and Next, or return to the opening line with Reset game
- Tap a piece, then a square, to try a legal move
- Load a full FEN position or a PGN move list
- Turn each layer of marks on or off
- Read the same marks as a text list below the board

<div align="center">
  <img src="./docs/img/chess-threat.png" alt="chess" width="550">
</div>

## Marks

| Mark | Meaning |
|---|---|
| Blue arrow | A check available to the side to move |
| Green arrow | A capture that wins material |
| Yellow arrow | An even trade |
| Red arrow | An opponent threat: a winning capture or mate in one |
| Solid purple circle | A piece that can be won |
| Dashed purple circle | An undefended piece |

Arrows that share two squares curve apart. Losing captures get no capture arrow, and the status line counts them. A losing capture that gives check still gets a blue arrow.

## Running it

Open `index.html` in a modern browser. You need an internet connection, because chess.js 0.10.3 loads from jsDelivr with a Subresource Integrity check.

## How captures are rated

Each capture is followed by recaptures on the same square, using the cheapest legal piece. Either side may stop when recapturing would not pay.

Piece values are pawn 1, knight 3, bishop 3, rook 5 and queen 9.

<div align="center">
  <img src="./docs/img/chess-threat-full.png" alt="chess" width="550">
</div>

## Limitations

- This is not an engine. A green capture can still be a blunder, such as 5. Qxc7 in the default position, which runs into 5...Bd6.
- Red arrows are hidden while the side to move is in check.
- While in check, circles on your own pieces are estimates.
- Dashed circles count pinned pieces as defenders.
- Tapping a pawn to the last rank always promotes to a queen.

## Fair play

Use this for study and review only, not during live games.
