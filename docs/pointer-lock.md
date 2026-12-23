# Mouse look without pointer lock

**What the player saw:** a first-person game where the camera doesn't turn.

Every first-person tutorial for the web has this line:

```js
canvas.requestPointerLock();
```

The cursor disappears and you get mouse movement forever, with no screen edge. But it is called *request* for a reason. The browser can say no, and a page that embeds your game in an iframe can leave out the permission.

This happened in [Grain by Grain](https://zoomygames.com/games/grain-by-grain), our first-person sand digging game. We fixed it on one evening, 19 December 2026, and we got it wrong three times first.

## Notice the refusal

The promise can reject, an event can fire, and an older browser can throw. Listen for all three:

```ts
document.addEventListener("pointerlockerror", () => this.useFreeMouse());

try {
  const p = canvas.requestPointerLock();
  p?.catch(() => this.useFreeMouse());
} catch {
  this.useFreeMouse();
}
```

## Try 1: hold the button to look

It works, but in a digging game the same button digs. Every look around dug a hole.

## Try 2: turn at the edge

Without the lock you can still work out movement from positions, `e.clientX - lastX`. That turned the camera, until the cursor reached the edge of the canvas and ran out of room.

So we made the outer 24 pixels keep turning for as long as the cursor stayed there, the way strategy games scroll a map. In a first-person view it feels bad: you stop your hand and the world keeps spinning.

## Try 3: remove that

Eight minutes later the edge strip was gone. The camera stopped when the mouse stopped, and you couldn't turn all the way round any more.

## Try 4: make the canvas wide enough

What we wanted was simple to say. A still mouse never turns the camera, and you can always face any direction. So we map the cursor's *position* to an angle. Near the centre it moves one to one, for fine aim. Further out each pixel counts for more, so that a full turn fits between the centre and the edge:

```ts
function mousePosition(x: number, width: number, sens: number) {
  const offset = x - width / 2;
  const span = width * 0.47;
  const fine = width * 0.1;
  const t = Math.max(0, (Math.abs(offset) - fine) / (span - fine));
  const extra = Math.max(0, (2 * Math.PI) / (LOOK_RADIANS * sens) - span);
  return offset + Math.sign(offset) * t * t * extra;
}

// on every mousemove
lookDX += mousePosition(e.clientX, width, sens) - mousePosition(previousX, width, sens);
```

`LOOK_RADIANS` is how far one pixel of movement turns the player. Using the difference of two positions means the result doesn't depend on how often the browser sends events.

We also ask for the lock once more when the player first presses on the canvas. A direct press sometimes succeeds where the Start button didn't.

## Touch screens on laptops

"Is this a touch device?" is the wrong question for a laptop with a touch screen. Ask what the player is using right now:

```ts
document.addEventListener("pointerdown", (event) => {
  const touch = event.pointerType !== "mouse";
  if (touch !== this.touch) this.switchControls(touch);
}, true);
```

And don't trust `navigator.maxTouchPoints` alone. Desktop browsers can report touch points on a computer that only has a mouse. In [Forest Survival](https://zoomygames.com/games/forest-survival) that hid the keyboard hints from people who needed them.

## Test it on purpose

Your own browser will say yes, so make it say no. Put the game in an iframe with a `sandbox` attribute that leaves out `allow-pointer-lock`:

```html
<iframe src="/game/" sandbox="allow-scripts allow-same-origin"></iframe>
```

Then check four things: you can look around, you can turn all the way round, the camera stops when your hand stops, and the main button still works.
