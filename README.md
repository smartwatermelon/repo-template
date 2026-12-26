# repo-template

Template repository for new `smartwatermelon` and `nightowlstudiollc` repos.

## How to create a repo from it

Use `new-repo.sh` in `smartwatermelon/github-workflows`. It creates the repo from this template
and applies the settings a template can't seed:

```bash
~/Developer/github-workflows/new-repo.sh <owner>/<name>
```

Then clone the new repo and work on a branch. Do not start with `git init`. The full steps, and
the reason, are in the
[new-repo runbook](https://github.com/smartwatermelon/dev-env/blob/main/docs/runbooks/new-repo.md)
in `smartwatermelon/dev-env`.

A bare `gh repo create <owner>/<name> --template smartwatermelon/repo-template` also works, but
then the manual steps below are yours.

## What this template gives you

- `.github/workflows/standards-check.yml`: runs the fleet's standards check on every PR.
- `.github/workflows/dependabot-auto-merge.yml`: auto-approves and merges patch/minor
  Dependabot PRs once CI passes.
- `.github/dependabot.yml`: daily GitHub Actions dependency bumps, with a 3-day cooldown.
- `.github/CODEOWNERS`: requests review from `@twistedmelonman` on every PR, so
  agent-opened PRs reach Andrew without a manual request.
- `CLAUDE.md`: starter file for repo-specific Claude Code guidance.

It gives you no CI workflow for the project's own code. Add one with a code check job: the
Dependabot auto-merge gate merges nothing without it.

See `smartwatermelon/github-workflows`'s `README.md` for the full documentation on each
reusable workflow, including versioning and security invariants.

## Manual steps still required after creation

GitHub gives no way to seed these from a template repo. They need one-time action per new repo.

`new-repo.sh` does the first two for you:

1. **`can_approve_pull_request_reviews`**: required for `dependabot-auto-merge.yml`'s approval
   step to succeed. If you used a bare `gh repo create --template`, set it yourself:

   ```bash
   gh api -X PUT repos/<owner>/<name>/actions/permissions/workflow \
     -F can_approve_pull_request_reviews=true \
     -f default_workflow_permissions=read
   ```

2. **Delete branch on merge, Dependabot alerts and Dependabot security updates.**

The owner does the rest by hand, with or without the script:

1. **The `main` ruleset**: only the owner's personal account may write rulesets.
2. **A CI workflow with a code check job**: see above.
3. **Required status check** (optional but recommended): add
   `standards-check / run-standards-check` as a required status check.
   (`claude-review / run-review` is retired in W3.)
