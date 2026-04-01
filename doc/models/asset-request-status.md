
# Asset Request Status

Asset Request Status

## Structure

`AssetRequestStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `String` | Optional | Status of the asset request<br><br>**Constraints**: *Maximum Length*: `10` | String getStatus() | setStatus(String status) |
| `AssetId` | `Integer` | Optional | ID of the associated asset<br><br>**Constraints**: `>= 0`, `<= 2147483647` | Integer getAssetId() | setAssetId(Integer assetId) |
| `Comments` | `String` | Optional | Comments related to the asset request<br><br>**Constraints**: *Maximum Length*: `1000` | String getComments() | setComments(String comments) |
| `IssuerId` | `Integer` | Optional | ID of the issuer<br><br>**Constraints**: `>= 0`, `<= 2147483647` | Integer getIssuerId() | setIssuerId(Integer issuerId) |
| `RequestId` | `Integer` | Optional | ID of the asset request (ignored in XML serialization)<br><br>**Constraints**: `>= 0`, `<= 2147483647` | Integer getRequestId() | setRequestId(Integer requestId) |
| `Message` | `String` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "status": "Pending",
  "assetId": 12345,
  "comments": "This is a test.",
  "issuerId": 123244,
  "requestId": 123244,
  "message": "This is a test"
}
```

