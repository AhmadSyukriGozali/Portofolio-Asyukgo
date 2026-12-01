# Architecture

Personal portfolio site for Ahmad Syukri Gozali, built with Next.js 16 App Router and TypeScript. Content is static and code-driven; there is no database in this repository.

## Stack

- Next.js 16.3, React 19, TypeScript 5
- Tailwind CSS v4 via PostCSS
- Swiper for carousels
- Fontsource variable fonts: Montserrat and Unbounded
- Deployed as a standard Next.js app (Vercel-friendly)

## Runtime and rendering

- App Router (`app/`) with Server Components by default.
- Client components are used only where browser interactivity is needed (for example `CustomCursor`, `Reveal`, certificate gallery interactions).
- No API data fetching for page content; section data comes from `data/*`.
- One Route Handler, `app/api/resume/route.ts`, proxies a PDF from GitHub raw with a one-hour revalidation/cache policy.

## Directory layout

```text
app/
  page.tsx                 Home composition
  layout.tsx               Root layout, metadata, fonts, CustomCursor
  globals.css              Tailwind v4 theme and custom utilities
  certificates/page.tsx    Certificate gallery route
  api/resume/route.ts      Resume PDF download
  robots.ts                robots.txt
  sitemap.ts               sitemap.xml
  opengraph-image.tsx      OG image generation
components/                Section and UI components
data/                      Typed static content
public/                    Images, certificates, resume, icons
```

## Routing

- `/` renders `Header`, `Hero`, `About`, `Projects`, `Work`, `Services`, `Testimonials`, `Contact`, `Footer`.
- `/certificates` renders the full certificate gallery.
- `/api/resume` returns `CV-Ahmad-Syukri-Gozali.pdf`.

## Content and data model

- `data/projects.ts`: `Project[]`
- `data/skills.ts`: `SkillGroup[]`
- `data/certificates.ts`: `Certificate[]`
- `data/testimonials.ts`, `data/contact.ts`: section content

Adding entries to these arrays is the normal way to update portfolio content. Component lists follow the data arrays.

## Styling

- Tailwind CSS v4 with `@theme` tokens in `app/globals.css`.
- Custom color tokens: `bg`, `card`, `title`, `copy`, `muted`, `first`, and variants.
- Custom breakpoints: `xs` (`33.75rem`) and `desk` (`71.875rem`).
- Custom font-size utilities: `fs-biggest`, `fs-bigger`, `fs-h1`, etc.
- Fonts are loaded through Fontsource imports in `app/layout.tsx`.

## SEO

- `metadata` and `viewport` are defined in `app/layout.tsx`.
- `app/robots.ts`, `app/sitemap.ts`, and `app/opengraph-image.tsx` provide crawler assets.
- Site URL is currently `https://portofolio-asyukgo.vercel.app`.

## Known constraints and gotchas

- Resume source is inconsistent: `components/About.tsx` links directly to `/resume/CV-Ahmad-Syukri-Gozali.pdf`, while `/api/resume` fetches from GitHub raw. Choose one source before changing resume handling.
- `Reveal.tsx` toggles visibility on every intersection; repeated scroll can cause animation/content flicker.
- `CertificateCard.tsx` renders an iframe PDF preview per card; keep `loading="lazy"` when adding cards.
- `CustomCursor.tsx` only activates on `pointer: fine`.
- User-facing copy is Indonesian and should preserve tone.
- Do not commit generated artifacts (`.next/`, `build.log`, `tsconfig.tsbuildinfo` is generated but currently tracked).

## Commands

- Dev: `npm run dev`
- Build: `npm run build`
- Start: `npm run start`
- Lint: `npm run lint`
- Typecheck: `npx tsc --noEmit`

## Extension points

- New portfolio sections: add component, import in `app/page.tsx`.
- New certificate route variants: extend `app/certificates/page.tsx` and `CertificatesGallery`.
- New static assets: place under `public/` and reference with root-relative paths.
- New API routes: add under `app/api/`.