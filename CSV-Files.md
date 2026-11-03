# CSV Files

Cells are separated by a comma by default (configurable). Cells containing the delimiter, quotes or line
breaks are quoted.

| Node | Signature | Notes |
|---|---|---|
| `Parse Csv Line` | `ParseCsvLine(const FString& line, const FString& delimiter = ",")` → `TArray<FString>` | Splits one line into cells. |
| `Join Csv Line` | `JoinCsvLine(const TArray<FString>& cells, const FString& delimiter = ",")` → `FString` | Builds one line from cells. |
| `Read Csv File` | `ReadCsvFile(const FString& path)` → `FFileToolManagerResponse` | `paths` holds one line per row. |
| `Write Csv File` | `WriteCsvFile(const FString& path, const TArray<FString>& rows)` → `EFileToolManagerStatus` | Writes one line per entry of `rows`. |

`Read Csv File` and `Write Csv File` work on whole lines: use `Parse Csv Line` and `Join Csv Line` on each row.

```
Rows = ReadCsvFile(path).paths
ForEach Rows -> Cells = ParseCsvLine(Row)
```

## Csv ↔ Struct

Converts one CSV row to or from a Blueprint struct. Each column header is matched to the struct property
with the same name.

| Node | Signature | Notes |
|---|---|---|
| `Convert Csv Row To Struct` | `ConvertCsvRowToStruct(TArray<FString> headers, TArray<FString> values, struct)` → `bool` | Wildcard struct pin. `false` if `headers` and `values` have different lengths. Unknown headers are ignored. |
| `Convert Struct To Csv Row` | `ConvertStructToCsvRow(TArray<FString> headers, struct, out TArray<FString> values)` → `bool` | Wildcard struct pin. One cell per header, empty if the struct has no such property. |

```
struct FHighScoreRow { FString PlayerName; int32 Score; };

Headers = ParseCsvLine(Rows[0])            // ["PlayerName", "Score"]
ForEach Rows[1..] as Row:
    Values = ParseCsvLine(Row)
    ConvertCsvRowToStruct(Headers, Values, OutRow)

ConvertStructToCsvRow(Headers, MyRow, OutValues)
WriteCsvFile(path, [JoinCsvLine(Headers), JoinCsvLine(OutValues)])
```
