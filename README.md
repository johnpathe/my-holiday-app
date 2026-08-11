# my-holiday-app
github copilot workshop

## Security pipeline example (GitHub)

This repo includes an example setup for 4 common security checks:

1. **CodeQL code scanning**  
   - Workflow: `.github/workflows/codeql.yml`
   - Runs on push/PR to `main`, plus a weekly schedule.

2. **Dependency review in PRs**  
   - Workflow: `.github/workflows/dependency-review.yml`
   - Fails PRs when newly introduced dependencies have high-severity risk.

3. **Secret scanning configuration**  
   - Config: `.github/secret_scanning.yml`
   - Works with GitHub Secret Scanning (enable in repository settings).

4. **Dependabot updates/alerts support**  
   - Config: `.github/dependabot.yml`
   - Keeps GitHub Actions dependencies updated weekly.

## How to use this pipeline

1. Push this branch and open/refresh a PR to `main`.
2. In GitHub, open **Actions** to see CodeQL and Dependency Review runs.
3. In **Security** tab, enable:
   - Code scanning
   - Secret scanning
   - Dependabot alerts
4. Add a branch protection rule on `main` and require these status checks:
   - `Analyze (javascript)` (CodeQL)
   - `dependency-review`

## Notes

- This project is currently a static HTML app, so dependency checks are minimal.
- If you add npm packages later, Dependabot and Dependency Review become more valuable.
