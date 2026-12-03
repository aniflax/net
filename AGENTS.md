# AGENTS.md

Instructions for any AI agent working in this repository.

## Project

A single-file static portfolio site (`index.html`) with a `seva/` form page and `images/` assets. No build step, no package manager — edit the HTML/CSS/JS directly and open it in a browser.

## Git rules (mandatory)

- **Every change must be committed and pushed.** Do not leave work uncommitted at the end of a task.
- **Author and committer must be** `aniflax <aniflax@aol.com>`.
- **No co-author trailers.** Never append `Co-authored-by:` (or any other attribution trailer) to commit messages. The commit message must be the message only.
- Push to `main` on `origin` (`git@github.com:aniflax/net.git`).

Commit flow:

```sh
git config user.name "aniflax"
git config user.email "aniflax@aol.com"
git add -A
git commit -m "<concise description of the change>"
git push origin main
```

Use `git commit -m "..."` (or `-F` with a message-only body). Do not use the default Command Code heredoc that adds a `Co-authored-by` trailer.
