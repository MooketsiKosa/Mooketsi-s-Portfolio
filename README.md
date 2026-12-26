<h1 align="center">Mooketsi Kosa: Portfolio</h1>

<p align="center">
The source for my personal portfolio site. A fast, accessible, no-build static site that shows my software and AI projects with the problem, what I built and a measured result for each.
</p>

<p align="center">
  <a href="https://mooketsikosa.netlify.app"><b>View the live site</b></a>
</p>

## What's on the site

- **Hero** with a results panel that prints my project numbers like a test run (103 tests passed, 47/53 questions correct, 30% lower forecast error)
- **Project case studies** for Ubuntu AI, ClinicFlow AI and Job Radar, then FarmForward, Eco-Hub, SentinelPath SA and more
- **Experience and education** timeline
- **Skills** grouped by area, with no meaningless percentage bars
- **Downloadable CVs** for software and AI roles
- **Contact form** handled by Netlify Forms, with a honeypot field against spam

## Design decisions

- **No framework and no build step.** It's plain HTML, CSS and one small JavaScript file, so it loads quickly and nothing can break at build time.
- **Readable without JavaScript.** Content is visible if the script fails, and JavaScript only adds motion.
- **Purposeful animation.** Short entrance effects, a scroll progress line, a route that draws itself in the SentinelPath card, and hover details. All of it switches off for visitors who have "reduce motion" turned on.
- **Light and dark themes** that follow the visitor's system setting.
- **Mobile first.** No hover-only content, and the layout works down to small phones.
- **Accessible by default.** Semantic landmarks, a skip link, visible focus styles and descriptive alt text.
- **Search and sharing basics.** Page title and description, Open Graph tags, JSON-LD for a Person, `robots.txt` and `sitemap.xml`.

## Tech

HTML5, CSS3 (custom properties, grid, `prefers-color-scheme`, `prefers-reduced-motion`), vanilla JavaScript (IntersectionObserver), Netlify for hosting and forms. Fonts: Newsreader and IBM Plex Mono.

## Project structure

```
.
├── index.html
├── robots.txt
├── sitemap.xml
└── assets
    ├── css/style.css
    ├── js/main.js
    ├── img/profile-img.jpg
    └── cv/            # software and AI CVs (PDF)
```

## Run it locally

No install needed. Serve the folder with any static server:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

The contact form only works once it's deployed on Netlify.


## License

The code is available under the MIT License, so you may reuse the structure. The text, project descriptions, CVs and photo are mine, so please don't copy them.

## Contact

Mooketsi Kosa | [LinkedIn](https://www.linkedin.com/in/mooketsikosa/) | [GitHub](https://github.com/MooketsiKosa) | Kosamooketsi@gmail.com
