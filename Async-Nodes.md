# Async Nodes

Async nodes do the same work as their synchronous version without blocking the game. Use them for large
directories, many files or big archives. Their callbacks run on the game thread.

## Find / list files

Same parameters as the synchronous nodes of [Finding & Listing Files](Finding-and-Listing-Files), with a
`callback` instead of a return value. The callback receives an `FFileToolManagerResponse`, see
[Return Values & Errors](Return-Values-and-Errors).

- `Get Files In Dir Async`
- `Get Directories In Dir Async`
- `Get Files And Directories In Dir Async`
- `Find Files By Name And By Extension In Dir Async`
- `Find Files By Extension In Dir Async`
- `Find Files By Name In Dir Async`
- `Find Files By Extension Starting With In Dir Async`
- `Find Files By Name Starting With In Dir Async`

## Reading files

| Node | Notes |
|---|---|
| `Read File As String Async` | Same callback as above, the content is in `paths[0]`. |

## Copy, move and zip

| Node | Signature |
|---|---|
| `Copy Directory Async` | `CopyDirectoryAsync(oldPath, newPath, bOverwrite, progressCallback, completedCallback)` |
| `Move Directory Async` | `MoveDirectoryAsync(oldPath, newPath, completedCallback)` |
| `Zip Directory Async` | `ZipDirectoryAsync(directoryPath, zipPath, bOverwrite, progressCallback, completedCallback)` |
| `Unzip File Async` | `UnzipFileAsync(zipPath, destinationPath, bOverwrite, progressCallback, completedCallback)` |

- `progressCallback(float Percent, const FString& CurrentFile)`: called while the operation runs. `Percent`
  goes from `0` to `1`. `Move Directory Async` has no progress.
- `completedCallback(EFileToolManagerStatus Status)`: called once at the end.

See [Zip Archives](Zip-Archives) for the details of the zip nodes.

## Delegates

| Delegate | Signature | Used by |
|---|---|---|
| `FGetFromDirDelegate` | `(const FFileToolManagerResponse&)` | Find, list and read nodes |
| `FFileToolManagerProgressDelegate` | `(float Percent, const FString& CurrentFile)` | Copy and zip progress |
| `FFileToolManagerStatusDelegate` | `(EFileToolManagerStatus)` | Copy, move and zip completion |
