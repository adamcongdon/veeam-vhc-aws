# Pull request flow

How Dependabot, auto-merge, and stale handling work in this repository, and
what a repo admin must enable once.

## Branch target

- Open pull requests against `dev`.
- Do not push directly to `dev` or `main`/`master`.

## Dependabot

Configured in `.github/dependabot.yml` (weekly, `target-branch: dev`):

| Ecosystem | Groups | Notes |
|-----------|--------|--------|
| `github-actions` | `codeql-action` (all bump types for `github/codeql-action*`); `github-actions-other` (minor/patch for everything else) | Majors outside CodeQL stay ungrouped |
| `nuget` | `nuget-test` (test SDK / xunit / bunit / coverlet, minor/patch); `nuget-prod-minor` (everything else, minor/patch) | Majors stay ungrouped |

## Auto-merge

Workflow: `.github/workflows/dependabot-automerge.yml`.

1. **Dependabot PRs** (`pull_request`, actor `dependabot[bot]`):
   - Reads the update type via `dependabot/fetch-metadata`.
   - Enables GitHub native auto-merge with squash for `semver-patch` and `semver-minor` only.
   - Never auto-merges `semver-major`.
   - For a **grouped** Dependabot PR, metadata reports the highest bump in the group — if any member is major, the whole PR is skipped.
2. **`automerge` label** (`pull_request_target` / `labeled`):
   - Applying the `automerge` label enables auto-merge with squash for that PR.
   - The job does **not** check out or run PR code.

Native auto-merge still waits for required status checks, so nothing merges while CI is red.

Repo setting required: **Allow auto-merge** (see [Admin setup](#admin-setup) below).

## Stale pull requests

Workflow: `.github/workflows/stale-prs.yml` (Monday 09:00 UTC + `workflow_dispatch`).

| Setting | Value |
|---------|--------|
| PR stale after | 21 days of inactivity |
| PR close after stale | **disabled** (`-1`) — **label-only mode** |
| Label | `stale` |
| Exempt labels | `keep`, `automerge` |
| Draft PRs | exempt |
| Issues | ignored (`days-before-issue-*`: `-1`) |

Closing is intentionally off. To start auto-closing, set `days-before-pr-close` to `14` in the workflow (closes 14 days after the `stale` label).

## Required checks on `dev`

When a ruleset requires status checks, use these **exact** check-run names (verified on upstream PRs such as VeeamHub/veeam-vhc-aws#76 and #84):

- `Test (.NET)`
- `Build win-x64 & VT Scan`
- `Vulnerable Package Audit`
- `Secret Scan`
- `Plaintext Credential Check`
- `Dependency Review`
- `Analyze C#`
- `CodeQL`

### Path / event caveats

A required check that never runs on a PR **blocks the merge**. Notes:

| Check | Runs when | Caveat |
|-------|-----------|--------|
| `Dependency Review` | `pull_request` only (not bare pushes) | Fine if the ruleset requires a pull request before merge |
| `CodeQL` / `Analyze C#` | `push` and `pull_request` to `dev` | Both names appear as separate check runs; require both if you list both |
| `Build win-x64 & VT Scan` | After `Test (.NET)`; VirusTotal step skips without `VT_API_KEY` | Job still completes; do not require a separate VT check name |
| All listed jobs | No `paths` / `paths-ignore` filters today | If you add path filters later, drop those jobs from required checks or every unrelated PR will stick |

Zero required approvals on the ruleset is what lets Dependabot auto-merge after green checks.

## Admin setup

Paste-ready steps for a repository admin:

### (a) Enable auto-merge

**UI:** Settings → General → Pull Requests → enable **Allow auto-merge**. Optionally enable **Automatically delete head branches**.

**CLI:**

```bash
gh api -X PATCH repos/OWNER/REPO -f allow_auto_merge=true
# optional:
gh api -X PATCH repos/OWNER/REPO -f delete_branch_on_merge=true
```

### (b) Protect `dev` with a ruleset

**UI:** Settings → Rules → Rulesets → New branch ruleset targeting `dev`:

- Require a pull request before merging
- Required status checks (exact names above)
- Required approvals: **0** (so Dependabot can auto-merge)

**CLI** (adjust `OWNER` / `REPO`; omit `bypass_actors` or set to your admin team):

```bash
gh api -X POST repos/OWNER/REPO/rulesets \
  -H "Accept: application/vnd.github+json" \
  --input - <<'EOF'
{
  "name": "dev required checks",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "include": ["refs/heads/dev"],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "required_reviewers": [],
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "do_not_enforce_on_create": false,
        "required_status_checks": [
          { "context": "Test (.NET)" },
          { "context": "Build win-x64 & VT Scan" },
          { "context": "Vulnerable Package Audit" },
          { "context": "Secret Scan" },
          { "context": "Plaintext Credential Check" },
          { "context": "Dependency Review" },
          { "context": "Analyze C#" },
          { "context": "CodeQL" }
        ]
      }
    }
  ]
}
EOF
```
