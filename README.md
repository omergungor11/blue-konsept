# Azura Grid (concept)

Azura Grid is a fictional brand and a design and motion concept study: an immersive LED display and digital experience company, built as a Next.js site. The layout and motion were inspired by studying a public website. All names, projects, clients, quotes and figures here are invented, and all imagery is generated procedurally.

No data is collected: forms are demonstrations only, and the site embeds no analytics or third-party trackers.

## Run

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run typecheck
```

## Structure

- `src/reference/*.html` page markup, one file per route
- `src/lib/routes.json` route table (title, description, per-page scripts)
- `src/app/[[...slug]]/page.tsx` renders a page from the route table
- `public/media/` generated abstract images, loops, logos and scrub frames
- `public/vendor/` Webflow-style runtime and per-page interaction scripts
- `public/concept-*.js`, `public/concept.css` concept runtime (forms, tabs, sections)

## Notes

- The body font (Beausite Classic) comes from the original build and is a commercial typeface; replace it before any real use.
- Contact details use the reserved `.example` domain and a fictional phone number.
