# Between Moves: A Chess Engine You Can Explore

When a chess engine suggests a move, the score alone doesn’t tell you which replies it considered. I built Between Moves so I could play a game, pause at a position and follow the search that led to the next move.

[Play in the browser](https://zulfkicar.github.io/playground/chess/) · [Search code](search.js) · [Search experiments](BENCHMARK.md)

![The chessboard and the moves explored by the engine](reports/public-demo.jpg)

## Follow a move

Select a piece and a highlighted square. After the engine replies, open **Explore** and pick a move to see the replies it checked. You can follow a different line and then choose **Return to game** without changing the game.

The engine searches one move at a time, looking further ahead on each pass. It skips branches that can’t improve the result and saves earlier calculations when it reaches the same position again. The explorer shows a sample of the moves it actually examined.

## How a deeper search changes the move

I used this position to compare three search depths. White is to move.

```text
rnbqk1nr/pp1p1p1p/2pb4/4p1p1/6P1/2PPP3/PP3P1P/RNBQKBNR w KQkq g6 0 5
```

The line above describes the board in Forsyth–Edwards Notation (FEN). Each player’s turn adds one level to the search. At depth one the engine picked Nd2, tied with Nf3. At depth two it preferred Nf3. At depth three it picked Nh3.

![White to move, with the two leading lines at each depth. The best line at depth three is Nh3, Na6, Nd2.](reports/depth.svg)

These are the [engine’s own lines](engine.js) for the position above. Each pair of lines starts from the same board. The engine searches one turn deeper each time, a technique called [iterative deepening](https://www.chessprogramming.org/Iterative_Deepening). The scores are in hundredths of a pawn from White’s point of view.

## What the cache saved

I ran the same search on 16 positions with and without the cache. At depth three, all 16 scores agreed. The engine visited **128,177 positions with the cache and 141,646 without it**. This test measures how much work the search did, not how strong the engine is.

## Run locally

With Node.js installed, run `npm start` and open [the local board](http://127.0.0.1:8768/). Select **Analyze board** to search without making a move. The browser uses a worker, so serve the files over HTTP rather than opening the HTML file directly.

Run `npm test` to check move generation, search and the opponent profile. The [historical strength experiment](BENCHMARK.md) used an earlier engine. The current build is unrated.

[Search checks](reports/upgrade-search-check.json) · [Verification](VERIFICATION.md)
