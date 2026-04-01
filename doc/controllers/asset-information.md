# Asset Information

```java
AssetInformationApi assetInformationApi = client.getAssetInformationApi();
```

## Class Name

`AssetInformationApi`

## Methods

* [Search Identifiers](../../doc/controllers/asset-information.md#search-identifiers)
* [Get Code List](../../doc/controllers/asset-information.md#get-code-list)
* [Get Assets Lookup](../../doc/controllers/asset-information.md#get-assets-lookup)
* [Get Assets](../../doc/controllers/asset-information.md#get-assets)


# Search Identifiers

There is a maximum of 5 values that will be returned to the user. These are the available Search Identifiers used in the lookup API.

```java
CompletableFuture<ApiResponse<SearchIdentifiers>> searchIdentifiersAsync(
    final UUID uuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SearchIdentifiers`](../../doc/models/search-identifiers.md).

## Example Usage

```java
UUID uuid = UUID.fromString("f6c7f7cc-a3d5-47dd-8788-7aa522a3cce1");

assetInformationApi.searchIdentifiersAsync(uuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof BaseErrorModelException) {
        BaseErrorModelException baseErrorModelException = (BaseErrorModelException) cause;
        baseErrorModelException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Code List

Returns all results for the code type (i.e. country) entered. The results include codes and descriptions for the entered code type.

```java
CompletableFuture<ApiResponse<CodeAssetTypeList>> getCodeListAsync(
    final UUID uuid,
    final String codeType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |
| `codeType` | `String` | Template, Required | Code Type<br><br>**Constraints**: *Maximum Length*: `25` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CodeAssetTypeList`](../../doc/models/code-asset-type-list.md).

## Example Usage

```java
UUID uuid = UUID.fromString("b927d2df-32c2-4ff6-b95d-403258e438a3");
String codeType = "ASSET_TYPE";

assetInformationApi.getCodeListAsync(uuid, codeType).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof BaseErrorModelException) {
        BaseErrorModelException baseErrorModelException = (BaseErrorModelException) cause;
        baseErrorModelException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets Lookup

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search across multiple search identifiers(retrieved from the GET Search Identifiers API), with multiple asset ids.

```java
CompletableFuture<ApiResponse<AssetLookUpResult>> getAssetsLookupAsync(
    final UUID uuid,
    final AssetLookUp body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |
| `body` | [`AssetLookUp`](../../doc/models/asset-look-up.md) | Body, Optional | input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AssetLookUpResult`](../../doc/models/asset-look-up-result.md).

## Example Usage

```java
UUID uuid = UUID.fromString("73a20683-03f2-4425-8093-d757101d1746");
AssetLookUp body = new AssetLookUp.Builder(
    "CUSIP Number",
    "12345ABC",
    1
)
.asOfDate(DateTimeHelper.fromSimpleDate("2025-05-25"))
.assetType("Facility")
.subAssetType("Term Loan")
.build();

assetInformationApi.getAssetsLookupAsync(uuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof BaseErrorModelException) {
        BaseErrorModelException baseErrorModelException = (BaseErrorModelException) cause;
        baseErrorModelException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search multiple assets using their Asset ID.

```java
CompletableFuture<ApiResponse<Assets>> getAssetsAsync(
    final UUID uuid,
    final String assetIds)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |
| `assetIds` | `String` | Query, Required | semicolon separated asset id list<br><br>**Constraints**: *Maximum Length*: `2000` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Assets`](../../doc/models/assets.md).

## Example Usage

```java
UUID uuid = UUID.fromString("2603dd4d-d3ea-400c-842c-71288cc2c412");
String assetIds = "12345;67890";

assetInformationApi.getAssetsAsync(uuid, assetIds).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof BaseErrorModelException) {
        BaseErrorModelException baseErrorModelException = (BaseErrorModelException) cause;
        baseErrorModelException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |

