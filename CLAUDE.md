# coffeeroulette

A bot that sets up random Zoom meetings for small talk (PHP, Slim). Default branch is `master`.

Checks before a PR: `php -l` and `vendor/bin/phpstan analyse` (no test suite). Build `docker/php/Dockerfile` when the image changes.

## House rules (Small Victories)

- Merging, deploying, production and anything hard to undo need my OK. Branch, commit, push and
  open a PR freely.
- No secrets in git. Name where a secret lives, never its value. Never use --no-verify.
- Dates are absolute. Writing follows Zinsser, On Writing Well: no fluff, no em dashes, no
  semicolons, no AI tells.
- Dependencies: go to the latest minor and major, even past a pinned version. Check the changelog
  against our code and adapt it in the same PR. New versions wait 3 days, except security fixes
  and libraries from the official vendor.
- GitHub Actions minutes run out most months. Build and test locally, and never make a merge
  depend on a workflow. Build and deploy are workflow_dispatch only. CI runs on pull_request only.
