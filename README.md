# adaptix-hk/.github

Organization-wide automation shared by all `adaptix-hk` repositories.

## Auto-assign Project "Issue No." / "Ref. No."

Reusable workflow: [`.github/workflows/auto-assign-ids.yml`](.github/workflows/auto-assign-ids.yml)

When an issue is opened (or its Issue Type is set) in any repository, this assigns two
text fields on the org Project **Adaptix DWSS**:

- **Issue No.** — `DWSS-00001`, unique across the whole project.
- **Ref. No.** — `Feat-00001` / `Bug-00001` / `Task-00001`, numbered per type
  (derived from the issue's Issue Type).

### Enabling it in a repository

Add `.github/workflows/auto-assign-ids.yml` to that repository:

```yaml
name: Auto-Assign Project IDs
on:
  issues:
    types: [opened, typed]
jobs:
  assign-ids:
    uses: adaptix-hk/.github/.github/workflows/auto-assign-ids.yml@main
    secrets: inherit
```

Then add a repository secret named `PROJECT_TOKEN` — a classic PAT with `repo` and
`project` scopes. On GitHub Free, organization-level secrets are not visible to
private repositories, so the secret must be set on each repository.

### Repair tool

Run **Backfill Project Issue No. and Ref. No.** (`.github/workflows/backfill-project-ids.yml`)
manually — it is a dry run by default. Use it to fill in gaps or fix duplicates.
