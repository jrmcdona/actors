# Actor playground

Small browser projects that show how **actors** work: tiny, separate programs that share nothing and only send each other messages.

The code is plain JavaScript in the style of Erlang. There is nothing to install or build. Open `index.html`, or turn on GitHub Pages.

## Projects

| Project | What it shows |
|---|---|
| [Star Actor Galaxy](projects/galaxy/) | A galaxy where every star is an actor. Stir the stars, burn one by its ID, launch a meteor, and watch the workers in the control center |
| [Five stars, step by step](projects/five-stars/) | The same idea with five stars, slowed down, so that you can follow one message |

### Ideas for later

- A human body: blood cells, a heart and a brain that send each other messages
- The three restart strategies, side by side

## Guides

1. [What is an actor?](docs/what-is-an-actor.md)
2. [How the galaxy works](docs/how-the-galaxy-works.md)
3. [From 3.7 GB to 1 GB](docs/memory.md)
4. [Let it crash](docs/supervision.md)
5. [Scaling up](docs/scaling.md)

## Add a project

1. Make a folder: `projects/your-project/`.
2. Put the page in it as `index.html`. Keep it to one file if you can.
3. Add a picture of 1200 by 720 pixels to `images/`.
4. Add an `<article>` to the home page, `index.html`, and a row to the table above.

## Layout

```text
index.html               the home page
projects/                one folder for each project
docs/                    the guides
images/                  pictures for the home page
star-actor-galaxy.html   sends old links to the galaxy's new place
```

## Credits

Made with AI (Claude). The galaxy was inspired by [Noctiluca](https://github.com/govcraft/acton-reactive/tree/main/demos/noctiluca), a sea of a million actors written in Rust.
