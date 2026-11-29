# Muhammedamin Gebi Sinkero — Portfolio

Personal portfolio website, live at **https://muhegebi.me**.

Built with **React 19**, **TypeScript**, **Vite** and **Tailwind CSS 4**. Shows skills, projects, experience and a contact form powered by Web3Forms. Hosted on GitHub Pages with a custom domain.

## Setup on a new machine

Requires Node.js 20.19+ (or 22.12+) and npm, as Vite 8 needs.

```bash
git clone https://github.com/muhegebi20/portfolio.git
cd portfolio
npm install
cp .env.example .env   # then paste your Web3Forms key into .env
npm run dev            # http://localhost:5173
```

`.env` is git-ignored, so the Web3Forms key never goes to GitHub. Without it the site still runs, but the contact form won't send messages.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |
| `npm run deploy` | Build and publish `dist/` to the `gh-pages` branch (goes live) |

## Deploying

```bash
npm run deploy
```

This builds the site and pushes `dist/` to the `gh-pages` branch, which GitHub Pages serves at muhegebi.me. The change appears within a minute or two. Pushing to `main` alone does **not** update the live site.

Two settings keep the custom domain working, so don't change them:

- `base: "/"` in `vite.config.ts`. The site is served from the domain root, not `/portfolio/`.
- `public/CNAME` contains `muhegebi.me`. Each deploy replaces the whole `gh-pages` branch, and this file keeps the custom domain from being removed.

## Editing content

All content lives in `src/data/portfolio.json`. Types for it are in `src/types/index.ts`.

### Adding a project

```json
{
  "name": "Project name",
  "description": "One or two short sentences shown on the card.",
  "details": ["Optional bullet shown under Read more...", "Another bullet"],
  "tech_stack": ["TypeScript", "ReactJs"],
  "image": "project-name.webp",
  "link": "https://example.com"
}
```

- `details` is optional. When present, the card shows a **Read more...** link that expands the bullets.
- `image` is a filename in `src/assets/projects/`. Leave it `""` to show a "No image" placeholder.
- Only `.webp` and `.svg` files in that folder are loaded. Convert screenshots to WebP (about 1600px wide, quality ~80) so the page stays fast.

### Resume

Host each resume PDF on Google Drive and paste the share links into `header.links.resume_en` and `header.links.resume_tr`. Set the Drive sharing to "Anyone with the link". A language only appears in the Resume menu if it has a link. In Drive, use *Manage versions → Upload new version* to replace a PDF and keep the same link.

### Social links

Edit `header.links` and `footer.socials` in `portfolio.json`.

## Project structure

```
public/
├── CNAME                   # Custom domain for GitHub Pages (muhegebi.me)
└── favicon.png
src/
├── assets/
│   ├── myphoto.webp        # Hero photo
│   └── projects/           # Project screenshots (.webp)
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx      # Sticky nav + mobile menu
│   │   └── Footer.tsx      # Footer with social icons
│   └── ui/
│       └── ResumeMenu.tsx  # Resume dropdown (English / Türkçe)
├── sections/
│   ├── home/Hero.tsx
│   ├── skills/Skills.tsx
│   ├── projects/Projects.tsx
│   ├── experience/Experience.tsx
│   └── contact/Contact.tsx # Web3Forms contact form
├── data/portfolio.json     # All site content
├── types/index.ts          # Types for portfolio.json
├── App.tsx                 # Assembles the sections
├── main.tsx                # Entry point
└── index.css               # Tailwind, @theme colors, shared classes
```

## Design

- Dark background (`#0a0a0a`) with a neon-lime accent (`#bfff00`), defined in `@theme` in `src/index.css`
- Mobile-first, with breakpoints at `md` (768px) and `lg` (1024px)
