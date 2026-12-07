# Stacked pull requests

Use stacked PRs when a change is easier to review as several small, dependent slices.

1. Branch from the current base and name branches by purpose.
2. Make each PR independently coherent. Keep the first PR closest to `main` and point each dependent PR at the previous branch.
3. Record the stack position and dependency in every PR body.
4. Review and merge from the bottom upward. After a merge, rebase the next branch onto the updated base and refresh its PR.
5. Do not merge a dependent PR before its parent. Preserve merged behavior when resolving conflicts and rerun required checks.

If the stack becomes difficult to understand, split or flatten it before merging.
