# Return Values & Errors

Every node that can fail reports why through the same enum.

## `EFileToolManagerStatus`

| Value | Meaning |
|---|---|
| `Success` | The operation did what was asked |
| `DirectoryError` | The file or directory involved doesn't exist (or already exists, for `Create Folder`). Shown as *Directory / File Error* |
| `PathNotSafe` | A path (or a file name such as `../x`) was rejected by [`Is Path Safe`](Safe-Paths-and-Security) |
| `FunctionError` | The call was valid and allowed, but the operation itself failed (disk error, read-only file, corrupt archive...) |

Nodes that only perform an action (`Create File`, `Delete Directory`, `Copy File`, `Zip Directory`, ...)
return this enum directly.

## `FFileToolManagerResponse`

Nodes that also return data (`Get/Find ... In Dir`, `Read File As String`, `Read File As String Array`,
`Read Csv File`, and their Async versions) return this struct:

| Field | Type | Meaning |
|---|---|---|
| `status` | `EFileToolManagerStatus` | The outcome. Check it first |
| `paths` | `TArray<FString>` | The data: file/directory paths, the lines of a file, or the file content in `paths[0]` for `Read File As String`. **Empty when `status` is not `Success`** |
| `errorMessage` | `FString` | A readable reason when `status` is not `Success` (it is also written to the Output Log). Empty on success |

In C++ you can also call `Response.IsSuccess()`.

```
Response = GetFilesInDir("C:/Missing/", Absolute, false, 0)
Response.status        -> DirectoryError
Response.paths         -> []
Response.errorMessage  -> "Directory does not exist"
```
