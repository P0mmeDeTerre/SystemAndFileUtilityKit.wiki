# File Hashing & Integrity

| Node | Signature | Returns |
|---|---|---|
| `Get File Hash MD5` | `GetFileHashMD5(const FString& path)` | Lowercase hex MD5 string, or `""` if the file doesn't exist |
| `Get File Hash SHA1` | `GetFileHashSHA1(const FString& path)` | Uppercase hex SHA1 string, or `""` if the file doesn't exist |
| `Are Files Identical` | `AreFilesIdentical(const FString& pathA, const FString& pathB)` | `bool` |

`Are Files Identical` first compares file sizes (cheap early-out), then falls back to a full MD5
comparison of both files if the sizes match.

Both hashes are **streamed** in 256 KB blocks, so hashing a multi-gigabyte file (a mod, a build) uses a few
hundred kilobytes of memory, never the whole file.

## Use cases

- **Verifying a download**: compare `Get File Hash MD5` against a known-good hash before trusting a
  downloaded mod/DLC/patch file.
- **Deduplication**: `Are Files Identical` to detect duplicate save files, cached assets, etc.
- **Cache invalidation**: hash a source file and compare against a stored hash to decide whether to
  regenerate a derived asset.

MD5 and SHA1 are both intended for **integrity checking, not security** (detecting accidental
corruption or verifying a known-good copy), neither is collision-resistant enough to be trusted against
a deliberately malicious actor trying to forge a matching hash.
