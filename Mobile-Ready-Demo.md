# Mobile Ready Demo

## Large screen (desktop)
<img width="1899" height="906" alt="home desktop pov" src="https://github.com/user-attachments/assets/7b14d9ed-c903-4fa3-8e89-be3e1ee3c1ca" />
<img width="1872" height="941" alt="shop desktop pov" src="https://github.com/user-attachments/assets/d234d3df-c3f5-4f0e-80e5-9031883a9c49" />

## Small screen (mobile-sized)
<img width="401" height="857" alt="home phone collapse pov" src="https://github.com/user-attachments/assets/68f262fd-f04d-4d58-aff6-f7bd975861e3" />
<img width="397" height="858" alt="home phone menu pov" src="https://github.com/user-attachments/assets/669caba1-48c6-4517-a518-91f59b9d4bb0" />
<img width="393" height="854" alt="shop phone pov" src="https://github.com/user-attachments/assets/81cdfa31-2f40-4f01-a0d4-2fd7df70b171" />
<img width="407" height="859" alt="acc phone pov" src="https://github.com/user-attachments/assets/1d326896-8284-4f06-98f0-dc993fc2e14a" />

## How Bootstrap supports different screen sizes
**Responsive navigation.** `NavBar.jsx` uses Bootstrap's `navbar navbar-expand-md`. At 768px and wider the links appear in a single horizontal row; below that they collapse behind a hamburger (`navbar-toggler`). When opened, the links stack vertically in a full-width list, which is easier to tap on a phone. React controls the menu with a `menuOpen` state value that adds Bootstrap's `show` class, and the menu closes automatically after a link is chosen. `sticky-top` keeps the header visible while scrolling.

**Responsive grid.** Layouts use Bootstrap's `container`, `row`, and `col-*` classes with breakpoints. For example, on the create-account form the city field is `col-md-6` while state and ZIP are `col-6 col-md-3`: on phones state and ZIP share a row, and on wider screens city, state, and ZIP sit in one row. Product listings similarly use column classes so more cards fit per row as the screen gets wider, and a single column on phones.

**Utility classes.** Classes such as `d-flex flex-column min-vh-100` (sticky footer layout), `flex-grow-1`, `w-100` (full-width button), `justify-content-end`, `gap-md-2`, `align-items-md-center`, `mb-0`, and `mt-4` handle layout and spacing without extra CSS.

## Custom CSS for responsiveness
`src/css/styles.css` adds two media queries on top of Bootstrap:
- `@media (max-width: 767.98px)` – adjustments for tablets and phones (this matches Bootstrap's `md` breakpoint so custom and Bootstrap rules switch at the same width).
- `@media (max-width: 575.98px)` – extra tightening for small phones.

Other responsive CSS includes `clamp()` for the hero title and keycap font sizes, so text scales smoothly with screen width without needing a breakpoint, and a prefers-reduced-motion rule that turns off transitions for users who ask their device to reduce motion.

The only JavaScript used for responsiveness is the React `menuOpen` state in `NavBar.jsx` described above.
