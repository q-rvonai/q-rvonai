# site-com-rvonai: Claude Notes

Public repo for rvonai.com: only the finished site (`index.html`, `essays/`, `assets/`, `feed.xml`, `sitemap.xml` once published), README.md and `CNAME`.

## Rules
- Never edit the site files here. Sources live privately in wip-research `drafts-rvonai/home/ai-progression/` (edit `source/`, build there).
- The site is a tree now: `index.html`, `essays/`, `assets/`, `feed.xml`, `sitemap.xml`. wip-research `./run.sh stage` builds it into `wip-research/build/rvonai/`; the user reviews it in q-web (http://q/rvonai).
- To publish after the user approves the staged tree: check and test in wip-research, commit and push there, copy the staged tree here (everything except `staging.json`; keep `CNAME`, `README.md`, `CLAUDE.md`, `.nojekyll`), commit, push, then confirm the live pages match.
- Never publish without the user's yes. Keep `CNAME` as is.

## Key Decisions
- 2026-12-27: Research essays will live in full at `rvonai.com/essays/<slug>/`; Substack gets only a quick note linking to each. Essays live in `wip-research/drafts-rvonai/essays/`; not on q-notes. Quick notes go on rvbit (2026-12-27). Staged locally since 2026-12-27, not published (todos `T191`, `T192`, `T183`).
