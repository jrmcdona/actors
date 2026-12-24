# How the city works

In [City at Night](../projects/city/), every car, traffic light and building is an actor. Kill one light, and a jam grows backwards through the streets. The runtime is the one from the galaxy, with one new thing: a letter can stay in the mailbox.

## The parts

- **2,000 cars** know the map, their goal, and what the car in front tells them. A car that stands still sleeps.
- **80 traffic lights** have never seen a car. They only have their mailbox.
- **450 buildings** keep parked cars, send them off, and light a window when someone comes home.
- **The supervisor** starts dead actors again, if you switch it on.
- **The page** only draws. It gets a picture of the city about 20 times a second.

All actors live in one worker. They send about 4,500 letters for each second in the city.

## One crossing

| Step | Message |
|---|---|
| A car comes close, and asks the light | `may_i_go` |
| The light says yes, and names the last car on the next street | `go` |
| The car asks that one to report its place | `follow_me`, `at` |
| It leaves its street, so the light behind it has room again | `left` |
| It is over the crossing | `through` |

## A mailbox that is a queue

A red light can't answer, so it returns `LATER`. The letter stays in the mailbox, and the light looks at it again when something has changed. Erlang calls this a **selective receive**. So the number of letters is the number of cars that wait, and the stacks over the crossings show nothing but that.

## Why the jam grows backwards

A street has room for 11 to 21 cars. The light at its start keeps count, and sends nobody to a full street. That one rule is the whole traffic jam:

1. A light dies. The streets to it fill up.
2. The light before it has no room to send cars to. It works, but it can't answer, so its mailbox fills.
3. The streets to that light fill up, and so on.

In software this is called **backpressure**. A queue that can grow without a limit uses up the memory. A queue with a limit pushes the waiting back to whoever sends. Neither makes the slow part faster.

We ran each case six times and looked after five minutes in the city:

| | Other lights with 10 or more letters | Cars that stand |
|---|---|---|
| Nothing broken | 0 or 1 | 30 to 50 |
| One dead light | 4 to 9 | 160 to 200 |
| One frozen light | 5 to 9 | 160 to 250 |
| One dead light, supervisor on | 0 | 30 to 50 |

After a repair, it took between 2 and 15 minutes until fewer than three lights were jammed. New cars keep coming while the old queue is worked off.

## Dead or frozen

A **dead** light has no mailbox. Letters to it are lost, and the supervisor hears `DOWN` at once. A **frozen** light still has one, and after five minutes it held 70 to 90 letters. Nobody is told, so the supervisor asks `are_you_there` and treats five seconds of silence as a crash.

## Starting again with an empty head

A new light doesn't know which cars wait, who is on the crossing, or which streets are full. The old one took that with it. So the supervisor asks every car `who_is_here`. The cars near the light write again, and it answers nobody until it has heard them.

That works because the truth is with the cars, and the light only has a copy. See [Let it crash](supervision.md).

## What is simplified

Real drivers at a dark light take turns. These wait for an answer, and after 200 seconds at a working light they take any way that is free. There are no pedestrians, and each street has one lane each way.

## Links to a scene

Add `?scene=` to the address to start one right away: `kill frozen saved bridge busy`. `?speed=` can be `1`, `8` or `20`, and `?traffic=` can be `2`, `3` or `4.2`. You can combine them: `?scene=kill&speed=20`.
