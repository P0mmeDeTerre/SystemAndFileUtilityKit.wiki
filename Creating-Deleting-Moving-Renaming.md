# Creating, Deleting, Moving & Renaming

All nodes check their paths with [`Is Path Safe`](Safe-Paths-and-Security) and return an
`EFileToolManagerStatus` (see [Return Values & Errors](Return-Values-and-Errors)), except the existence checks.

| Status | Meaning |
|---|---|
| `PathNotSafe` | A path or a file name is rejected |
| `DirectoryError` | The source, or the directory to write into, does not exist |
| `FunctionError` | The operation failed |

## Creating

| Node | Signature | Notes |
|---|---|---|
| `Create File` | `CreateFile(const FString& name, const FString& extension, const FString& path, EFileEncoding encoding = Auto)` | Creates `path/name.extension`, an empty file. `extension` has no dot. `path` must exist. An existing file with the same name is replaced. |
| `Create Folder` | `CreateFolder(const FString& path)` | Creates one folder. Its parent must exist. `DirectoryError` if the folder already exists. |

To create Ini, JSON, XML and CSV files, see [Ini Files](Ini-Files), [JSON Files](JSON-Files),
[XML Files](XML-Files) and [CSV Files](CSV-Files).

## Deleting

| Node | Signature | Notes |
|---|---|---|
| `Delete File` | `DeleteFile(const FString& path)` | Permanent. |
| `Delete Directory` | `DeleteDirectory(const FString& path)` | Deletes the folder and its content. Permanent. |
| `Delete Directory Content` | `DeleteDirectoryContent(const FString& path)` | Deletes the content and keeps the folder. If an entry cannot be deleted, the others are still deleted and the node returns `FunctionError`. |

For the recycle bin and deletion by age, see [Cleanup & Trash](Cleanup-and-Trash).

## Files

| Node | Signature | Notes |
|---|---|---|
| `Copy File` | `CopyFile(const FString& oldPath, const FString& newPath)` | The destination directory must exist. An existing file is overwritten. |
| `Move File` | `MoveFile(const FString& oldPath, const FString& newPath)` | Creates the missing destination directories. On Windows, `FunctionError` if the destination file exists. |
| `Rename File` | `RenameFile(const FString& path, const FString& newName)` | `newName` is a name, not a path: the file stays in its folder. |

## Directories

| Node | Signature | Notes |
|---|---|---|
| `Copy Directory` | `CopyDirectory(const FString& oldPath, const FString& newPath, bool bOverwrite = false)` | Creates the destination folders. With `bOverwrite` disabled, existing files are kept. If a file cannot be copied, the others are still copied and the node returns `FunctionError`. |
| `Move Directory` | `MoveDirectory(const FString& oldPath, const FString& newPath)` | The source is deleted only after everything was copied. If the copy is incomplete, the source is kept and the node returns `FunctionError`. |
| `Rename Directory` | `RenameDirectory(const FString& path, const FString& newName)` | `newName` is a name, not a path. `path` can end with `/`. |

A destination equal to the source or inside it returns `FunctionError`.

`Copy Directory Async` and `Move Directory Async` are described in [Async Nodes](Async-Nodes).

## Existence checks

| Node | Signature | Notes |
|---|---|---|
| `File Exists` | `FileExists(const FString& path)` | `false` for an unsafe path. |
| `Directory Exists` | `DirectoryExists(const FString& path)` | `false` for an unsafe path. |
| `Is Directory Empty` | `IsDirectoryEmpty(const FString& path)` | `false` if the directory does not exist or the path is unsafe. |
