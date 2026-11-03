# File Attributes & Metadata

## Full attribute snapshot

`Get File Attributes` (`GetFileAttributes(const FString& path)`) returns a `FFileToolManagerFileAttributes`:

| Field | Type | Meaning |
|---|---|---|
| `bExists` | bool | |
| `bIsReadOnly` | bool | |
| `bIsDirectory` | bool | |
| `FileSize` | int64 | In bytes (`-1`/unspecified for directories) |
| `CreationDate` | FDateTime | |
| `ModificationDate` | FDateTime | |
| `AccessDate` | FDateTime | |

Runs the safe-path check like everything else that touches a path, even though it's read-only, same as
`File Exists`/`Directory Exists`.

## Read-only

| Node | Signature |
|---|---|
| `Set File Read Only` | `SetFileReadOnly(const FString& path, bool bReadOnly)` |
| `Is File Read Only` | `IsFileReadOnly(const FString& path)` |

## Hidden

`Set File Hidden` (`SetFileHidden(const FString& path, bool bHidden)`):
- **Windows**: toggles the `FILE_ATTRIBUTE_HIDDEN` flag.
- **Mac/Linux**: renames the file to add/remove a leading `.` (the Unix convention most file managers
  treat as hidden, there's no separate hidden-attribute bit on these platforms).

## Size

| Node | Signature |
|---|---|
| `Get File Size` | `GetFileSize(const FString& path)` → `int64` bytes, `-1` if the file doesn't exist |
| `Get Directory Size` | `GetDirectorySize(const FString& path)` → `int64` bytes, recursive sum of every file inside |

Combine with the byte-unit converters `Octets To Mo` / `Octets To Go` / `Octets To To` (see
[Hardware & System Info](Hardware-and-System-Info)) to display these as MB/GB/TB.

## Symlinks

| Node | Signature | Returns |
|---|---|---|
| `Is Symlink` | `IsSymlink(const FString& path)` | `bool` |
| `Create Symlink` | `CreateSymlink(const FString& targetPath, const FString& linkPath, bool bTargetIsDirectory)` | `EFileToolManagerStatus` |
| `Resolve Symlink` | `ResolveSymlink(const FString& path)` | `FString` |

All paths are checked by [`Is Path Safe`](Safe-Paths-and-Security).

### Create Symlink

Creates `linkPath`, a link that points to `targetPath`. `targetPath` does not need to exist.

| Parameter | Meaning |
|---|---|
| `bTargetIsDirectory` | `true` if the target is a directory. Required on Windows, ignored on Mac and Linux. |

| Status | Meaning |
|---|---|
| `Success` | The link was created |
| `PathNotSafe` | `targetPath` or `linkPath` is rejected |
| `FunctionError` | `linkPath` already exists, or the link could not be created |

On Windows, creating a link requires Developer Mode (Windows Settings > For Developers) or Administrator
rights. Mac and Linux need no special rights.

```
CreateSymlink(ProjectDir + "SaveData/profile.json", ProjectDir + "SaveData/current_profile.json", false)
```

### Resolve Symlink

Returns the final path that a link points to, following chained links. Returns `""` if `path` is unsafe,
does not exist or cannot be resolved.

```
ResolveSymlink(ProjectDir + "SaveData/current_profile.json")  // -> ".../SaveData/profile.json"
```

### Is Symlink

Returns `true` if `path` is a symbolic link, `false` otherwise (including an unsafe path).
