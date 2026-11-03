# OS Dialogs, Clipboard & Environment

## File explorer & dialogs

| Node | Signature | Notes |
|---|---|---|
| `Open File Explorer` | `OpenFileExplorer(const FString& path)` | Opens the OS file browser at `path`. Checked by [`Is Path Safe`](Safe-Paths-and-Security). |
| `Open File Dialog` | `OpenFileDialog(DialogTitle, DefaultPath, const TMap<FString,FString>& Types, bAllowMultipleType = true, bAllowMultipleSelection = false)` | `paths` holds the selected files. |
| `Open Directory Dialog` | `OpenDirectoryDialog(DialogTitle, DefaultPath)` | `paths[0]` holds the selected directory. |
| `Save File Dialog` | `SaveFileDialog(dialogTitle, defaultPath, defaultFileName, fileContent)` | Writes `fileContent` to the chosen file. The chosen path is checked by `Is Path Safe`. |

The dialogs block the game thread until they close and have no Async version.

`Types` maps a filter name to wildcard patterns separated by `;`:

```
Types = {
  "Save Files": "*.sav",
  "Images":     "*.png;*.jpg;*.jpeg",
  "All Files":  "*.*"
}
```

`Result` (`EFileToolManagerDialogResult`):

| Value | Meaning |
|---|---|
| `Success` | A file or directory was picked (and written, for `Save File Dialog`) |
| `ApiUnavailable` | The platform has no native dialog (Linux) |
| `CancelledOrFailed` | The dialog was cancelled or could not be opened, or `Save File Dialog` could not write the file (unsafe path, disk error) |

The dialogs are available on Windows and Mac, not on Linux.

## File clipboard

Copies file references, like Ctrl+C on a file in the file manager. For plain text, use Unreal's
`Copy to Clipboard` / `Paste from Clipboard`.

| Node | Signature | Notes |
|---|---|---|
| `Copy Files To Clipboard` | `CopyFilesToClipboard(const TArray<FString>& paths)` → `bool` | Windows and Mac. Every path is checked by `Is Path Safe`. |
| `Get Files From Clipboard` | `GetFilesFromClipboard()` → `TArray<FString>` | Windows and Mac. |

Not available on Linux.

## Environment variables

| Node | Signature |
|---|---|
| `Get Environment Variable` | `GetEnvironmentVariable(const FString& name)` → `FString` |
| `Set Environment Variable` | `SetEnvironmentVariable(const FString& name, const FString& value)` |
