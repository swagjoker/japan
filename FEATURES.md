# Features

Each finished component of **Wander Japan**, with a short description of how it works.

- [x] **Sticky navigation bar.** The header uses `position: sticky` so it stays at the top while you scroll. Flexbox puts the logo on the left and the links on the right. The current page's link is red.
- [x] **Mobile menu button.** On screens narrower than 768px the links hide behind a **Menu** button. A short script in `js/menu.js` toggles an `open` class on the link list and updates `aria-expanded` for screen readers.
- [x] **Hero banner.** A full-width Mount Fuji and bullet train photo with a dark gradient on top (`linear-gradient` + `url()` in one `background-image`) so the white text stays readable.
- [x] **Destination cards.** Six cards in a CSS Grid: one column on phones, two on tablets and three on wide screens. Each card is a flex column, so the buttons line up at the bottom even when the text lengths differ.
- [x] **Seasons strip.** Four boxes in a grid (2 × 2 on phones, 4 in a row on desktop). Each box has a colored top border for its season, set with `:nth-child()`.
- [x] **Image and text rows.** These split rows show a photo beside its description. They stack on phones and become two columns on desktop. The `.reverse` class flips every other row so the photos zig-zag left and right.
- [x] **Section jump links.** Cards on the home page link straight to sections on the Where to Go page (for example `places.html#kyoto`). `scroll-behavior: smooth` makes the jump glide.
- [x] **7-day itinerary timeline.** An ordered list with a red left border. A `::before` circle marks each day.
- [x] **Food cards.** Four food cards (sushi, ramen, takoyaki, matcha) reuse the same card component in a 2-column grid.
- [x] **Etiquette tips.** Six tips in a grid. Each tip uses Flexbox to put a round emoji icon next to its text.
- [x] **Call-to-action bands.** Full-width red sections that send visitors to the next page.
- [x] **Photo credits.** Every photo is listed with its title, photographer and license, linking to its Wikimedia Commons page. A CSS `columns` layout splits the list into two columns on desktop.
- [x] **Responsive design.** The CSS is mobile first. One breakpoint at 768px switches to the desktop layout, and a second at 1024px gives the destination grid three columns.
- [x] **Accessibility basics.** Every photo has descriptive `alt` text, the pages use semantic tags (`header`, `nav`, `main`, `section`, `article`, `figure`, `footer`), and the current page is marked with `aria-current`.
