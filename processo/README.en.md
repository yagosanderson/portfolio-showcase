[← Back to the showcase](../README.en.md) · [Figma frames](../figma/README.en.md) · [Português](README.md)

# How the portfolio works

I built the interface with **React 19 and TypeScript**. **Vite** handles the build, with **Tailwind CSS 4** and custom CSS for layout, image crops and animation. The most important decisions came from testing the Figma designs in a browser.

## Three layers in the opening scene

[![The original Figma carousel and the diagonal composition on the site.](../images/en-evolution.webp)](../figma/README.en.md)

**Composition.** I arranged the six cards in three columns. On desktop the group rotates 11° counterclockwise. I staggered the columns within the grid to preserve the gaps between them. Both the width and height of the viewport influence card size. A short laptop display and a tall monitor can have the same width but very different amounts of space for artwork.

**Interaction.** GSAP handles the entrance sequence and the floating motion. The composition follows the mouse slightly. When the pointer reaches the group or a link receives keyboard focus, the floating motion pauses so the visitor can select a card. ScrollTrigger follows native scrolling. When the next section covers the opening, the `inert` attribute takes its hidden links out of the tab order.

**Scenery.** The canvas uses a smaller grid than the viewport. At 1440 × 900 px, I measured a drawing surface of 480 × 300 px. The background uses 144,000 pixels, one ninth of the full area. The browser scales it up with crisp pixel edges.

![The isolated horizon layer, canvas size and viewport dimensions.](../images/en-canvas.webp)

The background stars and converging lines are cached on a separate surface. Each update reuses this layer and redraws the glints and horizontal floor lines. Animation stops when the tab is hidden or the opening becomes inactive. With reduced motion enabled, the scene starts out still.

## Width and input

In the [original grid](../figma/projetos.webp), two 656 px images occupy 1312 px of a 1440 px frame. On the site I capped the content at **1200 px** to align it with the rest of the page. At this width the side margins grew from 64 to 120 px. I kept the image proportions and adapted the placement of the labels.

I checked the Projects page in a local build using Chromium in Portuguese and English. These are the results from the simulated viewports and input modes.

| Viewport width | Input | Columns | Title and categories |
| --- | --- | --- | --- |
| 320, 390 and 768 px | Touch | 1 | Below the image |
| 980 px | Mouse | 1 | Below the image |
| 981 px | Mouse | 2 | Over the image on interaction |
| 1280 px | Touch, no hover | 2 | Below the image |
| 1280, 1440 and 1920 px | Mouse | 2 | Over the image on interaction |

The **1280 px** test separates two decisions that can look like one. There is room for two cards, but a visitor may still need to read the details without hovering. The caption therefore also responds to the device’s hover capability.

![Two card states in Figma and the caption in a mobile browser.](../images/en-states.webp)

### The 1 px detail

Adjacent borders made some lines look heavier. Elsewhere, full-width images covered the frame. I gave each shared line a single owner and reserved space for the frame. In the two-column grid, only the card on the left draws the center divider. That line disappears in the single-column layout.

## Navigation and language

- **Keyboard.** On the [Projects page](https://yagosanderson.com/projetos?lang=en), press Tab until a card receives focus. Its title and categories appear. Inside a gallery, use the arrow keys to browse. Esc closes the dialog and returns focus to the control that opened it. I tested moving from item 4 to 5 and back, then checked that focus returned.
- **Shared links.** The URL language takes priority, followed by the visitor’s saved choice. If both are absent, the site uses the country reported by Vercel. Brazil and Portugal get Portuguese. Other countries get English. The browser language takes over if the request fails, returns no country or exceeds one second. Automatic detection leaves the saved preference untouched.
- **Try it.** Choose English on the site, open [this Portuguese link](https://yagosanderson.com/projetos?lang=pt), then open [the URL without a language](https://yagosanderson.com/projetos). The first visit follows the link and the second restores English.

## From review to production

I keep previews and production separate on GitHub. The `preview` branch generates a Vercel URL for reviewing layouts, navigation, languages and media. The main domain follows the `main` branch.

The build checks types, compiles the site and creates HTML entry points for internal routes. This lets visitors open or reload a shared project URL directly. I also configured link previews for individual pages and integrated Vercel Analytics and Speed Insights.

[Back to the showcase](../README.en.md) · [Visit the site](https://yagosanderson.com/?lang=en)
