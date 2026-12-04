# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

no-thank-you blocks bare sign-off prompts such as "thanks" before they reach a model, so they cost no tokens. Each blocking method lives in its own folder under `implementations/`.

## Layout

- `implementations/<method>/`: one self-contained method each (code, tests, `README.md` install guide).
- `docs/`: pages that cover all methods (overview, choosing a method, cost findings).
- `analysis/`: published measurement scripts and charts.

## Conventions

- Branch from `main` as `feat/…`, `fix/…`, `docs/…`, `chore/…` or `test/…`. Changes reach `main` only through squash-merged pull requests.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org): `feat: block bare sign-off prompts`.
- Stage files by explicit path. Do not use `git add .` or `git add -A`.
- Run `pre-commit run --all-files` before committing. CI runs the same checks on every pull request.
- Never commit secrets. Settings go in `.env` (gitignored); `.env.example` lists them with no values.
