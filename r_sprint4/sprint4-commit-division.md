# Sprint 4 Commit & Push Division - Group 11

## Branch & Release Rules

* **Source sync:** `rough_labs_4312/sprint4/` has been updated with all 27 latest files from `sprint4.zip` (including the card-format `final/requirements-baseline-v4.md`).
* **Target branch for all commits:** `baseline-v4.0` (already created from `main` at `a99fed0` and pushed to `origin/baseline-v4.0`, with `requirements-baseline-v3.0` already tagged).
* **Do not push directly to `main`.** All four members commit and push their assigned files to `baseline-v4.0`.
* **Keep folder paths exact:** Copy files from `rough_labs_4312/sprint4/...` into `doc/sprint4/...` in `eecs4312-project-group-11` without moving `models/` or `evidence/` (the specification links to `../models/*.svg`).
* **Final PR & Tag:** Once all four members have pushed to `baseline-v4.0`, open a Pull Request from `baseline-v4.0` -> `main`, complete the peer reviews listed below, merge into `main`, and create/push the final tag `requirements-baseline-v4.0-final`.

---

## File Assignments (All 27 Sprint 4 Files + Root README)

Each member's files align with their assigned responsibilities in `finalization-plan.md`. There is zero overlap between members, so commits will not conflict.

### 1. Mohammad Zain Al Syed (`eszain`) - 6 files
*Role: Branch setup, Sprint 4 plan, Sprint 3 feedback, integrated final specification & PDF, AI disclosure, presentation link.*

| Target Path in Repo (`doc/sprint4/...`) | Suggested Commit Message |
| :--- | :--- |
| `doc/sprint4/finalization-plan.md` | `Add Sprint 4 finalization plan and Sprint 3 feedback response` |
| `doc/sprint4/sprint3-feedback.md` | *(same commit)* |
| `doc/sprint4/final/final-requirements-specification.md` | `Add integrated final requirements specification and PDF` |
| `doc/sprint4/final/final-requirements-specification.pdf` | *(same commit)* |
| `doc/sprint4/ai-use.md` | `Add Sprint 4 AI use and human review record` |
| `doc/sprint4/presentation/video-link.md` | `Add final presentation link record` *(update once video is uploaded)* |

* **Extra GitHub step:** `baseline-v4.0` is already created and pushed. Open the final PR (`baseline-v4.0` -> `main`) once all four pushes are in.
* **Peer Review Assignment:** Review Anirudh's validation summary, evidence dataset, and unresolved issues register.

---

### 2. Muhammad Sufyan (`abdullah998020-gif`) - 4 files
*Role: Authoritative Baseline v4.0, requirements evolution history, repository handoff checklist, root README.*

| Target Path in Repo | Suggested Commit Message |
| :--- | :--- |
| `doc/sprint4/final/requirements-baseline-v4.md` | `Add Requirements Baseline v4.0 and evolution summary` |
| `doc/sprint4/final/requirements-evolution-summary.md` | *(same commit)* |
| `doc/sprint4/final-repository-checklist.md` | `Add final repository handoff checklist and update root README` |
| `README.md` *(root of repo)* | *(same commit - update links to point to Sprint 4 final package)* |

* **Extra GitHub step:** Verify active GitHub Issues and labels match Baseline v4.0 (42 tracked, 40 selected, 34 first release).
* **Peer Review Assignment:** Review Zuhaib's final models, consistency audit, and traceability matrix.

---

### 3. Anirudh Sundar (`asxter`) - 7 files
*Role: Final validation summary, unresolved issues register, project retrospective, RT-007 validation evidence dataset.*

| Target Path in Repo (`doc/sprint4/...`) | Suggested Commit Message |
| :--- | :--- |
| `doc/sprint4/final/final-validation-summary.md` | `Add final validation summary and RT-007 evidence artifacts` |
| `doc/sprint4/evidence/README.md` | *(same commit)* |
| `doc/sprint4/evidence/rt007-answer-key.csv` | *(same commit)* |
| `doc/sprint4/evidence/rt007-items.csv` | *(same commit)* |
| `doc/sprint4/evidence/rt007-reports.csv` | *(same commit)* |
| `doc/sprint4/unresolved-issues-register.md` | `Add unresolved issues register and final project retrospective` |
| `doc/sprint4/final/project-retrospective.md` | *(same commit)* |

* **Peer Review Assignment:** Review Zain's final specification (scope, context, stakeholders, PDF rendering) and Sprint 3 feedback response.

---

### 4. Zuhaib Khan - 11 files
*Role: Final consistency audit, final traceability matrix, all four editable + rendered final models.*

| Target Path in Repo (`doc/sprint4/...`) | Suggested Commit Message |
| :--- | :--- |
| `doc/sprint4/final-consistency-audit.md` | `Add final consistency audit and final traceability matrix` |
| `doc/sprint4/final/final-traceability.md` | *(same commit)* |
| `doc/sprint4/models/README.md` | `Add final Sprint 4 context, domain, custody, and goal models` |
| `doc/sprint4/models/context.dot` | *(same commit)* |
| `doc/sprint4/models/context.svg` | *(same commit)* |
| `doc/sprint4/models/custody.dot` | *(same commit)* |
| `doc/sprint4/models/custody.svg` | *(same commit)* |
| `doc/sprint4/models/domain.dot` | *(same commit)* |
| `doc/sprint4/models/domain.svg` | *(same commit)* |
| `doc/sprint4/models/goals.dot` | *(same commit)* |
| `doc/sprint4/models/goals.svg` | *(same commit)* |

* **Peer Review Assignment:** Review Sufyan's Baseline v4.0 counts, evolution summary, root README navigation, and Git evidence.

---

## Quick Git Workflow for Everyone

1. **Branch status:** `baseline-v4.0` is already live on GitHub (`origin/baseline-v4.0`). Everyone can pull it directly.
2. **Each teammate switches to `baseline-v4.0` and pulls before committing:**
   ```powershell
   git fetch origin
   git checkout baseline-v4.0
   git pull --rebase origin baseline-v4.0
   ```
3. **Copy only your assigned files into the repo, then stage, commit, and push:**
   ```powershell
   git status
   git add <your-assigned-files>
   git commit -m "<suggested commit message>"
   git pull --rebase origin baseline-v4.0
   git push origin baseline-v4.0
   ```
4. **Final PR, Merge, and Tag (before Dec 9, 11:59 PM):**
   * Open PR `baseline-v4.0` -> `main`.
   * Teammates post substantive peer review comments and approve.
   * Merge PR into `main`, then tag the merged commit on `main`:
     ```powershell
     git checkout main
     git pull origin main
     git tag -a requirements-baseline-v4.0-final -m "Requirements Baseline v4.0 Final Release"
     git push origin requirements-baseline-v4.0-final
     ```
