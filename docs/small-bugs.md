# Small bugs that felt big

Three fixes of a few lines each. None of them showed up as an error anywhere.

## The lawn that could never be finished

**What the player saw:** every blade of grass cut, and the counter still under 100%.

In [Mowtopia](https://zoomygames.com/games/mowtopia) you can leave a lawn half mown and come back. When you come back, two things happen: the mower is put on its starting strip, which cuts the grass under it, and then the saved lawn is loaded.

The loading code counted the cells that it cut itself. It didn't count the cells that the mower had already cut a moment earlier. The total was a few cells short, forever.

The fix was to stop keeping count along the way, and to look at the lawn when loading is done:

```ts
recount() {
  let total = 0, cut = 0;
  for (const cell of this.grassCells()) {
    total++;
    if (cell.height === 0) cut++;
  }
  this.total = Math.max(1, total);
  this.cutCount = cut;
}
```

**The rule:** after loading a save, work totals out from the state. Don't add them up from the steps that led there.

## The key that turned off the sound

**What the player saw:** a game with no sound, and no idea why.

In [Underground Empire](https://zoomygames.com/games/underground-empire) the M key muted the game. It was easy to hit by accident, all that changed on the screen was a small speaker icon, and the setting was saved, so the game stayed silent on the next visit too.

Taking the key away was the easy half. The other half was everyone who was already muted without knowing it. We couldn't tell those people from the ones who wanted silence, so we saved the setting under a new name. The old value is ignored once, and everyone hears the game again:

```ts
// before
settings.muted = stored.muted === true;
// after
settings.muted = stored.silent === true;
```

**The rule:** when a bug has written bad values into saves, fixing the code isn't enough. Fix the saves too.

## The keyboard that did nothing

**What the player saw:** a shop game where W, A, S and D don't move anyone.

We removed the title screen from [Supermarket Game](https://zoomygames.com/games/supermarket-game), so that you start straight in the store. That also removed the first click. The game runs in an iframe, and an iframe that nobody has clicked doesn't get key presses.

The game now takes the focus itself when it opens. It checks first that nobody is busy elsewhere on the page:

```ts
const active = window.parent.document.activeElement;
const free = !active
  || active === window.parent.document.body
  || active === window.frameElement;
if (free) {
  window.frameElement?.focus({ preventScroll: true });
  window.focus();
}
```

Reading the parent page like this only works when both pages come from the same site. In a frame from another site it throws an error, so wrap it in `try`.

**The rule:** when you remove a screen, write down what its button did besides closing it.
