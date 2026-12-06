# EcoCycle Style Guide

EcoCycle helps people assess, repair, reuse, and recycle electronics. This guide defines the application's visual foundations, common UI components, and interaction patterns.

## Live website

**[Open the EcoCycle Style Guide](https://pinhsuaw-cmu-f26.github.io/ecocycle-style-guide/)**

The website is publicly hosted on GitHub Pages. Each component includes an expandable CSS example and a **Copy CSS** button. The complete stylesheet is also available to download.

## Contents

- Brand and logo: an E/C monogram combining a plug, wire, and circular arrow.
- Colors, typography, page layout, and spacing.
- Buttons, icons, forms, validation, feedback, navigation, menus, dialogs, and tables.
- Five selected design patterns: Wizard, Cards, Progressive Disclosure, Search Filters, and Dashboard.
- Responsive examples, including mobile record cards and required-field error states.

Headings use **Montserrat SemiBold**. Body text uses **Open Sans Regular**, with **Open Sans SemiBold** for labels and buttons. The palette combines forest green, warm orange, Charcoal, and warm white.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Style guide content and component examples. |
| `style.css` | Shared tokens, component styles, and responsive rules. |
| `app.js` | Example interactions and form validation. |
| `component-css.js` | Per-component CSS examples and copy controls. |
| `assets/` | Approved logo and one-page overview image. |
| `jama-overview.txt` | Text version of the Jama overview. |
| `.nojekyll` | Serves the project as a plain static GitHub Pages site. |

## Local preview

No build step or package installation is required. From the repository directory, run:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Using a local server supports the browser clipboard behavior better than opening `index.html` directly. Fonts and icons load from external CDNs and require an internet connection.

The examples demonstrate UI behavior only; they do not save real device records or connect to live service and rewards systems.

## Updating and deployment

GitHub Pages publishes the repository root from the `main` branch. Commit and push changes to `main`, then wait for the Pages build to finish.

When changing component styles, also update the corresponding CSS examples in `component-css.js` so the copied code matches the displayed component.

## Flow reference

[EcoCycle Figma](https://www.figma.com/design/ZpiPVs3J6ahRnwwGP2kqPL/EcoCycle) supplies the user-flow reference. The visual style was developed separately.

## Design conversation

[English style-guide conversation transcript](docs/style-guide-conversation-en.txt) records the user requests and substantive assistant replies behind the visual direction, logo iterations, typography, responsive behavior, CSS examples, and deployment. Tool output and routine progress updates are excluded; image positions are described in brackets.
