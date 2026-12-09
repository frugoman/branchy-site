# Branchy site SEO

## Audit score (`seo-audit.mjs`)
- Baseline 2026-11-09 (live): **9/21**
- After (local server): **18/21**. Live after deploy 2026-11-09: **18/21**. Remaining fails are N/A for a macOS-only, English-only site: hreflang, apple-itunes-app, App Store link.

## Done
canonical, twitter:card, og:type/url, JSON-LD SoftwareApplication (macOS, free, DMG download), robots.txt + sitemap.xml, 404.html, `/guides/` with two guides (Article + FAQPage JSON-LD), Guides link in nav and footer.

## Keyword research (WebSearch 2026-11-09, no volume data; honest read)
Head terms ("best git GUI Mac", "git client mac") are dominated by Tower/Fork/GitKraken roundups and aren't winnable. Branchy's real edge is worktrees + PR inbox. Candidates, ranked:
1. **git worktree: work on multiple branches without stashing** — published (`/guides/git-worktree-multiple-branches/`). Steady how-to demand, competition is DataCamp/dev.to-level, a good guide can compete.
2. **git worktrees for parallel AI coding agents (Claude Code etc.)** — published (`/guides/git-worktree-ai-coding-agents/`). Hot, new, many shallow posts; gotchas angle is differentiated.
3. git worktree vs git clone vs git stash (comparison)
4. "fatal: is already used by worktree" fix (error-message query, great long-tail)
5. git worktree node_modules / .env / copy ignored files
6. How to review a pull request locally without losing your work
7. Resolve "this branch has conflicts" on a PR locally (links to Fix conflicts)
8. Stage individual lines/hunks (`git add -p` vs GUI)
9. Generate commit messages with AI (Ollama local option)
10. Git GUI for Mac with worktree support (comparison; needs fact-checking of rivals)
11. **How to remove a git worktree (remove vs prune, errors)** — published 2026-11-28 (`/guides/git-worktree-remove/`), weekly auto-guide. Source: keyword-ideas (seeds now in `seo-seeds.json`), the largest autocomplete cluster ("git worktree remove example", "how to delete a git worktree", "remove vs prune", "is not a working tree", "is a main working tree"). Every command and error message verified against git 2.54. Covers part of #4 ("already used by worktree" after deleting a folder); a dedicated guide for that error is still open.
12. **Fix "fatal: branch is already used by worktree"** — published 2026-12-10 (`/guides/branch-already-used-by-worktree/`), weekly auto-guide. Closes #4. Source: keyword-ideas, the "already used by worktree" cluster (e.g. "is already used by worktree at claude", "fatal main is already used by worktree at", "git checkout already used by worktree"). Every command and message verified against git 2.54 (rebase/bisect hold the branch, --ignore-other-worktrees, worktree add -f, fetch refusal, branch -D/-f errors, branch -m allowed, worktree repair).

Not verified: search volumes. Check Search Console after indexing and pick the next guide from `gsc-report.mjs opps`.

## Open items / to verify
- Guide claims about Claude Code storing worktrees in `.claude/worktrees/` come from direct observation; other agent-specific flags deliberately omitted.
- Guides have no app screenshots yet; add real Branchy worktree sidebar screenshot.
- og:image is the 512px icon; a 1200x630 social card would be better.
- "frugoman.github.io/branchy-site" in the app README is stale (site is branchy.frusoft.dev).

## Analytics
- GA4 `G-8YEB17G493`, `analytics.js` (unchanged copy of the playbook's `site-analytics.js`) included with `defer` on home, 404, guides index, both guides and `/privacy/`. Consent Mode v2 default denied, banner, DNT respected. No CSP on this site.
- Layer 1: no store link (Mac app, DMG + Homebrew), so no `pt/ct` tokens. DMG download buttons and guide CTAs carry `data-cta="download"`; JSON-LD `downloadUrl` left untagged.
- New `/privacy/` page (en) with the analytics paragraph; linked from home and guide footers; in sitemap.
- Read data: GA4 events `cta_click`, `guide_read`.

## llms.txt
`llms.txt` at the repo root is generated from sitemap.xml (served at /llms.txt). Regenerate after each new guide: `node ~/.claude/skills/frusoft-playbook/scripts/llms-txt.mjs --dir . --host branchy.frusoft.dev --name "Branchy" --summary "<1-2 sentences>" [--about "<paragraph>"]`, then commit it.
