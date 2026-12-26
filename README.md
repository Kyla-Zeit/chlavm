# Canadian Hispanic–Latin American Virtual Museum — Website Concept

A cultural and educational website concept built with **HTML, CSS, and JavaScript**.

> **Portfolio concept:** This is an independent front-end concept, not the official Canadian Hispanic–Latin American Virtual Museum website, and it is not affiliated with or endorsed by the museum. The newsletter form is a demonstration and does not send or store information. Team photos were not included in this repository, so the museum logo is shown as a placeholder. For the official site, visit [chlavm.ca](https://www.chlavm.ca/).

**[View the live demo](https://kyla-zeit.github.io/chlavm/)**

## What is included

- Five static pages: home, history, mission and vision, press room, and team members
- Responsive layout for desktop, tablet, and mobile, using Bootstrap 5 and AOS from CDNs
- Hero sections, exhibit cards, a team directory, and a demonstration newsletter form

## Project structure

```text
chlavm/
├── assets/            # images and icons used by the pages
├── original_assets/   # source images collected for the concept
├── index.html         # home page
├── history.html
├── mission-vision.html
├── press-room.html
├── team-members.html
├── styles.css         # global stylesheet
└── script.js          # menu, animation, and team data behaviour
```

## Run locally

No build step or dependencies are required, although the pages load Bootstrap, AOS, and fonts from CDNs, so an internet connection is needed for full styling. Serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Deployment

The live demo is deployed with GitHub Pages from the `main` branch:

https://kyla-zeit.github.io/chlavm/

## Licence

No licence is granted for reuse of this code or content. The museum's name, logo, photographs, and content belong to their respective owners.
