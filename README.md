# Michael Nyawade - Portfolio

My personal portfolio site: projects, experience and ways to get in touch.

Live site: https://michael-nyawade.github.io

## Built with

- [Astro](https://astro.build) for the static site
- Plain CSS, with a light and dark theme toggle
- IBM Plex fonts through Fontsource, and brand icons from simple-icons
- GitHub Actions and GitHub Pages for deployment

## Run it locally

Requires Node 22.

```bash
npm install
npm run dev       # dev server at http://localhost:4321
npm run build     # production build in dist/
npm run preview   # preview the production build
```

## Where things live

- `src/data/site.js` - name, contact links, CV path and navigation
- `src/data/projects.js` - the project cards
- `src/data/experience.js` - experience, education, certifications and skills
- `src/pages/` - the Home, Projects, About and Contact pages
- `src/assets/` - project screenshots, portrait and skill icons
- `public/` - the CV PDF, favicons, `robots.txt` and `sitemap.xml`

## Deployment

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes `dist/` to GitHub Pages.

## Contact

- Email: mikeokello17@gmail.com
- LinkedIn: https://www.linkedin.com/in/michael-nyawade
- GitHub: https://github.com/Michael-Nyawade
