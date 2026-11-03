# Directory Watcher

Watches a folder and calls a callback when a file or subdirectory inside it is added, removed or modified.
Works on Windows, Mac and Linux, in the Editor and in packaged builds. The callback runs on the game thread.

## Starting and stopping

| Node | Signature |
|---|---|
| `Start Watching Directory` | `StartWatchingDirectory(const FString& path, bool bWatchSubtree, FFileToolManagerWatchDelegate callback)` → `int32 WatcherId` |
| `Stop Watching Directory` | `StopWatchingDirectory(int32 WatcherId)` → `bool` |

- `path` is checked by [`Is Path Safe`](Safe-Paths-and-Security) and must be an existing directory. Otherwise `WatcherId` is `-1`.
- `bWatchSubtree`: also report changes in nested subdirectories.

> ⚠️ **Linux**: the system does not watch subdirectories by itself, each one is watched separately.
> - Files created in a new folder right after it appears may not be reported.
> - If the number of folders exceeds the system limit (`fs.inotify.max_user_watches`), the folders beyond the limit are not watched.
`callback` receives an `FFileToolManagerFileChangeEvent`:

| Field | Type | Meaning |
|---|---|---|
| `Path` | FString | The file or directory that changed |
| `ChangeType` | `EFileToolManagerFileChangeType` | `Added`, `Removed` or `Modified` |

## Pausing, resuming, listing

| Node | Signature | Notes |
|---|---|---|
| `Pause Watcher` | `PauseWatcher(int32 WatcherId)` → `bool` | Stops the events. |
| `Resume Watcher` | `ResumeWatcher(int32 WatcherId)` → `bool` | Restarts with the same path, callback and subtree setting. |
| `Get Active Watchers` | `GetActiveWatchers()` → `TArray<int32>` | Ids of the watchers that are not paused. |

A paused watcher is kept until `Stop Watching Directory`.

## Example

```
OnBeginPlay:
  WatcherId = StartWatchingDirectory(GetSavedDir() + "Mods/", true, OnModFolderChanged)

OnModFolderChanged(Event):
  Switch on Event.ChangeType
    Added / Removed -> reload mod list

OnEndPlay:
  StopWatchingDirectory(WatcherId)
```
