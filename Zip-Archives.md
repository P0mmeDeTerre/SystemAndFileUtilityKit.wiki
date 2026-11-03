# Zip Archives

| Node | Signature | Returns |
|---|---|---|
| `Zip Directory` | `ZipDirectory(const FString& directoryPath, const FString& zipPath, bool bOverwrite = true)` | `EFileToolManagerStatus` |
| `Unzip File` | `UnzipFile(const FString& zipPath, const FString& destinationPath, bool bOverwrite = true)` | `EFileToolManagerStatus` |
| `Zip Directory Async` | `ZipDirectoryAsync(directoryPath, zipPath, bOverwrite, progressCallback, completedCallback)` | See [Async Nodes](Async-Nodes) |
| `Unzip File Async` | `UnzipFileAsync(zipPath, destinationPath, bOverwrite, progressCallback, completedCallback)` | See [Async Nodes](Async-Nodes) |

Standard `.zip` files (deflate), compatible with 7-Zip, Explorer and Finder. Works in the Editor and in
packaged builds on Windows, Mac and Linux. There is no size limit for files or archives, and memory use
stays low whatever their size.

## Zip Directory

Zips everything under `directoryPath`, subfolders included, into `zipPath`. Entry names are relative to
`directoryPath` and keep accented characters. Missing folders of `zipPath` are created. The archive is
complete only on success: a failed run leaves no partial `.zip`.

`zipPath` must be outside `directoryPath`.

| Status | Meaning |
|---|---|
| `Success` | The archive was written |
| `PathNotSafe` | `directoryPath` or `zipPath` is rejected by [`Is Path Safe`](Safe-Paths-and-Security) |
| `DirectoryError` | `directoryPath` does not exist |
| `FunctionError` | `zipPath` exists and `bOverwrite` is `false`, `zipPath` is inside `directoryPath`, or reading or writing failed |

## Unzip File

Extracts `zipPath` into `destinationPath` and creates the folders. The CRC-32 of every file is verified.
With `bOverwrite` set to `false`, existing files are kept.

| Status | Meaning |
|---|---|
| `Success` | Everything was extracted |
| `PathNotSafe` | `zipPath` or `destinationPath` is rejected by `Is Path Safe`, or an entry was skipped (see below). The other entries are still extracted |
| `DirectoryError` | `zipPath` does not exist or cannot be read |
| `FunctionError` | Invalid or corrupt archive, CRC mismatch, unsupported feature, or write failure. A file that failed is deleted |

### Zip-slip protection

An entry is skipped, logged, and the node returns `PathNotSafe` when its name:
- contains `..`,
- starts with `/`,
- contains a drive letter (`:`),
- or resolves outside `destinationPath`.

## Async versions

- `progressCallback(Percent, CurrentFile)`: `Percent` goes from `0` to `1` and is based on the uncompressed size.
- `completedCallback(Status)`: same statuses as the synchronous nodes.

## Limitations

- Password-protected archives return `FunctionError`.
- Only stored and deflate entries are supported. Other methods (bzip2, LZMA...) return `FunctionError`.
- Permissions and modification dates are not restored on extraction.
- Empty folders are not stored when zipping.
- An Async run cannot be cancelled. Split archives are not supported.

## Example

```
Zip Directory(".../Saved/Logs", ".../Saved/Backups/logs.zip", true)  -> Success
Unzip File(".../Saved/Backups/logs.zip", ".../Saved/Restored", true) -> Success
```

To check a downloaded archive before extracting it, see [File Hashing & Integrity](File-Hashing-and-Integrity).
