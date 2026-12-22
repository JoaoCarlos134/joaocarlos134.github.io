# joaocarlos134.github.io — Roadmap

The board is the only list of what is open. It also covers the GitHub profile README (repository `JoaoCarlos134`).

## Board

Updated 2026-12-21. `[ ]` open · `[~]` in progress · `[x]` done (with the date) · `[-]` dropped (with the reason).
P1 = wrong results, lost data, or it blocks the next release · P2 = do next · P3 = nice to have.
An ID never changes and is never reused; use it in commit messages.

### Now (in progress or first in line, at most 3)

- [ ] **SITE-01** · P2 · **Correct News Radio's technology list** (`src/lib/projects.ts:28`): `asyncio` out, `feedparser` in.
  Checked 2026-12-21: the project does not use the first.
- [ ] **SITE-02** · P2 · Decide whether finance_tracker and claude-kit get a card. Both are public and on the profile README,
  but not here.

### Next

- [ ] **SITE-03** · P2 · No preview when the link is shared: `index.html` has no `og:title`, `og:description` or `og:image`.
  Worth doing before sharing the link more widely.
- [ ] **SITE-04** · P3 · Build on a supported Node: `deploy.yml` uses Node 20, whose support ended in April 2026.
- [ ] **SITE-05** · P3 · `contact.linkedin` is still `TODO` in both locale files.

### Waiting

- [ ] **SITE-06** · P2 · Add SciKeywordMap with a live link. Waits on its public beta (KM-11).

### Done since the board started

- [x] 2026-12-21 — Review: type check and build clean, lint with 3 warnings, all in vendored code. The profile README now
  says the same as the site about Lactec and the 2027 internship.
