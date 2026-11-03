# Cleanup & Trash

All nodes on this page check their path with [`Is Path Safe`](Safe-Paths-and-Security).

## Trash

Sends a file or folder to the recycle bin instead of deleting it. For a permanent deletion, see
[Creating, Deleting, Moving & Renaming](Creating-Deleting-Moving-Renaming).

| Node | Signature | Returns |
|---|---|---|
| `Move File To Trash` | `MoveFileToTrash(const FString& path)` | `bool` |
| `Move Directory To Trash` | `MoveDirectoryToTrash(const FString& path)` | `bool` |

Both return `false` if the path is unsafe, does not exist, or the move failed. They never fall back to a
permanent deletion.

| Platform | Destination |
|---|---|
| Windows | Recycle Bin. Windows deletes the item permanently if it is too large for the Recycle Bin or on a drive without one (network share, some removable drives). |
| Mac | Trash |
| Linux | Home Trash. Files on another partition than the home folder return `false`. |

## Delete Files Older Than

| Node | Signature | Returns |
|---|---|---|
| `Delete Files Older Than` | `DeleteFilesOlderThan(const FString& path, float days, bool bRecursive)` | `int`: number of deleted files |

Deletes the files of `path` last modified more than `days` days ago. Folders are kept. Returns `0` if
`path` is unsafe or does not exist.

```
DeleteFilesOlderThan(GetSavedDir() + "Logs/", 14.0, true)
```

## Oldest & newest file

| Node | Signature | Returns |
|---|---|---|
| `Get Oldest File` | `GetOldestFile(const FString& path, bool bRecursive)` | Full path of the file modified the earliest |
| `Get Newest File` | `GetNewestFile(const FString& path, bool bRecursive)` | Full path of the file modified the latest |

Both return `""` if the directory is unsafe, does not exist or has no file.
