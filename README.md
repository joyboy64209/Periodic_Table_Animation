# Periodic Table Animation

An interactive 3D periodic table. All 118 elements turn, move and settle into
four layouts with anime.js.

## Run it

```bash
npm start
```

This serves the folder with `npx serve`. Open the printed address, or open
`index.html` with any static server. A plain `file://` open does not work,
because the scripts are ES modules.

## Controls

| Action | Result |
| --- | --- |
| `table` / `sphere` / `helix` / `grid` buttons | Change the layout of all 118 elements |
| Drag on the scene | Rotate the table |
| Click an element | Open its card: atomic mass, density, melting and boiling point |
| Click the open card again | Open the element's Wikipedia page in a new tab |
| Click empty space, or press `Escape` | Close the open card |

Keyboard: `Tab` moves between elements and buttons, and `Enter` or `Space`
activates them. The card shows a focus ring, so you can see where you are.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page markup, the layout buttons, and one template card |
| `style.css` | Card design, the 2D table grid, 3D scene and intro fade |
| `script.js` | Element data (118 elements), card build, layouts, drag, clicks |
| `animejs/anime.esm.js` | anime.js v4 bundle, used for the layout animation |

## How the layouts work

`script.js` writes a `transform` on each card for the current layout. anime.js
`AutoLayout` then moves the cards from the old position to the new one, so only
`transform` and `opacity` change and the browser does not reflow the page.

The scene scales to fit the window with a single CSS variable, `--scene-scale`.
The resize handler runs at most once per animation frame.

## Accessibility

The card animation uses a shorter, calmer motion when the system asks for
reduced motion (`prefers-reduced-motion`). Layout buttons show their state with
`aria-pressed`. Each card reports its open state with `aria-expanded`.

## Credits

Element data is the standard periodic table data. The 3D transform math comes
from the three.js
[CSS3D periodic table demo](https://threejs.org/examples/css3d_periodictable.html).
Layout animation by [anime.js](https://animejs.com/).
