# AGENTS.md

Portfolio site: Next.js 16 App Router, React 19, TypeScript 5, Tailwind CSS v4.

## Commands

- Dev: `npm run dev`
- Build: `npm run build`
- Start: `npm run start`
- Lint: `npm run lint`
- Typecheck: `npx tsc --noEmit`
- No test runner is configured.

## Structure

- `app/page.tsx` composes home sections from `components/*`.
- `app/certificates/page.tsx` renders the certificate gallery.
- `app/api/resume/route.ts` fetches the PDF from GitHub raw and caches it for 1 hour.
- Content/data lives in `data/*`; static assets in `public/*`.
- `@/*` maps to the repo root (`tsconfig.json`).

## Styling

- Tailwind CSS v4 configured in `app/globals.css`.
- Theme tokens, breakpoints (`xs`, `desk`), and font-size utilities are defined there.
- Fonts are imported through Fontsource in `app/layout.tsx`.

## Gotchas

- Resume sources differ: `components/About.tsx` links directly to `/resume/CV-Ahmad-Syukri-Gozali.pdf`, while `/api/resume` fetches from GitHub. Pick one source before changing resume handling.
- `components/Reveal.tsx` toggles visibility on every intersection; repeated scroll can cause flicker.
- `components/CertificateCard.tsx` renders an iframe PDF preview per card; keep `loading="lazy"`.
- `components/CustomCursor.tsx` only activates on `pointer: fine`.
- User-facing copy is Indonesian; preserve language and tone.
- Do not commit generated artifacts: `.next/`, `build/`, `build.log`, `*.tsbuildinfo`, `next-env.d.ts`.