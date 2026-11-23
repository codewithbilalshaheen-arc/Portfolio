# Muhammad Bilal | Portfolio

Personal portfolio website of a freelance data scientist specializing in **Machine Learning**, **NLP & RAG Systems**, and **Agentic AI**. The site shows prospective clients and recruiters what I can build: intelligent AI solutions, reliable data pipelines, and clear, decision-ready dashboards.

🔗 **Live site:** [codewithbilalshaheen-arc.github.io](https://codewithbilalshaheen-arc.github.io/Portfolio)

---

## About

I'm a Data Science student (BS Data Science, Air University) and freelancer based in Islamabad, Pakistan. I build Python-based solutions that turn messy data and repetitive manual work into dependable, intelligent systems, from machine learning models and RAG pipelines to AI agents and interactive dashboards.

This portfolio presents my skills, services, selected projects, experience, and a simple way to get in touch.

## Sections

- **Hero:** introduction with a typewriter-style headline
- **About:** background and focus areas
- **Skills:** tools and technologies I work with
- **Services:** what I can build for clients
- **Projects:** filterable project cards (All, Machine Learning, NLP, and more)
- **Experience:** work and learning journey
- **Contact:** contact form that opens a pre-filled email, plus direct links

## Features

- **Light/dark theme toggle** with the preference saved in `localStorage`
- **Typewriter effect** in the hero section
- **Custom cursor effect** on desktop
- **Project filters** to browse work by category
- **Downloadable CV** (`assets/docs/Muhammad_Bilal_CV.pdf`)
- **Contact form** that composes a `mailto:` email, so it works on static hosting without a backend
- **Responsive layout** for desktop, tablet, and mobile
- **No build step:** just HTML, CSS, and vanilla JavaScript

## Tech Stack

| Layer | Details |
| --- | --- |
| Markup | HTML5 |
| Styling | Tailwind CSS (CDN) plus custom CSS in `assets/css/styles.css` |
| Behavior | Vanilla JavaScript (ES6+) in `assets/js/script.js` |
| Fonts | Inter, Fira Code (Google Fonts) |
| Hosting | GitHub Pages |

## Project Structure

```
Portfolio/
├── index.html
├── assets/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   └── script.js
│   ├── images/
│   │   ├── Profile_Photo.png
│   │   └── about.png
│   └── docs/
│       └── Muhammad_Bilal_CV.pdf
├── LICENSE
└── README.md
```

## Getting Started

No installation or build tools are needed.

```bash
# Clone the repository
git clone https://github.com/codewithbilalshaheen-arc/Portfolio.git

# Move into the project folder
cd Portfolio

# Open index.html in your browser, or serve it locally:
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

The site is fully static and deployed with **GitHub Pages** from the `main` branch (root folder). Every push to `main` automatically updates the live site within a couple of minutes.

To deploy your own copy: go to *Settings → Pages*, choose the `main` branch and the `/ (root)` folder, then save.

It can also be hosted on Netlify, Cloudflare Pages, or Vercel with no build command.

## Customization

- **Content:** update the text and project entries directly in `index.html`.
- **Styles:** edit `assets/css/styles.css` or the Tailwind classes in `index.html`.
- **Photos:** replace the images in `assets/images/` and keep the same filenames (or update the `src`).
- **CV:** replace `assets/docs/Muhammad_Bilal_CV.pdf` with your latest version.
- **Contact email:** change the `CONTACT_EMAIL` constant in `assets/js/script.js`.

## Contact

- **Email:** [codewithbilalshaheen@gmail.com](mailto:codewithbilalshaheen@gmail.com)
- **LinkedIn:** [linkedin.com/in/muhammad-bilal-002618367](https://www.linkedin.com/in/muhammad-bilal-002618367)
- **GitHub:** [@codewithbilalshaheen-arc](https://github.com/codewithbilalshaheen-arc)
- **Freelance:** Upwork / Freelancer.com / PeoplePerHour (links in the portfolio)

## License

© 2026 Muhammad Bilal. All rights reserved.
Source is shared for viewing purposes; please do not copy the design or content without permission. See [LICENSE](LICENSE) for details.
