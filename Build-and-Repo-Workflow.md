## Build and Repository Workflow

This page explains how the Makefile, helper scripts, and git tooling keep Vivado projects reproducible while you iterate across multiple branches.

### 1. One-Time Setup
- Clone the repository into a parent workspace (`Simulated-Bifurcation-FPGA`) and keep each branch in its own folder using `git worktree`.
- Install the pre-commit hook (normalizes the `.xpr` file) so Vivado GUI changes do not introduce noisy diffs:
  ```bash
  make hooks
  ```

### 2. Regenerating a Vivado Project
- Run `make build PROJECT_NAME=<name>` at the root of the branch. This calls `scripts/setup_build.sh` which:
  - Records the project name in `.project-name`.
  - Recreates the `build/` directory.
  - Generates relative symlinks `build/<name>.srcs -> ../srcs` and `build/<name>.xpr -> ../xpr`.
- Launch Vivado using the regenerated project (`build/<name>.xpr`).
- Repeat the command whenever you switch branches or change `PROJECT_NAME`.

### 3. Understanding the Helper Scripts
- `scripts/setup_build.sh [PROJECT_NAME]`
  - Creates a clean `build/` directory with symlinks back to version-controlled sources.
  - Stores the project name in `.project-name` so future invokes can omit the argument.
- `scripts/normalize_xpr.sh [PATH]`
  - Normalizes project file paths within `xpr` so Vivado regenerations remain path-agnostic.
  - Automatically invoked from the pre-commit hook.
- `scripts/install_git_hooks.sh`
  - Installs `normalize_xpr.sh` as a git `pre-commit` hook and stages the normalized XPR.

### 4. Recommended Git Worktree Layout
- From the default branch (for example `main`), create a new worktree for experiments or feature work:
  ```bash
  git worktree add ../my-feature
  cd ../my-feature
  make build PROJECT_NAME=sb_my_feature
  ```
- Each worktree keeps its own `build/` directory, preventing GUI state collisions.
- Generated bitstreams, logs, and other large artifacts remain ignored; commit only RTL and constraint changes in `srcs/`.

### 5. Daily Workflow Checklist
- `git pull --rebase` in the primary branch before creating new worktrees.
- `make build PROJECT_NAME=<branch>` immediately after switching to ensure the `.xpr` points to the right name.
- Run `make normalize` if Vivado paths shift or if you edit `xpr/` manually.
- Stage commits from `srcs/`, `scripts/`, and the normalized `xpr/` only; leave regenerated `build/` outputs untracked.

### 6. Cleaning Up
- `make clean` removes the `build/` directory (safe to regenerate at any time).
- `git worktree remove ../my-feature` cleans out completed branches.
- If multiple branches share the same project name, delete `.project-name` or override with `PROJECT_NAME=<new>` to avoid collisions.

### 7. Troubleshooting
- **Vivado complains about missing sources:** rerun `make build PROJECT_NAME=<name>` to re-establish symlinks.
- **Git shows many `.xpr` diffs:** run `make normalize` or reinstall hooks with `make hooks`.
- **Need a scripted rebuild:** extend `Makefile` targets or call `vivado -mode batch` from within each branch's `build/` directory after regeneration.

For hardware execution details, continue to [Vivado hardware flow](Vivado-Hardware-Flow). For post-run analysis, go to [Tools and utilities](Tools-and-Utilities).
