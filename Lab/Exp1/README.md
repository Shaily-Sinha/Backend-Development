# Experiment 1 - HTML5 Web Page

Experiment 1 is a static HTML5 demonstration page for the basics of
backend-development coursework. It shows how HTML structures a complete web
document and how browser-native elements can collect and present information
before styling or backend processing is added.

The main implementation is in `parta/index.html`. It uses a full-page layout
with internal CSS and examples of HTML semantic elements, navigation, forms,
tables, lists, media, and interactive controls.

## Concepts Covered

- HTML5 document structure
- Semantic elements:
  `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer`
- Text formatting and lists
- Images and hyperlinks
- Tables and table headings
- Forms and fieldsets
- Input types such as text, email, password, date, number, radio, checkbox,
  color, range, and file
- CSS reset and basic page layout
- Responsive behavior through viewport metadata

## Project Structure

```text
Exp1/
├── index.html
└── parta/
    └── index.html
```

- `parta/index.html` - complete HTML5 lab implementation
- `index.html` - currently empty placeholder at the experiment root

## Requirements

- A modern web browser
- Optional: Python 3, for running a local HTTP server

No npm packages or backend server are required.

## How to Run

### Option 1 - Open the file directly

Open [parta/index.html](/D:/UPES_FILES/SEM%205/Backend/Lab/Exp1/parta/index.html)
in a browser.

### Option 2 - Run with a local server

```powershell
cd "D:\UPES_FILES\SEM 5\Backend\Lab\Exp1"
python -m http.server 8000
```

Visit:

```text
http://localhost:8000/parta/index.html
```

Stop the server with `Ctrl+C`.

## What to Demonstrate

- Navigate through the header and page sections.
- Submit or reset the form fields.
- Inspect text, lists, tables, and media elements.
- Resize the browser to check layout behavior.
- Use browser developer tools to inspect the semantic HTML structure.