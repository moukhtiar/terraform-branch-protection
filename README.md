# Protecting the main branch in Azure Repos

A practice DevOps exercise (`DEVOPS-101`): stop broken infrastructure code from reaching `main`.

## Problem
In the exercise scenario, broken Terraform code was pushed straight to `main` and the next deployment failed.

## Solution
- Branch policy on `main`: changes go through a pull request with 1 minimum reviewer (self-approval enabled for solo testing) and a required **Build validation** policy (`OpenTofu fmt & validate`, automatic trigger, 12-hour expiration).
- Pipeline runs `tofu init -backend=false -input=false`, `tofu fmt -check -recursive -diff`, and `tofu validate` on pull requests.
- OpenTofu is used in place of Terraform (accepted by the lead); no credentials are stored in the repo or pipeline YAML, and no Azure resources were deployed.

## Results
| Test | Outcome |
|---|---|
| Direct push to `main` | Rejected (`TF402455`), local branch reset to `origin/main` |
| PR #1 (`feat/pr-terraform-checks` → `main`) | Added `azure-pipelines.yml` and `.terraform.lock.hcl`; run `#20261225.1` passed and merged |
| PR #2 (`test/bad-fmt` → `main`) | Run `#20261225.2` failed in `Install OpenTofu` (exit code `2`, GitHub API rate limit on latest-release lookup — not a formatting test); pinned `--opentofu-version 1.9.0` (`ce51f1b6`), run `#20261225.3` passed and merged |
| PR #3 (`test/bad-fmt-2` → `main`) | Unformatted `main.tf` failed required check (exit code `3`); after `tofu fmt` and push, check passed and merged (`7b1ad36a`) |

## Evidence

### Direct push blocked (`TF402455`)
![Direct push to main rejected](evidence/Push-rejected_2.png)

### Branch protection enabled on `main`
![Main branch protected badge](evidence/main-protected.png)

### PR #1: Pipeline added and passed
![PR 1 passed and merged](evidence/PR_2.png)

### PR #2: Installer rate-limit failure (`exit code 2`)
![PR 2 failed at Install OpenTofu](evidence/failed%20PR_2.png)

### PR #3: Formatting check failure (`exit code 3`)
![Local tofu fmt -check exit code 3](evidence/error3-cli.png)
![PR 3 blocked by required format check](evidence/error3-pipeline.png)

## What I learned
- A failed check is only evidence if it fails for the reason being tested: PR #2 caught an OpenTofu installer rate-limit issue (exit code `2`), while PR #3 proved the actual `tofu fmt -check` gate (exit code `3`).
- Pinning `--opentofu-version 1.9.0` eliminated the GitHub API latest-release lookup failure.
- Azure Repos branch policies—not the YAML `pr:` block alone—are what enforce PR validation.

## Cleanup & Limitations
- No billable Azure resources were created. After lead acceptance, delete `devops-101-branch-protection` under **Project settings > Overview** if no longer needed.
- Built on Azure DevOps; Azure Pipelines and branch policies do not execute automatically on GitHub.
- Allowing requestors to approve their own PRs fits a solo lab, not team production enforcement.