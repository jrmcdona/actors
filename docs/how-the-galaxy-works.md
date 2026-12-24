# How the galaxy works

## The parts

- **The page** draws the stars and listens to you.
- **Workers** are separate threads. Each one looks after a share of the stars. The stars are dealt out by ID, like cards.
- **A supervisor** in each worker hears when a star crashes.

The number of workers is the smallest of three numbers, and at least 1:

```js
Math.max(1, Math.min(8, cores - 2, Math.ceil(stars / 2500)))
```

## Burning a star, by ID

| Step | Function |
|---|---|
| You press **Burn it** | `call(id)` on the page |
| The message goes to the right worker | `postMessage`, then `onmessage` |
| It goes into the star's mailbox | `send` |
| If the star sleeps, it gets an object first | `wake` |
| The star reads it and sets a timer | `star`, on `burn` |
| The timer goes off, and the star throws an error | `star`, on `core_gives_way` |
| Only that star dies, and the supervisor hears `DOWN` | `run`, then `supervisor` |

No search is needed. The ID tells the worker which row the star is in.

## Stirring, by place

Your pointer knows no IDs. The page sends a place to every worker, and each one goes down its rows to see who is close:

```js
if (distance < reach) send(id, { tag: "stir" });
```

Meteors and explosions work the same way. A meteor is an actor too. It never finds out if its `hit` worked. The supervisor does.

## Drawing

The graphics chip works out where each star is from its orbit, in every frame. So the galaxy turns while every star is asleep.

## Two windows

The control center is a second window that listens on a `BroadcastChannel`. The browser passes the messages on. Nothing goes over the internet.
