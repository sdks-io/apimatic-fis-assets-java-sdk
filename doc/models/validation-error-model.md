
# Validation Error Model

Validation Error Model

## Structure

`ValidationErrorModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `Integer` | Optional | Code<br><br>**Constraints**: `>= 1`, `<= 2147483647` | Integer getCode() | setCode(Integer code) |
| `Field` | `String` | Optional | Field<br><br>**Constraints**: *Maximum Length*: `100` | String getField() | setField(String field) |
| `Message` | `String` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "code": 1001,
  "field": "FieldA",
  "message": "This field is required."
}
```

