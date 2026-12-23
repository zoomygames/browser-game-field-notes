# Browser Game Field Notes

These are notes on bugs we found in our own browser games in December 2026, and what fixed them. Each note has the problem as a player saw it, the cause, the code, and a way to test for it.

We make free games that run in a web page, at [ZoomyGames](https://zoomygames.com). They are written in TypeScript, most of the 3D ones with three.js. The code here is shortened, but it comes from the real fixes.

## The notes

- [Mouse look without pointer lock](pointer-lock.md): what to do when the browser won't capture the mouse. It took us four tries.
- [Loading that can't get stuck](loading.md): a missing picture that froze a loading screen, and file paths that pointed at the wrong folder.
- [Small bugs that felt big](small-bugs.md): a lawn that could never be finished, a key that muted the game, and a keyboard that did nothing.

## Who this is for

Anyone who puts a game, or anything else interactive, on a web page. You don't need to use our tools. The problems come from browsers, not from a library.

*Written with AI help from our code and commit notes.*
