# personal-portfolio-webpage · Project guide

My first personal portfolio page, hand-written in plain HTML and CSS while I was an undergraduate: a single-page site with a hero introduction, a short profile, skill highlights (web development and Python), a contact call-to-action, and social links in the footer.

[Open the README](./README.md)

## How the pieces fit together

The document defines both reading order and navigation targets. CSS controls the visual order, so review the page without styling when changing headings or anchor destinations. Deployment only needs the static files and their relative paths.

## Workflow and verification

Load the HTML page. Navigate to a section.

| Decision | Yes | No |
| --- | --- | --- |
| External destination? | Follow the contact or profile link | Read the selected section |

### Suggested check

Serve the folder over HTTP and check internal anchors, image paths and keyboard focus at phone width. Confirm external profile links still resolve.

## Source map

| Directory | Files |
| --- | --- |
| `.` | [index.html](./index.html) |
