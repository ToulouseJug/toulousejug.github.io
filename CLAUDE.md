# Toulouse JUG website

Hugo static site for https://www.toulousejug.org/ (Java User Group Toulousain), hosted on GitHub Pages. Content is in French.

## Two repos, one remote

Both point at `git@github.com:ToulouseJug/toulousejug.github.io.git`:

| Directory | Branch | Contains |
|-----------|--------|----------|
| `/` (repo root) | `source` | Hugo sources: `content/`, `data/`, `static/`, `themes/`, `config.toml` |
| `public/` | `master` | Generated site. Separate nested `.git`, ignored by the root repo. GitHub Pages serves this branch. |

Never edit files in `public/` by hand: they are overwritten by the build.

## Commands

Hugo is **not** installed locally. Use the pinned Docker image (it is an old Hugo; don't swap it for a newer one):

```sh
HUGO=registry.gitlab.com/pages/hugo@sha256:017b3e0d3620cf4a7d782656237b7aa8793909339d927c15dcd5bdd26180a849

# preview at http://localhost:1313
docker run -it --rm --volume=$(pwd):/src -p 1313:1313 $HUGO hugo serve --bind 0.0.0.0

# build into public/ (drop -it when there is no TTY, e.g. when run by Claude)
docker run --rm --volume=$(pwd):/src $HUGO hugo -d public/
```

The build prints a few `WARN` lines (deprecated `Page.Dir`, missing section/taxonomy layouts). They are known and harmless. Only `ERROR` matters.

## Layout

- `content/post/YYYY-MM-DD-slug.md`: one file per event. Front matter: `title`, `date`, `host`, `draft`, `sponsors`, `partners`, `authors`, `flyer`, `event` (Meetup URL). A post **without `event`** is an article, not an event: the home page's "Dernier événement" ignores it (it only considers posts that have `event`), so an article needs no `flyer`.
- `content/page/`, `content/team/`: static pages.
- `data/*.toml`: hosts, sponsors, partners, authors, members, menus, promotions.
- `static/images/`: copied as-is to the site. Event flyers live in `static/images/<date>-<slug>/`.
- `themes/LessOrMore/`: the theme, edited in place (it's committed in this repo, not a submodule). The home page is `themes/LessOrMore/layouts/_default/index.html`, the `<head>` / SEO meta tags are in `layouts/partials/head.html`.
- `config.toml` `[Params]`: site tagline, SEO `tags`, and the upcoming event shown on the home page (`next`, `nextDate`, `nextFlyer`, `nextEvent`). Update these when announcing a new event. Once an event is past, remove them: it becomes the "last event" (newest post) and the next one is TBD ("en cours de préparation") until a new event is announced. Never leave a past date in `nextDate`. As a safety net the home template ignores a `nextDate` that is not in the future (compared at build time), so a forgotten entry shows TBD instead of a past event, but only once the site is rebuilt.

## Workflow words

When the user says:

- **"commit"**: commit and push the `source` branch.
- **"deploy"**: commit and push `source`, build `public/`, then commit and push `public` (`master`).
- **"update next event"** (or similar: "update events", "new event", "sync meetup"): sync the site with the Meetup group. Creates a post and image dir for every Meetup event without a post, fixes stale drafts and the `next*` params in `config.toml`. It never commits; follow it with "commit" or "deploy".

Follow the `commit-deploy` skill (`.claude/skills/commit-deploy/SKILL.md`) for the first two, and the `update-next-event` skill (`.claude/skills/update-next-event/SKILL.md`) for the third.

## Rules

- **Ask before doing anything irreversible or surprising.** Pushes are shared state, and the `master` push goes live on the public site. If something unexpected shows up (untracked files, unrelated modifications, build errors, a diverged remote), stop and ask.
- Never force-push either repo. Never rewrite published history.
- Stage files by name on `source`; don't `git add -A` there. Tools drop stray files in the repo root (`.orca/`, `.nod/`, edits to `.gitignore`) that are not part of the site.
- Never commit `.DS_Store`, `.idea/`, or secrets.
- Commit messages: short, imperative, descriptive of the change (older history just says "update", don't copy that).
