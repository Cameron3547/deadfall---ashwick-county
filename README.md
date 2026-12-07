# deadfall — ashwick county

Original single-player isometric zombie survival prototype, v0.1. No dependencies, build step, or external assets.

## run
Open `index.html` in a desktop browser, or upload it to a GitHub repository and enable GitHub Pages on the main branch/root. Browser saves are per origin; export/import a JSON save to transfer between browsers or between local and hosted copies.

## controls
- WASD / arrow keys: screen-relative movement
- Shift: sprint
- Mouse: aim; left click: attack; Space: shove
- E: interact (loot, doors, beds, barricades)
- I: inventory; C: crafting; M: map
- F: flashlight when owned
- Mouse wheel: zoom; Escape: pause/close

## prototype scope
Nine buildings, 65 infected, randomized vegetation and abandoned vehicles, loot, weapon condition, hunger/thirst/stamina/energy, injuries/infection, weight limits, crafting, barricades, day/night, permanent death and browser saves. Inventory and other menus pause play. All art is drawn using Canvas 2D. Single-player desktop keyboard/mouse only. No multiplayer, vehicles to drive, or advanced base building yet.

JavaScript syntax and selected gameplay functions tested in a mocked DOM/canvas environment. Full interactive browser testing was blocked by the execution environment's navigation policy.
