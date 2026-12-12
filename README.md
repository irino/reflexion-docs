# reflexion documentation

The user/operator documentation for **reflexion** (the Rust
reimplementation of the flexiWAN-compatible management and edge
stack), written in English and built with
[MkDocs](https://www.mkdocs.org/) + the
[Material](https://squidfunk.github.io/mkdocs-material/) theme.

The pages describe what reflexion actually implements. Where
the original flexiWAN documentation covers a feature reflexion
does not have yet, there is no aspirational page here — the gap
is recorded in `COVERAGE.md` (the page-by-page mapping against
the flexiWAN 6.5.1 documentation) and in the main project's
open-items register (`docs/open-items.md` in the reflexion
repository).

## Layout

- `docs/` — the Markdown sources (the site content), including
  `docs/assets/images/` demo-data screenshots reused from the
  main repository.
- `mkdocs.yml` — site configuration and navigation.
- `COVERAGE.md` — coverage table against the flexiWAN docs
  (not part of the published site).
- `.github/workflows/deploy.yml` — builds and publishes the
  site to GitHub Pages on every push to `main`.

## Build locally

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
mkdocs serve      # preview at http://127.0.0.1:8000
mkdocs build --strict  # static site into site/
```

## Publish on GitHub Pages (first time)

This repository is set up for the "GitHub Actions" Pages
source. If you have never used GitHub Pages:

1. **Create the repository on GitHub.** On github.com, choose
   *New repository*, name it (for example `reflexion-docs`),
   and create it empty (no README/.gitignore — this tree
   already has them). A dedicated docs repository keeps the
   site independent of the main `reflexion` code repository.
2. **Push this tree to it:**
   ```sh
   git remote add origin git@github.com:<your-account>/reflexion-docs.git
   git push -u origin main
   ```
   (Use the HTTPS remote URL instead if you do not use SSH
   keys.)
3. **Enable Pages with the Actions source.** In the new
   repository on github.com: *Settings → Pages → Build and
   deployment → Source:* select **GitHub Actions**. (Do *not*
   pick "Deploy from a branch" — the workflow in this repo
   publishes the built site itself.)
4. **Wait for the first run.** The push in step 2 already
   triggered the *Deploy documentation to GitHub Pages*
   workflow (*Actions* tab). When it is green, the site is
   live at:
   `https://<your-account>.github.io/reflexion-docs/`
   If you named the repository `<your-account>.github.io`
   instead, the URL is `https://<your-account>.github.io/`.
5. **Later changes** are just `git push`: the workflow rebuilds
   and redeploys automatically. To publish from a different
   branch, adjust `on.push.branches` in
   `.github/workflows/deploy.yml`.

Troubleshooting: if the workflow fails at the deploy step
with a Pages error, re-check step 3 (the source must be
GitHub Actions) and that the repository's *Settings → Actions
→ General → Workflow permissions* allow the default
`GITHUB_TOKEN` to write Pages (the workflow requests
`pages: write` itself; organisation-owned repositories may
need an admin to approve the first deployment in the
`github-pages` environment).
