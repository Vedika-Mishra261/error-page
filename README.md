# Custom 404 Error Page

A clean, modern, and fully responsive 404 error page built with HTML5 and CSS3. It features a friendly message, a CSS-only illustration, and a clear path back to the homepage.

## Preview

Open `index.html` in any modern browser to see the page.

## Files

| File         | Purpose                          |
| ------------ | -------------------------------- |
| `index.html` | Page structure and content       |
| `style.css`  | Styling, layout, and animations  |

## Features

- Large gradient **404** heading as the main focus
- Friendly "Oops! Page Not Found" message
- CSS-only illustration (document, magnifying glass, floating dots)
- "Back to Home" button with hover animation
- Soft gradient background with decorative blurred blobs
- Responsive layout for mobile, tablet, and desktop
- Centered content using CSS Grid and Flexbox
- Smooth entrance, floating, and pulsing animations
- Respects `prefers-reduced-motion` for accessibility
- No JavaScript or frameworks required

## Usage

1. Place `index.html` and `style.css` in the same folder.
2. Open `index.html` directly in a browser, or serve the folder with any static server.
3. Configure your web server to serve `index.html` for `404` responses.

Example with a simple static server:

```bash
npx serve .
```

## Customization

- **Colors** – edit the CSS variables at the top of `style.css` (`--primary`, `--accent`, background colors, etc.).
- **Text** – update the heading, message, and description in `index.html`.
- **Home link** – change the button's `href="/"` to your desired destination.
- **Typography** – the page uses [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) via Google Fonts, with system font fallbacks.

## Browser Support

Works in all modern browsers that support CSS Grid, Flexbox, and `clamp()` (Chrome, Edge, Firefox, Safari). The font falls back to system fonts if Google Fonts is unavailable.

## License

Free to use and modify for personal or commercial projects.
