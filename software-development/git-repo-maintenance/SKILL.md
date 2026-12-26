---
name: git-repo-maintenance
category: software-development
description: Clean Git history, merge branches, push cleanly to remote.
version: "1.0.0"
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [git, history-rewrite, merge-conflicts, force-push, github]
    related_skills: [github, systematic-debugging]
---

## When to Use
- GitHub pre-receive hook rejects push due to files >100MB in history
- Need to remove sensitive data (secrets, large binaries) from all Git history
- Merging multiple feature branches into main with TypeScript/React conflict resolution
- Preparing a repository for clean push after history rewrite
- Force-pushing safely after local history modification

## Git History Cleanup

### Remove Large Files from Entire History
1. **Identify the offending object**: `git rev-list --objects --all | grep -i "<filename>"`
2. **Verify it's not in current HEAD**: `git ls-tree -r HEAD --name-only | grep -i "<filename>"` (should return nothing)
3. **Rewrite history with filter-branch**:
   ```bash
   git filter-branch --force --index-filter \
     'git rm --cached --ignore-unmatch <filename>' \
     --prune-empty --tag-name-filter cat -- --all
   ```
   - `--ignore-unmatch`: prevents failure if file absent in some commits
   - `--prune-empty`: removes commits that become empty
   - `--tag-name-filter cat`: rewrites tags too
   - `-- --all`: processes all refs
4. **Clean up dangling objects**: `git gc --prune=now --aggressive`
5. **Verify removal**: `git rev-list --objects --all | grep -i "<filename>"` (should return nothing)
6. **Force-push with safety**: `git push --force-with-lease origin <branch>`

### Pitfalls
- **filter-branch does not rewrite remote refs**: You must force-push after local rewrite. The remote still has the old history until pushed.
- **Reset reverts your rewrite**: `git reset --hard origin/main` after filter-branch undoes the local history rewrite. Push first, or fetch then re-apply filter-branch to the updated refs.
- **Large files in merge commits**: Even if removed from HEAD, they persist in merge commit trees. filter-branch with `--all` catches these.
- **git-filter-repo is faster**: If available, prefer `git filter-repo --path <filename> --invert-paths` over filter-branch.

## Safe Force Push
- Always use `--force-with-lease` (not `--force`): fails if remote has new commits you don't have locally.
- For GitHub: pre-receive hooks reject files >100MB. History rewrite is the only fix.

## Multi-Branch Merge Workflow
1. **Fetch all remotes**: `git fetch origin`
2. **Check merge status**: `git branch -a --no-merged main` to see unmerged branches
3. **Merge each branch**: `git merge origin/<branch-name>`
4. **Resolve conflicts**:
   - Search for markers: `grep -rn "<<<<<<<\|=======\|>>>>>>>" --include="*.ts" --include="*.tsx"`
   - Prefer the version that matches current architecture
   - Remove conflict markers entirely, don't leave extra braces/statements
5. **Verify after each merge**: `npm run build` (or project's build command)
6. **Commit merge**: `git add <resolved-files> && git commit -m "Merge <branch> into main (conflict resolved: <summary>)"`
7. **Push once all merged**: `git push origin main`

### Merge Conflict Patterns (TypeScript/React)
- **Extra closing braces**: After removing a conflict block, check for duplicate `}` `}` — run build to catch.
- **Import conflicts**: Keep imports from the branch that matches current dependencies.
- **Component/hook conflicts**: Prefer the implementation that matches current data flow.

## Verification Gates
- **Build must pass**: `npm run build` before push
- **TypeScript clean**: No `tsc` errors
- **History clean**: `git rev-list --objects --all | grep -i "<large-file>"` returns empty
- **Remote sync**: `git status` shows "up to date with origin/main"

## References
- `references/git-filter-branch-recipes.md` — common filter-branch patterns
- `references/merge-conflict-patterns.md` — TypeScript/React specific conflict resolution patterns