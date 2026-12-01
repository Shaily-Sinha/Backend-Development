# Experiment 2 - CSS Styling and Layout

Experiment 2 is a collection of static examples that demonstrates how CSS
changes the appearance and layout of HTML content. It compares CSS placement
methods and shows common selectors, responsive layout systems, transitions,
and animations.

## Examples

| Part | File | Concepts |
|---|---|---|
| A | `parta/index-external.html` | External stylesheets, reusable CSS, cards, responsive grids |
| B | `partb/index-internal.html` | Internal `<style>` rules and single-page styling |
| C | `partc/index-inline.html` | Element-level `style` attributes and specificity |
| D | `partd/index-selectors.html` | Universal, type, class, ID, attribute, and pseudo selectors |
| E | `parte/index-layout.html` | Flexbox and CSS Grid |
| F | `partf/index-animations.html` | CSS transitions, keyframes, and hover effects |

## Project Structure

```text
Exp2/
├── parta/
│   ├── index-external.html
│   └── styles.css
├── partb/
│   └── index-internal.html
├── partc/
│   └── index-inline.html
├── partd/
│   └── index-selectors.html
├── parte/
│   └── index-layout.html
└── partf/
    └── index-animations.html
```

## Requirements

- A modern web browser
- Optional: Python 3 for local hosting

The examples do not require a package manager or backend service.

## How to Run

### Option 1 - Open files directly

Open any `index-*.html` file in a browser. External CSS is resolved through
`parta/styles.css`.

### Option 2 - Start a local server

```powershell
cd "D:\UPES_FILES\SEM 5\Backend\Lab\Exp2"
python -m http.server 8000
```

Open:

```text
http://localhost:8000/parta/index-external.html
http://localhost:8000/partb/index-internal.html
http://localhost:8000/partc/index-inline.html
http://localhost:8000/partd/index-selectors.html
http://localhost:8000/parte/index-layout.html
http://localhost:8000/partf/index-animations.html
```

Stop the server with `Ctrl+C`.

## Learning Outcomes

- Compare external, internal, and inline CSS.
- Understand CSS specificity and selector targeting.
- Build layouts with Flexbox and CSS Grid.
- Create interactive hover, transition, and animation effects.
- Use browser developer tools to inspect computed styles.