# Let it crash

In Erlang, you don't write code for every possible problem. You let the broken actor crash, and a **supervisor** starts a new one with clean state. It is like turning a frozen phone off and on again.

## Three strategies

| Strategy | When one crashes | Good for |
|---|---|---|
| **One for one** | Only that one restarts | Actors that don't need each other |
| **One for all** | The whole group restarts | A group that must agree, like the players in one match |
| **Rest for one** | It restarts, with all that started after it | Steps that feed each other, like download, unzip, install |

The galaxy uses **one for one**, if restarting is switched on. Its stars don't depend on each other, so the others would make it worse.

## What the galaxy leaves out

- **A limit.** Erlang's supervisor gives up after too many crashes in a short time, and passes the problem to the supervisor above it.
- **Layers.** Each worker has one supervisor, with nobody above it.

[Regrowth](https://govcraft.github.io/acton-reactive/docs/demos/regrowth) shows all three strategies as living tissue.

## The same ideas for AI agents

- **One for one:** five agents research five companies. One fails, so only that one runs again.
- **Rest for one:** research, write, review. If writing fails, review has to run again as well.
- **A limit** matters most here, because an agent that retries forever keeps spending money.
