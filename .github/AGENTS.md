# Workflow Editing Convention

The three security-test workflows (`test-push.yml`, `test-pr.yml`, `test-pr-target.yml`) share
almost identical content. To avoid them drifting apart, **always edit the template first**.

## Template

`.github/workflows/template.yaml.disabled`

GitHub ignores this file (`.disabled` extension). It contains the full shared workflow logic
with `# PLACEHOLDER:` comments in the three places that differ across workflow files.

## Placeholders and their values per file

| Placeholder | test-push.yml | test-pr.yml | test-pr-target.yml |
|---|---|---|---|
| workflow `name:` | `Security Test - push` | `Security Test - pull_request` | `Security Test - pull_request_target` |
| `on:` trigger | `push: branches: ["main"]` | `pull_request: branches: ["main"]` | `pull_request_target: branches: ["main"]` |
| echo trigger name | `push` | `pull_request` | `pull_request_target` |

## How to apply a change

1. Edit `template.yaml.disabled` with the desired change.
2. Copy the changed sections into all three `.yml` files, substituting the placeholder values
   from the table above.
3. Verify the only differences between the three `.yml` files are the three placeholder values.
4. Commit template and all three workflow files together.
5. **Do not push.** Leave pushing to the user.

## What must stay identical across all files

- The entire `env:` block (all six hash values).
- All six secret/variable check steps (`Check repo secret`, `Check repo var`, `Check org secret`,
  `Check org var`, `Check env secret`, `Check env var`) — verbatim, including shell logic.
- The `Check GITHUB_TOKEN permissions` step body, except for the trigger name in the final `echo`.
- `runs-on`, `environment`, and `jobs.test-secrets` structure.
