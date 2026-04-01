
# Asset Delete Request

Delete Asset Request

## Structure

`AssetDeleteRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RequestId` | `int` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | int getRequestId() | setRequestId(int requestId) |
| `Comments` | `String` | Optional | Comments<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` | String getComments() | setComments(String comments) |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "comments": "This is a test."
}
```

