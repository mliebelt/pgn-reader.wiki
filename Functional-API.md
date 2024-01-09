The goal of that page is to specify the (to be done) functional API of `pgn-reader`. From my perspective, the  reader has 2 goals to fulfill:

* read(pgn|file, config): Reads game(s) and checks them. The 2 sub-goals should be callable individually.
  * parse(pgn|file, config): first step, calls the parser, not too much additionally.
  * check(game, config): validates the game read, converts the game into something that then can be played/edited.
* play: that may depend on the mode the reader should be in, so there may be different calls to provide that:
  * view: view a game (read-only), so no changes to the game are allowed, only existing moves can be played
  * edit: edit a game in all of its parts

From the perspective of the viewer, the steps of `read` are done together, but it would be nice to split them, so that the reader functionality is easier to integrate into `pgn-tools` (and others).

## What is a functional API?

From my perspective, the API has to be changed to have all state sent to a function, so that the function may use that state inside its inner working. See e.g. Chessground and how it handles its complex functionality, while having a simple API.

## How to implement it?

* Have the root API to return something like the API function in Chessground.
* Define in that API the functions that should be callable from the outside.
* Split the functions so that different behavior is isolated, only valid calls can be made then.

So the new separated interfaces should be:

* ViewApi: Explicit interface to the view functionality of the reader. Very minimal, mostly using existing state, and navigating through it.
* EditApi: More elaborate API, with much more freedom, that allows to change everything inside a pgn game.
* GameState: Used by both ViewApi and EditApi, to isolate the state of the game from the result of the functionality.

## Example Pseudo Code

Here is an example (not working yet), that will be possible in the future.

```Typescript
import { read, view, ViewApi } from '...'
let player:ViewApi = view(read('<PGN STRING>'), {...})
player.makeMove('e4')
...```