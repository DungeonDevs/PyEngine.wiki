# Welcome to the PyEngine wiki!

## Usage:

### Create new engine-object:
`engine = Engine([(windowWidth, windowHeight)[, displayMap]])`

- `(windowWidth, windowHeight)`:
The dimension in pixels for the window that is being shown.

- `displayMap`:
A map of `RenderObject`s and `None`s that is to be rendered. Standard is ((None, None, None), (None, None, None), (None, None, None))

### Set up engine for initial render:
`engine.startUp()`

### Render engine with current settings:
`engine.render()`

### Update the `RenderObject`-Map:
`engine.setMap(displayMap)`