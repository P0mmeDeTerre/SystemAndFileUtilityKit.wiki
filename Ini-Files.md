# Ini Files

| Node | Signature | Returns |
|---|---|---|
| `Create Ini File` | `CreateIniFile(const FString& path, const FString& name, const TMap<FString,FString>& map)` | `EFileToolManagerStatus` |
| `Read Ini File` | `ReadIniFile(const FString& path)` | `TMap<FString,FString>` |
| `Set Ini Value` | `SetIniValue(const FString& path, const FString& key, const FString& value)` | `EFileToolManagerStatus` |
| `Get Ini Value` | `GetIniValue(const FString& path, const FString& key, const FString& defaultValue)` | `FString` |

`Create Ini File` and `Set Ini Value` return `PathNotSafe`, `DirectoryError` (the directory does not exist)
or `FunctionError` (the file could not be written). Section and key names cannot contain `[`, `]`, `=` or
line breaks: the call returns `FunctionError`.

## Key format

A key is `"Section.Key"`, for example `"Graphics.Resolution"`. A key without `.` goes in the `Default`
section.

```
CreateIniFile(SaveDir, "settings", { "Graphics.Resolution": "1920x1080", "Audio.MasterVolume": "0.8", "FirstLaunch": "true" })
```

writes:

```ini
[Graphics]
Resolution=1920x1080

[Audio]
MasterVolume=0.8

[Default]
FirstLaunch=true
```

`Read Ini File` returns every key of every section in the same `"Section.Key"` form:

```
{ "Graphics.Resolution": "1920x1080", "Audio.MasterVolume": "0.8", "Default.FirstLaunch": "true" }
```

```
GetIniValue(SaveDir + "settings.ini", "Graphics.Resolution", "1280x720")  // -> "1920x1080"
```

## Ini ↔ Struct

Converts an ini section to or from a Blueprint struct. Each property is matched to the key with the same
name. All property types work: numbers, bools, vectors, arrays, nested structs.

| Node | Signature | Notes |
|---|---|---|
| `Convert Ini Section To Struct` | `ConvertIniSectionToStruct(FString path, FString section, struct)` → `bool` | Wildcard struct pin. Unknown keys are ignored, properties without key keep their value. |
| `Convert Struct To Ini Section` | `ConvertStructToIniSection(FString path, FString section, struct)` → `bool` | Wildcard struct pin. Only this section is changed, the others stay as they are. |

```
struct FGraphicsSettings { int32 ResolutionX; int32 ResolutionY; bool bFullscreen; };

ConvertStructToIniSection(SaveDir + "settings.ini", "Graphics", MyGraphicsSettings)
ConvertIniSectionToStruct(SaveDir + "settings.ini", "Graphics", OutGraphicsSettings)
```
