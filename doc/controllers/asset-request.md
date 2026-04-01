# Asset Request

```java
AssetRequestApi assetRequestApi = client.getAssetRequestApi();
```

## Class Name

`AssetRequestApi`

## Methods

* [Update Asset Request](../../doc/controllers/asset-request.md#update-asset-request)
* [Create Asset Request](../../doc/controllers/asset-request.md#create-asset-request)
* [Delete Asset Request](../../doc/controllers/asset-request.md#delete-asset-request)
* [Get Asset Request](../../doc/controllers/asset-request.md#get-asset-request)


# Update Asset Request

For an asset request that has successfully posted through the Asset Request API, the user will be able to update any field of the asset request.

```java
CompletableFuture<ApiResponse<AssetRequestResult>> updateAssetRequestAsync(
    final UUID uuid,
    final AssetUpdateRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |
| `body` | [`AssetUpdateRequest`](../../doc/models/asset-update-request.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```java
UUID uuid = UUID.fromString("60bd550c-3fea-4465-aa92-457c616e0bc8");
AssetUpdateRequest body = new AssetUpdateRequest.Builder(
    12345
)
.issuerName("1-800 Contacts")
.facilityName("Term Loan A")
.cusIpNumber("123AB45C")
.linNumber("123AB45C")
.loanXid("123AB45C")
.globalCommitment(10000000D)
.spreadType("LIBOR")
.spread(0.14D)
.maturityDate(DateTimeHelper.fromSimpleDate("2025-05-22"))
.marketTradeType("PRI")
.privateFacility(false)
.comments("This is a test.")
.priority("Normal")
.build();

assetRequestApi.updateAssetRequestAsync(uuid, body).thenAccept(result -> {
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


# Create Asset Request

Based on user supplied values a new asset request will be submitted. When successful a request ID will be returned to provide the user with the ability to search for the status or to delete the asset request.

```java
CompletableFuture<ApiResponse<AssetRequestResult>> createAssetRequestAsync(
    final UUID uuid,
    final AssetRequestInput body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |
| `body` | [`AssetRequestInput`](../../doc/models/asset-request-input.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```java
UUID uuid = UUID.fromString("b576d4f6-0deb-4b40-b9dd-16178216cbbd");
AssetRequestInput body = new AssetRequestInput.Builder()
    .issuerName("1-800 Contacts")
    .facilityName("Term Loan A")
    .cusIpNumber("123AB45C")
    .linNumber("123AB45C")
    .loanXid("123AB45C")
    .globalCommitment(10000000D)
    .spreadType("LIBOR")
    .spread(0.14D)
    .maturityDate(DateTimeHelper.fromSimpleDate("2025-05-22"))
    .marketTradeType("PRI")
    .privateFacility(false)
    .comments("This is a test.")
    .priority("Normal")
    .build();

assetRequestApi.createAssetRequestAsync(uuid, body).thenAccept(result -> {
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


# Delete Asset Request

The user will have the ability to cancel (delete) a new asset request. The user will be restricted to only those asset requests submitted by their organization.

```java
CompletableFuture<ApiResponse<AssetRequestResult>> deleteAssetRequestAsync(
    final UUID uuid,
    final AssetDeleteRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |
| `body` | [`AssetDeleteRequest`](../../doc/models/asset-delete-request.md) | Body, Optional | asset request for deletion |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AssetRequestResult`](../../doc/models/asset-request-result.md).

## Example Usage

```java
UUID uuid = UUID.fromString("fbf5094c-accf-4fe1-b7da-4ce29a950c7d");
AssetDeleteRequest body = new AssetDeleteRequest.Builder(
    12345
)
.comments("This is a test.")
.build();

assetRequestApi.deleteAssetRequestAsync(uuid, body).thenAccept(result -> {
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


# Get Asset Request

For an asset request that has successfully posted, the user will be able to retrieve the current status of that asset. This will allow the user to follow the steps of the asset request process.

```java
CompletableFuture<ApiResponse<AssetRequestStatus>> getAssetRequestAsync(
    final UUID uuid,
    final int requestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `UUID` | Header, Required | Unique request identifier |
| `requestId` | `int` | Template, Required | requestId<br><br>**Constraints**: `>= 1`, `<= 2147483647` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AssetRequestStatus`](../../doc/models/asset-request-status.md).

## Example Usage

```java
UUID uuid = UUID.fromString("e5a5532d-2479-46d2-bf99-e5f44022d922");
int requestId = 12345;

assetRequestApi.getAssetRequestAsync(uuid, requestId).thenAccept(result -> {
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

