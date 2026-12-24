# ChessCard

![ChessCard cover](AssetJam/itch_cover.png)

A local two-player game that mixes chess with a deck of cards. The cards in your hand decide which pieces you can move, and nobody owns a colour: both players can play White and Black.

Made with Unity 6 (2D, URP).

## How to play

Each player has a hand of 5 cards, drawn from a pile of four shuffled 52-card decks. On your turn:

1. **Hover** over a card to see which pieces it can move, and where.
2. **Click** the card to select it.
3. **Click** one of the highlighted pieces, then the square to move it to.

If you can't or don't want to move, click a card twice to discard it and end your turn. A played or discarded card is replaced from the pile.

### Cards

The suit gives the colour of the piece, and the rank gives its type:

| Suit | Pieces |
| --- | --- |
| Hearts, diamonds | White |
| Clubs, spades | Black |

| Rank | Piece | Points when captured |
| --- | --- | --- |
| 2 to 5 | Pawn | 2 |
| 6, 7 | Bishop | 4 |
| 8, 9 | Rook | 6 |
| 10, Jack | Knight | 8 |
| Queen, King | Queen | 10 |
| Ace | King | 12 |

### End of the game

- Taking either king wins the game immediately, whatever the score.
- If the pile runs out first, the highest score wins.

### Differences from chess

- There is no check or checkmate: kings are simply captured.
- There is no castling, en passant or promotion.
- Once a pawn has left its starting row, it can also capture straight ahead.

### Controls

The game is played with the mouse. The **Help** button shows the rules in game, and <kbd>Esc</kbd> quits (desktop builds only).

## Run the web build

A WebGL build is included in `AssetJam/ChessCard`. Browsers won't load it directly from disk, so serve it from a local web server, for example with Python from the repository root:

```sh
python -m http.server 8000 --directory AssetJam/ChessCard
```

Then open <http://localhost:8000>.

## Open the project in Unity

1. Install Unity **6000.3.13f1** with Unity Hub, with the Web Build Support module if you want to make web builds.
2. In Unity Hub, add the `AssetJam` folder **inside** this repository, not the repository root.
3. Open `Assets/Scenes/Start.unity` and press Play.

## Project structure

```
AssetJam/                 Unity project
├── Assets/
│   ├── Prefabs/          Cards (one folder per suit), chess pieces, squares
│   ├── Scenes/           Start (title screen) and Main (game)
│   ├── Scripts/          Game code
│   ├── Tilesheet/        Sprite sheets
│   └── UI/               Font, buttons and panels
└── ChessCard/            WebGL build
```

The main scripts:

| Script | Role |
| --- | --- |
| `ChessBoardManager.cs` | Sets up the board, handles turns and the end of the game |
| `Deck.cs` | Shuffles, deals and animates the cards |
| `Card.cs` | Card selection and discarding |
| `Piece.cs` | Piece types, point values and movement rules |
| `OutlineSelection.cs` | Moves and captures when a highlighted square is clicked |

In the code and prefabs, bishops are called `Foul`, rooks `Tower` and diamonds `Square`.
