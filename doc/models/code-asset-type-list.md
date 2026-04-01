
# Code Asset Type List

Code Asset Type List

## Structure

`CodeAssetTypeList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CodeType` | `String` | Optional | Code type<br><br>**Constraints**: *Maximum Length*: `25` | String getCodeType() | setCodeType(String codeType) |
| `Codes` | [`List<CodeType>`](../../doc/models/code-type.md) | Optional | Codes array<br><br>**Constraints**: *Maximum Items*: `500` | List<CodeType> getCodes() | setCodes(List<CodeType> codes) |
| `AssetTypes` | [`List<AssetType>`](../../doc/models/asset-type.md) | Optional | Asset type array<br><br>**Constraints**: *Maximum Items*: `500` | List<AssetType> getAssetTypes() | setAssetTypes(List<AssetType> assetTypes) |
| `Message` | `String` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "codeType": "ASSET_TYPE",
  "message": "This is a test",
  "codes": [
    {
      "code": "code0",
      "description": "description8"
    },
    {
      "code": "code0",
      "description": "description8"
    }
  ],
  "assetTypes": [
    {
      "assetType": "assetType0",
      "subAssetType": "subAssetType4"
    }
  ]
}
```

