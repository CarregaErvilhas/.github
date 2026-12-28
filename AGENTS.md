# AGENTS.md

The shared CI of the O Carro Elétrico group: reusable workflows and their scripts. [README.md](README.md) says what each one does and how the other repos call it. Read it before changing anything.

- **GitHub gives this repo's name a special meaning.** A `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, issue or pull request template here becomes the default of every repo in the organisation that has none, private ones included. `profile/README.md` becomes the organisation's public page. Don't add one by accident: this repo's own rules are in the README.
- `cla.yml` runs with write permissions on pull requests from forks. It must never check out or run the pull request's code.
- An exemption never depends on a commit's author alone: anyone can write any author. `scripts/own-pr.sh` decides, from the accounts GitHub authenticated, and says no when it can't tell.
- Changing a job id, an input or a check's name breaks the callers' rulesets. That is a major version.
- A change in `scripts/` needs a case in its test. `scripts/test-check-dco.sh` and `scripts/test-own-pr.sh` run anywhere with `git`, `jq` and a POSIX shell.
- Workflows, scripts, docs and commits in English. Every commit signed off (`git commit -s`). Merges are the maintainer's, squash or rebase.
