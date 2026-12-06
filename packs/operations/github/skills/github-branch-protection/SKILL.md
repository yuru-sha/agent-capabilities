---
name: github-branch-protection
description: Audit or protect the main branch of explicitly selected public GitHub repositories against force pushes, deletion, and direct pushes, including administrators. Use for missing main branch protection or branch protection enforcement.
---

# GitHub main branch protection

## Scope and policy

- Target only explicitly authorized public repositories with an existing branch named `main`. Never substitute the default branch, change visibility, or modify private/internal repositories.
- Audit only unless the caller explicitly requests a settings mutation. For an account-wide request, enumerate all pages of repositories owned by the specified account, exclude archived repositories and forks by default, and record skipped repositories. Never expand to other owners.
- Require pull requests before merging (zero required approvals for a new rule, so solo maintainers can merge), prohibit force pushes and deletion, and enforce protection for administrators and other bypass-capable actors.
- Preserve existing stronger settings, including required approvals, status checks, restrictions, and effective rulesets. Do not invent required check names or add mandatory approvals/checks unless requested. If checks are requested, verify their exact names and that they run on pull requests before enforcing them.

## Workflow

1. Run `gh auth status`. Resolve the exact owner/repository and verify public visibility, active status, and existence of `main` with `gh repo view OWNER/REPO --json nameWithOwner,visibility,isArchived,isFork` and `gh api repos/OWNER/REPO/branches/main`. Administration write access is required for mutation.
2. Read `gh api repos/OWNER/REPO/branches/main/protection` and `gh api repos/OWNER/REPO/rules/branches/main`. Inspect applicable rulesets and their bypass actors where permissions permit. Do not interpret a permission error or ambiguous 404 as an unprotected branch. Establish that protection is absent before creating a new rule. If effective rules already satisfy the policy without bypass, leave them unchanged.
3. For a genuinely unprotected branch, use the following example after confirming the scope and mutation authorization. Replace OWNER/REPO with the verified repository name.

   ```sh
   gh api --method PUT repos/OWNER/REPO/branches/main/protection --input - <<'JSON'
   {
     "required_status_checks": null,
     "enforce_admins": true,
     "required_pull_request_reviews": {
       "required_approving_review_count": 0
     },
     "restrictions": null,
     "allow_force_pushes": false,
     "allow_deletions": false
   }
   JSON
   ```

4. For existing classic protection, prefer targeted endpoints for administrator enforcement and pull request review settings when possible. Otherwise construct a complete writable payload from the current settings, preserving unrelated controls; never reuse the new-rule example to overwrite existing protection. Remove bypass allowances only as needed to enforce the authorized policy, preserving unrelated permissions. If settings cannot be read reliably or an overlapping ruleset prevents safe enforcement, report the blocker rather than guessing or weakening protection. Do not create duplicate rulesets or change organization-wide rules.
5. Re-read the protection and effective rules after mutation. Verify that force pushes and deletion are prohibited, pull requests are required, administrators are included, and no applicable bypass permits the prohibited actions. Confirm preserved settings; do not test protection by attempting a destructive push or deletion.
6. Report each repository as already compliant, updated and verified, skipped (with reason), or blocked/unverified. Include a settings link and the actual checks or approvals enforced. Repeated runs must leave compliant repositories unchanged. Never claim success from a write response alone.

If the GitHub integration cannot change administrative settings, use an authorized GitHub CLI session or report the limitation. Never request or expose credentials.

## References

- https://docs.github.com/en/rest/branches/branch-protection
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- https://docs.github.com/en/rest/repos/rules
