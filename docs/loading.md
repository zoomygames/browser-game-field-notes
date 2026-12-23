# Loading that can't get stuck

**What the player saw:** a loading screen that said "Planting the trees..." and never finished.

## One missing picture

[Fast Drive](https://zoomygames.com/games/fast-drive) waited until every texture had its image before it started. That is reasonable until one picture fails to arrive. Then the wait never ends, because nothing was told that the picture isn't coming.

Now a picture is asked for again, up to four times with a longer pause each time. After that the game gets a single grey pixel instead and goes on:

```ts
const go = (n: number) =>
  images.load(url, use, undefined, () => {
    if (n < 4) setTimeout(() => go(n + 1), 500 * n);
    else use(onePixel("#808080"));
  });
go(1);
```

A road with one grey texture is a small flaw. A game that doesn't start is no game.

For pictures with see-through parts, such as leaves, the spare pixel should be transparent instead. Otherwise the missing leaf picture becomes a grey box.

**The rule:** anything a loading screen waits for needs an answer for "it never came".

## Files that were looked for in the wrong folder

**What the player saw:** a strategy game with a menu and no world map.

[Country Wars](https://zoomygames.com/games/country-wars) loaded its map with a path relative to the page:

```ts
fetch("maps/world.json");
```

Our error reports had one browser asking for `/games/maps/world.json`, a folder that doesn't exist. The page address, or a `<base>` tag, had changed what "relative" meant.

The script itself always knows where it came from. So build the address from the module instead of the page:

```ts
const here = import.meta.url;

export function gameFile(path: string) {
  return new URL("../" + path, here).href;
}

fetch(gameFile("maps/world.json"));
```

Here the built script sits in `assets/`, so `../` is the game's own folder.

One trap: bundlers such as Vite rewrite `new URL("...", import.meta.url)` when they see it written out in one piece. Reading the address from a variable first keeps them from touching it.

## Test it on purpose

- Block one picture in the browser's network tools and reload. The game should still start.
- Open the page with an extra folder in the address, or add a `<base href="/somewhere/">` tag. Every file should still load.
