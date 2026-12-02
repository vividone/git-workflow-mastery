# Git Workflow and Basic Commands Mastery

Hands-on distributed version control, feature branching, manual merge conflict resolution, Pull Request collaboration, and release management executed on **Ubuntu 26.04.1 LTS** (`volaitan`).

---

## Repository Structure
- `README.md` — End-to-end documentation of repository setup, branching, remote sync, conflict resolution, and Pull Request collaboration.
- `app_config.yaml` — YAML service configuration tracked across atomic commits, branches, merge conflicts, and Pull Requests.
- `.gitignore` — Repository hygiene rules excluding `.env`, `*.pem`, `*.key`, `secrets.json`, and `*.log` files.
- `screenshots/` — Visual terminal and GitHub UI proof covering every workflow stage.

---

## 1. Repository Setup and Initial Commit
* **Global Git Configuration:** Configured identity and default branch name before initializing the repository:
  * `git config --global user.name "Victor Olaitan"`
  * `git config --global user.email` (verified via `git config --list`)
  * `git config --global init.defaultBranch main`
* **Local Initialization & Hygiene (`.gitignore`):**
  * Initialized the local repository with `git init -b main`.
  * Created `.gitignore` to block sensitive files (`.env`, `*.key`, `*.pem`) and logs (`*.log`). Verified with `git status -s --ignored` (`!! .env`, `!! debug.log`) that ignored files cannot be accidentally staged.
* **Selective Staging & Atomic Initial Commits:**
  * Staged and committed `.gitignore` independently (`git add .gitignore && git commit -m "chore(repo): add .gitignore to exclude secrets, logs, and temp artifacts"`).
  * Created baseline `app_config.yaml` and committed atomically (`git add app_config.yaml && git commit -m "feat(config): initialize baseline service configuration"`).

![Repository Setup, Commits, and Branch Graph](screenshots/05-repo-setup-and-branches.png)

---

## 2. Branching and Feature Work
To isolate changes and protect `main` as a stable production baseline, all modifications were developed on dedicated short-lived feature branches:
* **Branch Creation & Isolation:**
  * Created `feature/increase-replicas` (`git checkout -b feature/increase-replicas`) to test scaling `replicas` from `2` to `5` and `timeout_seconds` from `30` to `45` without altering `main`.
  * Created `feature/healthcheck-config` (`git checkout -b feature/healthcheck-config`) to implement `/healthz` readiness probe settings in isolation.
* **Branch Lifecycle Management:** Verified active and remote-tracking branches using `git branch -a` and `git branch -vv`, and cleaned up merged local branches with `git branch -d`.

---

## 3. Manual Merge Conflict Resolution
To demonstrate manual conflict resolution:
1. **Concurrent Edits:** `feature/increase-replicas` updated `replicas: 5` and `timeout_seconds: 45`, while `main` independently modified the exact same lines to `replicas: 3` and `timeout_seconds: 60`.
2. **Conflict Detection:** Running `git merge feature/increase-replicas` on `main` paused the merge with `CONFLICT (content): Merge conflict in app_config.yaml`.
3. **Resolution & Commit:** Inspected `<<<<<<< HEAD`, `=======`, and `>>>>>>> feature/increase-replicas` markers, reconciled the configuration (`replicas: 5` and `timeout_seconds: 60`), stripped all conflict delimiters, staged `app_config.yaml` (`git add app_config.yaml`), and finalized the merge commit.

![Merge Conflict Markers](screenshots/01-merge-conflict-markers.png)

---

## 4. Remote Sync and GitHub Push
* **SSH Remote Configuration:** Linked the local repository to GitHub over SSH (`git remote add origin git@github.com:vividone/git-workflow-mastery.git`), verified via `git remote -v` for both `fetch` and `push`.
* **Upstream Tracking & Synchronization:**
  * Published the initial `main` branch and established upstream tracking with `git push -u origin main` (`[origin/main]` verified in `git branch -vv`).
  * Pushed isolated feature branches (`git push -u origin feature/healthcheck-config`) and annotated release tags (`git push origin v1.0.0`) to GitHub.
  * Synchronized merged remote changes back to the local workstation using `git fetch origin` and `git pull origin main`.

![Remote Configuration and GitHub Sync](screenshots/06-remote-sync-push.png)

---

## 5. Pull Request, Fork Collaboration, Issues & Releases
* **Issue-Driven Scoping (Issue #1):** Opened **Issue #1** (`Add healthcheck endpoint configuration`) on GitHub to document requirements prior to coding.
* **Feature Branch Pull Request Workflow:**
  1. Committed the `/healthz` probe configuration on `feature/healthcheck-config` with `Closes #1` in the commit message to link the issue automatically.
  2. Pushed `feature/healthcheck-config` to origin and opened **Pull Request #2** targeting `main`.
  3. Reviewed the file diff on GitHub, confirmed zero merge conflicts, merged the Pull Request into `main` (automatically closing Issue #1), and deleted the remote feature branch.
* **Fork-and-Pull-Request Collaboration:** Forked `octocat/Spoon-Knife` to `vividone/Spoon-Knife`, cloned locally, pushed a feature branch (`docs/update-readme`) to the fork, and opened an upstream Pull Request (`https://github.com/vividone/Spoon-Knife/pulls`) to practice cross-repository code review.
* **Semantic Versioning (`v1.0.0`):** Created an annotated Git tag (`git tag -a v1.0.0`) on the merged `main` commit and published a GitHub Release.

### GitHub Issue Tracking (#1)
![GitHub Issue](screenshots/02-github-issue.png)

### Merged Pull Request (`feature/healthcheck-config` -> `main`)
![Merged Pull Request](screenshots/03-merged-pull-request.png)

### Annotated Git Tag & GitHub Release (`v1.0.0`)
![GitHub Release Tag](screenshots/04-github-release-tag.png)
