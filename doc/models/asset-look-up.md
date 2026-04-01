
# Asset Look Up

Asset Look up model

## Structure

`AssetLookUp`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SearchIdentifier` | `String` | Required | Search Identifier<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` | String getSearchIdentifier() | setSearchIdentifier(String searchIdentifier) |
| `SearchValue` | `String` | Required | Search Value<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `2147483647` | String getSearchValue() | setSearchValue(String searchValue) |
| `PageNumber` | `int` | Required | Page Number for pagination<br><br>**Constraints**: `>= 1`, `<= 2147483647` | int getPageNumber() | setPageNumber(int pageNumber) |
| `AsOfDate` | `LocalDate` | Optional | As of Date for filtering results | LocalDate getAsOfDate() | setAsOfDate(LocalDate asOfDate) |
| `AssetType` | `String` | Optional | Type of the Asset<br><br>**Constraints**: *Maximum Length*: `1000` | String getAssetType() | setAssetType(String assetType) |
| `SubAssetType` | `String` | Optional | Subtype of the Asset<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `100` | String getSubAssetType() | setSubAssetType(String subAssetType) |

## Example (as JSON)

```json
{
  "searchIdentifier": "CUSIP Number",
  "searchValue": "12345ABC",
  "pageNumber": 1,
  "asOfDate": "2025-05-25",
  "assetType": "Facility",
  "subAssetType": "Term Loan"
}
```

