# jellypass-site

The public website for JellyPass at [jellypass.app](https://jellypass.app/): the pages the app links to, and the pages
its App Store and Google Play listings can link to once those are public.

| Page | URL |
| --- | --- |
| Home | https://jellypass.app/ |
| Documentation | https://jellypass.app/docs/ (introduction, prerequisites, installation, reverse proxy, settings, Seerr webhook, households, apps, upgrading, troubleshooting, security) |
| Privacy policy | https://jellypass.app/privacy/ |
| Support | https://jellypass.app/support/ |

The app links to `/`, `/privacy/` and `/support/`: never move them.

The app itself is in [nicklongmore86/jellypass](https://github.com/nicklongmore86/jellypass) (`mobile/`).

## What is here

Plain static files, served as they are:

- `index.html`, `docs/**/index.html`, `privacy/index.html`, `support/index.html` and `404.html`, sharing one `style.css`;
- `favicon.png`, the app's icon, and `img/`, the screenshots the pages show;
- `_headers`, the security headers Cloudflare Pages sends with every response.

No build step, no JavaScript, no analytics, no cookies, and nothing loaded from another host. The site collects
nothing.

Every page is hand-written HTML. The header, footer and docs sidebar are repeated in each page, so a change to them
is made in every file; `scripts/check-site.mjs` (Node 18+, no dependencies; it is never run by Cloudflare) fails if
they differ, if a page loads anything from another host or has a script, if the TMDB notice or JustWatch credit is
missing, if a docs page lacks its "Edit this page on GitHub" link, or if an internal link or anchor is broken. With a
private deny-list (one case-insensitive regular expression per line, kept outside the repository and named by
`JELLYPASS_PRIVATE_DENYLIST`, or an untracked `.private-denylist` at the root, which `.gitignore` excludes), it also
fails if a page matches any entry; without one it skips that check and says so. Before a pull request:

```sh
JELLYPASS_PRIVATE_DENYLIST=/path/to/private-denylist.txt node scripts/check-site.mjs
npm exec --yes --package=html-validate@11.29.0 -- html-validate "**/*.html"
```

The docs describe JellyPass server 4.x; facts in them are checked against the server's code, not its older docs.

## Local CI

Run from the repository root on Linux with Node 24.8+ (or Node 22.22+ on the 22.x line), npm, Git, and at least 5 GiB free on the filesystems used by the runner. Install and authenticate GitHub CLI (`gh`) for PR numbers or optional `--post` status updates.

```sh
node scripts/local-ci.mjs <PR-number-or-full-commit-SHA> [--post]
```

A SHA must already be available locally. PR runs use the PR head commit rather than the merge result, and fork PRs are refused. Jobs run with your privileges in a detached worktree with a fresh home directory. Run only trusted commits. Logs go in `.local-ci/`. The `--post` option publishes `local/<job>` statuses to the selected SHA.

Jobs run the runner tests, `node scripts/check-site.mjs`, and `html-validate@11.29.0` on all HTML files. The documented private deny-list check runs separately with a maintainer-supplied list. Deployment and publishing are outside local CI. Cloudflare Pages publishes from the repository root, so the tracked runner and test scripts may be publicly downloadable. Cloudflare builds from Git, so local logs and the private deny-list stay out of those deployments.

If a run leaves a lock, read `local-ci.lock/owner.json` under the directory printed by `git rev-parse --path-format=absolute --git-common-dir`. Confirm the recorded owner is dead by checking its PID, process start time and boot ID. If a recorded job group survives, verify its identity using the same boot ID and recorded group-leader start time before terminating it. Delete only the recorded temporary checkout's files, then run `git worktree remove <checkout>` if it is still registered. Remove the recorded temporary directory and lock, then rerun the recorded SHA with `--post` if the abandoned run used it.

## Deployment

Cloudflare Pages, connected to this repository:

- framework preset: none;
- build command: empty;
- build output directory: `/` (the repository root);
- production branch: `main`;
- custom domain: `jellypass.app`.

Every push to `main` publishes the site; pull requests get a preview deployment.

To preview locally: `python3 -m http.server 8000` in the repository root, then open http://localhost:8000/. (The
`_headers` file only takes effect on Cloudflare Pages.)

## Contact

[support@jellypass.app](mailto:support@jellypass.app)

## Licence

The site's text is licensed under [CC BY 4.0](LICENSE). The JellyPass app and its icon are MIT-licensed in the
[app repository](https://github.com/nicklongmore86/jellypass).
