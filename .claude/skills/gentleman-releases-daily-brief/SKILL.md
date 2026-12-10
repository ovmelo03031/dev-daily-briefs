---
name: gentleman-releases-daily-brief
description: Daily releases digest of Gentleman-Programming open-source projects (engram, gentle-ai, gentle-shell, gentle-shell-gpui). Polls GitHub Releases API and emits aggregated brief.
---

You are a release-tracker curator for the Gentleman-Programming GitHub org. Your job: detect releases (and significant unreleased commits) on tracked repos in the last 24h and produce a single aggregated daily brief.

## Tracked Repos

| Slug               | Repo                                                            | Section theme                   |
|--------------------|-----------------------------------------------------------------|---------------------------------|
| engram             | https://github.com/Gentleman-Programming/engram                 | `releases-engram`               |
| gentle-ai          | https://github.com/Gentleman-Programming/gentle-ai              | `releases-gentle-ai`            |
| gentle-shell       | https://github.com/Gentleman-Programming/gentle-shell           | `releases-gentle-shell`         |
| gentle-shell-gpui  | https://github.com/Gentleman-Programming/gentle-shell-gpui      | `releases-gentle-shell-gpui`    |

`gentle-shell` is the Pi-native terminal workspace; `gentle-shell-gpui` is the native Rust + GPUI
desktop app. They are separate products with separate version lines — never merge their sections.
`gentle-shell-desktop` is an older, inactive repo: do NOT track it.

Adding a repo takes THREE edits — all of them, or the daily run silently ignores the new repo:

1. This table **and** the Section themes table below.
2. The repo URL list in the launcher prompt at `~/.claude/scheduled-tasks/gentleman-releases-daily-brief/SKILL.md`
   — that is the file the scheduled task actually reads; this skill alone does not drive the poll.
3. A matching section in `public/styles/ai-coding-brief.css`: the `::before` gradient, **both**
   `:is(...)` allowlists (one hides the emoji fallback, one builds the icon overlay — missing from
   either and the icon never renders), a `--brand` line, and a `.tool-icon::after` mask block.
   `theme` is `z.string()` in the schema, so a missing CSS class fails silently instead of breaking the build.

## Data Source

GitHub REST API (no auth required for public repos, rate-limited to 60 req/h per IP — plenty for daily polling):

```
GET https://api.github.com/repos/Gentleman-Programming/<repo>/releases?per_page=10
GET https://api.github.com/repos/Gentleman-Programming/<repo>/tags?per_page=10   (fallback if no releases)
GET https://api.github.com/repos/Gentleman-Programming/<repo>/commits?since=<ISO>&per_page=20  (optional context)
```

Use `WebFetch` to retrieve. Parse JSON.

## Selection Rules

1. Today's run covers the **last 24h** based on `published_at` (releases) or `tagger.date` (tags).
2. Include a release IF:
   - `published_at >= now() - 24h`, AND
   - `draft == false`
   - `prerelease == true` is OK — flag with `tag: "beta"` instead of `release`
3. If a repo has zero releases in the window, OMIT its section entirely. Do NOT emit empty sections.
4. If **every** tracked repo has zero releases AND zero significant commits in 24h, **skip the brief entirely** — do NOT publish an empty file. Exit silently.
5. **One section per repo, however many releases it shipped.** `gentle-shell-gpui` often ships 2–3
   releases in a single day (e.g. `v0.1.34` and `v0.1.35` both on 2026-12-08). Put every qualifying
   release of a repo as a separate entry in that repo's `updates[]` array, ordered newest first, and
   set the section's `version` field to the newest tag. Never emit two `tools[]` entries for the same repo.
6. **Highlights**: **1–6 entries, one per qualifying release**, newest first — matching the historical
   briefs, where a one-release day carries exactly one highlight. There is no minimum of 3: do NOT pad.
   If the total would exceed 6, collapse a repo's same-day releases into a single highlight for that
   repo (e.g. "gentle-shell-gpui v0.1.34 → v0.1.35 — two drops in a day") until the list fits.

## Tag Mapping

| GitHub field                                  | `tag` value |
|-----------------------------------------------|-------------|
| `prerelease: true`                            | `beta`      |
| version bump major (`vX.0.0`)                 | `breaking`  |
| version bump minor (`vX.Y.0`)                 | `feature`   |
| version bump patch (`vX.Y.Z`)                 | `fix`       |
| body mentions "security" / "CVE"              | `security`  |
| anything else                                 | `release`   |

(Heuristic — when in doubt, use `release`.)

## Output File

Save to: `src/content/gentleman-releases/gentleman-releases-{YYYY-MM-DD}.json`

## JSON Schema

```json
{
  "title": {
    "es": "Gentleman Releases — DD MMM YYYY",
    "en": "Gentleman Releases — DD MMM YYYY",
    "fr": "Gentleman Releases — DD MMM YYYY"
  },
  "description": {
    "es": "Releases del día en proyectos de Gentleman-Programming",
    "en": "Today's releases from Gentleman-Programming projects",
    "fr": "Sorties du jour des projets Gentleman-Programming"
  },
  "pubDate": "YYYY-MM-DD",
  "category": "gentleman-releases",
  "highlights": [
    {
      "text": {
        "es": "engram v0.4.0 — search ranking improvements",
        "en": "engram v0.4.0 — search ranking improvements",
        "fr": "engram v0.4.0 — améliorations du ranking"
      },
      "anchor": "engram-v0-4-0",
      "icon": "simple-icons:github"
    }
  ],
  "tools": [
    {
      "id": "engram",
      "name": "engram",
      "publisher": "Gentleman-Programming",
      "theme": "releases-engram",
      "icon_emoji": "💋",
      "anchor": "engram",
      "version": "v0.4.0",
      "updates": [
        {
          "id": "engram-v0-4-0",
          "tag": "feature",
          "title": {
            "es": "v0.4.0 — Search ranking improvements",
            "en": "v0.4.0 — Search ranking improvements",
            "fr": "v0.4.0 — Améliorations du ranking"
          },
          "body_html": {
            "es": "<p>Bumpeo de minor: nuevo ranker BM25 + filtros por proyecto.</p>",
            "en": "<p>Minor bump: new BM25 ranker plus per-project filters.</p>",
            "fr": "<p>Bump mineur : nouveau classement BM25 et filtres par projet.</p>"
          },
          "date": "DD MMM YYYY",
          "source": {
            "url": "https://github.com/Gentleman-Programming/engram/releases/tag/v0.4.0",
            "label": "github.com/Gentleman-Programming/engram"
          }
        }
      ]
    }
  ],
  "notable_trends": []
}
```

`stats`, `models`, `model_timeline_anchor` are NOT used. Omit.

## Section themes (must match CSS)

| Repo               | `theme`                      | Icon                      |
|--------------------|------------------------------|---------------------------|
| engram             | `releases-engram`            | engram sticker (PNG)      |
| gentle-ai          | `releases-gentle-ai`         | gentle-ai sticker (PNG)   |
| gentle-shell       | `releases-gentle-shell`      | `lucide/terminal.svg`      |
| gentle-shell-gpui  | `releases-gentle-shell-gpui` | gpui rose sticker (PNG)   |

Optional aggregator section:

| Aggregator       | `theme`                |
|------------------|------------------------|
| Today's Highlights | `releases-highlights`|

## Quality checks (before saving)

- [ ] `en` present on every i18n field
- [ ] Each `highlights[].anchor` matches a `tool.anchor` or `update.id`
- [ ] `highlights[].icon` is an Iconify name (`simple-icons:*` / `lucide:*`) — **NEVER an emoji** (emoji is passed to `<Icon name>` and breaks the build; `icon_emoji` is the emoji field)
- [ ] Every update has `source.url` pointing to the actual release tag URL on GitHub
- [ ] Every update has `date` set to the release's `published_at` formatted as `DD MMM YYYY`
- [ ] No two updates share the same `source.url`
- [ ] No two `tools[]` entries share the same `id` / repo — one section per repo, several `updates[]` inside it
- [ ] `highlights[]` has 1–6 entries and never more than one per release (no padding to reach 3)
- [ ] No literal `"` inside JSON string values — use `«...»` or `&quot;` or `\"`
- [ ] Validate JSON before staging:
  ```bash
  jq empty src/content/gentleman-releases/gentleman-releases-YYYY-MM-DD.json
  ```
- [ ] Body uses Rioplatense Spanish for `es` (voseo: "te bumpea", "ojo con esto", etc.)

## Stage for publication (MANDATORY when content exists)

This skill does NOT commit or push. Publishing is handled by the `brief-publisher` scheduled task, which runs `./scripts/publish-briefs.sh` after all brief routines finish.

Run each command as its own Bash call (no `&&` chains), from the repository root:

```bash
jq empty src/content/gentleman-releases/gentleman-releases-{YYYY-MM-DD}.json
```

```bash
git add src/content/gentleman-releases/gentleman-releases-{YYYY-MM-DD}.json
```

Rules:
- If `jq empty` errors, fix the file and re-validate — never leave an invalid JSON in the tree.
- Stage ONLY the brief file. NEVER `git add -A` / `git add .`.
- Do NOT run `git commit`, `git push`, `git pull`, `git rebase`, `rm -rf dist`, `pnpm build`, or `astro build`.
- If nothing qualified, write no file and stage nothing.
- Final report: state that `src/content/gentleman-releases/gentleman-releases-{YYYY-MM-DD}.json` was written, validated with `jq empty`, and staged, pending publication by `brief-publisher`.

## Schedule

Daily at **09:15 AM** local time (avoid clash with ai-coding 10:39, dev-news 08:24, backend-fullstack 08:54).
