# CLAUDE.md — joaocarlos134.github.io

My bilingual (PT/EN) résumé site: React, Vite, TypeScript, Tailwind v4, on GitHub Pages.

**Status (2026-12-21): active.** **Tracker:** `ROADMAP.md`.

## Commands

```bash
npm install
npm run dev       # http://localhost:5173
npm run lint      # oxlint; the 3 warnings are in vendored components
npm run build     # type check and production build
```

## Rules

- **Pushing to `main` publishes the site.** Show the change first.
- All copy lives in `src/locales/en.json` and `src/locales/pt.json`, key for key. Edit both.
- Every claim has to match the project it describes (technologies, test counts, costs). Check the repository first.
- Public CV only: no phone number, no private address.
- `src/components/originkit/` is vendored; do not restyle or lint-fix it.
- A placeholder stays hidden until it is real (LinkedIn, CV button). Never ship a guessed link.

## Where the content comes from

`README.md` "Where the content lives" maps the sections. Projects: `src/lib/projects.ts` plus `projects.items.<id>` in both
locale files.
