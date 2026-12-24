# How the body works

[Body Biology](../projects/body/) uses the same ideas as the galaxy: IDs, private state, mailboxes, workers, and sleeping actors stored as packed numbers. What is new is that many different kinds of actors depend on each other.

It is a simplified picture for learning, not a medical tool. The numbers were picked to show the idea.

## The parts

- **The page** draws the body and carries messages between the workers.
- **Worker 0** has the organs, the nerves, the bone marrow, the body cells and the doctor.
- **The other workers** share the blood cells. A sleeping blood cell is ten numbers and a flag, 41 bytes.

## One cell trades its oxygen

| Step | Message |
|---|---|
| The blood vessels see that a cell has reached an organ | `arrived` |
| The cell wakes up and says how much oxygen it has | `offer` |
| The organ answers how much it takes | `take` |
| The cell lowers its own number and goes back to sleep | none |

In the lungs, the same happens with `fill_me` and `fill`.

## Blood moves only when the heart beats

Each `beat` says how far all blood is pushed. The page and the workers work out every position from that, so thousands of cells drift while they are asleep.

## Nobody is in charge

The body has no supervisor at the top. It has many small ones:

| Who | Looks after | What it does |
|---|---|---|
| Bone marrow | Blood cells | Starts a new cell under the same ID |
| Tissue | Body cells | Asks a living neighbor to `divide` into the gap |
| Kidneys | The number of blood cells | Send `epo`, so the marrow works faster |

For whole organs there is none. If the heart crashes, nothing in the body can start it again. Only the **doctor** can, an actor that stands outside and waits until you call. See [Let it crash](supervision.md) for the ways Erlang does it.

## Profiles

A profile changes only a few settings. Low iron, for example, means that each new blood cell can carry less oxygen and that the marrow is slower. The faster heart is not written down anywhere. It follows from the messages.

`#patient` at the end of the address opens a view with plain words instead of numbers.

## The doctor and the nurse

Two actors stand outside the body.

- **The doctor** gets `DOWN` when an organ crashes, and does nothing until you call. For the heart, the doctor sends himself a `press` for every push on the chest, and each one moves the blood a little. Then comes one shock, and the heart starts again with its old state.
- **The nurse** gets `fetch` from the bone marrow when blood is missing and you ask for a transfusion. The donor cells start to flow when she tells the marrow `connected`.

The page only draws what these actors report. The scene is much shorter than in real life.

## Emergencies

**Emergency** tells two long stories. The rooms, the ambulance, the mountains and the helicopter are only drawings. What happens inside the body comes from the actors:

- **Heart attack:** the arteries get `narrow`, so the heart muscle runs low. During the operation the heart gets `still`, and beats marked `machine` keep the blood moving. When the detour is open, the arteries get `narrow` once more, this time with the way wide open.
- **Mountain rescue:** the tissue gets `damage`, and the arteries lose liquid. The pressure falls, and the brain sends the heart `faster`. The wound gets `press` when the tourniquet is tight, and the marrow gets `transfusion` during the flight.

**Air**, then **Choke on food**, blocks the lungs with `choke`. A helper gives back blows and the Heimlich maneuver, and then the lungs get `clear`. If the person has fainted, the helper starts CPR.

The people in these scenes are not actors in the Erlang sense, except for the doctor and the nurse. All scenes are much shorter than in real life, and they don't replace a first-aid course.

## A ride with one blood cell

**Ride with a blood cell** follows one real cell actor for a whole round: heart, artery, organ, vein, heart, lungs. At each stop the page slows time down until you go on. In the organ the cell sends `offer` and gets `take`. In the lungs it sends `fill_me` and gets `fill`. The oxygen numbers are the ones the cell carries.

## The control center

**Control center** opens a second window and moves the real buttons into it, so there is only one of each. The body can then fill a big screen while you keep the controls on your laptop. The **Scenes** there start a whole story with one click. When the window closes, the buttons move back.

## Links to a view

The page opens with only the skin. A link can open something else:

- `?show=skin,nerves` shows only those layers. `?show=all` and `?show=none` work too.
- `?profile=lungs` opens a profile, and you can combine the two: `?show=skin,lungs&profile=lungs`.

Layers: `skin blood brain heart lungs muscles gut kidneys cells nerves food waste`

Profiles: `run iron bleed heart legs lungs kidneys dry athlete`

The address changes as you click, so you can also set up a view and copy it.
