# How the rocket works

In [Rocket Launch](../projects/rocket/), every flame is an actor, and only their pushes lift the rocket. The runtime is the same as in the galaxy: IDs, private state, mailboxes, workers, and sleeping actors stored as packed numbers.

The rocket is made up. Its sizes and forces are close to those of a big NASA moon rocket, but the flight is simplified.

## The parts

- **The page** draws the scene and carries messages between the workers.
- **Worker 0** has the rocket, six engines, the flight computer and the tower.
- **The other workers** share the flames. A flame is four numbers and a state, 17 bytes, plus 2 bytes that count unread mail. Each worker also has its own injectors and a supervisor.

## One burn

| Step | Message |
|---|---|
| The injector gives a flame fuel | `fuel` |
| The flame burns for half a second to a second, and tells its engine how hard it pushed | `push` |
| It is done, and asks for more | `empty` |

Twelve thousand flames send about 60,000 messages a second. To save work, a worker puts all pushes for one engine into one envelope.

## From push to flight

The engine adds up what it gets and reports `thrust`. The rocket adds the six engines together and compares them with its weight. There is no other force that lifts it.

| Flames lost | What follows |
|---|---|
| 10% | The computer asks for more throttle, and it still gets to orbit |
| One main engine | It is slower, and the tanks are empty just before orbit |
| 30% early on | It is too slow, leans over, and breaks up or falls |
| One booster | One side pushes harder than the engines can balance |

None of these endings is written down. They follow from the numbers, so two flights are never quite the same.

## Dead or frozen

A flame that crashes is easy: the supervisor hears `DOWN` at once. A **frozen** flame is harder. It still exists, its mail piles up, and nobody is told. The engine only feels less push. So the supervisor goes on `rounds`, and treats two seconds of silence as a crash.

Real systems have the same problem, and mostly solve it the same way, with a time limit.

With the supervisor on, dirty fuel kills flames all the time and the rocket still gets to orbit. See [Let it crash](supervision.md).

## The fireball

When the tanks break, all flames get one last message, `burst`. Even the dead ones come back for it, because leftover fuel burns too.

## Links to a scene

Add `?scene=` to the address to start one right away: `clean fade saved booster engine frozen`. `?time=` can be `dawn`, `day` or `night`, and `?flames=` can be `3000`, `6000`, `12000`, `30000` or `100000`. You can combine them: `?scene=booster&time=night`.
