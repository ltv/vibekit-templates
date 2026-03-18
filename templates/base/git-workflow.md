# Git Workflow

## Commit Convention
Use Conventional Commits: `type(scope): message`
- Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`
- Example: `feat(auth): add email magic link`

## Branch Strategy
- `main` — production, protected
- `develop` — integration branch
- `feature/<name>` — new features, PR to `develop`
- `fix/<name>` — bug fixes

## PR Rules
- Small PRs: one concern per PR
- Include a test or screenshot for UI changes
- Squash-merge to keep history clean
