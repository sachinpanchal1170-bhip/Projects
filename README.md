# Business Landing Page Templates

Two multi-section landing page templates for fictional digital-services companies, each a single self-contained HTML file with embedded CSS. They show layout, typography and responsive design for agency-style websites.

**Live demo:** [projects-hhxf.vercel.app](https://projects-hhxf.vercel.app/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

> **Note:** "Nova Networks" and "Evo Systems" are fictional brands. Their statistics, testimonials and client lists are placeholder content for the templates.

## The templates

### 1. Nova Networks — Digital agency
[Live](https://projects-hhxf.vercel.app/landingpage1.html) · [`landingpage1.html`](landingpage1.html)

![Nova Networks template](docs/nova-networks.png)

Sections: hero · about us · services (web design, development, branding, SEO, marketing), each with sub-service cards · portfolio · FAQs · testimonials · call to action · contact form · footer.

### 2. Evo Systems — Business solutions company
[Live](https://projects-hhxf.vercel.app/landingpage2.html) · [`landingpage2.html`](landingpage2.html)

![Evo Systems template](docs/evo-systems.png)

Sections: hero with headline stats · services · "How we work" process · features · industry solutions (finance, healthcare, e-commerce) · four-step company process · business features · team · stats counters · client logos · three-tier pricing · reviews · newsletter signup · contact form · footer.

## Implementation notes

- Pure HTML and CSS with no frameworks or JavaScript. Each page is one file.
- Responsive layouts with Flexbox and Grid (Nova Networks: breakpoints at 1150, 992 and 768 px; Evo Systems: 992 px).
- `index.html` is a small hub page linking to both templates.

## Run locally

```bash
git clone https://github.com/sachinpanchal1170-bhip/Projects.git
cd Projects
# open index.html in a browser
```

## Structure

```
Projects/
├── index.html          # hub page
├── landingpage1.html   # Nova Networks
├── landingpage2.html   # Evo Systems
└── img/                # shared images
```

## Possible improvements

- Compress images: `img/IMAGE 6.jpg` alone is about 13 MB and slows the first load. Exporting to WebP at 1600 px wide should bring it under 300 KB.
- Rename image files without spaces (for example `image-6.jpg`) for safer URLs.
- Connect the contact forms to a form service (Formspree / Web3Forms), or label them as demo-only. Right now they have no `action`.

## Author

**Sachin Panchal**, Frontend Developer · [GitHub](https://github.com/sachinpanchal1170-bhip) · [LinkedIn](https://www.linkedin.com/in/sachin-panchal-a371802a8/)
