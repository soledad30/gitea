# SCS Configuration Workflow

This guide defines a lightweight software configuration workflow for the SCS Forge demo.

## 1) Change Request

1. Open an issue using `SCS Change Request`.
2. Define objective, affected scope, validation criteria, and rollback plan.
3. Link the request to the implementation branch.

## 2) Branching Model

- `main`: stable branch, protected, no direct pushes.
- `feature/*`: implementation branches for approved requests.
- Merge strategy: pull request with review and passing checks.

## 3) Pull Request Controls

- Use `scs_change.md` template.
- Include traceability: issue -> commits -> PR.
- Document risk and rollback before merge.

## 4) Validation Rules

- Build and basic smoke checks must pass locally.
- Reviewer confirms scope and non-regression risk.
- PR description must include evidence (logs/screenshots).

## 5) Baseline and Release

- After merge to `main`, tag a baseline release (SemVer).
- Update release notes with:
  - included changes
  - known risks
  - rollback reference

## 6) Audit Trail

For presentation evidence, keep:

- issue link
- PR link
- commit hash
- test evidence
- release tag
