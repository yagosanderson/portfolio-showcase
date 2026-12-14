[![Yago Sanderson’s portfolio — UI/UX design, visual design and illustration](images/en-cover.webp)](https://yagosanderson.com/?lang=en)

[**Visit the site**](https://yagosanderson.com/?lang=en) · [Projects](https://yagosanderson.com/projetos?lang=en) · [Português](README.md)

# A card-based portfolio

I wanted to bring interfaces, campaigns and illustrations together on one page while keeping each project’s visual identity. I arranged the work as a set of cards floating above a pixel horizon. Visitors can open whatever catches their eye or go straight to the gallery.

On the homepage, hovering over a card or focusing it with the Tab key pauses the motion and reveals the project title. Scrolling brings my introduction and selected work into view.

<a href="https://yagosanderson.com/?lang=en">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/en-home-static.webp">
    <img src="images/en-home.webp" alt="The homepage shows a group of floating cards, then scrolls down to my introduction and featured work." width="100%">
  </picture>
</a>

## The project gallery on desktop and mobile

On the [Projects page](https://yagosanderson.com/projetos?lang=en), I arranged the cards in two columns so visitors can scan the collection. On desktop, each title and its categories appear on hover or keyboard focus. On mobile, the cards form a single column with captions below each image.

[![The project gallery in two columns on desktop and a single column with captions on mobile.](images/en-catalog.webp)](https://yagosanderson.com/projetos?lang=en)

## Behind the interface

I designed the portfolio in **Figma**, pairing **Space Grotesk** for headings with **Plus Jakarta Sans** for longer passages. The same pixel shapes appear in the stars on the homepage, the navigation arrows and the smile that opens the contact form.

![Space Grotesk and Plus Jakarta Sans with the portfolio’s turquoise, yellow, light gray and charcoal palette.](images/en-identity.png)

The site remembers the selected language across pages and respects reduced motion preferences. Visitors can browse gallery images with the arrow keys and press Esc to return to their place in the project.

The site uses React, TypeScript, Vite and Tailwind CSS. GSAP handles the opening transitions, and Canvas draws the sky and perspective grid. The site runs on Vercel.

---

**Yago Sanderson** · [Website](https://yagosanderson.com/?lang=en) · [LinkedIn](https://www.linkedin.com/in/yagosanderson) · [Behance](https://www.behance.net/yagosanderson)
