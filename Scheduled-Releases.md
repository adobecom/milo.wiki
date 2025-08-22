### Description

Our releases are automated but don't support specific release timing. There are multiple paths to release on a specific schedule, contributors decide on the best path.

**Notify #milo-dev at least 1 week in advance** for any scheduled release requests to ensure your target time goal is hit.

### Release Options

#### 1. Metadata/Project Flag (Recommended)
- **Use case**: Project-specific feature rollouts
- **Pros**: Safest, easiest to revert, authoring change only
- **Cons**: May not work for global rollouts requiring exact timing

#### 2. Stage Batch Hold (Recommended)
- **Use case**: Short delays (max 1 day)
- **Process**:
  1. Get PR approved and ready for stage
  2. Join stage batch day before release
  3. Request changes on PR to block auto-merge
  4. Remove change request and trigger merge at release time

#### 3. Side-track PR (...Last resort)
- **Use case**: Precise time critical releases that allow for no delay
- **Process**:
  1. Create separate PRs for stage and main
  2. Get all sign-offs (4/5) on both PRs 1+ week ahead
  3. Merge to stage hours before release (with change request to block auto-merge)
  4. Sanity test on stage (1-2 sign-offs)
  5. Have Milo core/Adobe admin merge directly to main at exact time