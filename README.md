# Personal Portfolio Webpage (2022) — Early Work

My first personal portfolio page, hand-written in plain HTML and CSS while I was an undergraduate: a single-page site with a hero introduction, a short profile, skill highlights (web development and Python), a contact call-to-action, and social links in the footer.

> **Status:** Archived early work (2022), kept for the record of where I started. The content describes me as an ICT undergraduate and is long out of date — it has been superseded by my current portfolio and profiles, and should not be read as my present-day experience.

[Project guide and source map](./project.md)

## What's on the page

- Hero section with name, "A Programmer" tagline, and decorative cloud/mountain imagery
- Profile photo and short introduction
- Skills section covering full-stack web development and Python
- "Get In Touch" contact section with a mailto button
- Footer links to LinkedIn, Twitter, and Instagram

## Tech stack

- HTML5 and hand-written CSS (no framework or build step)
- Google Fonts (Merriweather, Montserrat, Sacramento)

## Viewing it

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Architecture

```mermaid
flowchart LR
    Browser["Browser"] --> Page["index.html<br/>single page"]
    Page --> Styles["styles.css"]
    Page --> Images["Profile / decorative images"]
```

## Workflow and verification

```mermaid
flowchart TD
    A(["Load the HTML page"]) --> B["Navigate to a section"]
    B --> C{"External destination?"}
    C -->|Yes| D["Follow the contact or profile link"]
    C -->|No| E["Read the selected section"]
    style A fill:#164e63,color:#fff,stroke:#0891b2
    style C fill:#fef3c7,color:#78350f,stroke:#b45309
```

**Suggested check** — Serve the folder over HTTP and check internal anchors, image paths and keyboard focus at phone width. Confirm external profile links still resolve.

## Project structure

```text
.
├── index.html    # The entire page
├── styles.css    # All styling
└── *.png / *.jpg # Profile photo and decorative images
```

## Known issues (left as-is for the archive)

- The favicon link points at a non-existent `css/` folder.
- Layout uses fixed pixel positioning (for example the top cloud), so it does not adapt well to small screens.
- Several committed images are unused, including one over 1.5 MB, and some CSS selectors do not match the markup.
- Contact and social details are from 2022 and may no longer be current.
