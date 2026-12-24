# What is an actor?

An actor is a small, separate unit of a program. It has three things:

- **An ID**, so that others can write to it
- **Private state** that nobody else can change
- **A mailbox**, a list of messages that wait to be read

It reads one message at a time. For each one it can change its own state, send messages, or start new actors.

## A message is not a function call

```js
star.burn();                          // a function: happens now, and you wait
star.box.push({ tag: "burn" });       // an actor: "read this when you get to it"
```

This gives you three things:

- **The sender never waits.**
- **No collisions.** Two messages can't change an actor at the same moment.
- **Crashes stay small.** The sender isn't in the middle of the actor's code, so it doesn't go down with it.

The catch: if messages come in faster than the actor reads them, the mailbox grows. Real systems need a limit.

## Where the idea comes from

Erlang is a language that Ericsson made in the 1980s for telephone exchanges. Its actors are called processes. These projects copy its ideas in JavaScript. They are **not** Erlang:

| | Erlang | These projects |
|---|---|---|
| Fairness | Can pause an actor in the middle of its work | A stuck actor holds up its whole worker |
| Memory | Each actor has its own, protected | Shared inside a worker, kept apart only by the code |
| Reach | Many computers | One browser |
| Supervision | Several strategies, limits and layers | One simple kind |

To see it move, open [Five stars, step by step](../projects/five-stars/).
