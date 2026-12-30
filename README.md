# Actor playground

Small browser projects that show how **actors** work: tiny, separate programs that share nothing and only send each other messages.

The code is plain JavaScript in the style of Erlang. There is nothing to install or build. Open `index.html`, or turn on GitHub Pages.

## Projects

| Project | What it shows |
|---|---|
| [Body Biology](projects/body/) | A see-through human body where blood cells, organs and nerves are actors. Eat, drink, damage cells, choose a profile such as low iron, or follow an emergency from the ambulance or the helicopter to the operating room |
| [Rocket Launch](projects/rocket/) | A rocket whose fire is made of actors. Only their pushes lift it. Put flames out, freeze them or stop a booster, and it loses power and can crash |
| [Sky Actors](projects/sky/) | A live map where every plane is an actor. Drag a snowstorm over the airports, watch air traffic control reroute the planes, crash one plane's program, or send Santa |
| [Star Actor Galaxy](projects/galaxy/) | A galaxy where every star is an actor. Stir the stars, burn one by its ID, launch a meteor, and watch the workers in the control center |
| [Five stars, step by step](projects/five-stars/) | The same idea with five stars, slowed down, so that you can follow one message |

### Ideas for later

- The three restart strategies, side by side

## Guides

1. [What is an actor?](docs/what-is-an-actor.md)
2. [How the galaxy works](docs/how-the-galaxy-works.md)
3. [From 3.7 GB to 1 GB](docs/memory.md)
4. [Let it crash](docs/supervision.md)
5. [How the body works](docs/how-the-body-works.md)
6. [How the rocket works](docs/how-the-rocket-works.md)
7. [How the sky works](docs/how-the-sky-works.md)
8. [Scaling up](docs/scaling.md)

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

Made with AI (Claude). The body is a simplified picture for learning, not a medical tool. Its profiles link to their sources. The rocket is made up, and not connected to NASA. The flights and weather in Sky Actors are made up. Its map comes from [us-atlas](https://github.com/topojson/us-atlas), which uses US Census shapes.
