# Switchyard – Home

**Live site:** https://storage.googleapis.com/switchyard/index.html
**Repository:** https://github.com/Ferno86/switchyard

## Wiki pages
- [Validation](Validation)
- [Mobile Ready Demo](Mobile-Ready-Demo)
- [createAccount Demo](createAccount-Demo)
- [Templates and other code](Templates-and-other-code)

## Overview
Switchyard is a single-page mechanical keyboard storefront built with **React 19**, **Vite**, and **Bootstrap 5**. Visitors can browse products, view a product detail page, choose a switch type and color, add items to a cart, and open a create-account form with client-side validation.

## Application architecture
The app is a single-page application with no router library. `App.jsx` is the root component and owns two pieces of shared state:

- `view` – which screen is showing (`home`, `shop`, `product`, `account`, `create-account`, `cart`) and, for the product screen, which product id.
- `cartItems` – the one shopping cart array that every component reads from.

`App.jsx` chooses which view to render with a `switch` statement and passes data and callbacks (`onNavigate`, `onAddToCart`, `onChangeQuantity`, `onRemove`) down as props. `NavBar` and `Footer` wrap every view. Product data comes from `src/data/products.json`, and images are served from `public/images`.

```
src/
  main.jsx            entry point, loads Bootstrap CSS + styles.css
  App.jsx             root component, view + cart state
  components/         reusable pieces (NavBar, Footer, ProductCard, ProductList,
                      Pagination, Cart, CartItem, FormField, StarRating)
  views/              full pages (HomeView, ShopView, ProductDetailView,
                      CartView, AccountView, CreateAccountView)
  utils/              validation.js, cart.js, format.js
  data/products.json  product catalog
  css/styles.css      custom styles layered on top of Bootstrap
public/images/        product photos and logo
```

## React components
| Component | Purpose |
|---|---|
| `NavBar` | Responsive Bootstrap navbar with a collapsing menu, active-link highlighting, and a live cart count badge |
| `Footer` | Site footer with navigation links |
| `ProductList` / `ProductCard` | Grid of products and the card for each one |
| `Pagination` | Page controls for the shop listing |
| `StarRating` | Displays a product's rating |
| `Cart` / `CartItem` | Cart table and each line item with quantity +/- and remove |
| `FormField` | Reusable labeled input that shows help text and validation errors |
| Views | `HomeView`, `ShopView`, `ProductDetailView`, `CartView`, `AccountView` (log in), `CreateAccountView` |

## Significant CSS and JavaScript/React functionality
- **State with hooks:** `useState` for the current view, the cart, form values, errors, and the mobile menu open/closed state.
- **Cart logic:** the same product + switch + color merges into one line; quantities are clamped between 1 and a per-product maximum; totals and the badge count are calculated from the cart array (`utils/cart.js`).
- **Form validation:** `utils/validation.js` checks every field of the create-account form with regular expressions and returns an error message per field (details on the [Validation](Validation) page).
- **Controlled inputs:** form fields are controlled components, and an error clears as soon as the user edits that field.
- **Custom CSS:** `styles.css` adds the brand look, sticky header, product cards, the cart badge, and media queries at 767.98px and 575.98px, plus a `prefers-reduced-motion` rule.
- **Accessibility:** `aria-label`, `aria-expanded`, `aria-current`, and `role="status"` messages are used throughout.
