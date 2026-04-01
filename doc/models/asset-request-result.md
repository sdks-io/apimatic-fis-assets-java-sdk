
# Asset Request Result

Asset Request Result

## Structure

`AssetRequestResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RequestId` | `Integer` | Optional | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` | Integer getRequestId() | setRequestId(Integer requestId) |
| `Message` | `String` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "requestId": 123245,
  "message": "This is a test"
}
```

