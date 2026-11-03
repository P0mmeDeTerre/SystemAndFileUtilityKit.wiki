# XML Files

## Validation

| Node | Signature |
|---|---|
| `Is Valid Xml File` | `IsValidXmlFile(const FString& path)` → `bool` |

The `<?xml ...?>` declaration must be on its own line, before the root element. A file with the declaration
and the root element on the same line is reported invalid.

## Xml File ↔ Struct

Converts an XML file to or from a Blueprint struct: one child element per property, matched by tag name.

| Node | Signature | Notes |
|---|---|---|
| `Convert Xml File To Struct` | `ConvertXmlFileToStruct(FString path, struct)` → `bool` | Wildcard struct pin. Unknown elements are ignored, properties without element keep their value. |
| `Convert Struct To Xml File` | `ConvertStructToXmlFile(FString path, FString rootTag, struct)` → `bool` | Wildcard struct pin. `rootTag` is the root element name: letters, digits, `_`, `-`, `.`, not starting with a digit. Otherwise nothing is written and the node returns `false`. |

```
struct FPlayerSave { FString PlayerName; int32 Level; float PlayTime; };

ConvertStructToXmlFile(SaveDir + "player.xml", "PlayerSave", MyPlayerSave)
```

writes:

```xml
<PlayerSave>
	<PlayerName>Player1</PlayerName>
	<Level>12</Level>
	<PlayTime>325.4</PlayTime>
</PlayerSave>
```

```
ConvertXmlFileToStruct(SaveDir + "player.xml", OutPlayerSave)
```
