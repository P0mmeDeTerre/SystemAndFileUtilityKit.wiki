# Reading & Writing File Content

## Reading

| Node | Signature | Returns |
|---|---|---|
| `Read File As String` | `ReadFileAsString(const FString& path)` | `FFileToolManagerResponse`, `paths[0]` holds the file content, `status` tells whether the read worked (see below). |
| `Read File As String Array` | `ReadFileAsStringArray(const FString& path)` | `FFileToolManagerResponse`, `paths` holds one entry per line. |
| `Read File As Bytes` | `ReadFileAsBytes(const FString& path, TArray<uint8>& outBytes)` | `bool` success + an output byte array pin. |
| `Read File As String Async` | Latent version of `Read File As String` | Same response, delivered via callback without blocking the game thread. |

`FFileToolManagerResponse::status` for these functions (see [Return Values & Errors](Return-Values-and-Errors)):
`Success`; `DirectoryError` = the file does not exist; `PathNotSafe`; `FunctionError` = read failed for
another reason (the file exists and the path is safe, but Unreal's own file-load call failed). On any
failure `paths` is empty and `errorMessage` says why.

## Writing

| Node | Signature | Notes |
|---|---|---|
| `Write String To File` | `WriteStringToFile(const FString& path, const FString& content, bool bAppend = false, EFileEncoding encoding = Auto)` | Creates or overwrites `path` (or appends if `bAppend` is true). The parent directory must already exist. |
| `Append String To File` | `AppendStringToFile(const FString& path, const FString& content)` | Shorthand for `Write String To File` with `bAppend = true`. |
| `Write Bytes To File` | `WriteBytesToFile(const FString& path, const TArray<uint8>& bytes)` | |

Both writers return `EFileToolManagerStatus` (`Success` / `PathNotSafe` / `DirectoryError` if the
parent directory doesn't exist / `FunctionError`).

## Encoding

`EFileEncoding` (used by `Create File` too): `Auto` (auto-detect on read / ANSI-or-UTF8 heuristic on
write), `ANSI`, `Unicode` (UTF-16), `UTF-8`, `UTF-8 Without BOM`.

## Related pages

- For CSV specifically, see [`Read Csv File`/`Write Csv File`](CSV-Files), thin
  wrappers around these same functions that also handle quoted-cell splitting/joining.
- For very large files where you don't want to block the game thread, see
  [Async Nodes](Async-Nodes).
