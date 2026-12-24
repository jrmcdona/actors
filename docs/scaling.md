# Scaling up

None of this is built. It is how the galaxy could grow.

## On one computer

1. **Group stars by place.** Now a meteor makes each worker check all its stars. With a grid, it would check only the squares on its path.
2. **Use more workers**, but only for millions of stars.
3. **Move the distance checks** to WebAssembly or the graphics chip.

## On many computers

**Make a region the actor, not the star.** A region holds about a million stars as packed numbers. Servers move, restart and save regions, never single stars.

A trillion stars at 41 bytes each is 41 TB. With 128 GB of stars on each server, that is about 320 servers, before copies.

| Layer | Job |
|---|---|
| Edge | Connects viewers, close to where they live |
| Regions | Run the stars, and write to their neighbours |
| Event stream | Records what happened, in order |
| Storage | Keeps snapshots of the regions |
| Control center | Shows load, queues and failures |

What it has to handle:

- **A server dies:** its regions start elsewhere from the last snapshot, and replay what came after.
- **A region gets crowded:** split it in two.
- **Too much mail:** limit the mailboxes, and slow the senders down.
- **A meteor crosses a border:** it must not be lost, or counted twice.

At this size, use a system that already solves placing and recovery, such as Erlang or Microsoft's Orleans.
