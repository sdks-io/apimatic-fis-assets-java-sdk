
# Asset Look Up Result

Asset Lookup Result

## Structure

`AssetLookUpResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TotalCount` | `Integer` | Optional | Total count of assets available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | Integer getTotalCount() | setTotalCount(Integer totalCount) |
| `ItemsPerPage` | `Integer` | Optional | Number of items displayed per page.<br><br>**Constraints**: `>= 0`, `<= 100` | Integer getItemsPerPage() | setItemsPerPage(Integer itemsPerPage) |
| `TotalPages` | `Integer` | Optional | Total number of pages available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | Integer getTotalPages() | setTotalPages(Integer totalPages) |
| `PageNumber` | `Integer` | Optional | Current page number.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | Integer getPageNumber() | setPageNumber(Integer pageNumber) |
| `CountOnPage` | `Integer` | Optional | Number of assets on the current page.<br><br>**Constraints**: `>= 0`, `<= 2147483647` | Integer getCountOnPage() | setCountOnPage(Integer countOnPage) |
| `Assets` | [`List<Asset>`](../../doc/models/asset.md) | Optional | Asset list<br><br>**Constraints**: *Maximum Items*: `100` | List<Asset> getAssets() | setAssets(List<Asset> assets) |
| `Message` | `String` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "totalCount": 100,
  "itemsPerPage": 30,
  "totalPages": 300,
  "pageNumber": 1,
  "countOnPage": 30,
  "message": "This is a test"
}
```

