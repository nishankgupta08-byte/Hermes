# Merge Conflict Patterns for TypeScript/React

## Common Patterns

### 1. Duplicate Closing Braces After Block Removal
**Symptom**: `} }` on consecutive lines, TypeScript error "Declaration or statement expected"
**Cause**: Removed conflict markers but left both the original and incoming function/component closing braces
**Fix**: Keep exactly one closing brace for each opening

### 2. Import Statement Conflicts
**Pattern**:
```typescript
<<<<<<< HEAD
import { oldApi } from '@/lib/old';
=======
import { newApi } from '@/lib/new';
>>>>>>> feature/new-impl
```
**Resolution**: Keep imports matching current dependencies. If old API removed, use new imports.

### 3. Component/Implementation Conflicts
**Pattern**: Entire component/function implementations differ
**Resolution**: Choose implementation matching current data architecture:
- Local-first architecture → prefer local file handling over API calls
- Type-safe implementation → prefer typed version
- Simpler implementation → prefer fewer dependencies

### 4. Type Definition Conflicts
**Pattern**: Same interface/type defined differently
**Resolution**: Merge fields, prefer stricter types, remove deprecated fields

## Verification
- Run `npm run build` after each conflict resolution
- Check `tsc --noEmit` for type errors
- Search for remaining markers: `grep -rn "<<<<<<<" .`