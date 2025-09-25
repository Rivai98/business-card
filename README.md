# Business Card (HTML + CSS)

Clean, single–page digital business card you can drop into any portfolio or GitHub profile. Hover the card or the avatar to see subtle interactive effects.

## Preview

<!-- Replace the image path with a full screenshot if you add one (e.g. images/screenshot.png). -->
![Business Card Preview](./images/preview.png)

## What’s Inside

* Pure HTML & CSS (no build tools required)
* Hover zoom on the avatar (`transform: scale(1.2)`) for a lively feel
* Card color + accent bar swap on hover for a dynamic highlight
* Soft text shadow for readable headline hierarchy
* Simple, easily swappable color palette

## File Structure

```
business-card/
├── index.html        # Markup for the card
├── style.css         # Styling & hover effects
└── images/
    └── Omar.png      # Current avatar / placeholder image
```

## Quick Start

1. Download or clone this folder.
2. Open `index.html` directly in your browser.
   *Optional:* Run a tiny local server for live reload convenience:
   ```powershell
   # Python 3 (if installed)
   python -m http.server 5500
   # then visit http://localhost:5500
   ```
3. Customize the text & image (see below).

## Customize It

| Element | Where | Tip |
|---------|-------|-----|
| Name / Role / Location / Hashtag | `index.html` | Edit the `<h3>`, `<p>`, `<h4>`, `<h5>` tags. |
| Avatar image | `images/Omar.png` | Replace with your own image (≈ 140×150 px) and keep the same filename or update the `src`. |
| Colors | `style.css` | Search the hex codes listed below to tweak quickly. |
| Hover scale | `.img-wrapper:hover` | Adjust `transform: scale(1.2)` to taste. |
| Card width | `.card` | Modify `width: 500px;` or switch to a responsive `%` / `max-width`. |

## Color Palette

| Purpose | Hex |
|---------|-----|
| Background | `#003566` |
| Card base | `#FFD166` |
| Card hover base | `#EF476F` |
| Accent bar (bottom) | `#06D6A0` |
| Accent hover bar | `#118AB2` |
| Text shadow | `#4F656D` |

## Accessibility Notes

* Provide meaningful `alt` text for the avatar (currently present in code).
* Maintain sufficient contrast if you change colors—aim for WCAG AA where possible.
* Consider adding semantic wrappers (e.g., `<main>`) if you expand the page.

## Ideas to Extend

* Add dark/light theme toggle.
* Make the layout responsive (flex wrap + media queries).
* Turn the hashtag into a clickable link or badge.
* Export as a shareable image (using a library like html2canvas) for social sharing.
* Add a simple fade-in animation on load.

## Contributing

Feel free to fork and adapt—this is intentionally minimal so you can reshape it quickly.

## License

MIT (or adapt to your needs). Add a LICENSE file if you formalize distribution.

---
Enjoy building your personalized digital calling card! If you add improvements, showcase them in your repo description for inspiration.
