# JSON Files

## Flat JSON

Key/value files without nested objects or arrays.

| Node | Signature | Notes |
|---|---|---|
| `Create JSON file From Map` | `CreateJsonFileFromMap(const FString& path, const FString& name, const TMap<FString,FString>& map)` → `bool` | Writes `path/name.json`. |
| `Create JSON file From String` | `CreateJsonFileFromString(const FString& path, const FString& name, const FString& json)` → `bool` | Writes `path/name.json` only if `json` is valid. |
| `Read JSON File As Map` | `ReadJsonFileAsMap(const FString& path)` → `TMap<FString,FString>` | Reads the top-level string values, other values are skipped. |
| `Is Valid Json` | `IsValidJson(const FString& json)` → `bool` | |

For nested JSON, use `Read File As String` and `Write String To File`
([Reading & Writing File Content](Reading-and-Writing-File-Content)), or the struct and object nodes below.

## JSON ↔ Struct / Object

Converts JSON to or from a Blueprint struct or object, nested fields included.

| Node | Signature | Notes |
|---|---|---|
| `Convert Struct To Json` | `ConvertStructToJson(struct, out FString)` → `bool` | Wildcard struct pin. All fields of the struct. |
| `Convert Json To Struct` | `ConvertJsonToStruct(FString json, struct)` → `bool` | Wildcard struct pin. Fills the connected struct. |
| `Convert Object To Json` | `ConvertObjectToJson(UObject* source)` → `FString` | Any object: Actor, component, SaveGame... |
| `Convert Json To Object` | `ConvertJsonToObject(UObject* target, const FString& json)` → `bool` | Fills an existing object. It does not spawn one. |

The object nodes only include properties marked `SaveGame`:

```cpp
UPROPERTY(BlueprintReadWrite, SaveGame)
FString PlayerName;
```

```
MyStruct -> Convert Struct To Json -> jsonString
jsonString -> Convert Json To Struct -> MyStruct

SpawnActor(MyActorClass) -> ConvertJsonToObject(spawnedActor, savedJson)
```

The struct nodes only work wired in a Blueprint graph, not called from C++.
