# How the sky works

In [Sky Actors](../projects/sky/), every plane is an actor on Christmas Eve. So are the airports, air traffic control, the storm, Santa and the supervisor. The runtime has the same ideas as the galaxy: IDs, private state, mailboxes and a supervisor.

The flights and the weather are made up. One second on the page is four minutes in the sky.

## The parts

- **The page** draws the map. It only knows what the actors tell it.
- **One worker** runs all the actors. Unlike in the galaxy, planes never sleep: each one stays a JavaScript object.
- **A course** is a smooth curve with a start time and a length of time. The graphics chip works out where each plane is, so a plane needs no messages just to fly.

## One flight

| Step | Message |
|---|---|
| The plane tells air traffic control where it wants to go | `file_plan` |
| Its destination is open | `plan_ok` |
| It asks its airport for the runway, and gets it when it is free | `request_takeoff`, `cleared` |
| It tells air traffic control its course | `airborne` |
| It arrives, and asks to land | `request_landing`, `land_ok` |

## Around the storm

Twice a second the storm says where it is, with `storm_at`. Air traffic control checks every course it knows about. If one runs into the storm, it sends `reroute` with a new course.

The plane turns and answers with `readback`. Only then does air traffic control write the new course down. If it hears nothing for two seconds, it can send the order again. Real pilots read orders back for the same reason: a message that was sent is not yet a message that arrived.

## A loop we had to fix

At first, air traffic control checked a course again as soon as it was read back. Its two checks used slightly different distances from the storm. So a plane right at the edge got a new order after every readback, and the two of them sent each other up to 190,000 messages a second. Now both checks agree, and air traffic control waits two seconds after a readback. The same storm takes about 900 messages a second.

## When an airport closes

The storm sends `close` to the airports it covers.

- Planes on the ground there wait in the airport's queue.
- Planes on their way get `divert` to an open airport nearby. They remember where they wanted to go.
- Those planes send `tell_me` to the closed airport. When it opens, it answers `reopened`, and they fly on.

## A plane that forgot who it was

**Crash a plane's program** makes one actor throw an error. The plane on the map flies on along its last course, but mail to it goes nowhere.

Five seconds later the supervisor starts a new actor with the same ID. It remembers nothing. So it asks air traffic control `who_am_i`, and `you_are_here` gives it its course back. State that must outlive a crash has to be kept by someone else. See [Let it crash](supervision.md).
