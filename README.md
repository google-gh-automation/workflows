# GitHub Actions Workflows

This repository contains opinionated GitHub Actions workflows.

## Contributing

External contributions and pull requests originating from forks are not accepted on this repository.

Pull requests created from forked repositories will be automatically closed and locked.

## Release Workflow

Changes follow a `staging` to `main` promotion model:

1. Open development pull requests against the `staging` branch (squash-merge after review and CI pass).
2. Let changes soak on `staging` in audit-only mode for at least one week and review scan output for regressions or new finding classes.
3. Update documentation or scanner configuration as needed before promotion.
4. Open a pull request from `staging` into `main` and select **Squash and merge** after review and CI pass.
5. After `main` updates, `.github/workflows/sync_staging.yml` automatically resets `staging` to match `main` whenever both branches have identical trees (keeping their commit histories aligned under squash-only merges). If `staging` has unpromoted commits or `main` received a direct change, the workflow fails safely without overwriting `staging`; reconcile the branches manually and re-run it via `workflow_dispatch` on `main`. Open pull requests targeting `staging` should rebase after a promotion reset.
