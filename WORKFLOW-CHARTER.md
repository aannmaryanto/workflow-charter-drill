            # Workflow Charter

## Purpose

This charter defines the team's standard process for branching, code review, validation, releases, and rollback. Its purpose is to make the repository predictable, maintainable, and safe to change.

## Branching and Collaboration

All development work must follow the branch naming convention defined in `BRANCHING.md`.

Changes to `main` must be made through pull requests. Direct commits to `main` are prohibited.

Every pull request must explain what changed, why it changed, how it was tested, provide evidence where applicable, and document known risks and dependencies.

## Code Review

Every pull request must receive at least one approving review before it can be merged.

Changes affecting paths covered by `CODEOWNERS` must receive the required code-owner approval.

Reviewers should check correctness, maintainability, security, test coverage, compatibility, and unintended side effects.

---

# Validation Gates

The following automated gates must pass before any pull request is allowed to merge into `main`.

## 1. Dependency Installation

**Gate:** Dependency Installation

**What it checks:** Verifies that the project's dependencies can be installed successfully from the repository configuration and lockfile.

**Failure meaning:** A failed dependency installation blocks the merge because the project cannot be reliably reproduced from the repository.

**Configuration:** `.github/workflows/ci.yml`

---

## 2. Linting

**Gate:** Lint

**What it checks:** Runs the project's configured linting command to detect syntax problems, code-quality issues, and configured style violations.

**Failure meaning:** The merge is blocked until the linting failure is resolved.

**Configuration:** `.github/workflows/ci.yml`

---

## 3. Automated Tests

**Gate:** Test Suite

**What it checks:** Runs the project's automated tests to verify that existing functionality continues to behave correctly.

**Failure meaning:** A failed test blocks the merge because the change may introduce a regression.

**Configuration:** `.github/workflows/ci.yml`

---

## 4. Production Build

**Gate:** Build Verification

**What it checks:** Builds the application using the production build process.

**Failure meaning:** The merge is blocked because the repository cannot currently produce a deployable application.

**Configuration:** `.github/workflows/ci.yml`

---

## 5. Pull Request Review

**Gate:** Required Review

**What it checks:** Confirms that the required human review and CODEOWNERS approvals have been completed.

**Failure meaning:** The pull request cannot merge until the required approvals are present.

**Configuration:** GitHub branch protection rules and `.github/CODEOWNERS`

---

## Non-Negotiable Validation Rule

Validation gates must never be bypassed because of deadline pressure.

If a gate fails close to a deadline, the team must fix the failure, reduce the release scope, or delay the release. No engineer may disable or bypass a required validation gate simply to meet a delivery deadline.

---

# Release Practices

## Versioning

The team uses **Semantic Versioning**:

```text
MAJOR.MINOR.PATCH
```

Examples:

* `1.0.0` — initial stable release.
* `1.1.0` — backward-compatible feature release.
* `1.1.1` — backward-compatible bug-fix release.
* `2.0.0` — breaking change.

Git release tags must use the `v` prefix.

Example:

```bash
git tag -a v1.4.0 -m "release: v1.4.0"
git push origin v1.4.0
```

## Release Checklist

Before creating a release tag, all of the following must be true:

* [ ] All intended changes are merged.
* [ ] Required pull requests have been approved.
* [ ] All validation gates pass.
* [ ] The production build succeeds.
* [ ] Known critical bugs are resolved or explicitly accepted.
* [ ] Documentation is updated.
* [ ] The version number is correct.
* [ ] Release notes are prepared.
* [ ] Required database or configuration migrations have been reviewed.
* [ ] The release commit is identifiable and stable.

## Standard Release Process

1. Confirm that `main` contains the intended release scope.
2. Create a `release/vX.Y.Z` branch when stabilization is required.
3. Run the complete validation suite.
4. Review release notes and documentation.
5. Confirm the version number.
6. Merge the release changes into `main`.
7. Create an annotated Git tag.
8. Push the tag to the remote repository.
9. Build and deploy the tagged release.
10. Verify the production deployment.

## Hotfix Release Process

Hotfixes are reserved for production-critical defects that cannot wait for the normal release cycle.

1. Start the hotfix branch from the currently deployed production tag or production commit.
2. Create a branch using the `hotfix/` prefix.

Example:

```text
hotfix/payment-crash
```

3. Make the smallest safe change possible.
4. Open a pull request.
5. Obtain the required review.
6. Run all applicable validation gates.
7. Merge the hotfix through the protected-branch process.
8. Increase the PATCH version.
9. Create an annotated hotfix release tag.

Example:

```bash
git tag -a v1.4.1 -m "release: v1.4.1 hotfix"
git push origin v1.4.1
```

10. Deploy the new tagged version.
11. Verify that the production issue has been resolved.

Hotfix urgency does not permit bypassing required review or validation.

---

# Rollback Readiness

The team uses two rollback methods depending on the scope of the failure.

## 1. `git revert` for Shared Branch Problems

**When it applies:** Use `git revert` when a problematic commit has already been merged into a shared branch such as `main` and the repository history must remain intact.

**First command:**

```bash
git log --oneline --decorate -20
```

After identifying the problematic commit, create a new commit that reverses it:

```bash
git revert <commit-sha>
```

The resulting revert must go through the normal pull request and validation process.

This method is preferred for shared branches because it preserves existing Git history rather than rewriting it.

---

## 2. Redeploy a Previous Release Tag for Widespread Failures

**When it applies:** Use a previous release tag when the current production release has a widespread failure and restoring the previous known-good production state is the safest response.

**First command:**

```bash
git tag --sort=-version:refname
```

Identify the last known-good release tag and redeploy that exact tagged version.

For example:

```text
v1.3.2
```

The deployment system should redeploy the artifact produced from that tag rather than creating an improvised production commit.

After stability is restored, the team must investigate the failed release and prepare a corrective change through the normal pull request workflow.

---

# Ownership and Accountability

Every engineer is responsible for following this charter.

Reviewers are responsible for protecting code quality and preventing unsafe changes from entering protected branches.

Repository administrators are responsible for enforcing branch protection, required checks, and CODEOWNERS rules.

Exceptions must be documented and approved by the engineering lead. Deadline pressure alone is not sufficient justification for bypassing a required control.

## Success Criteria

The workflow is successful when:

* `main` remains deployable.
* Every production change can be traced to a reviewed pull request.
* Releases have identifiable version tags.
* Failed changes can be reverted or rolled back quickly.
* Developers can understand repository history without inspecting every diff.
* Ownership of important repository areas is clear.
