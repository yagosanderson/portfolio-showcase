[![Yago Sanderson’s portfolio — UI/UX design, visual design and illustration](images/en-cover.webp)](https://yagosanderson.com/?lang=en)

[**Visit the portfolio**](https://yagosanderson.com/?lang=en) · [Figma frames](figma/README.en.md) · [Technical notes and tests](processo/README.en.md) · [Português](README.md)

# My portfolio, from Figma to the browser

In my first homepage design, only one piece was fully visible. The other images sat behind it in a stack. For a portfolio spanning interfaces, campaigns and illustrations, the carousel order was deciding which side of my work people saw first.

I replaced the stack with **six cards on a diagonal**. Visitors can pick an image straight away, scroll to the featured work or open the [full project grid](https://yagosanderson.com/projetos?lang=en).

[![On the left, overlapping cards in the original Figma design. On the right, the live homepage with six cards in three columns.](images/en-evolution.webp)](figma/README.en.md)

I designed the screens and components in **Figma** and built the site with help from **ChatGPT**. I used **GitHub** for version control and **Vercel** to preview changes and publish the site. This repository documents the design and implementation decisions.

## Motion that gives you time to choose

I wanted the cards to float, but aiming for a moving link is tricky. The group stops floating when the pointer enters it or a link receives keyboard focus. The selected card reveals its title.

The browser handles scrolling. As you scroll down, **About me** slides over the opening scene and leads into **Featured projects**. Images alternate positions while names and categories follow the grid. At the bottom, a link opens the full collection.

<a href="https://yagosanderson.com/?lang=en">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/en-home-static.webp">
    <img src="images/en-home.webp" alt="Floating cards on the homepage, followed by my introduction and featured work." width="100%">
  </picture>
</a>

## What happens without a cursor?

I designed two card states in Figma. At rest, the artwork fills the card. On hover, a gradient darkens the lower part of the image so the title and categories stand out. On the site, pressing **Tab** reveals the same information.

Hiding the caption on a phone would raise a question. Does the first tap show the title or open the project? I put the details **below the image** so one tap opens the work.

[![The same project gallery in two columns on desktop and one column with captions on mobile.](images/en-catalog.webp)](https://yagosanderson.com/projetos?lang=en)

Width determines the number of columns. Input capabilities also affect the captions. A **1280 px** screen without hover support keeps both columns and shows the captions by default. [Compare card states](figma/README.en.md#card-states) or [see the layout tests](processo/README.en.md#width-and-input).

## How does the sky stay pixelated while the type stays sharp?

I separated the scenery from the interface. **Canvas** draws the stars and perspective grid at one third of the available width and height. CSS scales up that layer with crisp pixel edges. Links, headings and cards remain HTML elements, so text stays selectable and links keep their keyboard focus.

![A 480 × 300 px background canvas inside a 1440 × 900 px viewport.](images/en-canvas.webp)

**GSAP** sequences the cards as they appear. **ScrollTrigger** tracks the scroll position. With reduced motion enabled, the composition appears immediately and the background stays still.

## Details I refined in the browser

| What I found | What I changed |
| --- | --- |
| Adjacent borders made some grid lines thicker. Images sometimes covered the frame. | One element draws each shared edge, with 1 px reserved for the outline. |
| The header, content and footer needed to line up on wide screens. | I capped the content area at 1200 px and shared margins across sections. |
| An English link might reach someone who prefers to browse in Portuguese. | The link sets the language for that visit. Only a manual selection changes the saved preference. |

I paired **Space Grotesk** for headings with **Plus Jakarta Sans** for longer passages. The smile on the contact button, the stars and the arrows echo the pixels in the opening scene.

![The typefaces and the turquoise, yellow, light gray and charcoal palette.](images/en-identity.png)

[**View four Figma exports**](figma/README.en.md) · [**Explore the React and TypeScript implementation, tests and deployment**](processo/README.en.md)

---

**Yago Sanderson** · [Website](https://yagosanderson.com/?lang=en) · [LinkedIn](https://www.linkedin.com/in/yagosanderson) · [Behance](https://www.behance.net/yagosanderson)
