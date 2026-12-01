## Animation

### Replacing animations

A new animation now also replaces the animations of the same property that are scheduled to start after it, like an animation that is still in its `delay`.

```js
animate(el, { x: 200, delay: 200 });
animate(el, { x: 300 });
// 4.5: ends at 200
// 5.0: ends at 300
```

### Replaced animations

`.restart()`, `.play()` and `.seek()` on a replaced animation now take its properties back from the newer animation.
The newer animation is cancelled without calling its `onComplete`.

```js
const enter = animate(el, { scale: 1.5, duration: 300, autoplay: false });
const leave = animate(el, { scale: 1, duration: 300, autoplay: false });
enter.restart();
// 4.5: scale stays at 1
// 5.0: scale animates to 1.5, and leave is cancelled
```

An animation that lost a property no longer writes it when you seek it to a time before the newer animation was created.

```js
const a = animate(el, { x: 100, y: 100, duration: 1000 });
// 400 ms later
const b = animate(el, { x: 300, duration: 2000 });
a.seek(100);
// 4.5: x and y take the values of a
// 5.0: x keeps the value of b, and y takes the value of a
```

### `reversed` and `loopDelay`

An animation with `reversed: true` and a `loopDelay` now holds the start of its next loop during each loop delay and calls `onLoop` when the delay starts, like the same animation played backward.

```js
const animation = animate(el, {
  x: 100,
  duration: 1000,
  loop: 2,
  loopDelay: 500,
  reversed: true,
  ease: 'linear',
});
animation.seek(1200);
// 4.5: x is 0, onLoop is called at 1500 and 3000
// 5.0: x is 100, onLoop is called at 1000 and 2500
```

### Negative `delay` on a looped animation

A seek on a looped animation with a negative `delay` now shows the time it seeks to, instead of adding the time that the delay skips.
The animation still starts in progress when it is created.

```js
const animation = animate(el, {
  scale: [0, 1],
  duration: 7000,
  loop: true,
  alternate: true,
  delay: -5250,
  ease: 'linear',
});
animation.seek(0);
// 4.5: scale is 0.75, currentTime is 5250
// 5.0: scale is 0, currentTime is 0
```

### `muted` property

`muted` is now an animation parameter that disables the value updates, the callbacks and the completion promises.
A target property named `muted` can no longer be animated or set with `utils.set()`. Write it directly instead.

```diff
- utils.set(video, { muted: true });
+ video.muted = true;
```

## Function-based values

### `delay` order

A function-based `delay` now runs before the function-based `to`, `from`, `ease` and `duration` of the same property.
Functions that share a counter or a seeded random now give other results.

```js
animate(el, { x: { to: () => log('to'), delay: () => log('delay') } });
// 4.5: to, delay
// 5.0: delay, to
```

### Function values with their own `delay`

A function-based `delay` now also runs when a function value like `scrambleText()` returns its own `delay`, and the result of the `delay` function is not used.
In a timeline, a function value that returns its own `delay` can run two times, when that delay moves the start of its animation after an earlier child of the same property.

```js
animate(els, { x: () => ({ to: 100, delay: 50 }), delay: () => log('delay') });
// 4.5: the delay function is never called
// 5.0: the delay function is called once for each target
```

## Timeline

### `from` values

Children now apply their `from` values when they are added, without `.init()`, when no earlier child animates the same property.

```js
const tl = createTimeline({ autoplay: false })
  .add(a, { opacity: [0, 1], duration: 300 }, 500)
  .add(b, { y: [50, 0], duration: 300 }, 800);
// 4.5: a.opacity is 1 and b.y is unchanged until tl.init() is called or the timeline reaches each child
// 5.0: a.opacity is 0 and b.y is 50 after the last .add()
```

### Children with a `delay`

A child now takes a property from the earlier children when its animation starts, after its `delay`, instead of at its position.
The earlier children keep playing during the delay.

```js
createTimeline({ defaults: { ease: 'linear' } })
  .add(el, { x: 100, duration: 1000 })
  .add(el, { x: 200, duration: 500, delay: 300 }, 500);
// 4.5: x stays at 50 from 500 to 800
// 5.0: x goes on to 80 at 800, where the second animation starts
```

A child with a `delay` now gives the same values as the same child at the end of its delay, like `.add(el, { x: 200, duration: 500 }, 800)` in the example above.
A child with `reversed: true` or a `playbackEase` still takes the property at its position, except a property with a `from` value.

`svg.morphTo()` and `scrambleText()` in a child with a `delay` now start from the shape or the text at the end of the delay, instead of at the position of the child.

### Floating point values

A value of a child of a timeline can now show floating point noise.

```js
const tl = createTimeline({ autoplay: false, defaults: { ease: 'linear' } })
  .add(el, { x: 10, duration: 1000 })
  .add(el, { x: 20, duration: 1000 })
  .add(el, { x: 30, duration: 1000 });
tl.seek(2999.99);
// 4.5: x is 29.9999
// 5.0: x is 29.999899999999997
```

Use the `modifier` parameter to round the values.

```diff
- .add(el, { x: 30, duration: 1000 });
+ .add(el, { x: 30, duration: 1000, modifier: utils.round(4) });
```

### `labels`

`timeline.labels` no longer inherits from `Object`, so it has no `hasOwnProperty()` or `toString()` methods.

```diff
- tl.labels.hasOwnProperty('intro');
+ Object.hasOwn(tl.labels, 'intro');
```

## Timer

### `duration`

`duration` and `iterationDuration` of timers, animations and timelines, `duration` of `waapi.animate()` animations, and `settlingDuration` of springs are now read only.
An assignment throws a `TypeError` in a module. Use `stretch()` to change the length, or add a child to make a timeline longer.

```diff
- animation.duration = 2000;
+ animation.stretch(2000);
```

### Zero `duration`

The `duration` of `animate(el, { x: 1, duration: 0 })`, of a timeline with only `call()` or `set()` children, and of an animation after `stretch(0)` now reads `1e-7` instead of `1e-11`.

```js
animate(el, { x: 1, duration: 0 }).duration;
// 4.5: 1e-11
// 5.0: 1e-7
```

## Engine

### `deltaTime`

The `deltaTime` of the engine, timers, animations and timelines is now read only.
An assignment throws a `TypeError` in a module.

### `computeDeltaTime()`

`computeDeltaTime()` is removed from the engine, timers, animations and timelines. Read `deltaTime` instead.

```diff
- const delta = timer.computeDeltaTime(time);
+ const delta = timer.deltaTime;
```

## Stagger

### Range `start`

The `start` of a range now adds to its first value, as a `start` of `0` already did.

```js
stagger([200, 800], { start: 100 });
// 4.5: 100, 400, 700
// 5.0: 300, 600, 900
```

To keep the 4.5 values, subtract the first value from the range:

```diff
- delay: stagger([200, 800], { start: 100 }),
+ delay: stagger([0, 600], { start: 100 }),
```

### Range as a timeline position

As a timeline position, a range now starts at its first value after a label or a relative `start`, and after the timeline end when it has no `start`.

```js
tl.add(els, params, stagger([200, 800]));
// 4.5: the first child starts at the end of the timeline
// 5.0: the first child starts 200 ms after the end of the timeline
```

```diff
- tl.add(els, params, stagger([200, 800]));
+ tl.add(els, params, stagger([0, 600]));
```

## Precision

Times and stagger values are now rounded to 7 decimals for any property, not only for times.
A seek to a written time reaches it exactly, and values smaller than that become `0`.

```js
stagger(1 / 3);
// 4.5: 0.3333333333333333 for the second target
// 5.0: 0.3333333 for the second target

stagger(.05, { start: .02 });
// 4.5: 0.12000000000000001 for the third target
// 5.0: 0.12 for the third target

stagger(1e-8);
// 4.5: 1e-8 for the second target
// 5.0: 0 for every target
```

## Easings

### Custom easing function

A custom `ease` function now runs once per frame for all the properties and targets that share its ease, delay and duration, instead of once per property and target.
An ease function with side effects, like a call counter or a random value, sees fewer calls.

```js
let calls = 0;
const animation = animate([a, b], { x: 100, y: 100, ease: t => (calls++, t), autoplay: false });
calls = 0;
animation.seek(500);
// 4.5: calls is 4
// 5.0: calls is 1
```

### String syntax of `steps()`, `linear()`, `irregular()` and `cubicBezier()`

The string syntax of these eases, like `ease: 'steps(4)'`, no longer logs a warning and plays as a linear ease.
Import the easing function and pass it directly:

```diff
- ease: 'steps(4)',
+ ease: steps(4),
```

### `irregular()`

`irregular()` now gives each step a random speed around a constant pace.
The progress no longer holds still, reaches `1` before the end, or always runs ahead of the linear pace.
A `randomness` above `1` now makes more slow steps and fewer fast ones.

```js
ease: irregular(12, 3),
// 4.5: about 28% of the time at zero speed
// 5.0: no time at zero speed
```

Pass a `seed` to get the same steps at each call and each page load, like `irregular(12, 1.5, 7)`.

## Completion promises

### `.then()`

`.then()` now resolves with the result of its callback, waits for a returned promise or animation, rejects when its callback throws, and resolves to the instance without a callback.

```js
await animation.then(() => 42);
// 4.5: undefined
// 5.0: 42

await intro.then(() => outro.play());
// 4.5: resolves when intro completes
// 5.0: resolves when outro completes too

await animation.then(() => { throw new Error('boom') });
// 4.5: never resolves or rejects
// 5.0: rejects with the error
```

## Transforms

### `transform` and individual transforms

Individual transform properties like `x` or `rotate` now always win over `transform` in the same animation, whatever their order.

```js
animate(el, { x: 100, transform: 'rotate(45deg)' });
// 4.5: rotate(45deg)
// 5.0: translateX(100px)
```

### Order of the styles

The `transform` of an element is now written after its other animated styles.
This changes the order of the declarations in its `style` attribute and of the `MutationObserver` records.

## Helpers

### `utils.get()` colors

`utils.get()` now returns colors in the `rgba()` form.

```js
utils.get({ color: '#ff0000' }, 'color');
// 4.5: '#ff0000'
// 5.0: 'rgba(255,0,0,1)'
```

Use `utils.parseColor()` to read the channels as numbers, like `utils.parseColor('#ff0000')` returning `[255, 0, 0, 1]`.

### `utils.forEachChildren()`, `utils.addChild()` and `utils.removeChild()`

These utilities no longer accept custom names for the properties that link the items. The items are always linked with `_prev` and `_next`.

```diff
- utils.addChild(list, item, null, 'prevItem', 'nextItem');
- utils.forEachChildren(list, callback, false, 'prevItem', 'nextItem');
+ utils.addChild(list, item);
+ utils.forEachChildren(list, callback);
```

## Scroll

### Smooth `sync`

A number `sync` of `onScroll()` now smooths less near `1` and more near `0`, and takes the same time at any frame rate.

```js
onScroll({ sync: .99 });
// 4.5: catches up with the scroll in about 0.4 s at 60 fps
// 5.0: catches up with the scroll in about 0.07 s

onScroll({ sync: .1 });
// 4.5: catches up with the scroll in about 3 s at 60 fps
// 5.0: catches up with the scroll in about 8 s
```

To keep the catch-up time of 4.5 at 60 fps, convert the value:

```js
const sync = Math.log(-150 * Math.log(.99 - .19 * sync4)) / Math.log(227);
```

| 4.5 | 5.0 |
|-----|-----|
| `.1` | `.27` |
| `.25` | `.4` |
| `.5` | `.52` |
| `.75` | `.59` |
| `.9` | `.63` |
| `.99` | `.65` |

```diff
- autoplay: onScroll({ sync: .5 }),
+ autoplay: onScroll({ sync: .52 }),
```

## Draggable

### `velocity`

The `velocity` of a draggable is now read only.
An assignment throws a `TypeError` in a module.

## Three.js adapter

### `visible`

A scale or opacity above `0` now shows a mesh only when a scale or opacity of `0` hid it.
`utils.get(mesh, 'visible')` returns `true` for a mesh hidden that way.

```js
mesh.visible = false;
animate(mesh, { scale: [1, 2] });
// 4.5: mesh.visible is true from the first frame
// 5.0: mesh.visible stays false
```

## Time unit in seconds

With `engine.timeUnit = 's'`, these values now follow the time unit. Remove the conversions that you added for 4.5.

### `engine.deltaTime`

`engine.deltaTime` now reads in the time unit like the `deltaTime` of timers, animations and timelines.

```js
engine.deltaTime;
// 4.5: 16.7 at 60 fps
// 5.0: 0.0167 at 60 fps
```

### `utils.damp()`

`utils.damp()` now takes its `deltaTime` in the time unit like `engine.deltaTime`.

```js
utils.damp(0, 100, .016, .5);
// 4.5: 0.08
// 5.0: 55.07, like utils.damp(0, 100, 16, .5) with the default time unit
```

### `currentTime`

`currentTime` and `iterationCurrentTime` now read 7 decimals instead of 4.

```js
timer.seek(.12345678);
timer.currentTime;
// 4.5: 0.1235
// 5.0: 0.1234568
```

### `velocity`

The `velocity`, `minVelocity` and `maxVelocity` of a draggable are now in px per second, like the `velocity` of `onScroll()` already was in 4.5.

```js
draggable.maxVelocity;
// 4.5: 50
// 5.0: 50000
```

## TypeScript

### `RandomNumberGenerator`

The `RandomNumberGenerator` type is removed.

```diff
- import type { RandomNumberGenerator } from 'animejs';
- let random: RandomNumberGenerator;
+ let random: ReturnType<typeof utils.createSeededRandom>;
```
