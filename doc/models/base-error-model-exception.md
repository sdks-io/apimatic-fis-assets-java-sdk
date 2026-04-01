
# Base Error Model Exception

Base Error Model

*This model accepts additional fields of type Object.*

## Structure

`BaseErrorModelException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Optional | Type<br><br>**Constraints**: *Maximum Length*: `100` | String getType() | setType(String type) |
| `Title` | `String` | Optional | Title<br><br>**Constraints**: *Maximum Length*: `100` | String getTitle() | setTitle(String title) |
| `Details` | [`List<ValidationErrorModel>`](../../doc/models/validation-error-model.md) | Optional | Details<br><br>**Constraints**: *Maximum Items*: `200` | List<ValidationErrorModel> getDetails() | setDetails(List<ValidationErrorModel> details) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "urn:fisglobal:api:error",
  "title": "Unprocessable request",
  "details": [
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    },
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

