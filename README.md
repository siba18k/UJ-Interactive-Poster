# UJConnect Interactive Poster

An interactive web poster presenting **UJConnect**, a conceptual e-business platform for the University of Johannesburg, built for the second group assignment in Business Analysis (BAY).

[![Live Site](https://img.shields.io/badge/Live_Site-GitHub_Pages-2ea44f?style=flat-square)](https://siba18k.github.io/UJ-Interactive-Poster/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

**Live Demo:** [https://siba18k.github.io/UJ-Interactive-Poster/](https://siba18k.github.io/UJ-Interactive-Poster/)

![UJConnect Interactive Poster Desktop](docs/screenshots/desktop.png)

## Overview

Built as a **group assignment** for the Business Analysis (BAY) module at the University of Johannesburg, this single-file interactive poster communicates the concept behind **UJConnect: Digital Future Initiative**. Instead of a static slide or PDF poster, it uses interactive hover/click cards to reveal deeper explanations of the platform's vision, AI technologies, e-business models, and compliance strategy.

## Features

- **Four Interactive Topic Cards:** Covers *UJConnect: Digital Future Initiative*, *AI Technologies*, *E-Business Models* (B2B, B2C, C2C), and *Overcoming Challenges* (trust, data security, POPIA/GDPR compliance, and scalability).
- **Hover & Click Detail Popovers:** Hovering over or clicking any card dynamically positions and displays a dark popover panel with expanded notes.
- **Responsive Grid Layout:** Displays a 2×2 card grid on desktop screens and stacks into a single column below `768px` and `480px`.
- **Zero Dependencies:** Self-contained single `index.html` file with inline CSS and vanilla JavaScript.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5 |
| Styling | Inline CSS3 (CSS Grid, Flexbox, Media Queries) |
| Interactivity | Vanilla JavaScript |
| Hosting | GitHub Pages |

## Screenshots

| Desktop (1440×900) | Mobile (500×844) |
| --- | --- |
| <img src="docs/screenshots/desktop.png" alt="UJConnect Poster Desktop View" width="520" /> | <img src="docs/screenshots/mobile.png" alt="UJConnect Poster Mobile View" width="220" /> |

## Getting Started

No build step or dependencies are required. To run locally:

```bash
git clone https://github.com/siba18k/UJ-Interactive-Poster.git
cd UJ-Interactive-Poster
```

Open `index.html` directly in your browser, or start a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## My Role

This was a University of Johannesburg BAY group assignment. I implemented and published the interactive web poster on GitHub Pages to present the group's UJConnect concept.

## Author

**Sibahle Dube** · [GitHub](https://github.com/siba18k) · [LinkedIn](https://www.linkedin.com/in/sibahle-dube-6553a8338/)
