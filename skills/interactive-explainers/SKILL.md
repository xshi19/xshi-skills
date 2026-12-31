---
name: interactive-explainers
description: "Build interactive and animated web explainers that are smooth, responsive, and accessible: animation and canvas, interaction and layout, accessibility checks, and performance debugging. Use when creating, changing, or reviewing a web page with sliders, draggable visuals, diagrams, or animations that explain a concept."
license: MIT
---

# Interactive Explainers

Use these rules when building an interactive or animated explainer for the web.

If the project has its own design or style rules, those rules win over this skill.

## Animation and canvas

- Drive animations with CSS or the Web Animations API instead of a per-frame `requestAnimationFrame` loop. `requestAnimationFrame` runs on the main thread, and Safari limits it to 60 fps. See [Motion's web animation performance tier list](https://motion.dev/magazine/web-animation-performance-tier-list) and [The expensive main thread](https://kciter.so/posts/the-expensive-main-thread/en/).
- Prefer HTML and SVG to canvas where they are sufficient.
- If you use canvas, redraw immediately after every resize. Setting `width` or `height` clears the canvas and causes a flash otherwise.
- Keep canvas sharp on high-DPI screens: set its pixel dimensions to its CSS size multiplied by `window.devicePixelRatio`. Zooming or moving the window to another display changes the ratio. Watch for this with a `window.matchMedia` query on the current resolution; when it fires, reapply the size, redraw, and register a new query for the new ratio, because the old query will not fire again.
- Use `IntersectionObserver` to pause animations while they are offscreen and resume them when they return.

## Interaction and layout

- Keep the layout stable during interaction. Move only what the interaction should change, and reserve space for figures with CSS `aspect-ratio`.
- Put controls below the figure so a mobile reader's hand does not cover it.
- Let the reader control the pace. Do not autoplay animations that carry the explanation forward; wait for a button press or a slider change.
- Do not hijack page scrolling, especially with full-width components. Set `touch-action` so the component takes only the gestures it needs; see [MDN on touch-action](https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action).
- Disable double-tap zoom on buttons with `button { touch-action: manipulation; }`.
- For drag interactions, call `element.setPointerCapture(event.pointerId)` in `pointerdown`.
- Move heavy computation into Web Workers. Use `OffscreenCanvas` to draw canvas content in a worker when needed.

## Accessibility and debugging

- In Chrome DevTools, open the command menu with Cmd+Shift+P and type `no red` or similar to emulate color vision deficiencies, reduced contrast, or blurred vision. Type `dont emul` to turn emulation off.
- Run `show accessibility tree` in the same menu to see what a screen reader receives, and listen to the page with VoiceOver.
- Use paint flashing in the Rendering panel to find unnecessary repaints. Do not rely on the FPS counter while DevTools is open; it is inaccurate.
- To optimize performance, connect Chrome DevTools MCP and profile the page. Target 60 fps with the CPU throttled 4x.

## Principles

- By default, build interactive widgets with plain web APIs and no libraries, including chart libraries. This gives full control over the result.

## Credit

Based on [Sam Rose's thread on interactive visual blog posts](https://x.com/samwho/status/2138314134546440269).
