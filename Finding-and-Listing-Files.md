# Finding & Listing Files

All nodes return an `FFileToolManagerResponse` (see [Return Values & Errors](Return-Values-and-Errors)):

| Field | Meaning |
|---|---|
| `status` | `Success`, `DirectoryError` (the directory does not exist) or `PathNotSafe` |
| `paths` | The results. Empty if `status` is not `Success` |
| `errorMessage` | The reason of the failure |

## Common parameters

| Parameter | Meaning |
|---|---|
| `path` | The directory to search. Checked by [`Is Path Safe`](Safe-Paths-and-Security) |
| `EPathType type` | `Absolute`: `path` joined with each result. `Relative`: each result relative to `path`, without a leading `/` |
| `bool recursive` | Also search the subdirectories |
| `int32 recursiveCount` | Number of subdirectory levels to search when `recursive` is `true`. `0` searches `path` only, `-1` returns nothing. For unlimited depth use a large value such as `2147483647` |

```
GetFilesInDir("C:/MyProject/Saved/Mods/", Absolute, true, 1) -> ["C:/MyProject/Saved/Mods/Skins/red.pak"]
GetFilesInDir("C:/MyProject/Saved/Mods/", Relative, true, 1) -> ["Skins/red.pak"]
```

## Listing

| Node | Signature | Returns |
|---|---|---|
| `Get Files In Dir` | `GetFilesInDir(path, type, recursive, recursiveCount)` | Files |
| `Get Directories In Dir` | `GetDirectoriesInDir(path, type, recursive, recursiveCount)` | Directories |
| `Get Files And Directories In Dir` | `GetFilesAndDirectoriesInDir(path, type, recursive, recursiveCount)` | Both |

## Finding

`name` is the file name without its extension, `extension` is written without the dot.

| Node | Signature | Matches |
|---|---|---|
| `Find Files By Name In Dir` | `FindFilesByNameInDir(path, name, ...)` | The exact name |
| `Find Files By Name Starting With In Dir` | `FindFilesByNameStartingWithInDir(path, name, ...)` | Names starting with `name` |
| `Find Files By Extension In Dir` | `FindFilesByExtensionInDir(path, extension, ...)` | The exact extension |
| `Find Files By Extension Starting With In Dir` | `FindFilesByExtensionStartingWithInDir(path, extension, ...)` | Extensions starting with `extension` |
| `Find Files By Name And Extension In Dir` | `FindFilesByNameAndByExtensionInDir(path, name, nameType, extension, extensionType, ...)` | See below |

`...` stands for the common parameters.

`nameType` and `extensionType` (`EFindingName`) choose how each value is compared: `All` (ignores the
value), `Starts With`, `Ends With` or `Contains`.

```
name = "player", nameType = Contains, extension = "sav", extensionType = All
-> every file whose name contains "player", with any extension
```

## Get Paths Of Files In Dir

`GetPathsOfFilesInDir(const FString& path, bool recursive = false)` returns the full paths of the files as a
`TArray<FString>`. It returns an empty array on failure and gives no error. Prefer `Get Files In Dir`.

## Async versions

`Get` and `Find` nodes have an Async version, see [Async Nodes](Async-Nodes).
