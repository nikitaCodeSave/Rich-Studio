@AGENTS.md
<!-- harness -->

## Claude Code

- Сессию запускайте из корня репозитория: запреты в `.claude/settings.json` (`.env`, секреты `deploy/`, `api.json`, `requirements.lock`, force push) читаются только оттуда.
- В git worktree (`.claude/worktrees/…`) нет своих `.venv` и `node_modules`. Перед `make check` выполните `ln -sfn "$(git rev-parse --path-format=absolute --git-common-dir)/../.venv" .venv` и `npm ci`: `eslint` и `tsc` находят и корневой `node_modules`, а проверка вендора CodeMirror читает только свой.
- Несколько `make e2e-local` одновременно: каждому свои порты, `STUDIO_PORT=75NN MOCK_PORT=81NN make e2e-local`.
- Авто-память выключена: что должна знать следующая работа, записывайте в `AGENTS.md`, `docs/ARCHITECTURE.md` или `docs/decisions/`.
- `origin/main` общий для всех worktree, его двигают чужие `git fetch`: свежий main подтягивайте `git merge origin/main`, а не `git reset` по нему (force push запрещён).
- harness observations go to the kit's repository (/harness:wrap files them)

## Agent skills

### Issue tracker

Задачи и спецификации — GitHub issues этого репозитория, через `gh`. См. `docs/agents/issue-tracker.md`.

### Triage labels

Пять ролей триажа под именами по умолчанию; `P1`–`P3` и `later` остаются метками приоритета. См. `docs/agents/triage-labels.md`.

### Domain docs

Один контекст: решения в `docs/decisions/`, словаря пока нет. См. `docs/agents/domain.md`.
