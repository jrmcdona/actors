# How the city works

In [Manhattan at Night](../projects/city/), every car, traffic light and building of Midtown is an actor. Turn off a stop light, and a jam grows backwards through the streets. The runtime is the one from the galaxy, with one new thing: a letter can stay in the mailbox.

## The parts

- **6,000 cars** know the map, their goal, and what the car in front tells them. A car that stands still sleeps.
- **336 traffic lights** have never seen a car. They only have their mailbox.
- **6,238 buildings** keep parked cars, send them off, and light a window when someone comes home.
- **The supervisor** starts dead actors again, if you switch it on.
- **The page** only draws. It gets a picture of the city about 20 times a second.

All actors live in one worker. They send about 8,500 letters for each second in the city, and 14,000 at 1× speed, when the cars look around more often.

## One crossing

| Step | Message |
|---|---|
| A car comes close, and asks the light | `may_i_go` |
| The light says yes, picks a lane, and names the last car in it | `go` |
| The car asks that one to report its place | `follow_me`, `at` |
| It leaves its street, so the light behind it has room again | `left` |
| It is over the crossing | `through` |

## A mailbox that is a queue

A red light can't answer, so it returns `LATER`. The letter stays in the mailbox, and the light looks at it again when something has changed. Erlang calls this a **selective receive**. So the number of letters is the number of cars that wait, and nobody has to count them. The **Mailboxes** button shows them as stacks over the crossings. It is off at the start.

## Why the jam grows backwards

A block of an avenue has room for 24 cars, in three lanes. The light at its start keeps count for each lane, and sends nobody to a full one. That one rule is the whole traffic jam:

1. A light dies. The streets to it fill up.
2. The light before it has no room to send cars to. It works, but it can't answer, so its mailbox fills.
3. The streets to that light fill up, and so on.

In software this is called **backpressure**. A queue that can grow without a limit uses up the memory. A queue with a limit pushes the waiting back to whoever sends. Neither makes the slow part faster.

We ran each case four times at 1× speed and looked after five minutes in the city:

| | Other lights with 14 or more letters | Cars that stand |
|---|---|---|
| Nothing broken | 0 or 1 | 110 to 155 |
| One dead light | 2 to 4 | 200 to 290 |
| One frozen light | 2 to 4 | 210 to 320 |
| One dead light, supervisor on | 0 | 120 to 145 |

If nobody repairs the light, the jam goes on growing. After a repair, it took between one and eight minutes until fewer than two lights were jammed. New cars keep coming while the old queue is worked off.

## Dead or frozen

A **dead** light has no mailbox. Letters to it are lost, and the supervisor hears `DOWN` at once. A **frozen** light still has one, and after five minutes it held 45 to 55 letters. Nobody is told, so the supervisor asks `are_you_there` and treats five seconds of silence as a crash.

## Starting again with an empty head

A new light doesn't know which cars wait, who is on the crossing, or which streets are full. The old one took that with it. So the supervisor asks every car `who_is_here`. The cars near the light write again, and it answers nobody until it has heard them.

That works because the truth is with the cars, and the light only has a copy. See [Let it crash](supervision.md).

## The map

The outlines, roof heights, shores and lakes come from [NYC Open Data](https://opendata.cityofnewyork.us/): 6,238 buildings between 30th and 60th Street with their real outlines, and about 9,700 more, from the harbor to Harlem, as simple boxes. The avenues and streets stand where they are in the city, and most one-way directions are the real ones. Streets end where they do in life, at Grand Central, the library, Port Authority and Columbus Circle.

Outlines alone make flat boxes, so more than twenty famous buildings were shaped by hand, from their real heights. Other tall ones get steps or a base by rule. Windows, rooms, colors, shops and screens are made up by the graphics chip.

## Keeping it light

- While the camera stands still, the buildings are drawn once and kept. Only cars, streets and lights are drawn on top. So a window can't flicker, and there is far less to do.
- Far windows come from a few small pictures with smaller and smaller copies, so that no pattern is finer than a pixel.
- The city is cut into squares. Only those in sight are drawn, the near ones first, so that the graphics chip can skip what they hide.
- Water tanks, parked cars and lamp posts are only drawn close by.
- A corner of a wall takes 24 bytes instead of 44.
- If the pictures come too slowly, the page lowers the detail by itself. **Settings** shows the level, and you can choose one.

## What is simplified

- Drivers at a real dark light take turns. These wait for an answer, and after 200 seconds at a working light they take any way that is free.
- Avenues have three lanes, and Broadway has no cars.
- There are no pedestrians, buses or hills.

## Links to a scene

Add `?scene=` to the address to start one right away: `kill fifteen frozen saved times busy`. `?speed=` can be `1`, `5` or `20`, `?traffic=` can be `6`, `9` or `14`, and `?detail=` goes from `0` (high) to `4` (lowest). You can combine them: `?scene=kill&speed=20`.
