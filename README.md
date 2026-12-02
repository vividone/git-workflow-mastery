# Git Workflow and Basic Commands Mastery

Comprehensive version control engineering, branching isolation, manual merge conflict resolution, fork-and-pull-request collaboration, and release management executed on **Ubuntu 26.04.1 LTS** (`volaitan`).

---

## Repository Structure
- `README.md` — Complete documentation covering Git setup, branching strategy, conflict resolution, fork/PR workflow, release tagging, and verification screenshots.
- `app_config.yaml` — Service configuration artifact tracked across atomic commits, feature branches, merge conflicts, and Pull Requests.
- `.gitignore` — Repository hygiene rules excluding environment secrets (`.env`, `*.key`, `*.pem`), logs (`*.log`), and temporary artifacts.
- `screenshots/` — Visual evidence of merge conflict markers, GitHub Issues, merged Pull Requests, and tagged Releases.

---

## 1. Repository Setup & Hygiene (`.gitignore`)
* **Global Identity & SSH Transport:** Configured `user.name` (`Victor Olaitan`), `user.email`, and `init.defaultBranch=main`, authenticating with GitHub via an `ed25519` SSH key (`git@github.com:vividone/git-workflow-mastery.git`).
* **`.gitignore` Enforcement:** Created `.gitignore` patterns to prevent sensitive credentials (`.env`, `*.pem`, `*.key`, `secrets.json`) and runtime noise (`*.log`, `tmp/`) from entering the staging index (`git add`). Verified with `git status` that untracked `.env` and `debug.log` files were completely ignored.
* **Atomic Commits:** Staged individual logical changes selectively (`git add <file>`) using Conventional Commit messages (`chore:`, `feat:`, `fix:`, `merge:`).

---

## 2. Branching Strategy
This project implements a **Feature Branch Workflow** to protect `main` as a stable, deployable baseline:
* **`main` Branch:** Holds only verified, integrated code. Direct experimental edits are avoided in favor of isolated branches.
* **Isolated Feature Branches (`feature/*`):** Created short-lived branches (`git checkout -b feature/increase-replicas` and `git checkout -b feature/healthcheck-config`) to develop scaling and healthcheck changes independently without affecting `main`.

---

## 3. Manual Merge Conflict Resolution
To practice resolving concurrent modifications to the same file region:
1. **Concurrent Edits:** `feature/increase-replicas` updated `replicas: 5` and `timeout_seconds: 45`, while `main` independently updated the same lines to `replicas: 3` and `timeout_seconds: 60`.
2. **Conflict Detection:** Executing `git merge feature/increase-replicas` on `main` halted with `CONFLICT (content): Merge conflict in app_config.yaml`.
3. **Marker Inspection & Resolution:** Inspected `<<<<<<< HEAD`, `=======`, and `>>>>>>> feature/increase-replicas` delimiters in `app_config.yaml`, reconciled the values (`replicas: 5` from the feature branch paired with `timeout_seconds: 60` from `main`), removed all conflict markers, staged the clean file (`git add app_config.yaml`), and completed the merge commit.

---

## 4. Remote Collaboration, Fork Workflow, Issues & Releases
* **Issue-Driven Development:** Opened **Issue #1** (`Add healthcheck endpoint configuration`) to track requirements before implementation.
* **Pull Request Integration:** Pushed `feature/healthcheck-config` to origin with `Closes #1` in the commit message, opened a Pull Request against `main`, reviewed the diff, merged via GitHub, and deleted the stale remote branch.
* **Fork-and-Pull-Request Model:** Forked `octocat/Spoon-Knife` into `vividone/Spoon-Knife`, cloned locally, pushed a feature branch (`docs/update-readme`) to the fork, and opened an upstream Pull Request (`https://github.com/vividone/Spoon-Knife/pulls`) to demonstrate cross-repository collaboration.
* **Release Tagging (`v1.0.0`):** Created an annotated Git tag (`git tag -a v1.0.0 -m "..."`), pushed the tag to GitHub, and published a formal Release.

---

## Verification Evidence

### 1. Manual Merge Conflict Markers & Resolution
![Merge Conflict Markers](screenshots/01-merge-conflict-markers.png)

### 2. GitHub Issue Tracking (#1)
![GitHub Issue](screenshots/02-github-issue.png)

### 3. Merged Pull Request (`feature/healthcheck-config` -> `main`)
![Merged Pull Request](screenshots/03-merged-pull-request.png)

### 4. Annotated Git Tag & GitHub Release (`v1.0.0`)
![GitHub Release Tag](screenshots/04-github-release-tag.png)
