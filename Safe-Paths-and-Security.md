# Safe Paths & Security

Every node that reads, writes, lists or deletes a file or directory checks its path with `Is Path Safe`
first. A rejected path returns `PathNotSafe` (or `false`, an empty value or `-1` for nodes without a status)
and the reason is written to the Output Log.

## `Is Path Safe` (`IsPathSafe`)

```
bool IsPathSafe(const FString& path)
```

Returns whether `path` is allowed, based on the **Safe Path** project setting (see
[Settings](Installation-and-Settings)):

- **Disabled**: always `true`.
- **Blacklist** (default): `true` unless `path` matches an entry of **Paths List**.
- **Whitelist**: `true` only if `path` matches an entry of **Paths List**.

If **Make Unreal Default Paths Safe** is enabled (default), any path under a built-in Unreal directory
(Project, Content, Saved, Engine...) is always safe. "Under" is checked on whole folder names, so
`<Project>Backup/` is not treated as part of the project.

The path is converted to a full absolute path before the check, so relative paths and `..` segments are
resolved first.

## `Are Paths Safe` (`ArePathsSafe`)

```
bool ArePathsSafe(const TArray<FString>& paths)
```

Returns `true` if every path of the array is safe.

## `Sanitize File Name` (`SanitizeFileName`)

```
FString SanitizeFileName(const FString& rawName)
```

Turns any string into a valid file *name* (not a path), identical on Windows, Mac and Linux:
- Replaces `? : & \ * " < > | % # @ ^ / '` and control characters with `_`.
- Removes trailing dots and spaces.
- Prefixes the reserved Windows names `CON`, `PRN`, `AUX`, `NUL`, `CLOCK$`, `COM1`-`COM9` and `LPT1`-`LPT9` with `_`.
- Returns `_` if the result is empty.

### Examples

```
SanitizeFileName("Player: John?")    -> "Player_ John_"
SanitizeFileName("../../evil")       -> ".._.._evil"
SanitizeFileName("CON")              -> "_CON"
SanitizeFileName("save...   ")       -> "save"
SanitizeFileName("player@email.com") -> "player_email.com"
SanitizeFileName("")                 -> "_"
```

## File name parameters

A node that takes a file or folder **name** separately from its **path** (`Create File`, `Create Ini File`,
`Rename File`, `Rename Directory`, the JSON writers...) rejects a name that is empty or contains `/`, `\`
or `..`, and returns `PathNotSafe`. The resulting path is then checked with `Is Path Safe` as well.

```
path = "C:/MyProject/Saved/"     <- safe
name = "../../../Windows/evil"   <- rejected: contains ".."
```

To accept free text as a name, pass it through `Sanitize File Name` first.
