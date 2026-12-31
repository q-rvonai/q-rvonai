# site-com-rvonai: Claude Notes

Public repo for rvonai.com: only the finished site (`index.html`, `essays/`, `fun/`, `assets/`, `feed.xml`, `sitemap.xml`), README.md and `CNAME`.

## Rules
- Never edit the site files here. Sources live privately in wip-research `wip-rvonai/home/ai-odyssey/` (edit `source/`, build there).
- The site is a tree: `index.html`, `essays/`, `fun/`, `assets/`, `feed.xml`, `sitemap.xml`. wip-research `./run.sh stage` builds it into `build/rvonai/` for review in q-web (http://q/rvonai) from the essay versions RV approved (`<slug>-essay-<date>.html`): the newest at `essays/<slug>/`, older ones at `essays/<slug>/<date>/`.
- To publish after the user approves the staged tree: check and test in wip-research, commit and push there, run `./run.sh publish-site` there (dry run), then `./run.sh publish-site --yes`, which copies the stage here (keeping `CNAME`, `README.md`, `CLAUDE.md`, `.nojekyll`), commits and pushes; then confirm the live pages match.
- Never publish without the user's yes. Keep `CNAME` as is.

## Key Decisions
- 2026-12-27: Research essays will live in full at `rvonai.com/essays/<slug>/`; Substack gets only a quick note linking to each. Essays live in `wip-research/wip-rvonai/essays/`; not on q-notes. Quick notes go on rvbit (2026-12-27). Staged locally since 2026-12-27, not published (todos `T191`, `T192`, `T183`).
- 2026-12-31: Home, Fun and an essays "Coming soon" page published; essays go live one by one after RV reviews each (user).
