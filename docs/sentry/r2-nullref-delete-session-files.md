# R2StorageService NullReferenceException on empty list responses

Sentry-driven production bug fix. Outside Phase 5 scope.

Date: 2026-12-13. Branch: `transval`, HEAD `c8be5f0`. Not committed.

## Root cause

Sentry stack:

```
System.ArgumentNullException: Value cannot be null. (Parameter 'source')
  at Enumerable.Select<TSource, TResult>(IEnumerable<TSource> source, ...)
  at R2StorageService.DeleteSessionFilesAsync(...)
    in Services/Storage/R2StorageService.cs:line 874
```

The AWS SDK for .NET returns `null`, not an empty list, for `ListObjectsV2Response.S3Objects` when the prefix matches no objects. Any `.Where`, `.Select` or `.Count` on it throws.

File: `src/Modules/ToolboxTalks/QuantumBuild.Modules.ToolboxTalks.Infrastructure/Services/Storage/R2StorageService.cs`

| Line at HEAD | Method | Unguarded access | On failure |
|---|---|---|---|
| 446 | `DeleteToolboxTalkFilesAsync` | `.Where(...).Select(...)` | logs and **rethrows** |
| 579 | `DeleteFilesByFolderAsync` | `.Where(...).Select(...)` | logs and **rethrows** |
| 632 | `DeleteAllTenantFilesAsync` | `.Count`, then `.Where(...).Select(...)` | logs and **rethrows** |
| 874 | `DeleteSessionFilesAsync` (caught by Sentry) | `.Select(...)` | logs and continues |

It occurs when cleanup runs against a prefix that holds no objects, for example a second cleanup of the same session.

**Correction to the original diagnosis:** the catch-log-and-continue behaviour applies only to `DeleteSessionFilesAsync`. There the parent operation is unaffected. The other three methods rethrow, so before this fix an empty listing would have surfaced as an error to their callers. The guards cover both cases. The catch blocks were not changed.

## In-scope work

Line numbers are after the change.

- Line 446: `(response.S3Objects ?? [])`
- Line 579: `(response.S3Objects ?? [])`
- Line 632: `var s3Objects = response.S3Objects ?? [];`. This guard also protects the `.Count == 0` break condition, as well as the `.Where`/`.Select` after it. Break behaviour is unchanged.
- Line 875: `(response.S3Objects ?? [])`
- Created the `docs/sentry/` directory for Sentry-driven fixes. File naming: `<area>-<short-issue-description>.md`.
- Added BACKLOG entry `### 43 - R2StorageService list-based deletes do not paginate` at `BACKLOG.md:2802` (P3, `[Engineering]`, Open). It cites lines 437, 571 and 867.

The BACKLOG entry adds one point to the requested text. The two talk-delete methods list a tenant-wide (or tenant plus folder) prefix and filter by talk afterwards. The 1000-object limit therefore applies to everything under that prefix, not to one talk's files.

## Verification results

### Tests

Baseline at HEAD, run before any source edit (exit code 0):

```
Passed!  - Failed:     0, Passed:   388, Skipped:     0, Total:   388, Duration: 2 s - QuantumBuild.Tests.Unit.dll (net9.0)
Passed!  - Failed:     0, Passed:   832, Skipped:     0, Total:   832, Duration: 7 m 13 s - QuantumBuild.Tests.Integration.dll (net9.0)
```

With the change (exit code 0):

```
Passed!  - Failed:     0, Passed:   388, Skipped:     0, Total:   388, Duration: 3 s - QuantumBuild.Tests.Unit.dll (net9.0)
Passed!  - Failed:     0, Passed:   832, Skipped:     0, Total:   832, Duration: 7 m 35 s - QuantumBuild.Tests.Integration.dll (net9.0)
```

`git stash` was not used for the baseline: the source was still at HEAD, and the only modified tracked files were IDE `.lscache` files.

No test was added for the empty-listing case, as agreed. The passing runs show no regression, not that the null path was exercised.

### Build

`dotnet build QuantumBuild.sln --no-incremental`, with the source file stashed and then restored:

| | Errors | Warnings |
|---|---|---|
| HEAD | 0 | 19 |
| With change | 0 | 19 |

The de-duplicated warning lists (line numbers ignored) are identical. None refer to `R2StorageService`.

### Grep

`S3Objects` / `?? []` in `R2StorageService.cs`:

```
446:            var keysToDelete = (response.S3Objects ?? [])
579:            var keysToDelete = (response.S3Objects ?? [])
632:                var s3Objects = response.S3Objects ?? [];
875:            var keysToDelete = (response.S3Objects ?? [])
```

Every `response.S3Objects` access is guarded. A search of `src` and `tests` before the change found no access in any other file.

`ListObjectsV2Async`, `paginate` and `1000 objects` all match in entry 43 of `BACKLOG.md`.

### Files

- `docs/sentry/` exists.
- `docs/sentry/r2-nullref-delete-session-files.md` exists.

## Sentry issue

Session ID `749bc95a-8c38-4f14-827a-bcd158e201ba` (from the original stack trace). After this fix deploys, confirm the issue stops firing in Sentry.
