# Templates, Framework Code, and References

## Vite + React starter template (HTML, JavaScript, configuration)
The project began from the official Vite React template [1], which provides a working project with `index.html`, `src/main.jsx`, `vite.config.js`, and `package.json`. I replaced the starter content with my own components, views, data, and styles, and kept the overall structure.

**How it works.** `index.html` contains one empty `<div id="root">` and a `<script type="module" src="/src/main.jsx">` tag. Vite serves and bundles the JavaScript [2], and `main.jsx` uses React's `createRoot` to render the `App` component into that div [3]. `vite.config.js` loads `@vitejs/plugin-react` so JSX is compiled, and I set `base: "./"` so the built files use relative paths and work when hosted in a folder on Google Cloud Storage. Running `npm run build` produces the `dist` folder that I uploaded.

## React (JavaScript framework)
React [4] builds the interface from components, which are functions that return JSX. I used the `useState` hook [5] to store data that changes: the current view and the shopping cart in `App.jsx`, the form values and errors in `CreateAccountView.jsx`, and whether the menu is open in `NavBar.jsx`. When state changes, React re-renders the parts of the page that depend on it. Data and functions are passed down to child components as props, for example `onNavigate` and `onAddToCart`.

## Bootstrap 5 (CSS framework)
I installed Bootstrap [6] with npm and imported its stylesheet in `main.jsx` before my own `styles.css`, so my styles can override it. Bootstrap's JavaScript is not imported; the menu is opened and closed by my own React code.

- **Navbar** [7]: `navbar navbar-expand-md` shows the links in a row at 768px and wider and collapses them into a hamburger button on smaller screens. When the React `menuOpen` state is true, I add Bootstrap's `show` class, which makes the stacked menu visible.
- **Grid** [8]: pages are laid out with `container`, `row`, and `col-*` classes. Each row has 12 columns, and a class like `col-6 col-lg-4 col-xl-3` sets how many columns an element takes at each screen width, which is how the shop shows two, three, or four product cards per row.
- **Utilities** [9]: small classes like `d-flex`, `flex-column`, `min-vh-100`, `flex-grow-1`, `w-100`, and `mt-4` handle layout and spacing, for example keeping the footer at the bottom of short pages.

## Google Fonts (CSS)
The fonts Bricolage Grotesque and DM Sans [10] are loaded by a `<link>` tag in `index.html`. The browser downloads them from Google's servers, and my CSS then uses them for headings and body text.

## CSS techniques
`styles.css` uses the CSS `clamp()` function [11] to scale the hero title and keycap text smoothly between a minimum and maximum size depending on screen width. It also uses CSS variables, grid layouts, and media queries, as described on the Mobile Ready Demo page.

## Tools
The W3C Nu Html Checker [12] was used for HTML validation, and Chrome DevTools device mode [13] was used to test small screens. The site is hosted with Google Cloud Storage [14].

## Code written by me
The components, views, cart logic, form validation, product data file, and custom CSS were written by me.

## References

[1] Vite contributors, "create-vite: React template," *GitHub*. [Online]. Available: https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react (accessed Oct. 1, 2026).

[2] Vite contributors, "Getting Started," *Vite*. [Online]. Available: https://vite.dev/guide/ (accessed Oct. 1, 2026).

[3] Meta Platforms, Inc., "createRoot," *React*. [Online]. Available: https://react.dev/reference/react-dom/client/createRoot (accessed Oct. 1, 2026).

[4] Meta Platforms, Inc., "React: The library for web and native user interfaces." [Online]. Available: https://react.dev (accessed Oct. 1, 2026).

[5] Meta Platforms, Inc., "useState," *React*. [Online]. Available: https://react.dev/reference/react/useState (accessed Oct. 1, 2026).

[6] Bootstrap contributors, "Bootstrap," v5.3. [Online]. Available: https://getbootstrap.com (accessed Oct. 1, 2026).

[7] Bootstrap contributors, "Navbar," *Bootstrap v5.3 Documentation*. [Online]. Available: https://getbootstrap.com/docs/5.3/components/navbar/ (accessed Oct. 1, 2026).

[8] Bootstrap contributors, "Grid system," *Bootstrap v5.3 Documentation*. [Online]. Available: https://getbootstrap.com/docs/5.3/layout/grid/ (accessed Oct. 1, 2026).

[9] Bootstrap contributors, "Flex," *Bootstrap v5.3 Documentation*. [Online]. Available: https://getbootstrap.com/docs/5.3/utilities/flex/ (accessed Oct. 1, 2026).

[10] Google LLC, "Google Fonts." [Online]. Available: https://fonts.google.com (accessed Oct. 1, 2026).

[11] Mozilla Contributors, "clamp()," *MDN Web Docs*. [Online]. Available: https://developer.mozilla.org/en-US/docs/Web/CSS/clamp (accessed Oct. 1, 2026).

[12] World Wide Web Consortium (W3C), "Nu Html Checker," *W3C Markup Validation Service*. [Online]. Available: https://validator.w3.org (accessed Oct. 2, 2026).

[13] Google LLC, "Chrome DevTools: Device mode," *Chrome for Developers*. [Online]. Available: https://developer.chrome.com/docs/devtools (accessed Oct. 2, 2026).

[14] Google LLC, "Cloud Storage," *Google Cloud*. [Online]. Available: https://cloud.google.com/storage (accessed Oct. 2, 2026).
