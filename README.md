# Protecting the main branch in Azure Repos

A practice DevOps exercise: stop broken infrastructure code from reaching `main`.

## Problem
In the exercise scenario, broken Terraform code was pushed straight to `main` and the next deployment failed.

## Solution
- Branch policy on `main`: changes go through a pull request with reviewer approval.
- Required Build validation that runs `tofu fmt -check` and `tofu validate`.
- No credentials in the repo or pipeline, and no Azure resources deployed.

OpenTofu is used in place of Terraform.

## Results
| Test | Outcome |
|---|---|
| Direct push to `main` | Rejected (`TF402455`) |
| Pull request with bad formatting (`#20261225.2`) | Required check failed in `Install OpenTofu` (exit code `2`, GitHub API rate limit on latest-release lookup — not `tofu fmt -check`) |
| Same pull request after pinning OpenTofu (`#20261225.3`) | Check passed and merged (`tofu fmt -check` exit code `3` applies to unformatted code once the installer succeeds) |

## Evidence
Saved outside or alongside this repo as part of the lab submission:
- `azure-pipelines.yml` (pinned to `--opentofu-version 1.9.0`, no credentials)
- `main` branch policy settings screenshot
- Direct-push rejection screenshot (`TF402455`)
- Failed PR screenshot (`#20261225.2`, installer API failure)
- Passed PR screenshot (PR #1 or PR #2 after `#20261225.3`)

## What I learned
- A failed check is only evidence if it fails for the reason being tested. My first failure was the OpenTofu installer, not the formatting check.
- Pinning the OpenTofu version fixed that installer failure.
- Azure Repos ignores the YAML `pr:` trigger. The Build validation policy is what runs the pipeline on pull requests.

## Limitations
- This was built on Azure DevOps. The pipeline and branch policies do not run on GitHub.
- Authors can approve their own pull requests, which suits a solo lab but not a team.