# ContextHop — SEO + GEO + AEO + SXO pack (v2)

This zip contains the first landing page for ContextHop, with the full
SEO + GEO + AEO + SXO layers, in the same pattern as Aryan's other 22 sites.

## Files
- index.html — landing page (hero, problem, two ways to use it, comparison table, roadmap)
- style.css — small self-contained stylesheet
- robots.txt — allows Googlebot, Google-Extended, GPTBot, ClaudeBot, Claude-SearchBot, OAI-SearchBot, PerplexityBot, CCBot, Bingbot
- sitemap.xml — the one page
- llms.txt — plain-text summary of the site for AI assistants

## How to publish (GitHub Pages)
1. Upload ALL files in this zip to the ROOT of the contexthop repo
   (github.com/aryancodes-dev/contexthop), main branch.
2. Repo Settings → Pages → Source: Deploy from a branch → Branch: main, folder: / (root) → Save.
3. Wait a few minutes. The site is live at https://aryancodes-dev.github.io/contexthop/
4. Submit https://aryancodes-dev.github.io/contexthop/sitemap.xml in Google Search Console
   (and Bing Webmaster Tools). Ranking takes days to weeks — no file guarantees #1.

## Notes
- The PyPI page (https://pypi.org/project/contexthop/) text can only change with a new
  release (v0.1.1). This pack does NOT change PyPI.
- No analytics added — only a TODO comment for Google Analytics 4 in index.html.
- Repo description + topic tags to set on GitHub are in contexthop-repo-description.txt
  (in ~/workspace/your_files/, NOT in this zip).
- Last Updated: 29 Nov 2026. Checked: HTML parses, 1 H1, all JSON-LD valid,
  title/description/canonical/robots/sitemap verified.
