# Git filter-branch Recipes

## Remove a Single File from All History
```bash
# Remove specific file
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch path/to/large-file.zip' \
  --prune-empty --tag-name-filter cat -- --all
```

## Remove Files Matching Pattern
```bash
# Remove all .zip files
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch *.zip' \
  --prune-empty --tag-name-filter cat -- --all
```

## Remove Directory from History
```bash
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch -r path/to/dir' \
  --prune-empty --tag-name-filter cat -- --all
```

## Post-Rewrite Cleanup
```bash
# Remove original refs backup (after verifying push succeeded)
git update-ref -d refs/original/refs/heads/main

# Aggressive garbage collection
git gc --prune=now --aggressive
```

## Verify Complete Removal
```bash
# Should return nothing
git rev-list --objects --all | grep -i "filename"

# Verify object count dropped
git count-objects -vH
```