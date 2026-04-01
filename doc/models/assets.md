
# Assets

Assets

## Structure

`Assets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Assets` | [`List<Asset>`](../../doc/models/asset.md) | Optional | Asset list<br><br>**Constraints**: *Maximum Items*: `100` | List<Asset> getAssets() | setAssets(List<Asset> assets) |
| `Message` | `String` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "message": "This is a test",
  "assets": [
    {
      "assetId": 218,
      "issuerBorrowerId": 234,
      "issuerBorrowerName": "issuerBorrowerName4",
      "issuerCusip": "issuerCusip2",
      "issuerBloombergTicker": "issuerBloombergTicker2"
    },
    {
      "assetId": 218,
      "issuerBorrowerId": 234,
      "issuerBorrowerName": "issuerBorrowerName4",
      "issuerCusip": "issuerCusip2",
      "issuerBloombergTicker": "issuerBloombergTicker2"
    },
    {
      "assetId": 218,
      "issuerBorrowerId": 234,
      "issuerBorrowerName": "issuerBorrowerName4",
      "issuerCusip": "issuerCusip2",
      "issuerBloombergTicker": "issuerBloombergTicker2"
    }
  ]
}
```

