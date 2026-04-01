
# Search Identifiers

Base Model

## Structure

`SearchIdentifiers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SearchIdentifiers` | `List<String>` | Optional | Search Identifiers used to look up assets<br><br>**Constraints**: *Maximum Items*: `100` | List<String> getSearchIdentifiers() | setSearchIdentifiers(List<String> searchIdentifiers) |
| `Message` | `String` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "message": "This is a test",
  "searchIdentifiers": [
    "searchIdentifiers6",
    "searchIdentifiers5"
  ]
}
```

