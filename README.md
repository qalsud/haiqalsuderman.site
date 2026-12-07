# haiqalsuderman.site

Personal portfolio for **Haiqal Suderman** — software developer and data analyst.

Built with [Astro](https://astro.build), Tailwind CSS, and a small amount of vanilla JavaScript. Deployed to GitHub Pages.

## Local development

```bash
npm install
npm run dev
```

The site runs at `http://localhost:4321`.

## Build

```bash
npm run build
npm run preview
```

Static output goes to `dist/`.

## Content

- `src/pages/index.astro` — homepage
- `src/pages/work/` — work index and six case studies
- `src/pages/for-business.astro` — productized services for businesses
- `src/pages/for-employers.astro` — data/ML-first profile for employers
- `src/pages/about.astro` — background
- `src/pages/contact.astro` — contact
- `src/pages/resume.astro` — web CV (print styles generate the PDF)
- `src/components/` — header, footer, cards, and custom data visuals
- `src/data/` — real model outputs used by the district profiler and reconciliation visuals

## Data visuals

The district profiler visual is built from a real run on OpenDOSM 2024 data (162 districts, K-Means k=3, PCA, Random Forest). The reconciliation visual is built from a real run on the repository's realistic sample fixture (60 GL rows × 53 e-invoices).

## Deployment

Pushes to `main` deploy through `.github/workflows/deploy.yml`. The custom domain is declared in `public/CNAME`.

DNS for `haiqalsuderman.site` should point at GitHub Pages:

```
A     @     185.199.108.153
A     @     185.199.109.153
A     @     185.199.110.153
A     @     185.199.111.153
CNAME www   qalsud.github.io
```

## Notes

The USM research platform case study is intentionally anonymised and contains no client screens, data, or project name. Details are available on request.
