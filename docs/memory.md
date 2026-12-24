# From 3.7 GB to 1 GB

With ten million stars, the first version crashed the browser. Memory was the likely cause, though that was never proven on the laptop where it happened.

## Before: every star was an object, all the time

```js
{
  name: 3, box: null, queued: false, behaviour: star,
  state: { r: 0.56, angle: 5.6, speed: 0.02, y: 0.01, doomed: false }
}
```

That is two objects and an entry in a `Map` for each star, about 300 bytes, mostly for stars that did nothing.

## After: a sleeping star is a row of numbers

```js
const b = row * 9;
const r = board[b], angle = board[b + 1], speed = board[b + 2];
```

- **What the numbers mean** follows from their order.
- **The ID** follows from the row.
- **What to do** is in one function that all stars share.

When a message comes, the worker builds the object from the row. When the mail is read, it saves the numbers and throws the object away. Erlang has a similar trick called hibernating, and Microsoft's Orleans loads its actors only when they are needed.

## The result

| Ten million stars | Before | After |
|---|---|---|
| One idle star, in its worker | about 300 bytes | 41 bytes |
| After starting | 3.7 GB | 1.0 GB |
| After burning one star | 4.4 GB | 1.3 GB |

These were measured in Chrome on a test machine with two cores and no graphics card.

Two more changes helped. An explosion now writes only to the stars nearby, not to all of them. And the graphics chip gets at most 4 million stars.

## What it costs

A little work each time a star wakes up, and code that is harder to read.

## Try the crash

In the galaxy, open **Settings**, tick **Stars never sleep** and choose 25 or 50 million. Do it in a window of its own. After the crash, reload the page, and it tells you how far it got.
